# Network Science and Graph Learning on Facebook100 Networks

This repository contains a complete experimental study of large-scale university social networks from the Facebook100 (FB100) dataset, using tools from network science and graph learning.

The goal of the project is to understand how social structure emerges in online friendship networks and how node attributes such as graduation year, dormitory, gender, and academic major relate to network topology.

## Project Scope

The project explores Facebook university networks through multiple complementary analyses:

Structural analysis of large social graphs

Statistical characterization of node-level and network-level properties

Attribute-based analysis of social mixing patterns

Prediction tasks using graph structure alone

Community detection and interpretation of group formation mechanisms

All experiments are conducted on real-world networks containing thousands of nodes and hundreds of thousands of edges.

## Main Analyses Performed
### Social Mixing and Structural Patterns

We analyze how friendships are organized with respect to different student attributes.
This includes studying whether nodes with similar attributes are more likely to connect, and how these tendencies vary across universities and network sizes.

### Link Prediction

We investigate whether missing friendships can be predicted using only the network structure.
Several classic neighborhood-based link prediction methods are implemented from scratch and evaluated using precision and recall on multiple networks.

### Recovering Missing Node Attributes

We address a semi-supervised learning problem where a fraction of node labels is hidden.
A label propagation algorithm is used to infer missing attributes by exploiting the graph structure, and performance is evaluated across multiple attributes and networks.

### Community Detection and Group Formation

Unsupervised community detection is applied to extract groups of students directly from the network.
Detected communities are then compared to known attributes using information-theoretic measures to understand which factors best explain group formation.
Multiple community detection algorithms are tested and compared in terms of quality and computational cost.






