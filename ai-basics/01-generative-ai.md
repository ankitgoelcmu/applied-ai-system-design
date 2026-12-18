# 1. Generative AI

**How it works:** prompt → model → tokens → output

Try to answer each question out loud before opening it.

<details>
<summary><b>1. What is generative AI?</b></summary>

- Models that create new content: text, images, audio, code.
- Older ML mostly sorted or scored existing data (spam or not, fraud score).
- It learns patterns from huge data, then produces new examples that fit them.
- Examples: chat assistants, code completion, image generators.
</details>

<details>
<summary><b>2. What's the difference between generative and discriminative models?</b></summary>

- **Discriminative:** learns the boundary between classes. "Is this email spam?"
- **Generative:** learns what the data looks like, so it can make more of it. "Write an email."
- Generative models can also classify, by asking them to. Discriminative models can't generate.
- For narrow, high-volume classification, a small discriminative model is often cheaper and faster.
</details>

<details>
<summary><b>3. What is a neural network?</b></summary>

- Layers of connected units. Each connection has a weight.
- Input goes in, passes through the layers, and produces an output.
- Training compares the output with the right answer and nudges the weights to reduce the error (backpropagation).
- Enough layers and data let it learn complex patterns no one wrote by hand.
</details>

<details>
<summary><b>4. What is a transformer, and why did it win?</b></summary>

- The architecture behind modern LLMs, introduced in "Attention Is All You Need" (2017).
- Built on attention instead of reading text one word at a time like older RNNs.
- Processes all tokens of a sequence in parallel, so it trains fast on GPUs.
- That made training on internet-scale data practical, and scale brought capability.
</details>

<details>
<summary><b>5. What is attention?</b></summary>

- Each token looks at every other token and decides how much each one matters to it.
- Example: in "The bank raised rates", attention links "bank" to "rates", so it means a financial bank.
- Lets the model use context from anywhere in the input, not just nearby words.
- Cost grows with the square of the input length, one reason long contexts are expensive.
</details>

<details>
<summary><b>6. What is a token?</b></summary>

- A small chunk of text the model reads and writes, usually a word or part of a word.
- Rough rule for English: 1 token ≈ 4 characters ≈ ¾ of a word.
- Context limits, speed and price are all measured in tokens.
- Output tokens usually cost several times more than input tokens.
</details>

<details>
<summary><b>7. What is an embedding?</b></summary>

- A list of numbers (a vector) that represents meaning.
- Similar meanings sit close together: "car" near "vehicle", far from "banana".
- Used for semantic search, RAG, clustering, recommendations and deduplication.
- Made by an embedding model, separate from the chat model.
</details>

<details>
<summary><b>8. What is pre-training?</b></summary>

- The first, biggest training stage: predict the next token on huge amounts of raw text and code.
- The model picks up grammar, facts, reasoning patterns and coding skill.
- Costs millions of dollars in compute. Almost no one does it themselves.
- Produces a base model that continues text but doesn't reliably follow instructions.
</details>

<details>
<summary><b>9. What is fine-tuning, and when would you use it?</b></summary>

- Training a pre-trained model further on a smaller, focused dataset.
- Good for: a fixed format or style, a narrow task at high volume, making a small model do what a big one does.
- Not good for: adding facts that change. Use RAG for knowledge.
- Try prompting and RAG first. Fine-tune when they plateau and you have good labelled data.
</details>

<details>
<summary><b>10. What is instruction tuning?</b></summary>

- Fine-tuning on pairs of instructions and good answers.
- Turns a base model that continues text into one that follows requests.
- Example: base model given "Write a poem about cats" might continue with more prompts. The tuned model writes the poem.
- Usually followed by preference training like RLHF.
</details>

<details>
<summary><b>11. What is RLHF?</b></summary>

- Reinforcement learning from human feedback.
- People compare model answers and rank them. A reward model learns those preferences.
- The LLM is then trained to produce answers the reward model scores highly.
- Makes models more helpful and safer. Variants: DPO (simpler, no separate reward model), RLAIF (AI feedback).
</details>

<details>
<summary><b>12. What are prompts and completions?</b></summary>

- **Prompt:** everything you send: system instructions, history, documents, the question.
- **Completion:** what the model writes back.
- In chat APIs these are messages with roles: system, user, assistant.
- You pay for both, by tokens.
</details>

<details>
<summary><b>13. What do temperature and top-p do?</b></summary>

- They control how random the output is.
- **Temperature:** low (near 0) picks the likeliest tokens, focused and repeatable. High is more varied and creative.
- **Top-p:** samples only from the smallest set of tokens whose probabilities add up to p (e.g. 0.9).
- Use low temperature for extraction, classification and facts. Higher for brainstorming. Usually tune one, not both.
</details>

<details>
<summary><b>14. What is a context window?</b></summary>

- The most tokens the model can see at once: input plus output.
- Everything the model knows about your task must fit in it.
- Bigger windows cost more and are slower, and quality can drop on facts buried in the middle.
- So choose what goes in carefully, even when the window is large.
</details>

<details>
<summary><b>15. What are hallucinations, and how do you reduce them?</b></summary>

- Confident answers that are wrong or made up.
- Cause: the model predicts likely text, it doesn't check facts.
- Reduce with: RAG with citations, tools for facts (APIs, databases), "say I don't know" instructions, structured output with nullable fields.
- Catch with: validators, grounding checks, evaluation sets. You can reduce them, not eliminate them.
</details>

<details>
<summary><b>16. What is a diffusion model?</b></summary>

- An image (or audio, video) model that starts from pure noise and removes it step by step.
- Trained by adding noise to real images and learning to reverse it.
- A text prompt guides each step toward the description.
- Examples: Stable Diffusion, and the image side of many commercial tools.
</details>

<details>
<summary><b>17. What is a multimodal model?</b></summary>

- A model that takes in or produces more than one kind of data: text, images, audio, video.
- Example: send a photo of a receipt and ask for the total.
- Useful for documents, screenshots, charts and voice assistants.
- Images cost tokens too, often many per image.
</details>

<details>
<summary><b>18. How does image and video generation work?</b></summary>

- A text prompt is turned into an embedding that guides generation.
- Mostly diffusion models, increasingly combined with transformers (diffusion transformers).
- Video adds consistency across frames, which is much harder and more expensive.
- Risks: deepfakes, copyright, so providers add filters and watermarks.
</details>

<details>
<summary><b>19. How do you evaluate generative AI?</b></summary>

- **Benchmarks:** public tests for comparing models, not your use case.
- **Your own test set:** real examples with expected answers. The one that matters most.
- **Checks in code** where possible: exact match, schema valid, numbers match the source.
- **Human review** and **LLM-as-judge** for open-ended quality. Check the judge against humans.
</details>

<details>
<summary><b>20. What do safety and alignment mean?</b></summary>

- Making models helpful, honest and harmless.
- Done in training (RLHF, constitutional methods) and at runtime (filters, guardrails).
- In products: refuse harmful requests, resist prompt injection, protect private data, keep humans on risky actions.
- Red-team before launch: try to break it on purpose.
</details>
