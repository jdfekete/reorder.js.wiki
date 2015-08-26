> [Wiki](Home) ▸ **API Reference**

Everything in Reorder.js is scoped under the `reorder` namespace.

Reorder.js uses [semantic versioning](http://semver.org). You can find the current version of Reorder.js as `reorder.version`.

See one of:
* [Core](#reorder-core) - Matrix, Graphs, Permutations
* [Conversion](#reorder-conversions) - Converting Matrix into Graphs and vice versa
* [Reordering](#reorder-reorder) - Finding a good order
* [Measures](#reorder-measures) - Quality measures
* [Visualization](#reorder-visualization) - Visualizing the results
* [Linear Algrebra](#reorder-linearalgrebra) - Linear Algebra

## [Reorder.js (core)](Core)

### [Matrix](Matrix)

* [reorder.condition](Matrix#condition) - scale the rows of a matrix to be in [0,1].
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
* [reorder.graph_random_erdos_renyi](Graph#random) - return a random graph.
* [reorder.graph_empty](Graph#graph_empty) - return a graph with a specified number of nodes and no links.
* [reorder.graph_random](Graph#graph_random) - return a random graph with a specified size.
* [reorder.graph_complete](Graph#graph_complete) - return a complete graph with a specified size.
* [reorder.graph_connect](Graph#graph_connect) - connect all the components of a specified graph.
* [reorder.all_pairs_distance](Graph#all_pairs_distance) - return the distance matrix of the weighted graph.
* [reorder.bfs](Graph#bfs) - apply a function over the nodes of a graph in Breadth-First order.
* [reorder.bfs_distances](Graph#bfs_distances) - compute the Breadth-First distances from a node of a graph.
* [reorder.all_pairs_distance_bfs](Graph#all_pairs_distance_bfs) - compute the distance between all nodes of a graph using the Breadth-First-Search algorithm.

### [Permutation](Permutation)

* [reorder.permutation](Permutation#permutation) - return a identity permutation of a specified length.
* [reorder.inverse_permutation](Permutation#inverse_permutation) - return the inverse of a permutation so that `inverse_permutation(permutation(i)) == i`.
* [reorder.permute](Permutation#permute) - apply a permutation to a list/vector.
* [reorder.permute_inplace](Permutation#permute_inplace) - permutes a list/vector in place.
* [reorder.permute_transpose](Permutation#permute_transpose) - permutes the columns of an array.
* [reorder.randomPermutation](Permutation#randomPermutation) - return a random permutation of a specified length.
* [reorder.stable_permute](Permutation#stable_permute) - apply a permutation that starts with the lowest index of the two ends.


## [Conversion](Conversion)

* [reorder.mat2graph](Matrix#mat2graph) - transform a matrix into a graph.
* [reorder.graph2mat](Conversion#graph2mat) - return a matrix from a graph.
* [reorder.graph2valuemats](Conversion#graph2valuemats) - return a valued matrix from a weighted graph.

## [Reordering](Reordering)

* [reorder.valuemats_reorder](Reordering#valuemats_reorder) - reorder an undirected graph using its value matrix and a matrix ordering algorithm.
* [reorder.barycenter_order](Reordering#barycenter_order) - reorder a graph using the barycenter heuristic.
* [reorder.adjacent_exchanges](Reordering#adjacent_exchanges) - improves a barycenter_order by swapping adjacent vertices when that decreases the number of crossings.
* [reorder.bfs_order](Reordering#bfs_order) - reorder an undirected graph using a Breadth-First order.
* [reorder.cuthill_mckee_order](Reordering#cuthill_mckee) - reorder an undirected graph using the Cuthill-McKee bandwith reduction algorithm (bad).
* [reorder.reverse_cuthill_mckee](Reordering#reverse_cuthill_mckee) - reorder an undirected graph using the Reverse Cuthill-McKee bandwith reduction algorithm (bad).
* [reorder.optimal_leaf_order](Reordering#optimal_leaf_order) - reorder a table using the Optimal Leaf Ordering algorithm.
* [optimal_leaf_order.distance](Reordering#distance) - get or set the distance function for the optimal leaf ordering algorithm.
* [optimal_leaf_order.linkage](Reordering.linkage) - get or set the linkage for the hierarchical clustering used by the optimal leaf ordering algorithm.
* [optimal_leaf_order.distance_matrix](Reordering#distance_matrix) - get of set the distance matrix used for computing the optimal leaf order.
* [reorder.order](Reordering#order) - Manipulation and control of optimal leaf ordering parameters to interact with the reordering.
* [order.distance](Reordering#order_distance) - get or set the distance function for the optimal leaf ordering.
* [order.linkage](Reordering#order_linkage) - get or set the linkage for the hierarchical clustering used by the optimal leaf ordering algorithm.
* [order.limits](Reordering#order_limits) - get or set the min/max indices of the matrix manipulated.
* [order.except](Reordering#order_except) - get or set ranges of indices the ordering algorithm should not change.
* [reorder.pca_order](Reordering#pca_order) - reorder a matrix using PCA.
* [reorder.sort_order](Reordering#sort_order) - reorder a matrix according to a sort function.
* [reorder.spectral_order](Reordering#spectral_order) - reorder a graph according to its Fiedler vector.


## [Measure](Measure)

* [reorder.bandwidth](Measure#bandwidth) - compute the bandwidth of an ordered graph.
* [reorder.edgesum](Measure#edgesum) - compute the edge sum measure of an ordered graph.
* [reorder.count_crossings](Measure#count_crossings) - compute the number of crossing of a 2-layer graph.

## [Visualization](Visualization)

## [Statistics/Linear Algebra](LinearAlgebra)

* [reorder.fiedler_vector](LinearAlgrebra#fiedler_vector) - compute the Fiedler vector of a graph: the eigenvector with the smallest non-null eigenvalue of the Laplacian of the graph.
* [reorder.correlation](LinearAlgrebra#correlation) - compute the Pearson correlation of two rows.
* [reorder.covariance](LinearAlgebra#covariance) - compute the covariance of two rows.
* [reorder.covariancetranspose](LinearAlgebra#covariancetranspose) - compute the covariance of two columns.
* [reorder.distance](LinearAlgebra#distance) - provide several distance functions.
* [distance.euclidean](LinearAlgebra#euclidean) - Euclidean (L2) distance.
* [distance.manhattan](LinearAlgebra#manhattan) - Manhattan (L1) distance.
* [distance.minkowski](LinearAlgebra#minkowski) - Minkowski distance.
* [distance.chebyshev](LinearAlgebra#chebyshev) - Chebyshev distance.
* [distance.hamming](LinearAlgebra#hamming) - Hamming distance.
* [distance.jaccard](LinearAlgebra#jaccard) - Jaccard distance.
* [distance.braycurtis](LinearAlgebra#braycurtis) - Braycurtis distance.
* [reorder.dist](LinearAlgebra#dist) - compute pairwise distances.
* [reorder.distmax](LinearAlgebra#distmax) - compute the maximum distance in a distance matrix.
* [reorder.distmin](LinearAlgebra#distmin) - compute the minimum distance in a distance matrix.
* [reorder.dist_remove](LinearAlgebra#dist_remove) - remove a line/column from a distance matrix.
* [reorder.hcluster](LinearAlgebra#hcluster) - hierarchical clustering.
* [hcluster.linkage](LinearAlgebra#linkage) - get or set the type of linkage.
* [hcluster.distance](LinearAlgebra#distance) - get or set the distance function.
* [hcluster.distanceMatrix](LinearAlgebra#distanceMatrix) - get or set the distance matrix.
* [reorder.laplacian](LinearAlgebra#laplacian) - compute the Laplacian of a graph.
* [reorder.mean](LinearAlgebra#mean) - compute the mean value of a vector.
* [reorder.meancolumns](LinearAlgebra#meancolumns) - compute a column containing the means of a matrix's rows.
* [reorder.meantranspose](LinearAlgebra#meantranspose) - compute the mean of a matrix column.
* [reorder.poweriteration](LinearAlgebra#poweriteration) - compute the eigenvector with the largest eigenvalue from a symmetric definite positive matrix using a power iteration.
* [reorder.poweriteration_n](LinearAlgebra#poweriteration_n] - compute the n eigenvectors with the largest eivenvalues from a symmetric definite positive matrix using a power iteration.
* [reorder.fix_distance_matrix](LinearAlgebra#fix_distance_matrix) - fix numerical precision issues with a computed distance matrix.
* [reorder.check_distance_matrix](LinearAlgebra#check_distance_matrix) - test if a matrix is symmetric definite positive.
* [reorder.ca](LinearAlgebra#ca) - compute the Correspondence Analysis (or decomposition) of a positive matrix.
