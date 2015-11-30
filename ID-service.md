Generates ranges of unique identifiers.

##Protocol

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

