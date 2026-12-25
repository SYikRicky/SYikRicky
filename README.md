# Hi, I'm Ricky 👋

### AI writes the code. I design the system that makes it safe to ship.

I'm a Computer Engineering student at CUHK in Hong Kong, heading into **AI engineering**. I'm open to internships and part-time work in 2027, and a full-time role after I graduate in December 2027.

## 🏭 My software factory

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SYikRicky/SYikRicky/main/factory-dark.svg">
  <img alt="How my software factory works, from requirements to production" src="https://raw.githubusercontent.com/SYikRicky/SYikRicky/main/factory-light.svg">
</picture>

- **Requirements first:** agents question me until the spec is clear, using [Matt Pocock's skills](https://github.com/mattpocock/skills).
- **Tests first:** they write a failing test, then the code that passes it (TDD).
- **Checks:** every change goes through linting, type checks, tests and a review, on runners I host myself.
- **Memory:** every decision is written down, and agents message me on Telegram when they need an answer.
- **Server:** the agents run on my Mac mini, which I reach from anywhere through Tailscale.

## 🔨 Things I've built

| Project | What it does | Result |
|---|---|---|
| [**CreditRent**](https://app.creditrent.com.hk)<br>client work | Lets tenants pay rent by credit card, with recurring payments and 3-D Secure. I built the whole environment too | Live. 800+ pull requests merged in seven weeks |
| **Context tools for AI agents**<br>HKICL | Lets agents look up facts instead of guessing: specification search (agentic RAG, using BM25 in Qdrant), a graph of the codebase (Neo4j and Graphify), bug tracker details and read-only database queries | Works in Open WebUI through an MCP server, and in OpenCode through CLI tools and a skill |
| **Pull request reviewer**<br>HKICL | An AI agent that reads a change, checks it with the context tools above and its own review skills, and comments on the code | Helped review about 50 pull requests |
| **Issue sync**<br>HKICL | Keeps two separate bug trackers in step during user acceptance testing, without leaking private issues | 500+ issues synced |
| [**RegPulse**](https://www.youtube.com/watch?v=2vOVC3xIzlQ)<br>demo video | Finds company policies affected by a new law and drafts the changes | Top 7 finalist, iFX Hackathon 2026 |

HKICL (Hong Kong Interbank Clearing Limited) runs Hong Kong's interbank payment systems. I was an application development trainee there in 2026.

**Just for fun:** [掛住你](https://gwaa3zyu6nei5.rickyyysin.cloud/) 🎄, a Christmas tree you decorate with friends and open together on 1 January.

## 🧰 Tools

**Build:** Python, TypeScript, FastAPI, React, PostgreSQL, LangGraph, MCP, Qdrant, Neo4j<br>
**Run:** Docker, GitHub Actions, Linux, VPS, Caddy, Tailscale<br>
**AI workflow:** Claude Code, [Herdr](https://herdr.dev), [Hermes](https://github.com/NousResearch/hermes-agent), [Hindsight](https://github.com/hindsightai/hindsight), spec-driven and test-driven development

📚 Reading *AI Engineering* by Chip Huyen. Next: *Designing Data-Intensive Applications*. I turn what I read into [flashcards](https://github.com/SYikRicky/book-flashcards) with an app I built.

📫 [LinkedIn](https://www.linkedin.com/in/rickyysin)
