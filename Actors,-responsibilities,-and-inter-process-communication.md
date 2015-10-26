Here we document the different actors in an interactive, prediction-augmented, segmentation and proofreading workflow, and how they communicate to achieve a coherent segmentation.

All the actors will use ZMQ + JSON as a communication protocol. This ensures broad and simple interoperability between processes written in different languages. Given the heterogeneous backgrounds of the wider Saalfeld team, this is an enormous advantage.

If performance becomes an issue, JSON can be replaced quite simply by Protobuf.

# Actors

There are at least four kinds of actors in this problem:

- **Reference volume**: This consists of the grayscale images and the initial segmentation (aka superpixel map). It's important that all other actors agree on the reference volume, because communication can then be limited to references to this volume.
- **Solvers**: Using the reference volume and feature computations, they can *learn* a model given superpixel groupings (superpixels known to belong to the same segment) and exclusions (superpixels known to belong to different segments), and *predict* new superpixel *solutions*, which are segmentations and associated confidences.
- **Clients**: These visualize the reference and solutions, and allow operations that create new groupings and exclusions.
- **Hypothesis generators**: These are a bit like *stochastic solvers*. They generate candidate segmentations. (Do these have confidences associated with them?)

# Messaging protocols

The actors need to exchange information. For example, a client can send groupings and exclusions to a solver, which can then retrain and resolve, and send back a solution (whole or partial) to the client.