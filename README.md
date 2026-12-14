# Abdul Rahman · Engineering portfolio

[Visit the portfolio](https://xatreus.github.io/abdul-rahman-portfolio/) · [GitHub profile](https://github.com/Xatreus)

A collection of my work in AI agents, backend engineering and software reliability. Filter the projects by category, then select a card to see the problem, implementation details, technology stack and source code. Keyboard users can open a card with Enter or Space and close it with Escape.

## Featured project · [Cognis](https://github.com/Xatreus/cognis)

Cognis checks whether an AI agent followed the rules for using its tools. In the [notebook example](https://github.com/Xatreus/cognis#try-a-recording-without-a-model), one version saves a note before approval. The next waits for approval. Reviewing both recordings shows exactly which step changed.

- **Review your own agent.** Select a folder for a project inventory or import a recording to check permissions, approval, call order and budget. The browser reads the files locally. Cognis never executes uploaded code.
- **Try the sandbox.** Run 20 checks on isolated sample agents across the ten OWASP agentic risk areas. Compare the evidence, score and coverage before and after a policy change. The demo needs no model account or API key.
- **Keep results.** Save sandbox assessments in SQLite or PostgreSQL, export JSON, HTML or CSV, and apply release criteria in CI. Imported review summaries stay separate from verified findings.

[Run Cognis locally](https://github.com/Xatreus/cognis#quick-start) · [Recording formats](https://github.com/Xatreus/cognis/blob/main/docs/trace-review.md)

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
