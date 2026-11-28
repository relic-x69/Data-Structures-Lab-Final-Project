# Data-Structures-Lab-Final-Project
# RouteWise

RouteWise is a C++14 console application for managing parcel deliveries and planning routes across a city road network. It was developed as a semester project for the CL2001 Data Structures Lab at FAST-NUCES.

Users can register customers and parcels, track shipments, schedule normal and urgent deliveries, and view completed deliveries. Normal requests are dispatched in arrival order using a circular queue. Urgent requests take precedence and are handled by a max heap, with arrival order breaking priority ties. A stack lets users undo the latest delivery operation.

The project uses a hash table with linear probing for tracking lookups and compares a binary search tree with an AVL tree using the same parcel records. The city network is stored as both an adjacency list and an adjacency matrix. BFS and DFS check reachability, Dijkstra’s algorithm finds the shortest route, and Prim’s algorithm finds the minimum-cost network connecting all locations.
