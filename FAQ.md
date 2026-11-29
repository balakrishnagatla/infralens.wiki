# FAQ

**Is infralens an MCP server?**
Yes. Its main interface is a Model Context Protocol server (stdio and Streamable HTTP), so any MCP client can use it. It also has a CLI and a scheduled watch mode.

**Can it change or delete my resources?**
No. Providers only call read APIs, the shipped IAM policy and RBAC role have no write permissions, and suggested actions are returned as text for a human to run.

**Which AI models work?**
Any MCP client (Claude, ChatGPT, Cursor, Goose, local models through an MCP client). Watch mode summaries work with any LiteLLM model, including local Ollama models.

**Are the dollar amounts exact?**
No. They are on-demand list-price estimates for ranking opportunities. Actual costs from Cost Explorer are on the roadmap.

**Do secrets reach the AI?**
They are masked first: passwords, tokens, keys, JWTs and connection strings in evidence, logs and prompts.

**How do I silence a finding?**
Ask your AI to suppress it with a reason, tag the resource `infralens=ignore`, or add an `ignore_tags` rule. Resources tagged `env=sandbox` are ignored by default.

**Where is state kept?**
A local SQLite file (`~/.infralens/`). In Lambda it's synced to S3 between runs.

**Multiple AWS accounts?**
Run one scan per account profile today. Assume-role across accounts is on the roadmap.

**Is it on PyPI?**
Not yet. Install from GitHub: `pip install "infralens-mcp[aws] @ git+https://github.com/balakrishnagatla/infralens"`.

**How do I contribute?**
See [[Adding a Provider]] and [CONTRIBUTING.md](https://github.com/balakrishnagatla/infralens/blob/main/CONTRIBUTING.md).
