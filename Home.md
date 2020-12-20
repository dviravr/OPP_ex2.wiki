Welcome to the OPP_ex2 wiki!


`   private int scan(directed_weighted_graph g, int src, int dest) {
`

     this is the  private method that do all the algorithm to find the shortest path and check connectivty.
    
     The method starts with declaring the queue, resetting the _path
        and re-creating '_nodes' and initializing the vertices in the map.
    
     the scan base on BFS algorithem.
     we start from the node 'src' and scan all the graph untill the first time that we meet the dest node.
    
     the method use the parameter _AlgoDist that contain in each Algo_Node and mark the distance from the node to the start node.
     the method hold {@link PriorityQueue} and use it to make sure that the node with the smallest weight (from the start node)
          is the one that will continue the algorithm and this is how we know every time that if a certain vertex is out of the queue
          it is necessarily with the shortest path so far.
     the method save the prev node of each node in HashMap we will use it in the method 'shortestPath'.
     the method count the number of the node that connect and return that, it will help us to in 'isConnected()'.
    
     @param g
     @param src
     @param dest
     @return

`isConnected()`

    The method that check if all the graph is 'strong' Connected.
    
     'strong connectivity' it means - that you can reach from any vertex to any vertex.
     According to the start of Kosaraju algorithm it is enough to do deep scan to the graph and
        calculat the number of nodes are connected that obtained from the scan.
        if it is equals to the total number of vertices in the graph
        its mean that the graph has weak connect.
    
     After that the method invert the graph and scan in the exact same way.
        if also the reverse graph is weak connect it means that the graph has strong connect.
    
     All scans are done using the method scan
        which receives the graph on which the scan base on (original or revers),
        the start vertex and an end vertex that is initialized to vertex -1 (that does not exist)
        so that the scan is performed to the end.
     the method used the method scan.
    
     @return true if connect; false if not.