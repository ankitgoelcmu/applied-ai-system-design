# 5. MCP (Model Context Protocol)

**How it works:** AI app → MCP client → MCP server → tools and data

Try to answer each question out loud before opening it.

<details>
<summary><b>1. What is MCP?</b></summary>

- Model Context Protocol: an open standard for connecting AI apps to tools and data.
- Introduced by Anthropic in 2024, now supported by many AI apps and frameworks.
- Often called "USB-C for AI": one plug shape for many devices.
- Defines how apps discover and call tools, read resources and use prompts.
</details>

<details>
<summary><b>2. Why does MCP exist?</b></summary>

- Before: every app needed custom code for every tool. M apps × N tools = M×N integrations.
- With MCP: build a server once, use it in every MCP app. M + N.
- Tool owners maintain their own server.
- Users can add tools to their AI app without new code.
</details>

<details>
<summary><b>3. What are the host, client and server?</b></summary>

- **Host:** the AI app the user runs (a chat app, an IDE, an agent).
- **Client:** a connector inside the host, one per server.
- **Server:** a program that exposes tools, resources and prompts.
- Example: Claude Code (host) → client → GitHub MCP server.
</details>

<details>
<summary><b>4. Which transports does MCP use?</b></summary>

- **stdio:** the host starts the server as a local process and talks over standard input and output.
- **Streamable HTTP:** for remote servers over the network.
- stdio is simple for local tools. HTTP is for shared, hosted servers.
- Same messages either way.
</details>

<details>
<summary><b>5. What do MCP messages look like?</b></summary>

- JSON-RPC 2.0: requests, responses and notifications.
- A request has a method (e.g. `tools/call`), parameters and an ID. The response matches the ID.
- Notifications have no reply, e.g. "the tool list changed".
- Simple, language-neutral, easy to debug.
</details>

<details>
<summary><b>6. What are MCP tools?</b></summary>

- Functions the model can call: search, send an email, run a query.
- Each has a name, a description and an input schema.
- The model chooses to call them. The host usually asks the user to approve.
- Tools can change things, so they carry the most risk.
</details>

<details>
<summary><b>7. What are MCP resources?</b></summary>

- Read-only data the app can load into context: files, records, documents.
- Identified by URIs.
- The app or the user chooses them, not the model on its own.
- Example: attach a database schema as context.
</details>

<details>
<summary><b>8. What are MCP prompts?</b></summary>

- Reusable prompt templates a server offers, often with arguments.
- The user picks them, e.g. as slash commands.
- Example: a "review this PR" template from a code review server.
- Lets tool owners share the best way to use their tools.
</details>

<details>
<summary><b>9. What is sampling?</b></summary>

- Lets a server ask the host's model to write text for it.
- The server doesn't need its own model or API key.
- The host stays in control and can ask the user to approve.
- Example: a server asks the model to summarize data it fetched.
</details>

<details>
<summary><b>10. What are roots?</b></summary>

- Tell a server which folders or locations it should work in.
- Example: a file server limited to the project folder.
- A scoping hint from the client, not a security boundary by itself.
- Combine with real permissions on the server side.
</details>

<details>
<summary><b>11. What is the capability handshake?</b></summary>

- When they connect, client and server exchange versions and supported features.
- Example: the server says it has tools and resources. The client says it supports sampling.
- Each side only uses what the other supports.
- Lets the protocol evolve without breaking old clients.
</details>

<details>
<summary><b>12. How do you build an MCP server?</b></summary>

- Use an official SDK: Python, TypeScript, and others.
- Define tools with names, descriptions and input schemas, plus the code that runs them.
- Add resources and prompts if useful.
- Test with the MCP Inspector, then connect it to a host.
</details>

<details>
<summary><b>13. How do you connect a client to a server?</b></summary>

- Add the server to the host app's config: command to run (stdio) or URL (HTTP).
- The host starts or connects to it and lists its tools.
- The model now sees those tools and can call them.
- Remote servers may ask the user to sign in.
</details>

<details>
<summary><b>14. How does auth work for remote MCP servers?</b></summary>

- OAuth 2.1: the user signs in and grants access, no passwords shared with the app.
- The server gets a token scoped to what the user approved.
- Act as the user, with the user's permissions, not a shared admin key.
- Tokens should be short-lived and limited in scope.
</details>

<details>
<summary><b>15. How are permissions handled?</b></summary>

- Users approve which tools can run and what data they can touch.
- Hosts often ask before each tool call, or allow trusted tools.
- Servers should still enforce their own access checks.
- Least privilege: read-only unless writing is needed.
</details>

<details>
<summary><b>16. What are remote MCP servers?</b></summary>

- Hosted servers reached over the internet. Nothing to install.
- Often offered by SaaS companies for their products.
- Easier to update and share across a team.
- Trust and network exposure matter more than for local servers.
</details>

<details>
<summary><b>17. What makes a good tool description?</b></summary>

- A clear name and a description of what it does and when to use it.
- Describe the inputs, with examples and limits.
- Few, distinct tools. Overlapping tools confuse the model.
- Return small, focused results, not whole records.
</details>

<details>
<summary><b>18. How should MCP servers handle errors?</b></summary>

- Return clear, specific errors the model can act on: "order not found", not "error 500".
- Say how to fix it if possible: "date must be YYYY-MM-DD".
- Separate tool errors (the model can retry) from protocol errors.
- Never leak secrets or stack traces in error text.
</details>

<details>
<summary><b>19. What are the main MCP security risks?</b></summary>

- **Prompt injection:** tool results or descriptions with hidden instructions.
- **Overly broad permissions:** one server can read or change too much.
- **Untrusted servers:** a malicious server, or one that changes its tools after approval.
- Mitigate: trusted servers only, least privilege, user approval for risky tools, treat tool output as data.
</details>

<details>
<summary><b>20. MCP vs function calling: what's the difference?</b></summary>

- **Function calling:** the model's ability to output a structured tool call.
- **MCP:** a standard way to package, discover and share those tools across apps.
- MCP uses function calling under the hood.
- Function calling = the skill. MCP = the plug standard.
</details>
