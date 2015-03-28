Under their 7th Framework programme (FP7), the European Commission funded 25,788 research projects, delivered by about 31,000 organizations (normally organized in consortia). The Commission's choice *not* to output their organization-related data by unique identifier (Participant Identification Code or PIC in EC parlance) makes these data quite messy: we cannot be precise on the number of participating organizations, but they are definitely between 31 and 32 thousands. Together, projects and organizations give rise to a graph defined as follows: both projects and organizations are nodes; participation of organization 1 to project A is represented by an edge connecting 1 to A. This graph has 57,644 nodes and 135,911 edges.

We next projected this graph onto an organization-to-organization graph: organization 1 is connected to organization 2 if they participated together in a project. 1 and 2 can be connected by more than one edge; if they participated together in 3 projects, they are connected by 3 edges. This graph has over 31,000 nodes and almost 900,000 edges. Like all affiliation networks, this graph is very dense, impossible to visualize in any meaningful way. We reduced it by "stacking" all edges connecting the same pair of organizations; in our example, organization 1 co-participating with organization 2 in 3 projects would now be give rise to only *one* edge connecting them. The edge encodes the number of projects that the two organizations have been partners in. The reduced graph has the same number of nodes, 31,000, and about 680,000 edges. The maximum number of collaborations for a pair of partners is 127, and it concerns two French organizations, the Centre National de la Recherche Scientifique and the Commissariat National a l'Energie Atomique et aux Energies Alternatives. 

This graph consists of 351 small "islands", representing organizations that co-participate only with each other, and only to one project; and one giant component, that includes 98% of nodes and over 99.9% of the edges.
![](https://github.com/spaghetti-open-data/fp7-funding-network-analysis/blob/master/Images/stackedEdgesAll.png)
*The "stacked edges" FP7 graph. The giant component is obviously bottom left.*

![](https://github.com/spaghetti-open-data/fp7-funding-network-analysis/blob/master/Images/giantComponent.png)
*The giant component of the "stacked edges" FP7 graph*

This graph has a degree distribution that, at least to visual inspection (**warning! No formal statistical goodness-of-fit test yet!!!**) looks like a *very* fat-tailed distribution. In fact, it looks like a power law with some extra-fat in the tail. This is consistent with the following two statements (no causality implied at this stage):
1. the probability of a newcomer in the network of FP7 participants to partner up with existing organizations is proportional to its degree, i.e. organizations who have co-participated with many other organizations are more likely to get even more new partners. This dynamics is known as preferential attachment
2. even accounting for preferential attachment, there are more highly connected hubs in the network than you would expect. So, there could be forces giving extra advantages to large, highly connected organizations.


At the deep center of this component, we found a mathematical structure called a K-core of degree 159
