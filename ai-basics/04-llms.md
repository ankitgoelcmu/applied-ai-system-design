# 4. LLMs (large language models)

**How it works:** text → tokens → transformer → next token

Try to answer each question out loud before opening it.

<details>
<summary><b>1. How does an LLM work, in one minute?</b></summary>

- Text is split into tokens, and each token becomes a vector.
- A stack of transformer layers mixes information across tokens with attention.
- The last layer gives a probability for every possible next token.
- One token is picked, added to the input, and the process repeats until done.
</details>

<details>
<summary><b>2. What is next-token prediction?</b></summary>

- The core training task: guess the next token from everything before it.
- Trained on trillions of tokens, the model learns grammar, facts and reasoning patterns to do this well.
- Simple objective, very general skill.
- Also why models hallucinate: they produce likely text, not checked facts.
</details>

<details>
<summary><b>3. How does a BPE tokenizer work?</b></summary>

- Byte pair encoding starts from characters (or bytes).
- It repeatedly merges the most common adjacent pair into a new token.
- Common words become one token. Rare words split into pieces.
- Effects: non-English text and code often use more tokens, and models can struggle with letter-level tasks like counting characters.
</details>

<details>
<summary><b>4. What are token embeddings in an LLM?</b></summary>

- Each token ID maps to a learned vector, the model's starting representation of it.
- Layers refine these vectors using context, so "bank" ends up different in "river bank" and "bank loan".
- Learned during training, not hand-made.
- Different from sentence embeddings used for search, though related.
</details>

<details>
<summary><b>5. What is self-attention?</b></summary>

- Each token builds a query, a key and a value.
- It compares its query with every token's key to get weights, then takes a weighted mix of their values.
- Multiple heads look for different relations at once (multi-head attention).
- In decoder LLMs, a token only looks at earlier tokens (causal mask).
</details>

<details>
<summary><b>6. What is a transformer block?</b></summary>

- Self-attention, then a feed-forward network.
- Plus residual connections and normalization, so deep stacks train stably.
- Attention mixes information between tokens. The feed-forward part processes each token.
- Large models stack dozens to over a hundred of these blocks.
</details>

<details>
<summary><b>7. Why do we need positional encoding?</b></summary>

- Attention alone treats input as a set, so "dog bites man" = "man bites dog".
- Positional encoding adds word order information.
- Original: fixed sine waves. Modern: rotary embeddings (RoPE).
- Methods for extending positions are part of how context windows got longer.
</details>

<details>
<summary><b>8. What are parameters, and does bigger always mean better?</b></summary>

- Parameters are the learned weights, billions of them.
- More parameters and more data usually mean more capability (scaling laws).
- But bigger is slower and costlier to run.
- Data quality, training method and distillation let smaller models beat older bigger ones.
</details>

<details>
<summary><b>9. Why does pre-training data matter?</b></summary>

- Web pages, books, code and papers: the model learns what's in them.
- Quality shapes the model: filtered, deduplicated data beats more raw data.
- Gaps and biases in the data become gaps and biases in the model.
- Sets the knowledge cutoff: nothing after it is known without RAG or tools.
</details>

<details>
<summary><b>10. What is LoRA?</b></summary>

- Low-rank adaptation: freeze the model, train small adapter matrices added to some layers.
- Trains a tiny fraction of the weights, so much less memory and cost.
- Adapters are small files. Swap them per task or per customer on one base model.
- QLoRA: same idea on a quantized base model, so it fits on smaller GPUs.
</details>

<details>
<summary><b>11. What is quantization?</b></summary>

- Storing weights in fewer bits: 16-bit → 8-bit or 4-bit.
- Less memory, faster inference, cheaper hardware.
- Small quality loss, larger at very low bits. Test on your tasks.
- Common for self-hosting open models (GPTQ, AWQ, GGUF).
</details>

<details>
<summary><b>12. What is decoding?</b></summary>

- How the next token is picked from the probabilities.
- **Greedy:** always the most likely token. Repeatable, can be dull or loop.
- **Sampling:** pick randomly, weighted by probability, shaped by temperature, top-k and top-p.
- Constrained decoding forces output to match a schema (structured outputs).
</details>

<details>
<summary><b>13. What do temperature, top-k and top-p each do?</b></summary>

- **Temperature:** sharpens (low) or flattens (high) the probabilities.
- **Top-k:** sample only from the k most likely tokens.
- **Top-p:** sample from the smallest set whose probabilities add up to p.
- Low temperature for facts and extraction, higher for creative work.
</details>

<details>
<summary><b>14. What is the KV cache?</b></summary>

- Stores the attention keys and values of earlier tokens during generation.
- Each new token reuses them instead of recomputing the whole sequence.
- Makes generation much faster, but uses a lot of GPU memory on long contexts.
- Prompt caching across requests builds on the same idea.
</details>

<details>
<summary><b>15. What are the trade-offs of long context?</b></summary>

- More tokens fit: whole documents, long chats, big codebases.
- Costs more, slower first token, more memory.
- Quality can drop for facts in the middle ("lost in the middle").
- Long context doesn't replace retrieval. Put in what's relevant.
</details>

<details>
<summary><b>16. Open or closed models: how do you choose?</b></summary>

- **Closed (API):** usually strongest, no infrastructure, pay per token. Data goes to the provider, under contract.
- **Open weights:** host yourself, data stays inside, fine-tune freely. You run the GPUs and operations.
- Open often wins at high, steady volume or with strict data rules. Closed wins for the hardest reasoning and fast start.
- Decide with your own eval set and cost math, not benchmarks.
</details>

<details>
<summary><b>17. How much should you trust benchmarks?</b></summary>

- Standard tests for comparing models: MMLU (knowledge), SWE-bench (coding), GPQA (hard science), and others.
- Useful for a shortlist.
- Weaknesses: test data leaks into training, saturation, and they don't match your task.
- Always test on your own data before choosing.
</details>

<details>
<summary><b>18. Which latency and cost numbers matter?</b></summary>

- **Time to first token (TTFT):** how fast output starts. Matters for chat.
- **Tokens per second:** how fast it streams.
- **Total time** = TTFT + output tokens ÷ speed. Long answers dominate.
- **Price** per million input and output tokens. Output usually costs more. Measure cost per solved task.
</details>

<details>
<summary><b>19. What is distillation?</b></summary>

- Training a small model (student) to copy a big model's (teacher's) outputs.
- The student gets much of the teacher's skill on target tasks, at lower cost and latency.
- Common way to build fast production models for a narrow task.
- Check the provider's terms: some forbid training on their outputs.
</details>

<details>
<summary><b>20. When would you use a small language model?</b></summary>

- Compact models that run on laptops, phones or cheap GPUs.
- Good for focused tasks: classification, routing, extraction, autocomplete.
- Benefits: low latency, low cost, privacy (runs on device), works offline.
- Weak at broad knowledge and hard reasoning. Often fine-tuned for one job.
</details>
