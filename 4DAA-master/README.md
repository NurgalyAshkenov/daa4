Assignment 4: Graph-Based Task Scheduling for Smart Infrastructures

Course: Design and Analysis of Algorithms

Student: Ashkenov Nurgaly

Group: SE-2406

Instructor: Nursultan Khaimuldin

1. Introduction

This project explores the application of graph algorithms to solve task scheduling problems within a Smart City or Smart Campus. The goal is to efficiently manage interdependent tasks (e.g., sensor maintenance, utility repairs) which can have complex, sometimes cyclic, dependencies.

To handle this, the project focuses on two core concepts from our course:

Finding Strongly Connected Components (SCCs) to manage and consolidate cyclic dependencies.

Calculating Shortest & Longest Paths in a Directed Acyclic Graph (DAG) for optimal schedule planning.

The implementation includes:

Tarjan’s algorithm for SCC detection

Topological Sort (Kahn’s algorithm)

Condensation graph construction (treating each SCC as a single node)

Shortest and longest path algorithms for DAGs

All code is written in Java, with packages organized by function (e.g., scheduler.scc, scheduler.topo, scheduler.dagsp).

2. Datasets

The algorithms were validated using nine distinct datasets located in the /data/ directory, designed to cover various graph structures and sizes.

Category

Files

Nodes

Description

Small

dataset_1.json - dataset_3.json

6-10

Basic graphs with clear cycles or simple DAG structures

Medium

dataset_4.json - dataset_6.json

10-20

More complex graphs with multiple SCCs and mixed dependencies

Large

dataset_7.json - dataset_9.json

20-50

Larger, dense graphs to check performance and scalability

The repository also includes tasks.json (the instructor-provided sample) and two minor graphs used specifically for unit testing.

3. Implementation

Edge weights are used throughout the project to signify the time or cost associated with moving between tasks.

Core components of the program:

Tarjan’s SCC Algorithm: Uses a single DFS traversal, along with discovery times and low-link values, to identify all strongly connected components.

Condensation Graph: A new DAG is built where each SCC from the original graph is compressed into a single "super-node."

Kahn’s Topological Sort: An iterative algorithm that uses in-degrees of nodes to produce a linear ordering of the condensation graph.

DAG Path Algorithms: By processing nodes in topological order, the program can find the shortest path (minimum cost/time) and longest path (critical path) from a source node in linear time.

Metrics collected during execution:

DFS stack operations and visited edges (for Tarjan's)

Kahn's algorithm queue pushes/pops

Total relaxation steps during path calculations

Total execution time in nanoseconds (System.nanoTime())

4. Results

All nine datasets were processed, and the performance analysis was compiled into /data/results.csv. Visual representations of how runtime and component count scale with graph size are located in /data/graphs/.

Key findings:

Performance of SCC detection scaled predictably with the number of edges and nodes.

The size of the condensation graph was a good indicator of task "grouping," showing how many cyclic tasks could be bundled.

Kahn’s algorithm demonstrated consistent linear performance.

The longest path (critical path) varied significantly, highlighting scheduling bottlenecks.

For all test cases, including the 50-node graphs, the total computation time remained under 5 milliseconds.

5. How to Run

The project is built with Maven and can be run from an IDE or the command line.

In IntelliJ IDEA

Open the project using the pom.xml file.

Run the main class:

scheduler.App


To run with a specific dataset:

java -cp target/classes scheduler.App data/dataset_5.json


Using Maven

mvn clean test
mvn package
java -cp target/classes scheduler.App


6. Testing

Unit tests using JUnit 5 are located in src/test/java/scheduler.

SccTests validates the correct detection of components in a known cyclic graph.

DagSpTests confirms the shortest path algorithm calculates the correct distances in a simple DAG.

7. Conclusion

This assignment was a practical exercise in applying complex graph theory to a realistic problem. The most challenging aspect was correctly implementing the condensation graph, which serves as the crucial bridge between cyclic and acyclic analysis.

I found the critical path (longest path) algorithm to be the most insightful, as it directly identifies the primary bottlenecks in a potential task schedule. The performance results confirm that these algorithms are highly efficient for the tested scale, making them suitable for a real-world smart campus management tool.