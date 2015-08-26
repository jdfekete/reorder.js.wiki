> [Wiki](Home) ▸ **API Reference**

Everything in Reorder.js is scoped under the `reorder` namespace.

Reorder.js uses [semantic versioning](http://semver.org). You can find the current version of Reorder.js as `reorder.version`.

See one of:
* [Core](#reorder-core) - Matrix, Graphs, Permutations
* [Conversion](#reorder-conversions) - Converting Matrix into Graphs and vice versa
* [Reordering](#reorder-reorder) - Finding a good order
* [Visualization](#reorder-visualization) - Visualizing the results

## [Reorder.js (core)](Core)

### [Matrix](Matrix)

* [reorder.condition](Matrix#condition) - scale the rows of a matrix to be in [0,1].
* [reorder.mat2graph](Matrix#mat2graph) - transform a matrix into a graph.
* [reorder.random_matrix](Matrix#random_matrix) - generate a random matrix of size (n,m).
* [reorder.transpose](Matrix#transpose) - transpose a matrix (swap rows/columns).

### [Graph](Graph)

* [reorder.graph](Graph#graph) - create a graph object.
* [graph.nodes](Graph#nodes) - get or set the array of nodes.
* [graph.node_indices](Graph#node_indices) - return the list of node indices.
* [graph.generate_nodes](Graph#generate_nodes) - fills the graph with n nodes.
* [graph.links](Graph#links) - get or set the array of links between nodes.
* [graph.link_indices](Graph#link_indices) - return the list of node indices.
* [graph.link_distance](Graph#link_distance) - get or set the link distance.
* [graph.directed](Graph#directed) - get or set whether the graph is directed or not.
* [graph.init](Graph#init) - initialize the graph structure.
* [graph.edges](Graph#edge) - return the edges connected to a node.
* [graph.inEdges](Graph#inEdges) - return the incoming edges of a node in a directed graph.
* [graph.outEdges](Graph#outEdges) - return the outgoing edges of a node in a directed graph.
* [graph.degree](Graph#degree)  - return the degree (number of edges) of a node.
* [graph.inDegree](Graph#inDegree) - return the number of incoming edges of a node in a directed graph.
* [graph.outDegree](Graph#outDegree) - return the number of outgoing edges of a node in a directed graph.
* [graph.sinks](Graph#sinks) - return the nodes with no outgoing edges in a directed graph.
* [graph.sources](Graph#sources) - return the nodes with no incoming edges in a directed graph.
* [graph.distance](Graph#distance) - return the distance of a link.
* [graph.neighbors](Graph#neighbors) - return the list of nodes with an edge to the specified node.
* [graph.other](Graph#other) - return the other endpoint of an edge, given a link and an edge.
* [graph.components](Graph#components) - return the list of connected components of the graph.

### [Permutation](Permutation)

## [Conversion](Conversion)

## [Reordering](Reordering)

## [Visualization](Visualization)

## [Tweaking](Tweaking)
