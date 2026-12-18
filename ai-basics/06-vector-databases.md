# 6. Vector databases

**How it works:** text → embedding → index → nearest match

Try to answer each question out loud before opening it.

<details>
<summary><b>1. What are vectors and embeddings?</b></summary>

- Lists of numbers that represent text, images or audio.
- Similar meaning → short distance between vectors.
- Made by an embedding model.
- Let you search by meaning instead of exact words.
</details>

<details>
<summary><b>2. What do dimensions mean, and do more help?</b></summary>

- How many numbers are in each vector, often 384 to 3,072.
- More dimensions can hold more detail.
- But more memory, more storage and slower search.
- Some models let you shorten vectors with little loss (Matryoshka embeddings). Test on your data.
</details>

<details>
<summary><b>3. What is cosine similarity?</b></summary>

- Compares the angle between two vectors, ignoring their length.
- 1 = same direction (very similar), 0 = unrelated, −1 = opposite.
- The most common measure for text embeddings.
- On normalized vectors it ranks the same as dot product.
</details>

<details>
<summary><b>4. Dot product vs L2 distance?</b></summary>

- **L2:** straight-line distance. Smaller = more similar.
- **Dot product:** mixes angle and length. Larger = more similar.
- On normalized vectors, cosine, dot product and L2 give the same ranking.
- Use the measure the embedding model was trained for.
</details>

<details>
<summary><b>5. What is kNN search?</b></summary>

- Exact nearest neighbors: compare the query with every vector.
- Perfect accuracy.
- Slow at scale: millions of comparisons per query.
- Fine for small collections (tens of thousands) or as a gold standard to measure ANN recall.
</details>

<details>
<summary><b>6. What is ANN search?</b></summary>

- Approximate nearest neighbors: finds most of the true nearest neighbors much faster.
- Gives up a little accuracy (recall) for big speed gains.
- What every vector database uses at scale.
- Main methods: HNSW, IVF, product quantization.
</details>

<details>
<summary><b>7. How does HNSW work?</b></summary>

- Hierarchical navigable small world: a layered graph of vectors.
- Top layers have few, long links. Lower layers have more, short links.
- Search starts at the top and hops toward the query, layer by layer.
- Fast and accurate. Uses a lot of memory. The most popular ANN index.
</details>

<details>
<summary><b>8. How does IVF work?</b></summary>

- Inverted file index: groups vectors into clusters, each with a center.
- A query searches only the nearest few clusters.
- Searching more clusters raises recall and lowers speed.
- Less memory than HNSW. Often combined with product quantization.
</details>

<details>
<summary><b>9. What is product quantization?</b></summary>

- Splits each vector into parts and replaces each part with a short code.
- Cuts memory many times over.
- Some accuracy loss. Often re-score the top results with full vectors.
- Used for very large collections where memory is the limit.
</details>

<details>
<summary><b>10. What does indexing decide?</b></summary>

- Building the search structure: HNSW, IVF, flat, with its settings.
- Settings decide speed, memory and recall.
- Building takes time, and some indexes need rebuilding as data changes.
- Measure recall against exact kNN on a sample.
</details>

<details>
<summary><b>11. Why combine vector search with metadata filtering?</b></summary>

- Restrict results by fields: customer, date, category, permissions.
- Essential for multi-tenant apps and access control.
- Filter during search (pre-filtering), not after, or you can end up with too few results.
- Databases differ a lot in how well they filter. Test it.
</details>

<details>
<summary><b>12. What is hybrid search in a vector database?</b></summary>

- Combines keyword scores (BM25) and vector scores.
- Keywords catch exact terms. Vectors catch meaning.
- Merge with weighted scores or reciprocal rank fusion.
- Many vector databases support it natively.
</details>

<details>
<summary><b>13. What are namespaces?</b></summary>

- Separate collections inside one index, e.g. one per customer.
- Queries only search one namespace.
- Simple tenant isolation, easy deletion of one customer's data.
- Many small namespaces vs one big filtered index is a design choice: test both.
</details>

<details>
<summary><b>14. How do upserts and deletes work?</b></summary>

- Upsert: insert a vector by ID, or replace it if the ID exists.
- Delete: remove vectors by ID or filter.
- Keep the index in sync when source documents change or are deleted.
- Use stable IDs (e.g. document + chunk number). Deletion matters for privacy requests.
</details>

<details>
<summary><b>15. How do you trade recall against latency?</b></summary>

- Search settings (e.g. HNSW `ef`, IVF probes) let you search more or less.
- More search → higher recall, slower queries.
- Pick the cheapest setting that meets your recall target at your latency goal.
- Measure on real queries.
</details>

<details>
<summary><b>16. What is sharding?</b></summary>

- Splitting data across machines.
- Each shard searches its part. Results are merged.
- Needed when data or query load outgrows one machine.
- Shard by tenant or by hash. Replicas add read capacity and availability.
</details>

<details>
<summary><b>17. What is pgvector, and when is it enough?</b></summary>

- A Postgres extension that adds vector columns and search (HNSW, IVF).
- Keeps vectors next to your other data: joins, transactions, existing backups and access rules.
- Enough for many apps, up to millions of vectors.
- Consider a dedicated database at very large scale or for advanced features.
</details>

<details>
<summary><b>18. What are Pinecone, Weaviate and Qdrant?</b></summary>

- Dedicated vector databases.
- **Pinecone:** fully managed, serverless.
- **Weaviate, Qdrant:** open source, self-host or managed cloud.
- All support filtering, and most support hybrid search.
</details>

<details>
<summary><b>19. What are Chroma and FAISS?</b></summary>

- Lightweight options.
- **Chroma:** easy, embedded database for prototypes and small apps.
- **FAISS:** Meta's fast search library. Not a database: no server, metadata or access control by itself.
- Good for learning and experiments, often replaced in production.
</details>

<details>
<summary><b>20. How do you choose a vector database?</b></summary>

- **Scale:** vectors now and in two years, queries per second.
- **Filtering and hybrid search:** quality and speed with your filters.
- **Hosting and data rules:** managed or self-hosted, region, compliance.
- **Cost and fit:** what your stack already uses. Often start with pgvector or your search engine.
</details>
