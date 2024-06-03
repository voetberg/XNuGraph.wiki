# Current Progress: 

- Made a heterogeneous graph adaptation of the algorithm - producing different masks for each plane. 
- Produce a mask for the edges in both planes and nexus -> operating on the graph itself, not on a network level. 
- Can do this with multiple filterings, but 
## Node masking process 
- Apply the sigmoid operation of a given mask to the node feature, use as input to the network to evaluate the mask (multiply the two)
- Assess only the nodes specifically pointed to by node index. 

> Note: The paper suggests doing a marginalization process that is not included in the source code from pyg. [This can be added in. Note this particular line](https://github.com/RexYing/gnn-model-explainer/blob/bc984829f4f4829e93c760e9bbdc8e73f96e2cc1/explainer/explain.py#L694)

## Edge masking process 
- Take the top quartile of nodes as defined by the importance, completely mask everything else (remove them from the network)
- Optimize based on the output from the network after being applied 

# Current open questions 
- How do we avoid using redundant edges
> - We prune the network, but this needs to be done (which is in progress from Vitor) 
- How do we properly mask the nodes of the graph (or, how do we graph the network?) 
> - We can just mask the network, but there is no way to do it node wise without changing the network at every single step in the process, which is impossible with the message passing network. 

# Conclusions 
- Too much redundancy in graph to adequately show results. Because there are so many message passing steps, if an edge is removed or de-weighted during the optimization progress, it is very easy to get the same information from a different route. 
- There was so way for this method to weight a feature without modifying them in a way that changes the meaning feature representation - so feature importance was sort of meaningless. 
- Trying to force the method to re-weight the graph into correctly predict the nodes was generally unsuccessful. This is hypothesized to be because there was missing information in the graph itself. 
- While the optimization worked decently well in some cases, it failed miserably in others. This is most likely because the gradient is hard to navigate for the optimizer - There are multiple losses its trying to combine and navigate. 

