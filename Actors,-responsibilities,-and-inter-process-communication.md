Here we document the different actors in an interactive, prediction-augmented, segmentation and proofreading workflow, and how they communicate to achieve a coherent segmentation.

All the actors will use ZMQ + JSON as a communication protocol. This ensures broad and simple interoperability between processes written in different languages. Given the heterogeneous backgrounds of the wider Saalfeld team, this is an enormous advantage.

If performance becomes an issue, JSON can be replaced quite simply by Protobuf.

# Actors

There are at least four kinds of actors in this problem:

- **Reference volume**: This consists of the grayscale images and the initial segmentation (aka superpixel map). It's important that all other actors agree on the reference volume, because communication can then be limited to references to this volume.
- **Solvers**: Using the reference volume and feature computations, they can *learn* a model given superpixel groupings (superpixels known to belong to the same segment) and exclusions (superpixels known to belong to different segments), and *predict* new superpixel *solutions*, which are segmentations and associated confidences.
- **Clients**: These visualize the reference and solutions, and allow operations that create new groupings and exclusions.
- **Hypothesis generators**: These are a bit like *stochastic solvers*. They generate candidate segmentations. (Do these have confidences associated with them?)

Questions:

- The reference volume could be versioned. Should clients and solvers specify the reference once, or in each message? How do we ensure that they are talking about the same thing?
- How do we ensure that we can transfer all prior information from solvers/clients to new versions of the reference volume?

# Data types

There are many data types required to segment a volume. Different actors will need various of these, and need to keep them in sync.

- grayscale data.
- superpixel map.
- region adjacency graph(s) (with or without confidences) (with or without features)
- look-up tables (LUTs) (maps from superpixels to regions and vice versa)
- region hierarchies (with or without confidences/branch heights)

# Messaging protocols

The actors need to exchange information. For example, a client can send groupings and exclusions to a solver, which can then retrain and resolve, and send back a solution (whole or partial) to the client.

Initially, we will communicate using JSON, because it has the virtue of being human-readable, which is an enormous boon for debugging.

In this section, we describe possible schemas for the interface between actors.

## reference <-> any

Possible message types:

- Request unique ID: solvers and clients need to define regions (superpixels or agglomerations of superpixels). To effectively communicate about these higher-order structures (e.g. nodes in an agglomeration tree), these need to be unused by other solvers/clients. One way to ensure this is by having the reference provide them.

## clients -> solvers, hypothesis generators

Possible message types:

- join regions (2 or more)
- separate superpixels (1 pair)
- separate superpixels (batch) (see figure; this might instead be encoded client-side as many 1 pair messages)
- *split* a superpixel. This alters the reference and we might leave this to later iterations of the schema.

![superpixel-drag](https://github.com/saalfeldlab/bigcat/wiki/superpixel-drag.png)

## solvers -> clients

Possible message types:

- suggested merges (superpixel pair + confidence)
- suggested segmentation (superpixel -> region LUT)
- region hierarchy (e.g. list of `(parent, height, child, child)` tuples)

## hypothesis generators -> solvers

- candidate segmentation (LUT)
