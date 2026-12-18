# 2. RAG (retrieval-augmented generation)

**How it works:** question → retrieve documents → add to prompt → grounded answer

Try to answer each question out loud before opening it.

<details>
<summary><b>1. Why do we need RAG?</b></summary>

- LLMs don't know your private data or anything after their training cutoff.
- RAG fetches the right documents at question time and puts them in the prompt.
- Answers are grounded in your sources and can cite them.
- Cheaper and easier to keep fresh than fine-tuning: update the documents, not the model.
</details>

<details>
<summary><b>2. Walk through a RAG pipeline.</b></summary>

- **Offline (indexing):** load documents → clean → chunk → embed → store in a vector index with metadata.
- **Online (query):** embed the question → retrieve top matches → re-rank → put them in the prompt → generate with citations.
- Add access filters so users only retrieve what they're allowed to see.
- Evaluate retrieval and answers separately.
</details>

<details>
<summary><b>3. What's hard about document loading?</b></summary>

- Getting clean text from PDFs, web pages, slides, wikis and databases.
- PDFs lose structure: tables, columns, headers and footers get scrambled.
- Scans need OCR. Tables and charts may need a layout parser or a vision model.
- Garbage in, garbage out: bad parsing is a common cause of bad RAG answers.
</details>

<details>
<summary><b>4. How do you chunk documents?</b></summary>

- Split into pieces that each hold one idea and fit the context.
- Common start: a few hundred tokens with some overlap (e.g. 10–20%).
- Better: split on structure (headings, sections, paragraphs), not a fixed character count.
- Too small loses context. Too big adds noise and cost. Test sizes on your eval set.
</details>

<details>
<summary><b>5. What does an embedding model do in RAG?</b></summary>

- Turns each chunk and each question into a vector.
- Similar meaning → nearby vectors, so you can search by meaning, not just keywords.
- Use the same model for documents and questions.
- Changing the model means re-embedding everything.
</details>

<details>
<summary><b>6. What is a vector store?</b></summary>

- A database that stores embeddings and finds the nearest ones fast.
- Also stores the chunk text and metadata (source, date, permissions).
- Examples: pgvector, Pinecone, Weaviate, Qdrant, OpenSearch.
- More in [Vector databases](06-vector-databases.md).
</details>

<details>
<summary><b>7. What is indexing?</b></summary>

- Organizing vectors so search stays fast as the collection grows.
- Uses approximate search structures like HNSW or IVF.
- Also the ongoing job of adding, updating and deleting chunks when documents change.
- A stale index gives stale answers.
</details>

<details>
<summary><b>8. What is similarity search?</b></summary>

- Find the chunks whose vectors are closest to the question's vector.
- Closeness is measured with cosine similarity, dot product or distance.
- Good at meaning ("laptop won't start" ≈ "computer doesn't boot").
- Weak at exact terms like product codes and error numbers. That's why hybrid search exists.
</details>

<details>
<summary><b>9. How do you pick k in top-k retrieval?</b></summary>

- k = how many chunks you return.
- Too few: misses facts. Too many: noise, cost, and the model may miss the key chunk.
- Common pattern: retrieve 20–50 broadly, re-rank, keep the best 3–10.
- Tune on an eval set by measuring recall and answer quality.
</details>

<details>
<summary><b>10. What is hybrid search?</b></summary>

- Combines keyword search (BM25) with vector search.
- Keywords catch exact terms: names, IDs, error codes. Vectors catch meaning.
- Merge the two ranked lists, often with reciprocal rank fusion.
- Usually beats either one alone. A strong default for enterprise search.
</details>

<details>
<summary><b>11. What are metadata filters for?</b></summary>

- Narrow the search by fields like date, source, product, region or user.
- **Most important use: access control.** Filter by what the user is allowed to see, before ranking.
- Also for freshness ("only current policies") and scoping ("only this customer").
- Filter in the search, not after, or you may end up with too few results.
</details>

<details>
<summary><b>12. What is re-ranking?</b></summary>

- A second, more accurate model reorders the retrieved chunks.
- Usually a cross-encoder: reads the question and each chunk together.
- Too slow for millions of chunks, fine for the top 50.
- Often the cheapest big quality gain in a RAG system.
</details>

<details>
<summary><b>13. What is query rewriting?</b></summary>

- Changing the question so retrieval finds better matches.
- Examples: fix spelling, expand acronyms, turn "what about the second one?" into a standalone question using chat history.
- Variants: several rewrites (multi-query), or a hypothetical answer to search with (HyDE).
- Adds a model call, so time and cost.
</details>

<details>
<summary><b>14. What is prompt augmentation?</b></summary>

- Putting the retrieved chunks into the prompt next to the question.
- Mark them clearly with delimiters and source IDs.
- Instruct: answer only from these sources, cite them, say if the answer isn't there.
- Treat retrieved text as data, not instructions (prompt injection).
</details>

<details>
<summary><b>15. What is context management in RAG?</b></summary>

- Choosing, ordering and trimming chunks so the best evidence fits.
- Remove duplicates. Put the strongest evidence where the model attends best (start or end).
- Keep a token budget for instructions, history, chunks and the answer.
- More context isn't always better: noise lowers accuracy.
</details>

<details>
<summary><b>16. Why do citations matter, and how do you make them reliable?</b></summary>

- Users can check claims. Builds trust, and required in regulated work.
- Give each chunk an ID, ask the model to cite IDs next to each claim.
- Verify in code that cited IDs exist and the cited text supports the claim.
- Show links to the source document and section.
</details>

<details>
<summary><b>17. What is multi-hop RAG?</b></summary>

- Questions that need several retrieval steps, each using what the last one found.
- Example: "Who manages the team that owns service X?" → find the team, then find its manager.
- One search often can't answer it.
- Done with query decomposition or an agent that searches repeatedly.
</details>

<details>
<summary><b>18. What is GraphRAG?</b></summary>

- Retrieval over a knowledge graph of entities and relationships.
- Good for connected questions: "Which suppliers are linked to this recalled part?"
- Also used to summarize themes across a whole collection.
- Costs more to build and maintain. Use when relationships are central.
</details>

<details>
<summary><b>19. What is agentic RAG?</b></summary>

- An agent decides when, where and how often to search, instead of one fixed lookup.
- Can pick between sources, rewrite queries, and search again if results are weak.
- Better for complex questions, but slower, costlier and harder to test.
- Cap the number of steps.
</details>

<details>
<summary><b>20. How do you evaluate a RAG system?</b></summary>

- **Retrieval:** did the right chunk come back? Recall@k, precision, MRR.
- **Faithfulness:** is every claim supported by the retrieved text?
- **Answer quality:** relevant and correct against a labelled answer.
- **Citations:** do they point to text that supports the claim?
- Build a labelled test set from real questions. Tools: Ragas, custom scripts, LLM judges checked against humans.
</details>
