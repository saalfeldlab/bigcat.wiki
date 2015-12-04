Generates ranges of unique identifiers.

##Protocol


- forget all used ids
```json
{"type": "reset"
}
```
- inform about already used ids
```json
{"type": "set_used",
 "data": {"ids": [0, 1, 2, 3]}
}
```

- mark a whole range of ids as used (end being exclusive)
```json
{"type": "set_used_range",
 "data": {"begin": 0, "end": 3}
}
```

- generate a range of unused ids
```json
{"type": "create_ids",
 "data": {"number": 100}
}
```
- answer to ids request
```json
{"type": "ids",
 "data": {"ids": [0,1,...99]}
}
```

