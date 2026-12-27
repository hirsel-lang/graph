# petgraph cases

The cases of `tests/graph.rs` in petgraph 0.8.3 (`162903562ce5b00cdba390a0d9c1bb80f1c75bf5`, MIT,
[PETGRAPH-LICENSE](PETGRAPH-LICENSE)) and the example of its `dijkstra`.

| petgraph case | Law in `graph_laws` |
| --- | --- |
| `test_toposort`, `test_toposort_eq`, `is_cyclic_directed` | `kahn_always_takes_the_smallest_ready_index` |
| `test_has_path` | `every_arc_is_reachable_but_islands_are_separate` |
| `scc`, `tarjan_scc` | `tarjan_emits_sinks_first_and_condenses_parallel_crossings`, `undirected_tarjan_after_removing_bridge`, `diamond_and_edges_into_finished_components` |
| `condensation` with `make_acyclic` | `tarjan_emits_sinks_first_and_condenses_parallel_crossings` |
| `connected_comp` | `weak_components_include_isolated_vertices_and_reverse_arcs` |
| `cyclic` | `parallel_arcs_and_undirected_cycles` |
| `dijkstra` example | `unit_weight_distances_and_unreachable_target` |
| `dijk` | Not copied: `kronecker_routes_keep_cost_and_tie_order` checks weighted undirected distances |

These have no counterpart, because the package has no such operation:

- editing or mapping a built graph, and edge and index iterators: `undirected`, `selfloop`,
  `multi`, `update_edge`, `try_update_edge`, `without`, `walk_edges`, `index_twice_mut`, `retain`,
  `from_edges`, `oob_index`, `degree_sequence`, `neighbor_order`,
  `neighbors_selfloops`, `iter_*`, `test_edge*`,
  `test_node_*`, `test_neighbors_*`, `test_weight_iterators`, `test_map*`, `test_filter_map*`,
  `test_try_add_*` and `filter*`; the package's own row order and limits are in
  `parallel_arcs_and_undirected_cycles` and `invalid_vertices_and_resource_limits`
- narrow index types: `usize_index`, `u8_index*`
- traversal objects and visitors: `dfs`, `dfs_order`, `bfs`, `dfs_visit`, `filtered_post_order`
- other algorithms: `test_astar_*`, `bipartite`, `test_dominators_simple_fast`, `test_generate_*`,
  `dot`, and `condensation` that keeps parallel crossings
- resumable topological walks: `toposort_generic`
