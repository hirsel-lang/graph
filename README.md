# Hirsel graph

`hirsel.ai/graph@1` provides deterministic algorithms on directed and undirected
multigraphs. Version 1.2.0 requires Hirsel 0.5.0 or later and toolchain `std@1`.
All exports are pure. The package and its tests require no grants.

## Example

With the package bound as `graph`, the cheapest route can differ from the
fewest-hop route.

```hirsel
let edges: List[graph.Edge] = [
    graph.Edge(from: 0, to: 2, weight: 9),
    graph.Edge(from: 0, to: 1, weight: 2),
    graph.Edge(from: 1, to: 2, weight: 3),
]
let limits = graph.Limits(max_vertices: 4, max_arcs: 3)
let Ok(g) = graph.build(4, Directed, edges, limits) else {
    return Error(Exit(status: 1))
}
```

From 0 to 2, `graph.shortest_path_bfs` returns the single hop `[0, 2]`.
`graph.dijkstra` returns `[0, 1, 2]` at cost 5. Vertex 3 is isolated.
See the [executable example](examples/consumer/main.hirsel).

## API

`graph.build(n, direction, edges, limits)` validates vertex IDs in `0 .. n`
and builds an immutable `Graph` in compressed sparse row (CSR) form.
An `Edge` has three `u64` fields, `from`, `to` and `weight`. Use weight 1
for unweighted graphs. Each directed edge or self-loop uses one stored arc.
An undirected edge between different vertices uses two. Parallel edges
retain their multiplicity. Input order has no effect on results.

| Operation | Contract |
|---|---|
| `vertex_count(g)`, `arc_count(g)` | Number of vertices and stored arcs respectively. |
| `is_directed(g)` | The direction mode given to `build`. |
| `neighbors(g, v)` | Borrowed outgoing row sorted by destination, then weight. `Neighbors` holds two columns: arc `i` leads to `row.to[i]` (`u32`) and has weight `row.weight[i]` (`u64`). |
| `reachable(g, s, t)` | Includes the zero-hop path from a vertex to itself. |
| `topological_order(g)` | Kahn's algorithm always removes the smallest ready index. Returns the lexicographically least order, `Cycle` or `RequiresDirected`. |
| `has_cycle(g)` | Counts loops in either direction mode and parallel edges in undirected graphs. |
| `strongly_connected(g)` | Iterative Tarjan. `Components.of[v]` gives a dense ID below `count`. Cross-component arcs point from higher to lower IDs. |
| `condensation(g)` | Returns `components` and a directed `dag`. Each distinct component pair retains only its minimum crossing weight. Internal edges disappear. |
| `connected_components(g)` | Weak connectivity, ignoring orientation. IDs follow the least member of each component. |
| `shortest_path_bfs(g, s, t)` | Minimum hop count, with lexicographically first vertex sequence on ties. |
| `dijkstra(g, s, t)` | Minimum sum of unsigned weights. Settles ties by vertex ID and keeps the first equal-cost predecessor. |
| `transitive_closure(g, max_cells)` | Reflexive boolean matrix indexed by source and target. Refuses with `CellLimit` before allocation if n² exceeds the budget. |

Both shortest-path functions return `Ok(Some(Path))` with `cost` and
`vertices` including both endpoints, or `Ok(None)` for unreachable targets.
Dijkstra accepts the full `u64` range and reports `DistanceOverflow` only
when every route to a reachable target exceeds that range.

## Searches with reusable scratch space

Both searches below run without allocation, in scratch space for graphs of up
to n vertices. They return the cost, or `Ok(None)` for unreachable targets, and
keep the path in the scratch space. A graph with more vertices than that gets
`ScratchTooSmall`.

```hirsel
let mut s = graph.astar_scratch(width * height)
let cost = graph.astar(g, from, to, Manhattan(width), mut s)?
let path = graph.astar_path(s)
```

| Operation | Contract |
|---|---|
| `astar(g, s, t, estimate, mut scratch)` | A cheapest path if no estimate exceeds the distance from its vertex to the target. Estimates need not be consistent: a vertex whose cost falls settles again. If one is too high, the path and its cost are real, but another path may be cheaper. |
| `Table(estimates)` | A borrowed view with an estimate for each vertex, zero for those past the end. With an empty table the search is Dijkstra's. |
| `Manhattan(width)` | An estimate for grids numbered row by row, whose arcs join cells that share an edge and cost at least 1. |
| `bidirectional(pair, s, t, mut scratch)` | The cost and the path of `dijkstra`, ties included, by a search from both ends. |
| `two_way(g)`, `one_way(pair)` | Pairs a graph with its reverse for `bidirectional`, and lends the graph back. An undirected graph is its own reverse. |
| `reversed(g)` | The same vertices with every arc turned around. |

A* settles the vertex with the least sum of cost and estimate, then the greatest
cost, then the lowest ID. It keeps the first predecessor of equal cost, so with
estimates of zero its path is that of `dijkstra`. Sums of 2^64 - 1 or more settle
last, by ID. Weights are unsigned, so there are no negative ones.

## Distance fields

`graph.field` keeps the distance of every vertex to one target, and the next
vertex on the way there, while arcs change.

| Operation | Contract |
|---|---|
| `build(g, target)` | Copies the arcs and finds all distances. Weights must be from 1 to 2^32 - 1, or it returns `InvalidCost`. The cheapest of parallel arcs counts. |
| `from_edges(n, direction, edges, limits, target)` | Finds the same routes with the same limits and errors as `graph.build` followed by `field.build`. Use this when you only need the field. |
| `repair(mut f, edits)` | Applies `Edit(from, to, cost)` in order and corrects the field. `Some(cost)` sets the cost of an arc and `None` removes the arc. In an undirected graph, an edit sets both arcs of an edge. An invalid edit changes nothing. |
| `repair_one(mut f, edit)` | Applies one edit with the same guarantees as `repair` without constructing an edit list. |
| `retarget(mut f, target)` | Moves the target and finds all distances again. |
| `distance(f, v)` | The least cost from `v` to the target, or `None` if there is no path. |
| `next(f, v)` | The lowest neighbor on a cheapest path, or `None` at the target and without a path. |
| `target(f)` | The current target. |
| `work(f)` | Vertices `settled`, arcs `scanned` and distances `rebuilt` since the build began. |

For directed input without loops, `from_edges` can place arcs directly in the
field when each source lists destinations in strictly increasing order. When
every arc also points to a higher ID, or every arc points to a lower one,
the initial solve needs no queue. The `settled` counter counts dequeued vertices,
so it is zero for that solve. Edits and retargeting can still use any arcs.

After any sequence of edits, distances and next vertices equal those of a new
build. A repair discards the vertices that have lost their last cheapest path,
in order of distance, then settles them again from their neighbors, along with
those that gained a cheaper path. If it would discard more than a quarter of
all vertices, it rebuilds the field.

These are times on one core of an i9-13900 for grids with an eighth of the cells
closed and costs from 1 to 4. A scatter changes single arcs anywhere, and a
crater closes or opens the cells around one point. A rebuild settles all
vertices and does not include the edits.

| Vertices | Rebuild | Edits | Repair, scatter | Repair, crater |
|--:|--:|--:|--:|--:|
| 4,096 | 126 µs | 1 | 0.5 µs | 0.9 µs |
| 4,096 | 126 µs | 16 | 7.1 µs | 3.2 µs |
| 4,096 | 126 µs | 256 | 196 µs | 19 µs |
| 4,096 | 126 µs | 4,096 | 385 µs | 222 µs |
| 16,384 | 540 µs | 1 | 0.7 µs | 1.4 µs |
| 16,384 | 540 µs | 16 | 12 µs | 4.6 µs |
| 16,384 | 540 µs | 256 | 308 µs | 33 µs |
| 16,384 | 540 µs | 4,096 | 1.1 ms | 189 µs |
| 65,536 | 2.8 ms | 1 | 1.9 µs | 3.0 µs |
| 65,536 | 2.8 ms | 16 | 22 µs | 4.8 µs |
| 65,536 | 2.8 ms | 256 | 948 µs | 57 µs |
| 65,536 | 2.8 ms | 4,096 | 4.2 ms | 344 µs |
| 262,144 | 11.8 ms | 1 | 1.9 µs | 5.0 µs |
| 262,144 | 11.8 ms | 16 | 26 µs | 7.9 µs |
| 262,144 | 11.8 ms | 256 | 1.1 ms | 25 µs |
| 262,144 | 11.8 ms | 4,096 | 22.6 ms | 284 µs |

A repair costs more than a rebuild when the edits touch a large share of the
graph: above, for 4,096 scattered edits at every size, and for 256 scattered or
4,096 crater edits on 4,096 vertices. To replace most arcs, build a new field.

## Incremental connectivity

Use `graph.union_find.new(n)` to start with n singletons. `add_node(mut sets)`
returns the next zero-based ID. `len` counts nodes and `component_count` counts
disjoint sets. `union(mut sets, a, b)` returns `Some(true)` on a merge and
`Some(false)` when the nodes already belong to the same set. `find`, `connected`
and `component_size` also take mutable sets for path compression. All four
operations return `None` for any invalid ID. Representatives can change on
merges. Union by size and path compression give amortized O(α(n)) operations.

## Bounds

Choose `max_vertices` and `max_arcs` to fit the caller's memory budget.
Construction refuses excess sizes with `VertexLimit` or `ArcLimit`.
Vertex IDs and arc positions are stored in 32 bits, so a graph holds at most
4,294,967,295 vertices and as many arcs. `build` refuses more with the same two
errors, even if the limits allow them. Bad endpoints and query indices return
`InvalidVertex(id)`.

A graph takes 4 bytes per vertex and 12 bytes per stored arc. Construction
takes linear time. Directed graphs with at least as many edges as vertices
and at most eight arcs per row scatter into the final arrays and sort each
row in place. Other inputs use a radix sort with up to two 16-byte records
per arc as scratch space. All other operations except closure use linear
scratch space per vertex, and Dijkstra also queues 4 bytes per successful
relaxation.

`shortest_path_bfs` and `reachable` search an undirected graph from both ends,
and a directed graph from the source, because no reverse arcs are stored.
Dijkstra keeps vertices in buckets by path cost. It takes the width of a bucket
from a sample of the weights, and may scan a vertex again if its cost falls
within a bucket. A bucket with a large share of the vertices is scanned in order
of ID, which follows the order of memory. If it meets a weight of zero, or has
scanned twice the arcs of the graph, it starts again with one cost per bucket
and a 64-way bitmap tree that puts vertices of equal cost in order. Topological
order keeps its ready vertices in the same kind of tree.

A* and bidirectional search link their open vertices into lists by the highest
base-64 digit in which a key differs from the least one. A* orders the vertices of
the least sum in a small heap. An indexed heap takes the vertices whose sum falls,
and those with estimates of 2^32 or more. Scratch space stays linear in the
vertices. A pair for a directed graph holds the graph twice.
A field takes 16 bytes per arc of a directed graph and 8 per arc of an undirected
one, plus linear space per vertex. A row that outgrows its room moves to the end
of the arcs, and its old room is not used again.

Closure runs a BFS per vertex and stores n² booleans. The caller's Hirsel
root limit still applies to all allocations.

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun --test-timeout 180
hirsel pack . --output graph.hpkg
```

The [laws](laws/graph_laws.hirsel) include a 50,000-vertex chain and ring,
all 512 directed graphs on three vertices, and 30,000 small weighted graphs
compared with a textbook search, up to costs past the integer limit.
Bidirectional search must return the path of `dijkstra` on all of them. A* is
[compared](laws/search_laws.hirsel) with a textbook search that scans for the
next vertex, under estimates that are zero, exact, halved, inconsistent and too
high. Distance fields are [compared](laws/field_laws.hirsel) after every batch
of edits with full relaxation over a matrix, and on grids with a new build.
[CI](.github/workflows/laws.yml) runs the laws.
