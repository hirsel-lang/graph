# Hirsel graph

`hirsel.ai/graph@1` provides deterministic algorithms on directed and undirected
multigraphs. Version 1.1.0 requires Hirsel 0.5.0 or later and toolchain `std@1`.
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

A graph takes 4 bytes per vertex and 12 bytes per stored arc. The build is a
radix sort in linear time, with up to two 16-byte records per arc as scratch
space. All other operations except closure use linear scratch space per vertex,
and Dijkstra also queues 4 bytes per successful relaxation.

`shortest_path_bfs` and `reachable` search an undirected graph from both ends,
and a directed graph from the source, because no reverse arcs are stored.
Dijkstra keeps vertices in buckets by path cost. It takes the width of a bucket
from a sample of the weights, and may scan a vertex again if its cost falls
within a bucket. A bucket with a large share of the vertices is scanned in order
of ID, which follows the order of memory. If it meets a weight of zero, or has
scanned twice the arcs of the graph, it starts again with one cost per bucket
and a 64-way bitmap tree that puts vertices of equal cost in order. Topological
order keeps its ready vertices in the same kind of tree.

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
[CI](.github/workflows/laws.yml) runs the laws.
