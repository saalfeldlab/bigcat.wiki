Here we document the different actors in an interactive, prediction-augmented, segmentation and proofreading workflow, and how they communicate to achieve a coherent segmentation.

All the actors will use ZMQ + JSON as a communication protocol. This ensures broad and simple interoperability between processes written in different languages. Given the heterogeneous backgrounds of the wider Saalfeld team, this is an enormous advantage.

If performance becomes an issue, JSON can be replaced quite simply by Protobuf.

# Actors

There are at least four kinds of actors in this problem:

<dl>
<dt>Reference volume</dt>
<dd>This consists of the grayscale images, the initial segmentation (*fragments*), and optionally the pixel-wise boundary probability map. It's important that all other actors agree on the reference volume, because communication can then be limited to references to this volume.</dd>
<dt>Solvers</dt>
<dd>Using the reference volume and feature computations, they can *learn* a model given candidate segments (fragments known to belong together) and separations (fragments known to be separate), and *predict* new *solutions*, which are segmentations and associated confidences.</dd>
<dt>Clients</dt>
<dd>These visualize the reference and solutions, and allow operations that create new groupings and separations.</dd>
<dt>Hypothesis generators</dt>
<dd>These are a bit like *stochastic solvers*. They generate candidate segmentations. (Do these have confidences associated with them?)</dd>
<dt>[[CRAG store]]</dt>
<dd>Graph storage for segmentations, candidates, and edges.</dd>
<dt>[[ID service]]</dt>
<dd>Generates ranges of unique identifiers.</dd>
</dl>

## Questions:

- The reference volume could be versioned. Should clients and solvers specify the reference once, or in each message? How do we ensure that they are talking about the same thing?
  - For communication with the solver server it would probably make most sense to send the version with each mesasage. When sending messages for training classifiers for edge labels in the region adjacency graph, the provided labels can be assigned to the appropriate version. During training, all training examples are used by traversing the (linear) version history and adding training examples with features derived from the features of the respective version.
- How do we ensure that we can transfer all prior information from solvers/clients to new versions of the reference volume?
- What events trigger a new version?
  - I (@hanslovsky) am currently in favor of a sequential version history (no branching) where the latest change overwrites any previous changes in case of conflict. Only events that change the underlying initial supervoxel segmentation should trigger new versions. Currently, the only such event would be painting into the supervoxel layer.
- Should merge and detach messages indicate whether they are meant as a suggestion/training example or hard constraint?

# Data types

There are many data types required to segment a volume. Different actors will need various of these, and need to keep them in sync.

- grayscale data.
- pixel-level boundary predictions.
- initial segmentation (made up of a partition of the image space into *fragments*)
- region adjacency graph(s) (with or without confidences) (with or without features)
- look-up tables (LUTs) (maps from fragments to segments and vice versa)
- segment candidate hierarchies (with or without confidences/branch heights)
- paths

# Messaging protocols

The actors need to exchange information. For example, a client can send groupings and separations to a solver, which can then retrain and resolve, and send back a solution (whole or partial) to the client.

Initially, we will communicate using JSON, because it has the virtue of being human-readable, which is an enormous boon for debugging.

In this section, we describe possible schemas for the interface between actors.

## reference <-> any

Possible message types:

- Request unique ID: solvers and clients need to define new fragments that are not in the initial segmentation (e.g. the segment resulting from merging several other segments).  To effectively communicate about these higher-order structures (e.g. nodes in an agglomeration tree), these need to be unused by other solvers/clients. One way to ensure this is by having the reference provide them. These could be single or batched. (Indeed, it could be like a RAM model, where solvers/clients request part of the address space, similar to malloc, and can choose to release it e.g. if an experiment finishes.)
- Another option is for fragments to be sequential but higher-order segments to be hashes of their included fragments. One downside to this is that sequential higher-order segments are useful for some implementations, including Gala. (But this could be fixed by a simple mapping internal to the solver.)

## clients -> solvers, hypothesis generators

Possible message types:

- merge fragments (2 or more)
- separate two fragments
- separate a fragment from a list of other fragments
- isolate a fragment (separates the fragment form any segment candidate that includes it, in other words, separates the fragment from all adjacent fragments).  An isolated fragment will wither stand alone forever or will be merged to either of its neighbors by overriding subsequent merges. 
- *split* a fragment from the initial segmentation.  This means creating one or more new fragments and removing one or more reference fragments.  This alters the reference and we might leave this to later iterations of the schema.
- paint a fragment. This actually edits the reference volume.

![superpixel-drag](https://github.com/saalfeldlab/bigcat/wiki/superpixel-drag.png)

Schema proposal:

- merge
```json
{"type": "merge",
 "data": {"fragments": [1, 2, 3]}
}
```

- separate; remove a fragment from a subset of its neighbors. This can be specified in the "from" list, or, an empty list can be transmitted, in which case that fragment is separated from *all* its neighbors in the fragment adjacency graph. This is obviously not the end goal, but can be fixed with history overriding.
```json
{"type": "separate",
 "data": {"fragment": 3,
          "from": [4]}
}
```

- merge and separate; merge a list of fragments and separate all fragments in this list from another list of fragments.  In the client, this can be used to 'confirm' that the currently visible merge of a set of fragments is correct and complete in the field of view.
```json
{"type": "merge-and-separate",
 "data": {"fragments": [3, 4],
          "from": [5, 6, 7]}
}
```

- paint a fragment, to update the reference volume. This uses linearized, C-order coordinates into the reference volume.
```json
{"type": "paint",
 "data": {"label": 99,
          "indices": [4, 5, 6, 93, 94, 95, 183]}
}
```

- request data, when the client wants to display the latest segmentation:
```json
{"type": "request",
 "data": {
     "what": "fragment-segment-lut",
     "timeout": 3.0
 }
}
```

Optionally, both of the above could include a `'reference': <hash>` element to specify the reference volume being used.

## solvers -> clients

Possible message types:

- suggested merges (fragment pair + confidence)
- suggested segmentation (fragments -> segment LUT)
- segment candidate hierarchy (e.g. list of `(parent, height, child, child)` tuples)

Proposed message schema:

- suggested merges:
```json
{"type": "pair-prediction",
 "data": {
     "segments": [5, 6],
     "score": 0.25,
     "score_type": "p_merge"
 }
}
```

- suggested segmentation LUT:
```json
{"type": "fragment-segment-lut",
 "data": {
     "fragments" : [7, 5, 6],
     "segments" : [8, 8, 9]
 }
}
```

- segment hierarchy. We separate tree and node heights because they have different types. The tree is assumed to be binary, and we use separate arrays for parents, "left" children, and "right" children, for efficiency of message transmission. Branch heights of children are assumed to be 0. (Or 1, if we use Pr(merge) instead of Pr(boundary).)
```json
{"type": "hierarchy",
 "data": {
     "parents": [7, 8],
     "children0": [5, 1],
     "children1": [6, 7],
     "heights": [0.50, 0.75]
 }
}
```

- paths, e.g. "Solver, find the most likely path from this synapse to a cell body":
```json
{"type": "path",
 "data": {
     "segments": [1, 2, 3]
 }
}
```

## hypothesis generators -> solvers

- candidate segmentation (LUT)

## Questions

- Do we want to use `Pr(merge)` or `Pr(boundary)` as our confidence values? I've always used `Pr(boundary)` but could be persuaded to switch. `Pr(boundary)` has the advantage that shortest path approaches can use the values directly, whereas `Pr(merge)` values would need to be transformed.
- Can the proposed messages encode everything that we want to express?

## Ideas

- With each new solution that the solver wants to send to the client, there is most likely a list of new constraints waiting to be considered in the next solving cycle.  The solver could now quickly test which of those constraints are in disagreement with the current solution and pass that along with the solution.  This may potentially provide useful feedback to users about how much they can expect to change with the next solution and where to focus proofreading. 
