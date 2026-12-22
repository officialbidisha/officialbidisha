<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Bidisha Das. AI agents that act safely in production: reason, independent review, human approval, execute, audit.">
</picture>

**Senior Member of Technical Staff, Applied AI at Salesforce** · Bengaluru, India

[Portfolio](https://portfolio-bidisha.vercel.app) · [LinkedIn](https://www.linkedin.com/in/bidisha-das) · [Writing](https://dev.to/officialbidisha)

I work on the layer between a model's output and a real side effect: MCP tools, orchestration, permission-aware execution, human approval, and the evals that decide whether a change ships.

Six years in production engineering, across enterprise AI agents at **Salesforce**, video playback for **50M+ users** at **Disney+ Hotstar**, and regulated lending and forex workflows at **MakeMyTrip**.

## How I design agent systems

- **Models propose, code decides.** An LLM can explain a decision. It should not be the final authority on one.
- **Permissions belong in the execution path.** A prompt that says "always ask first" is a behavior. A check in the function that performs the write is a boundary.
- **Approval is durable state.** A person may answer hours later, from a different request, after a restart.
- **Safety evals do not average.** One bypassed gate is a failed release, whatever the mean score says.
- **Abstaining is a feature.** A system that knows when it is unsure is worth more than one that is confidently wrong.

## Selected work

### [ResolveFlow](https://github.com/officialbidisha/ResolveFlow)

An agent that diagnoses GitHub issues and proposes a response, but cannot write to GitHub without passing an independent review and an explicit human approval. **[Try the live demo](https://resolveflow-web-officialbidishas-projects.vercel.app/)**

```mermaid
flowchart LR
    A[Gather evidence] --> B{Classify}
    B -- investigate --> C[Diagnose with citations]
    B -- deterministic --> E
    B -- ambiguous or risky --> H([Human])
    C --> D{Independent review}
    D -- escalate --> H
    D -- pass --> E[[Human approval]]
    E -- approved --> F[Execute as the approver]
```

| Decision | Why |
|---|---|
| The review gate is computed in code, not parsed from the LLM | The reviewing model writes the critique; it cannot approve anything |
| Citations must clear a measured relevance threshold | A real source can still be an irrelevant one |
| Approval pauses are checkpointed in Postgres | A pending decision survives restarts and separate requests |
| Writes use the approver's own GitHub token | GitHub's permission model applies, and attribution is verifiable |

`LangGraph` `FastAPI` `PostgreSQL` `Pinecone` `React` `TypeScript`

### [BhashaRoute](https://github.com/officialbidisha/bhasharoute)

Intent routing for English, Hindi and Bengali, including Hinglish. It abstains when unsure and asks before any action with side effects.

| Fine-tuned XLM-RoBERTa, 8,157 human-translated test requests | Result |
|---|---|
| Macro-F1 | **90.3%**, against 62.0% for keyword rules |
| State-changing requests caught by the safety gate | **99.3%** |

`PyTorch` `Transformers` `scikit-learn` `FastAPI`

### Also

- **[ai-engineering-harness](https://github.com/officialbidisha/ai-engineering-harness)**: LangGraph patterns taken toward production, with durable approvals, per-branch failure isolation and prompt-injection fencing.
- **[leetcode-review-coach](https://github.com/officialbidisha/leetcode-review-coach)**: a Chrome extension that schedules spaced repetition for LeetCode problems. Local-only data, minimal permissions.

## Open source

| Project | Merged contribution |
|---|---|
| [supabase/mcp](https://github.com/supabase/mcp) | [Schema filtering for `generate_typescript_types`](https://github.com/supabase/mcp/pull/592) |
| [supabase/mcp](https://github.com/supabase/mcp) | [Notebook `row_limit` aligned with Studio](https://github.com/supabase/mcp/pull/593) |
| [shaka-player](https://github.com/shaka-project/shaka-player) | [DASH subtitle support for `role` and `kind`](https://github.com/shaka-project/shaka-player/pull/10441) |
| [shaka-player](https://github.com/shaka-project/shaka-player) | [HLS subtitle role when none is declared](https://github.com/shaka-project/shaka-player/pull/5357) |
| [astro-weights](https://github.com/astro-weights/astro-weights) | [MCP tool descriptions that state the export limit](https://github.com/astro-weights/astro-weights/pull/139) |

[All merged pull requests](https://github.com/search?q=author%3Aofficialbidisha+is%3Apr+is%3Amerged+-user%3Aofficialbidisha&type=pullrequests) · [In review](https://github.com/search?q=author%3Aofficialbidisha+is%3Apr+is%3Aopen+-user%3Aofficialbidisha&type=pullrequests)

## Writing

- [The Most Important AI Agent Design Choice: Don't Let the Model Be the Final Authority](https://dev.to/officialbidisha/the-most-important-ai-agent-design-choice-dont-let-the-model-be-the-final-authority-1lj0)
- [From Prompt to Platform: How I Would Architect a Production-Grade GPT Application](https://dev.to/officialbidisha/from-prompt-to-platform-how-i-would-architect-a-production-grade-gpt-application-1k9g)
- [Port and Adapter Architecture in Real Life (with Java)](https://dev.to/officialbidisha/port-and-adapter-architecture-in-real-life-with-java-4cm7)

## Toolbox

| | |
|---|---|
| **Languages** | Java, Python, TypeScript, SQL |
| **AI** | MCP, LangGraph, LangChain, PyTorch, Hugging Face, Pinecone |
| **Backend and infrastructure** | Spring Boot, FastAPI, PostgreSQL, AWS, Docker, Kubernetes |
| **Frontend** | React, Next.js |

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/bidisha-das).
