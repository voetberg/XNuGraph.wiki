# Methodology 
1. Put a linear layer between every block in the network (encoder, message passing block 1-5, decoders) - to determine where the most information is learned
2. Place decomposition blocks in the same places to compress the M x N_Class space into a 2D representation of the latent space - cluster and determine the silhouette scores (include elbow plots in each step) 
3. Once the most important message passing step is identified, place probes before and after each part of the message passing block and perform the same analysis 

## 

## 

## Progress 

# Open Questions 