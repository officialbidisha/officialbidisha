<a href="https://portfolio-bidisha.vercel.app">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-still.webp">
    <img src="assets/hero.webp" width="100%" alt="Bidisha Das, Applied AI at Salesforce. I build the layer that lets AI agents act safely in production. Shown with floating screens of my portfolio, ResolveFlow and Review Coach.">
  </picture>
</a>

<h3 align="center">
  <a href="https://portfolio-bidisha.vercel.app">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://resolveflow-web-officialbidishas-projects.vercel.app/?ref=gh-profile">Live demo</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/bidisha-das">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://dev.to/officialbidisha">Writing</a>
</h3>

I'm a **Senior Member of Technical Staff at Salesforce** in Bengaluru, India. I work on the layer between a model's output and a real side effect: MCP tools, orchestration, permission-aware execution, human approval, and the evals that decide whether a change ships.

## Impact

| Result | How |
|:--|:--|
| **60 days to 5** | Five production agent workflows that turned a manual enterprise access process into self-serve. *Salesforce* |
| **150+ people, 8 teams** | Use a Slack agent whose privileged actions run under the requester's own permissions, behind human approval. *Salesforce* |
| **~70% fewer player failures** | By matching recovery to each class of playback error, without restarting the video. *Disney+ Hotstar* |
| **50M+ users** | Got about 10% faster load times through prefetching and a concurrency-capped preload manager. *Disney+ Hotstar* |

## Selected work

### [ResolveFlow](https://github.com/officialbidisha/ResolveFlow)

An agent that diagnoses GitHub issues, but cannot write to GitHub without passing an independent review and an explicit human approval.

<a href="https://resolveflow-web-officialbidishas-projects.vercel.app/?ref=gh-profile"><img src="assets/resolveflow-still.webp" width="100%" alt="ResolveFlow: the issue picker, and the approval screen showing the exact comment that will be posted with Approve and Reject buttons"></a>

| Decision | Why |
|:--|:--|
| The review gate is computed in code, not parsed from the LLM | The reviewing model writes the critique; it cannot approve anything |
| Citations must clear a measured relevance threshold | A real source can still be an irrelevant one |
| Approval pauses are checkpointed in Postgres | A pending decision survives restarts and separate requests |
| Writes use the approver's own GitHub token | GitHub's permission model applies, and attribution is verifiable |

**[Try it live](https://resolveflow-web-officialbidishas-projects.vercel.app/?ref=gh-profile)** · **[Read the architecture](https://github.com/officialbidisha/ResolveFlow#architecture)** · `LangGraph` `FastAPI` `PostgreSQL` `Pinecone` `React`

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/officialbidisha/bhasharoute"><img src="assets/bhasharoute-still.webp" width="100%" alt="BhashaRoute abstaining on a Hinglish food order and asking for confirmation. 90.3% macro-F1 on 8,157 test requests; 99.3% of state-changing requests caught."></a>
<h3><a href="https://github.com/officialbidisha/bhasharoute">BhashaRoute</a></h3>
<p>Intent routing for English, Hindi and Bengali, including Hinglish. It abstains when unsure and asks before any action with side effects. Keyword rules score 62.0% on the same test set.</p>
<p><code>PyTorch</code> <code>XLM-RoBERTa</code> <code>FastAPI</code></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/officialbidisha/leetcode-review-coach"><img src="assets/review-coach-still.webp" width="100%" alt="LeetCode Review Coach popup showing problems due for review, with sample data"></a>
<h3><a href="https://github.com/officialbidisha/leetcode-review-coach">LeetCode Review Coach</a></h3>
<p>A Chrome extension that brings solved problems back on a spaced repetition schedule. Data stays in the browser, with minimal permissions and no server.</p>
<p><code>JavaScript</code> <code>Manifest V3</code></p>
</td>
</tr>
</table>

Also: [ai-engineering-harness](https://github.com/officialbidisha/ai-engineering-harness), LangGraph patterns taken toward production, with durable approvals, per-branch failure isolation and prompt-injection fencing.

## How I design agent systems

- **Models propose, code decides.** An LLM can explain a decision. It should not be the final authority on one.
- **Permissions belong in the execution path.** A prompt that says "always ask first" is a behavior. A check in the function that performs the write is a boundary.
- **Approval is durable state.** A person may answer hours later, from a different request, after a restart.
- **Safety evals do not average.** One bypassed gate is a failed release, whatever the mean score says.

## Open source

Fixes and features merged into tools other engineers depend on.

<a href="https://github.com/search?q=author%3Aofficialbidisha+is%3Apr+is%3Amerged+-user%3Aofficialbidisha&type=pullrequests"><img src="assets/open-source-still.webp" width="100%" alt="Three merged pull requests. supabase/mcp 592: type generation for any schema. supabase/mcp 593: row_limit now applies to queries it silently skipped, 50 rows down to 5. shaka-player 10441: DASH subtitles detected without an explicit role."></a>

| Project | What was wrong | What I changed |
|:--|:--|:--|
| **[supabase/mcp](https://github.com/supabase/mcp)**<br>Connects Supabase to AI assistants | Notebook `row_limit` was silently ignored for read-only CTEs and for queries with a `;` inside a string | Made it parse SQL the way Studio does, with no change to the tool contract. [#593](https://github.com/supabase/mcp/pull/593) |
| **[supabase/mcp](https://github.com/supabase/mcp)** | `generate_typescript_types` could only see the `public` schema | Added an optional `schemas` input; existing calls send the same request as before. [#592](https://github.com/supabase/mcp/pull/592) |
| **[shaka-player](https://github.com/shaka-project/shaka-player)**<br>Google's DASH and HLS player | Subtitle tracks with no declared role were missed by role-based detection | Added the implied role for HLS, then for DASH, with tests. [#5357](https://github.com/shaka-project/shaka-player/pull/5357), [#10441](https://github.com/shaka-project/shaka-player/pull/10441) |
| **[astro-weights](https://github.com/astro-weights/astro-weights)**<br>Agent-driven weight edits for open LLMs | Agents hit an export limit the MCP tool descriptions never mentioned | Ran it end to end with Codex, then stated the limit where agents can see it. [#139](https://github.com/astro-weights/astro-weights/pull/139) |

[All merged pull requests](https://github.com/search?q=author%3Aofficialbidisha+is%3Apr+is%3Amerged+-user%3Aofficialbidisha&type=pullrequests) · [In review](https://github.com/search?q=author%3Aofficialbidisha+is%3Apr+is%3Aopen+-user%3Aofficialbidisha&type=pullrequests), including Supabase Studio and agent skills

## Writing

- [The Most Important AI Agent Design Choice: Don't Let the Model Be the Final Authority](https://dev.to/officialbidisha/the-most-important-ai-agent-design-choice-dont-let-the-model-be-the-final-authority-1lj0)
- [From Prompt to Platform: How I Would Architect a Production-Grade GPT Application](https://dev.to/officialbidisha/from-prompt-to-platform-how-i-would-architect-a-production-grade-gpt-application-1k9g)
- [Port and Adapter Architecture in Real Life (with Java)](https://dev.to/officialbidisha/port-and-adapter-architecture-in-real-life-with-java-4cm7)

## Toolbox

- **Languages:** Java, Python, TypeScript, SQL
- **AI:** MCP, LangGraph, LangChain, PyTorch, Hugging Face, Pinecone
- **Backend and infrastructure:** Spring Boot, FastAPI, PostgreSQL, AWS, Docker, Kubernetes
- **Frontend:** React, Next.js
