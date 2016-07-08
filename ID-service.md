Generates ranges of unique identifiers.

We use a simple [Python implementation](https://github.com/saalfeldlab/id-service).

##Protocol

- request a range of n ids (e.g. 100)
```json
{"count" : 100
}
```

- answer to ids request specifies the range by `[begin, end]`
```json
{"begin": 245,
 "end": 345
}
```

