# Qdrant blog series

Each post in the series completes the sentence "Qdrant is a ___ engine." The last post, "Putting it all together," ties the parts into "Qdrant is a Search Engine."

## Posts

1. **Storage Engine**: first draft written. Dimensions, distance, quantization, payload types, and strict mode.
2. **Distribution Engine**: collections, segments, sharding, and replication.
3. **Semantic Engine**: how words become vectors that carry meaning.
4. **Compression Engine**: quantization and TurboQuant trade-offs.
5. **Relevance Engine**: scoring, fusion, and reranking.
6. **Vector Engine**: dense, sparse, and multivector overview.
7. **Faceting Engine**: counts and grouped results from payload fields.
8. **Retrieval Engine**: feeding search results into RAG pipelines.
9. **Recommendation Engine**: recommend and discover queries from examples.
10. **Hybrid Engine**: dense and sparse vectors working together.
11. **Filter Engine**: payload indexes, filter performance, and strict mode.
12. **Ranking Engine**: fusion and reranking results.
13. **Cloud Engine**: running managed Qdrant clusters, including built-in inference.
14. **Deployment Engine**: the operating models: Managed Cloud, Hybrid Cloud, Private Cloud, and open source. Serverless to be added once it is confirmed.
15. **Operations Engine**: snapshots, monitoring, upgrades, and access control.
16. **Multitenant Engine**: keeping many users' data separate in one collection or cluster.
17. **Search Engine**: closing post, putting it all together.

Order after post 3 is not fixed yet.

## Deep dives

Each engine post gets a follow-up deep dive that goes further into the same part.

- **Storage Engine**: how segments, the write-ahead log, and the optimizer decide what your writes cost.
- **Distribution Engine**: sharding, replication, and what happens to a point during a node failure.
- **Semantic Engine**: how embedding models place words in space, and how to test whether a model fits your data.
- **Compression Engine**: when each quantization setting is worth its recall cost, measured on your own data.
- **Relevance Engine**: how fusion and reranking combine rankings, and how to tell when a change helped.
- **Vector Engine**: dense, sparse, and multivector search side by side, with the cost of each.
- **Faceting Engine**: counts and grouped results from payload fields, and how the indexes support them.
- **Retrieval Engine**: feeding Qdrant results into a RAG pipeline, and what to measure in retrieval quality.
- **Recommendation Engine**: the recommend and discover APIs, with examples of when each one fits.
- **Hybrid Engine**: running dense and sparse search together, and how the results are merged.
- **Filter Engine**: payload index choices, filter cost, and tuning the query planner.
- **Ranking Engine**: fusion methods and reranking models, with latency trade-offs.
- **Cloud Engine**: running a managed cluster day to day, from inference to scaling.
- **Deployment Engine**: choosing between Managed, Hybrid, Private Cloud, and open source for a team.
- **Operations Engine**: snapshots, monitoring, upgrades, and access control for a self-hosted cluster.
- **Multitenant Engine**: separating tenants with shard keys versus payload filters, with the trade-offs.
