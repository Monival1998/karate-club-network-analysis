# Social network analysis of Zachary's Karate Club (Python)

Group coursework for MA214 Network Analysis, University of Essex.

**Authors (group "PG Network Navigators"):** Gaspar Eduardo Caamal Euan, Mónica Valeria Galindo Madrigal, Frida Alejandra Ibarra Zavaleta and Nastaran Makoui.

**[Read the report (PDF)](social_network_analysis_karate_club.pdf)**

## What it covers

- A review of ten papers on social network analysis published between 2019 and 2025.
- Analysis of Zachary's Karate Club (34 members, 78 ties) with NetworkX: connectivity, density, degree distribution, clustering, k-core, community detection and centrality.

## Main results

- Average clustering is 0.57, about 4.1 times the network density.
- The first Girvan-Newman split separates the two club leaders into different groups; greedy modularity finds three communities.
- Node 33 has the most direct ties, while node 0 leads in closeness and betweenness.

The Python code is shown inside the report. Data source: [Network Repository](https://networkrepository.com) (Rossi and Ahmed, 2015).
