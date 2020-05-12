# Graphs 
### discrete structures consisting of vertices and edges

Graphs are discrete structures consisting of vertices and edges that connect these vertices. There are different kinds of graphs, depending on whether edges have directions, whether multiple edges can connect the same pair of vertices, and whether loops are allowed. A path is a sequence of edges that begins at a vertex of a graph and travels from vertex to vertex along edges of the graph. As the path travels along its edges, it visits the vertices along this path, that is, the endpoints of these edges.

Problems in almost every conceivable discipline can be solved using graph models. Using graph models, we can determine whether it is possible to walk down all the streets in a city without going down a street twice, and we can find the number of colors needed to color the regions of a map. Graphs can be used to determine whether a circuit can be implemented on a planar circuit board. We can distinguish between two chemical compounds with the same molecular formula but different structures using graphs. We can determine whether two computers are connected by a communications link using graph models of computer networks. Graphs with weights assigned to their edges can be used to solve problems such as finding the shortest path between two cities in a transportation network. We can also use graphs to schedule exams and assign channels to television stations.

![image](https://github.com/ebajcar/web10049/blob/master/images/graphExample.jpg)

This computer network can be modeled using a graph in which the vertices (or nodes) of the graph represent the data centers and the edges represent communication links.

In the figure on the left, Oakville, Mississauga, and Brampton are vertices or nodes in the graph. In Figure 1, each pair of vertices is connected with a single edge. In Figure 2, there are multiple edges between each pair of vertices. In Figure 3, the graph contains loops, feedback loop at each data center for diagnostic purposes.

In all three figures, there is a simple loop among the three vertices as well.

These graphs are undirected; there are no arrows indicating in which direction the data flows, in fact the flow along each edge is in bi-direction.

Source: Discrete Mathematics

# Trees 
### connected undirected graphs with no simple circuits

Trees are often defined as undirected graphs with the property that there is a unique simple path between every pair of vertices

Trees were used as long ago as 1857, when the English mathematician Arthur Cayley used them to count certain types of chemical compounds. Since that time, trees have been employed to solve problems in a wide variety of disciplines. Trees are particularly useful in computer science, where they are employed in a wide range of algorithms. For instance, trees are used to construct efficient algorithms for locating items in a list. They can be used in algorithms, such as Huffman coding, that construct efficient codes saving costs in data transmission and storage. Trees can be used to study games such as checkers and chess and can help determine winning strategies for playing these games. Trees can be used to model procedures carried out using a sequence of decisions. Constructing these models can help determine the computational complexity of algorithms based on a sequence of decisions, such as sorting algorithms.

A rooted tree is a tree in which one vertex has been designated as the root and every edge is directed away from the root. A vertex of a rooted tree is called a leaf if it has no children. Vertices that have children are called internal vertices. The root is an internal vertex unless it is the only vertex in the graph, in which case it is a leaf. The level of a vertex v in a rooted tree is the length of the unique path from the root to this vertex. The level of the root is defined to be zero. The height of a rooted tree is the maximum of the levels of vertices. In other words, the height of a rooted tree is the length of the longest path from the root to any vertex.

![image](https://github.com/ebajcar/web10049/blob/master/images/treeT.png)

The terminology for trees has botanical and genealogical origins.

Suppose that T is a rooted tree. If v is a vertex in T other than the root, the parent of v is the unique vertex u such that there is a directed edge from u to v. When u is the parent of v, v is called a child of u. Vertices with the same parent are called siblings. The ancestors of a vertex other than the root are the vertices in the path from the root to this vertex, excluding the vertex itself and including the root (that is, its parent, its parent’s parent, and so on, until the root is reached).

The descendants of a vertex v are those vertices that have v as an ancestor. A vertex of a rooted tree is called a leaf if it has no children. Vertices that have children are called internal vertices. The root is an internal vertex unless it is the only vertex in the graph, in which case it is a leaf. If a is a vertex in a tree, the sub-tree with a as its root is the sub-graph of the tree consisting of a and its descendants and all edges incident to these descendants.

### Exercise
Answer these questions about the rooted tree illustrated.

1. Which vertex is the root?
2. Which vertices are internal?
3. Which vertices are leaves?
4. Which vertices are children of j?
5. Which vertex is the parent of h?
6. Which vertices are siblings of o?
7. Which vertices are ancestors of m?
8. Which vertices are descendants of b?

> Web Development @Sheridan College
