---
title: 'Yet another "I build a software factory" post. Part 3'
tags: ai dotnet vercel
permalink: /blog/yet-another-software-factory-post-part-3
hero: /img/yet-another-software-factory-post-part-3/hero.png
hero_dark: /img/yet-another-software-factory-post-part-3/hero-dark.png
image: /img/yet-another-software-factory-post-part-3/hero.png
---

I ran out of tokens in the middle of the factory, and the cloud workers just stopped. Let me tell you how a local fx session can pick the work up.

In [Part 1](/blog/yet-another-software-factory-post) the orchestrator was a console app, one worker per issue, and the golden rule was that the boring parts stay boring code. In [Part 2](/blog/yet-another-software-factory-post-part-2) those workers moved to `claude --cloud`, with the repos already cloned so they would stop waiting for a permission prompt. Both of those spend Claude tokens. When the tokens are gone, a new cloud session does not start, and the factory just sits there, which is a silly way to take the afternoon off.

So I opened a door for a session I start myself. [fx](https://fx.sh) is Vercel's local coding agent, and it can use the models on the AI Gateway. The one I reach for when the paid side is empty is [`recursive/flint-v1.1`](https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free), which they put on the gateway for free. You pick it inside fx, with `/model`. The orchestrator never sees that model name, and it does not notice that I ran out of tokens. I do, and then I start the session.

The repo is still [hardkoded/oss-orchestrator](https://github.com/hardkoded/oss-orchestrator).

## A local session claims an issue

The agent on the PC now also listens for local agents, at `http://127.0.0.1:5391/mcp`. `ORC_MCP_URL` moves it, and it refuses anything that is not loopback, because there is no login on it. If that server does not start, the cloud sessions keep going. The dashboard shows the URL on the Repos tab, so I don't have to remember the port.

fx connects once, and Claude Code can use the same server if I still have tokens there:

```
fx mcp add orc http://127.0.0.1:5391/mcp
ln -s "$PWD/skills/orc-worker" ~/.fx/skills/orc-worker
```

Then, in a new fx session, I run `/orc-worker owner/repo`, with an issue number when I already know which one I want. The skill calls `claim_issue`, gets the worker prompt back, and follows it. One issue per session. If nothing is free, it says so and stops.

I start fx myself, because the factory does not launch it the way it fires a cloud routine. A claim also skips the work slots, the max sessions, and "Take new issues", because I already decided a session should run. After the claim, that session counts toward the limits, so the next cloud launch leaves the issue alone, and if they both reach for it the local session keeps it.

The orchestrator cannot push into that session, so the worker has to ask. `report_needs_answer` puts the question on the dashboard, and I answer it in the fx session, not as a comment on the issue. `update_issue_status` goes back to `working`, or to `blocked` with the numbers it is waiting on. `get_messages` is the inbox, so a red build, a conflict, a review, or the blockers being done all come back through that one call. The worker calls it after the PR is open, and it keeps calling it every few minutes until the PR is merged or closed, and once the session is already over that same call just says so.


## Final words

The paid session can run out. A local fx session, on a free model like flint-v1.1, can claim the next issue, and the console app still decides what is claimed, what is blocked, and what the worker is told about its PR. Same rule as [Part 1](/blog/yet-another-software-factory-post). The model writes the code. The orchestrator stays boring.

Don't stop coding!

## The series

| Part | Post | What it's about |
| --- | --- | --- |
| 1 | [Part 1](/blog/yet-another-software-factory-post) | A console app and a dashboard, so launching a worker stays boring code. |
| 2 | [Part 2](/blog/yet-another-software-factory-post-part-2) | Cloud sessions that waited for a repo, and the orchestrator watching the PR. |
| 3 (you are here) | [Part 3](/blog/yet-another-software-factory-post-part-3) | I ran out of tokens and started fx by hand on a free model. |
| 4 | [Part 4](/blog/yet-another-software-factory-post-part-4) | The orchestrator runs fx over ACP, on this PC and on other machines in my network. |
