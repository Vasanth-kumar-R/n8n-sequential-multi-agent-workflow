# Sequential Multi-Agent Research + Writer + Email Workflow (n8n)

A deterministic, sequential multi-agent AI workflow built in [n8n](https://n8n.io), using Groq-hosted LLMs, Tavily web search, and Gmail — all wired through native n8n nodes (no Code/JavaScript nodes), so it runs reliably even on resource-constrained self-hosted instances.

## What it does

1. **Chat Trigger** receives a user message.
2. **Classifier Agent** (fast LLM call) decides:
   - Does this request need live web research?
   - Did the user ask to have the result emailed, and to what address?
3. Based on that, the workflow deterministically branches:
   - **Needs research** → Research Agent (with Tavily search tool) gathers current information.
   - **No research needed** → the user's request (plus today's date, injected automatically) goes straight to the Writer.
4. **Writer Agent** turns whatever it receives into a polished reply, plus an email-formatted version.
5. The workflow decides — in code-free native logic, not by LLM guesswork — whether to actually send an email, based on the classifier's explicit intent detection.
6. The user always sees a clean `reply` in chat, regardless of whether an email was also sent.

## Why sequential, not "agent calls tools"

Earlier versions of this workflow tried to let a single orchestrator agent decide when to call "Research" and "Writer" as tools. In practice, smaller/faster models (needed for cost and latency) were unreliable at tool-calling discretion — sometimes skipping needed research, sometimes not calling tools at all. This version removes that discretion: research and writing always run in a fixed, predictable order, decided by a lightweight classification step instead of open-ended agent judgment.

## Requirements

- n8n (self-hosted or Cloud), version supporting `@n8n/n8n-nodes-langchain` agent nodes (2.x recommended)
- [Groq API key](https://console.groq.com) (free tier available)
- [Tavily API key](https://tavily.com) for web search
- Gmail OAuth2 credentials configured in n8n (only needed if you want the email feature)

## Setup

1. Import `workflow.json` into n8n (Workflows → Import from File).
2. Reconnect credentials on each node that needs them:
   - `Groq Chat Model - Classifier`, `Groq Chat Model - Research`, `Groq Chat Model - Writer` → your Groq API credential
   - `tavily` → your Tavily API credential
   - `Send a message` (Gmail node) → your Gmail OAuth2 credential
3. Activate the workflow, or use the built-in Chat panel to test it directly.

## Models used

- `meta-llama/llama-4-scout-17b-16e-instruct` on Groq — chosen because it supports tool calling (needed for the Research Agent's Tavily tool), and is fast/cheap enough to run three times per conversation turn.

## Known limitations

- The classifier and writer both expect the LLM to return strict JSON. Prompts are written defensively, but if you swap in a very small/weak model, output-format drift is possible. If that happens, check the failing node's raw output before assuming the workflow logic is broken.
- Email sending targets a single recipient per message; no CC/BCC support built in.
- This uses a public chat trigger. If you deploy this behind a publicly accessible link, treat it like any user-facing LLM agent: assume adversarial input is possible, and don't wire it to tools/actions with consequences you wouldn't want a stranger to trigger.

## Design decisions & lessons learned

This workflow went through several iterations before landing here. A few things that broke along the way, and why:

- **Tool-calling model choice matters more than expected.** The orchestrator's LLM was initially set to a model that doesn't support tool calling on Groq — it failed with a generic "bad request" error that gave no hint about the actual cause. Fixed by explicitly using a tool-calling-capable model, and by testing every model swap against the specific capability the node needs, not just general quality.
- **Giving an LLM orchestration discretion is fragile at small model sizes.** An early version let one agent decide when to call "Research" and "Writer" as tools. It intermittently skipped needed research calls, and once triggered an unwanted email send. Replaced with a deterministic classify-then-branch structure — the LLM still decides *content*, but never *control flow*.
- **Cross-node references in Code nodes can crash the whole execution, not just throw a catchable error.** Referencing a node that didn't execute in the current branch (`$('NodeName')` on a skipped branch) caused an unrecoverable task-runner crash on self-hosted n8n, not a normal JS exception — even inside a try/catch. Fixed by removing all Code nodes from the critical path and replacing them with native Set-node expressions, which run in n8n's main process instead of the separate task runner.
- **LLMs have no internal clock.** Any question involving "today," "now," "latest," etc. needs either injected real-time context (`$now` in n8n) or a live search — never assume the model can infer it.

## Author

Built by **Vasanth Kumar R** — [LinkedIn](https://www.linkedin.com/in/vasanth-kumar-r-03427a318/) — as a hands-on exploration of reliable multi-agent orchestration patterns in n8n.

## License

Free to use, modify, and redistribute. No warranty — review and test before using in production.

