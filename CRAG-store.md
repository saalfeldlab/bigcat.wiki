##Storage

The CRAG store stores `candidate_assignments`, `segmentation_assignments`, `edges`, `node_type`, and `history`

`candidate_assignments`, `segmentation_assignments` are lookup tables with two columns `segmentA_id`, `segmentB_id`

`node_type` specifies arbitrary types of nodes, currently `user_merge`, `default`. `user_merge` means that this segment cannot be split.

`edges` store edges in the graph between segments, they have three columns `segmentA_id`, `segmentB_id`, `type`.  `type` is either `adjacency` or `separation`.  Adjacencies are defined over fragments, separations are defined over segments (fragments are segments).

##Protocol

Actions are either graph operations or sets of graph operations (transactions).

- generate a range of unused ids
```json
{"type": "create_ids",
 "data": {"number": 100}
}
```
- answer to ids request
```json
{"type": "ids",
 "data": {[0,1,...99]}
}
```

- create new nodes, use ids previously requested
```json
{"type": "add_segments",
 "data": {"ids": [0, 1, 2], "types": ["default", "default", "user_merge"]}
}
```

- remove nodes
```json
{"type": "remove_segments",
 "data": {"ids": [0, 1, 2]}
}
```

- create new edges
```json
{"type": "add_edges",
 "data": {"segmentsA": [0,2], "segmentsB": [1,3], "types": ["adjacency", "separation"]}
}
```

- remove specific edges between nodes
```json
{"type": "remove_edges",
 "data": {"segmentsA": [0,2], "segmentsB": [1,3]}
}
```

- remove all edges incident to the given nodes
```json
{"type": "remove_all_edges",
 "data": {"segments": [0,1,2,3]}
}
```

- create new segmentation assignments (directed, from child to parent)
```json
{"type": "add_segmentations",
 "data": {"segmentsA": [0,2], "segmentsB": [1,3]}
}
```

- remove specific edges between nodes
```json
{"type": "remove_edges",
 "data": {"nodesA": [0,2], "nodesB": [1,3]}
}
```

- remove all edges incident to the given nodes
```json
{"type": "remove_all_edges",
 "data": {"nodes": [0,1,2,3]}
}
```