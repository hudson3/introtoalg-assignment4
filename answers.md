# CMPS 2200 Assignment 4
## Answers

**Name:**Hudson Weinfeld






- **1a.**
rounddown[log_d(n)] or theta(log_d(n)), in a d-ary heap that has n nods, every level has d times more nodes than the previous one, so height grows logarithmically with base d

- **1b.**
O(d log_d(n)), insert: O(log_d(n)), delete-min swaps down and compares with d children at each level for log_d(n) levels, while insert just swaps up log_d(n) levels with one comparison per level.

- **1c.**
O(|V| · d log_d(|V|) + |E| log_d(|V|)), Dijkstra does |V| delete-min operations at O(d log_d(|V|)) each and at most |E| insert/decrease-key operations at O(log_d(|V|)) each
- **1d.**
d = |E|/|V|, setting d equal to |E|/|V| makes both terms O(|E|) since |V| · d log_d(|V|) becomes |E| log_{|E|/|V|}(|V|) which simplifies to O(|E|) when |E| = |V|^{1+e}

- **2a.**
APSP(0,1,-1)=-2, APSP(0,2,-1)=2, APSP(1,2,-1)=1, APSP(0,0,k)=0, APSP(1,1,k)=0, APSP(2,2,k)=0 for all k
APSP(0,1,k)=-2 for all k>=-1, APSP(1,0,k)=infiniti for all k, APSP(0,2,k)=-1 for k>=1 (path 0→1→2), APSP(2,0,k)=infiniit for all k
APSP(1,2,k)=1 for all k>=-1, APSP(2,1,k)=infiniti for all k

- **2b.**
APSP(i,j,2) = min(APSP(i,j,1), APSP(i,2,1) + APSP(2,j,1)), to get to j using vertex 2, you either don't use vertex 2 at all (APSP(i,j,1)) or you go from i to 2 then 2 to j using only verticies 0,1 as intermediates

- **2c.**
APSP(i,j,k) = min(APSP(i,j,k-1), APSP(i,k,k-1) + APSP(k,j,k-1)), the shortest path from i to j using verticies 0 through k either doesn't use vertex k at all so it's APSP(i,j,k-1) or it goes through k so you take the path from i to k plus the path from k to j both using only vertices 0 through k-1
- **2d.**
O(n^3) subproblems with O(1) work each giving O(n^3) total work, there are n choices for i, n choices for j, and n choices for k so n^3 distinct subproblems, and each subproblem just compares two values and adds two numbers which is O(1) work
- **2e.**
O(n^3) DP is better when the graph is dense (|E| close to |V|^2) since Johnsons is O(|V||E|log|E|) which becomes O(|V|^3log|V|) for dense graphs, for sparse graphs where |E| is close to |V|, johnsons O(|V||E|log|E|) is better than the DP's O(|V|^3)


- **3a.**
no, MST is not guaranteed to solve MMET, MST minimizes the sum of all edge weights while MMET minimizes the maximum single edge weight, so they can produce different trees when a lighter total weight requires including one very heavy edge

- **3b.**
run MST algorithm, remove the heaviest edge from the MST creating two components, then add the lightest edge that reconnects those components, this gives the next best spanning tree since we're making the minimal modification to the optimal MST

- **3c.**
O(|E|log|E|) or O(|V|^2) depending on MST algorithm used, finding the MST takes O(|E|log|E|), finding the heaviest edge in the MST takes O(|V|), and finding the minimum reconnecting edge takes O(|E|), so overall it's dominated by the MST computation