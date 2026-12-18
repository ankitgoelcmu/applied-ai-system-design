# 3. AI agents

**How it works:** goal → plan → call a tool → observe, repeat

Try to answer each question out loud before opening it.

<details>
<summary><b>1. What is an agent?</b></summary>

- An LLM that takes actions in a loop, using tools, until it reaches a goal.
- The model decides the next step. Code runs the tools.
- Differs from a workflow, where code fixes the steps in advance.
- Use an agent when the steps can't be known ahead. Otherwise a workflow is cheaper and easier to test.
</details>

<details>
<summary><b>2. What is the agent loop?</b></summary>

- Think → act (call a tool) → observe the result → decide the next step.
- Repeat until the goal is met, a limit is hit, or a person is needed.
- Every step adds tokens, time and a chance of error.
- Always set limits: steps, time, cost.
</details>

<details>
<summary><b>3. What is ReAct?</b></summary>

- "Reason + Act": the model writes a short reasoning step, then an action, then reads the result.
- Example: "I need the order status" → call get_order → "It shipped yesterday, so..."
- Makes the agent's choices easier to follow and debug.
- Most modern tool-calling agents follow this pattern, often with reasoning hidden.
</details>

<details>
<summary><b>4. How does tool calling work?</b></summary>

- You describe tools to the model: name, description, input schema.
- The model returns a structured call, e.g. `get_order({"id": "W123"})`.
- **Your code** validates and runs it, then sends the result back.
- The model never runs anything itself. Your code is where you enforce permissions.
</details>

<details>
<summary><b>5. What is planning?</b></summary>

- Breaking a big goal into ordered steps, before or during the work.
- Plan-then-execute: write the full plan first. Good for long, predictable tasks.
- Plan as you go: decide one step at a time. Good when results change the path.
- Re-plan when a step fails or new information appears.
</details>

<details>
<summary><b>6. What is short-term memory?</b></summary>

- The conversation and recent tool results kept in the context window.
- Lost when the session ends, and limited by the window size.
- Long tasks fill it up, so trim, summarize (compaction) or clear old tool results.
- Keep only what the next step needs.
</details>

<details>
<summary><b>7. What is long-term memory?</b></summary>

- Facts saved to a store and recalled in later sessions.
- Examples: user preferences, past decisions, notes files, a vector store of past chats.
- Decide what's saved, who owns it, and when it's loaded.
- Risks: stale facts, private data, and poisoned memories. Validate before saving.
</details>

<details>
<summary><b>8. What is reflection?</b></summary>

- The agent reviews its own output, finds mistakes and tries again.
- Works best with an outside signal: failing tests, a validator, an error message.
- Without one, the model may just approve its own wrong answer.
- Cap the retries.
</details>

<details>
<summary><b>9. What is a multi-agent system, and when is it worth it?</b></summary>

- Several specialized agents working on one task.
- Benefits: each has a clean, focused context. Parallel work on independent parts.
- Costs: more tokens, harder debugging, errors passed between agents.
- Worth it for broad research or parallel work. Not for simple tasks one agent can do.
</details>

<details>
<summary><b>10. What is the orchestrator-workers pattern?</b></summary>

- One orchestrator splits the job and hands pieces to workers.
- Workers do their part in their own context and return a summary.
- The orchestrator combines the results.
- Example: research agent sends five sub-questions to five workers, then writes the report.
</details>

<details>
<summary><b>11. What is routing?</b></summary>

- Sending each request to the right model, tool or agent based on what it is.
- Example: simple questions to a small, cheap model. Hard ones to a large model.
- Done with rules, a small classifier, or a cheap LLM call.
- Saves cost and time. Measure routing mistakes separately.
</details>

<details>
<summary><b>12. What do agent frameworks do?</b></summary>

- Handle the loop, tool calls, state, memory, retries and tracing.
- Examples: LangGraph, CrewAI, Claude Agent SDK, OpenAI Agents SDK, Google ADK.
- Speed up building, but add abstraction and lock-in.
- For simple agents, a plain loop over the model API is often enough.
</details>

<details>
<summary><b>13. How does MCP relate to agents?</b></summary>

- MCP (Model Context Protocol) is a standard way to plug tools and data into any agent.
- Write a connector once as an MCP server, use it in any MCP-capable app.
- The agent still decides when to call the tools.
- More in [MCP](05-mcp.md).
</details>

<details>
<summary><b>14. What is computer use?</b></summary>

- Agents that see a screen (screenshots) and use the mouse and keyboard.
- Works with apps that have no API.
- Slower, costlier and less reliable than API tools.
- Run in a sandbox, limit what it can reach, and confirm risky actions.
</details>

<details>
<summary><b>15. Why give an agent code execution?</b></summary>

- The agent writes and runs code to calculate, analyze data or test things.
- More reliable than the model doing math in its head.
- Must run in a sandbox: no secrets, limited network, resource limits.
- Treat generated code as untrusted.
</details>

<details>
<summary><b>16. When do you need a human in the loop?</b></summary>

- Before risky or irreversible actions: moving money, deleting data, sending external emails.
- When confidence is low or rules conflict.
- Show the person the proposed action, the evidence and the reason.
- Pausing needs saved state, so the agent can resume after approval.
</details>

<details>
<summary><b>17. What are guardrails?</b></summary>

- Checks on inputs and outputs that block unsafe or off-task behavior.
- Input: prompt injection detection, topic filters, PII masking.
- Output: schema checks, policy checks, grounding checks, toxicity filters.
- The strongest guardrails are in code: permissions and validation the model can't talk its way past.
</details>

<details>
<summary><b>18. Why do state and checkpoints matter?</b></summary>

- Save progress after each step, so a long task can resume after a crash or a pause.
- Needed for human approval, retries and long jobs.
- Store: step, inputs, outputs, tool results, counters.
- Make writes idempotent, so resuming doesn't repeat an action.
</details>

<details>
<summary><b>19. How do you evaluate an agent?</b></summary>

- Run it on realistic tasks and check the final outcome, not just the text.
- Measure: success rate, steps, cost, time, errors, unsafe actions.
- Check the trajectory too: right tools, right order, no needless calls.
- Run each task several times: agents vary from run to run.
</details>

<details>
<summary><b>20. How do you control an agent's cost and latency?</b></summary>

- Every step costs tokens and time, and context grows each turn.
- Cap steps, tokens and time per task.
- Use smaller models for simple steps, and plain code where no model is needed.
- Cache the fixed prompt prefix, keep tool results small, run independent calls in parallel.
</details>
