# 7. Prompt engineering

**How it works:** role → context → instructions → format

Try to answer each question out loud before opening it.

<details>
<summary><b>1. What is zero-shot prompting?</b></summary>

- Asking for a task with no examples.
- Example: "Classify this review as positive or negative."
- Works well for common tasks on strong models.
- Start here. Add examples only if results are inconsistent.
</details>

<details>
<summary><b>2. What is few-shot prompting?</b></summary>

- Adding a few input and output examples so the model copies the pattern.
- Good for a specific format, style or tricky labels.
- Pick varied, representative examples. The model copies their quirks too.
- Costs tokens on every call. Prompt caching helps.
</details>

<details>
<summary><b>3. What is role prompting?</b></summary>

- Giving the model a role: "You are a senior code reviewer."
- Sets tone, depth and focus.
- Helps most with clear context about the audience and task.
- A role doesn't add knowledge the model doesn't have.
</details>

<details>
<summary><b>4. What is a system prompt?</b></summary>

- Top-level instructions that set behavior for the whole conversation.
- Holds the role, rules, tone, tools guidance and output format.
- Usually given more weight than user messages.
- Not a security boundary: users can try to override it, so enforce rules in code too.
</details>

<details>
<summary><b>5. What makes instructions clear?</b></summary>

- Say exactly what you want: the task, the audience, the length, what to avoid.
- Explain why. The model applies the reason to cases you didn't list.
- Say what to do, not only what not to do.
- Test: would a smart new colleague understand it with no other context?
</details>

<details>
<summary><b>6. Why use delimiters?</b></summary>

- Tags or markers that separate instructions from data, e.g. `<document>...</document>`.
- The model knows what's instruction and what's content.
- Helps with long inputs and multiple documents.
- Helps a little against prompt injection, but doesn't stop it.
</details>

<details>
<summary><b>7. What is chain of thought?</b></summary>

- Asking the model to reason before it answers.
- Helps on math, logic and multi-step problems.
- Costs more tokens and time.
- Many modern models have built-in reasoning (thinking) you can turn on instead.
</details>

<details>
<summary><b>8. What is step-by-step reasoning?</b></summary>

- Breaking the task into explicit steps the model follows in order.
- Example: "1. Find the dates. 2. Compare them with the policy. 3. Decide."
- Makes output more consistent and easier to check.
- For very different steps, split them into separate prompts (chaining).
</details>

<details>
<summary><b>9. How do you get reliable JSON output?</b></summary>

- Spell out the exact format, with field names, types and an example.
- Say what to do when a value is missing (null, not a guess).
- Parse and validate in code. Retry or fail cleanly if invalid.
- Better: use structured outputs, so the format is enforced.
</details>

<details>
<summary><b>10. What are structured outputs?</b></summary>

- An API feature that forces output to match a JSON schema.
- Guarantees valid shape: no parsing failures, no missing fields.
- Doesn't guarantee correct values. Still validate the content.
- Use for extraction, classification and tool inputs.
</details>

<details>
<summary><b>11. What are prompt templates?</b></summary>

- Reusable prompts with variables filled in at run time.
- Example: "Summarize this {document_type} for {audience}."
- Keep them in version control, test them like code.
- Escape or delimit user values so they can't break the template.
</details>

<details>
<summary><b>12. Why does giving context matter?</b></summary>

- The model only knows what you tell it, plus its training.
- Give background, the data, the goal and the constraints.
- Most bad answers come from missing context, not bad wording.
- But only relevant context: extra text adds noise and cost.
</details>

<details>
<summary><b>13. What is self-consistency?</b></summary>

- Generate several answers and keep the one that comes up most.
- Improves accuracy on reasoning tasks with a single right answer.
- Costs several times more.
- Disagreement between answers is also a useful low-confidence signal.
</details>

<details>
<summary><b>14. What is prompt chaining?</b></summary>

- Split a big task into prompts where each output feeds the next.
- Example: extract facts → check them → write the summary.
- Each step is simpler, easier to test and debug.
- Add checks in code between steps.
</details>

<details>
<summary><b>15. What is ReAct prompting?</b></summary>

- Reasoning and tool actions interleaved: thought → action → observation → thought.
- The basis of most tool-using agents.
- Now usually done with native tool calling, not text parsing.
- See [AI agents](03-ai-agents.md).
</details>

<details>
<summary><b>16. How do you set temperature?</b></summary>

- Low (0–0.3): factual, consistent answers, extraction, classification, code.
- Higher (0.7–1): creative writing, brainstorming, varied options.
- Even at 0, output may not be fully repeatable.
- Some reasoning models fix temperature or ignore it.
</details>

<details>
<summary><b>17. What is prompt injection, and how do you defend against it?</b></summary>

- Hidden text in inputs that tries to override your instructions.
- **Direct:** the user types it. **Indirect:** it hides in a web page, email, document or tool result.
- No prompt fully stops it.
- Defend in layers: treat outside text as data, least-privilege tools, permission checks in code, human approval for risky actions.
</details>

<details>
<summary><b>18. How do you evaluate a prompt?</b></summary>

- Run it on a set of test cases with expected results.
- Score with code checks where possible, LLM judges or people where needed.
- Include edge cases and past failures.
- Compare versions on the same set before shipping.
</details>

<details>
<summary><b>19. How do you iterate on prompts?</b></summary>

- Change one thing at a time.
- Rerun the test set and compare.
- Keep what improves the score, revert what doesn't.
- Version prompts like code, and retest when the model changes.
</details>

<details>
<summary><b>20. What is prompt caching?</b></summary>

- The provider reuses a long fixed prompt prefix across calls.
- Cached input costs much less and returns faster.
- Put fixed parts first (system prompt, tools, documents), changing parts last.
- Big savings for agents and chat with long, repeated context.
</details>
