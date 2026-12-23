# Abdul Rahman · Engineering portfolio

[Visit the portfolio](https://xatreus.github.io/abdul-rahman-portfolio/) · [GitHub profile](https://github.com/Xatreus)

A collection of my work in AI agents, backend engineering and software reliability. Filter the projects by category, then select a card to see the problem, implementation details, technology stack and source code. Keyboard users can open a card with Enter or Space and close it with Escape.

## Engineering tools

- [Aetheris](https://github.com/Xatreus/Aetheris) tests AI endpoints with generated cases, saves replies and compares runs to find regressions.
- [NexPilot](https://github.com/Xatreus/NexPilot) answers questions about a codebase, prepares changes and helps investigate CI failures. Users review patches before applying them or opening draft pull requests.

## Featured project · [RIFT](https://github.com/Xatreus/RIFT)

[Try RIFT in your browser](https://xatreus.github.io/abdul-rahman-portfolio/rift/). Ask **How do I run it?** in the sample project. RIFT shows the command and links to the instructions in the README. Add your own files to get an automatic summary, find commands or calculate totals and averages for complete numeric CSV columns. Copy the result or download it with citations. The dark blue workspace processes files in your tab and clears them on reload.

The [full engine](https://github.com/Xatreus/RIFT#run-locally) gives applications local retrieval, memory and context assembly. It requires no hosted AI service.

- **Find evidence.** Combine BM25 with vector search. Follow graph relationships back to their source sentences.
- **Build context.** See which passages fit, what was compressed and why evidence was discarded. Return one excerpt or fuse several with their citations.
- **Integrate and deploy.** Use the REST API, Python SDK, CLI or MCP. The single-host deployment uses a separate worker, PostgreSQL, pgvector, Redis and per-namespace access keys.

[Explore the graph](https://github.com/Xatreus/RIFT/blob/main/docs/graph.png) · [Read the benchmark and its limits](https://github.com/Xatreus/RIFT/tree/main/benchmarks)

## Featured project · [Cognis](https://github.com/Xatreus/cognis)

Cognis checks whether an AI agent followed the rules for using its tools. In the [notebook example](https://github.com/Xatreus/cognis#try-a-recording-without-a-model), one version saves a note before approval. The next waits for approval. Reviewing both recordings shows exactly which step changed.

- **Review your own agent.** Select a folder for a project inventory or import a recording to check permissions, approval, call order and budget. The browser reads the files locally. Cognis never executes uploaded code.
- **Try the sandbox.** Run 20 checks on isolated sample agents across the ten OWASP agentic risk areas. Compare the evidence, score and coverage before and after a policy change. The demo needs no model account or API key.
- **Keep results.** Save sandbox assessments in SQLite or PostgreSQL, export JSON, HTML or CSV, and apply release criteria in CI. Imported review summaries stay separate from verified findings.

[Run Cognis locally](https://github.com/Xatreus/cognis#quick-start) · [Recording formats](https://github.com/Xatreus/cognis/blob/main/docs/trace-review.md)

## Featured project · [Aetheris](https://github.com/Xatreus/Aetheris)

Aetheris compares model releases on the same examples. In the handwritten digit experiment, a faster classifier cleared the 90% accuracy target but dropped from 98.89% to 95.87% overall. Its biggest loss was on the digit 8, where accuracy fell from 95.08% to 85.25%. Both drops exceeded the release limits.

- **Compare models.** Train three scikit-learn classifiers locally, track experiments in MLflow and draw a digit to compare their predictions in the dashboard.
- **Investigate drift.** See how reducing image contrast changes input and prediction distributions. The dashboard labels this experiment separately from live request metrics collected with OpenTelemetry and Prometheus.
- **Review the evidence.** Download a read-only investigation report with the failed checks and suggested next steps. Optional local Ollama assistance cannot change the release decision.

[Run the lab without an API key](https://github.com/Xatreus/Aetheris/blob/main/docs/ML_LAB.md) · [View the dashboard](https://github.com/Xatreus/Aetheris/blob/main/docs/dashboard.png)

## Featured project · [Lead Reviver](https://github.com/Xatreus/lead-reviver-)

Lead Reviver turns a CSV of stalled deals into a ranked follow-up queue. In the local demo, a proposal has been quiet for 36 days. The follow-up is overdue, and the customer asked about onboarding. In the [sample queue](lead-reviver.png), Maya’s proposal scores 95 out of 100. Open her draft to compare its claim about a 30-minute session with the approved pilot guide.

- **Prioritize follow-ups.** Import a CSV, filter by stage or due date and inspect the reasons behind each score. Opted-out contacts are blocked from drafting.
- **Check the evidence.** Search locally by keyword or use Gemini embeddings and pgvector. Each saved draft keeps its reference passages.
- **Keep a person in control.** Use the offline template or connect Groq, Gemini, Z.ai, NVIDIA, Cloudflare or OpenRouter. A live Groq test produced a saved email with the correct onboarding duration and supporting passage. Email, SMS and LinkedIn messages stay in review. The app has no delivery integration.

[Run locally without keys](https://github.com/Xatreus/lead-reviver-#quick-start) · [Unlock Docker](https://github.com/Xatreus/lead-reviver-#unlock-your-workspace) · [Give a teammate access](https://github.com/Xatreus/lead-reviver-#give-a-teammate-access)

## Preview this website

The portfolio uses HTML, CSS and JavaScript. With Python installed, run these commands in a terminal.

```sh
git clone https://github.com/Xatreus/abdul-rahman-portfolio.git
cd abdul-rahman-portfolio
python -m http.server 8080 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8080/). No build step or API keys are required.

## Update a project

Edit the `projects` array in [script.js](script.js). Each entry supplies both the project card and its detail panel. Keep the project ID unique, use an existing filter category and check the repository link. The page sections live in [index.html](index.html) and the responsive layout lives in [styles.css](styles.css).

The static [RIFT browser edition](rift/) mirrors [apps/playground](https://github.com/Xatreus/RIFT/tree/main/apps/playground). Keep the four application files in sync and retain the [Apache 2.0 license](rift/LICENSE).
