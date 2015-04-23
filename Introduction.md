**Reorder.js** is a JavaScript library for reordering numerical tables and graph/networks.

# Introduction

Visualizing data tables and graph/network can be done using a matrix visualization. [Jacques Bertin](https://en.wikipedia.org/wiki/Jacques_Bertin), the French cartographer and visualization pioneer explained in his book "Semiology of Graphics" that, to make sense of a matrix, it should first be correctly ordered. This is what the **Reorder.js** library is doing.

Ordering is also useful for other purposes. For example, if you want to visualize with [Parallel Coordinates](https://en.wikipedia.org/wiki/Parallel_coordinates), you should provide an order for the dimension axes. **Reorder.js** can be used to find an good default order.

# Concepts

**Reorder.js** is based on two concepts: *matrix* and *graph*. A *matrix* is simply a table of *n* rows and *m* columns containing numerical values. A *graph* is a mathematical object made of a list of *vertices* or *nodes*, and *edges* or *links* connecting them. There is an equivalence between matrices and graphs.

