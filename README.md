# Hi, I'm Maximus 👋

Operations Manager for AI & Systems Integration at Banner Mountain Media, where I run the automation stack behind media production and client campaigns.

Thirteen years in IT and operations before "AI" was in the job title: support queues at GENPACT and UnitedHealth Group, then seven years at Karnox leading product launches and IT. Same work now, with better tools. Multi-agent systems, CRM pipelines, and services that have to keep running on a Tuesday when nobody is watching.

## Start here

Every one of these is a runnable service with a 90-second film in `demo/film.mp4` and a 60-second cut beside it.

- **[dashboard](https://github.com/Keshigami/dashboard)** — the front door. Every service below, a live status dot, the stack, and its brief.
- **[ticket_classifier](https://github.com/Keshigami/ticket_classifier)** — a raw support ticket goes in, validated JSON comes out: tags, priority, next action. One provider-agnostic LLM door behind it, plus an eval script that scores the output.
- **[internal_kb_qa](https://github.com/Keshigami/internal_kb_qa)** — ask a policy question, get an answer that cites the file and chunk it came from. Retrieval runs locally on MiniLM embeddings, no hosted vector service.
- **[inbox_triage_bot](https://github.com/Keshigami/inbox_triage_bot)** — paste an email, get category, urgency, one-line summary and a suggested route, validated by pydantic.
- **[content_ops_assistant](https://github.com/Keshigami/content_ops_assistant)** — one campaign brief and four brand sliders become an email, a LinkedIn post and three ad variants. The prompt the sliders produce is shown on the page.
- **[model_monitoring_api](https://github.com/Keshigami/model_monitoring_api)** — the churn model served by FastAPI with Prometheus histograms and a z-score drift check on the last 200 inputs.
- **[agent-api](https://github.com/Keshigami/agent-api)** — a chat agent on one LLM door that calls the sales-forecast service as a tool.

## Other builds

- **[llm-anti-laziness](https://github.com/Keshigami/llm-anti-laziness)** — instructions, a Claude Skill and an API tool that stop models truncating output and leaving `# rest of your code here`.
- **[POS-System](https://github.com/Keshigami/POS-System)** — a BIR-compliant point of sale for Philippine businesses: real-time inventory, meal packages, smart recommendations. TypeScript.
- **[blueprint-analysis-CV-OCR](https://github.com/Keshigami/blueprint-analysis-CV-OCR)** — CV and OCR over construction blueprints. Python.
- **[meta-ads-mcp](https://github.com/Keshigami/meta-ads-mcp)** — MCP server for Facebook and Instagram Ads.
- **[ghl-mcp-workiong](https://github.com/Keshigami/ghl-mcp-workiong)** — MCP server for GoHighLevel.

## How I work

Python and FastAPI for services, TypeScript when it needs a UI, PyTorch and TensorFlow for the models, n8n for the orchestration glue, Docker to keep it portable, Prometheus when something has to be watched. OpenAI and Claude sit behind one interface, so swapping a provider is a config change instead of a rewrite.

Caltech Post Graduate Program in AI & ML, capstones included. Based in Metro Manila.

## Say hello

- Email: [keshigami@gmail.com](mailto:keshigami@gmail.com)
- LinkedIn: [linkedin.com/in/maximusbaluyot](https://linkedin.com/in/maximusbaluyot)
- X: [@maximusbaluyot](https://twitter.com/maximusbaluyot)
- Banner Mountain Media: [bannermountainmedia.com](https://bannermountainmedia.com)
- ORCID: [0009-0006-6064-8011](https://orcid.org/0009-0006-6064-8011)
