# Current Progress: 

- Made a heterogeneous graph adaptation of the algorithm - producing different masks for each plane. 
- Produce a mask for the edges in both planes and nexus -> operating on the graph itself, not on a network level. 

## Node masking process 
- Apply the sigmoid operation of a given mask to the node feature, use as input to the network to evaluate the mask (multiply the two)
- Assess only the nodes specifically pointed to by node index. 

> Note: The paper suggests doing a marginalization process that is not included in the source code from pyg. [This can be added in. Note this particular line](https://github.com/RexYing/gnn-model-explainer/blob/bc984829f4f4829e93c760e9bbdc8e73f96e2cc1/explainer/explain.py#L694)

## Edge masking process 
- Take the top quartile of nodes as defined by the importance, completely mask everything else (remove them from the network)
- Optimize based on the output from the network after being applied 

# Current open questions 
- How do we avoid using redundant edges
- How do we apply this across the network 
- How do we properly mask the nodes of the graph (or, how do we graph the network?) 
