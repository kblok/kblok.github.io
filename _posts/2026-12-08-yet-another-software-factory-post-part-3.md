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

I start fx myself, because the factory does not launch it the way it fires a cloud routine. A claim also skips the work slots, the max sessions, and "Take new issues", because I already decided a session should run. After the claim, that session counts toward the limits, so the next cloud launch will not take the same issue. A launch and a claim hold one lock from the check to the save, and if they both reach for the same issue, the local one wins.

The orchestrator cannot push into that session, so the worker has to ask. `report_needs_answer` puts the question on the dashboard, and I answer it in the fx session, not as a comment on the issue. `update_issue_status` goes back to `working`, or to `blocked` with the numbers it is waiting on. `get_messages` is the inbox, so a red build, a conflict, a review, or the blockers being done all come back through that one call. The worker calls it after the PR is open, and it keeps calling it every few minutes until the PR is merged or closed.

## fx gives up after 30 seconds

The first version saved the local session in the same config document the pass saves. A pass holds that lock for about a minute, and fx gives up on a tool call after 30 seconds, so a claim that landed while a pass was writing got cancelled, and the worker just sat there. You can do that math without a spreadsheet.

Local sessions now live in their own document, id `local`, one entry per `owner/name#issue`. The tools read and save only that document, so they never wait for a pass. A pass still needs to see them, so it attaches the sessions in memory, and when it has to end one, or leave a message, it does a short save of that document and lets go.

The poll had a second sharp edge. The worker calls `get_messages` until the PR is merged, and the pass that sees the merge ends the session first, so the next poll threw and the agent log filled up with a stack trace for a thing that had already finished. Now that call answers in a normal sentence. The session is gone, which happens when the PR is merged or closed, the issue is closed, or I park it. Check that, stop calling, and if the PR is merged or closed, remove the worktree. No exception.

In dry run the tools still change nothing, and they say so and refuse.

The three commits are [the MCP server](https://github.com/hardkoded/oss-orchestrator/commit/5f6c4848a5bb4d129e4d137fd029ef16d589aaef), [a normal answer when the session has already ended](https://github.com/hardkoded/oss-orchestrator/commit/8331aff60b0f6244977a3f91b5cb944296566d34), and [the separate document, so fx is not waiting on a pass](https://github.com/hardkoded/oss-orchestrator/commit/88ff94b83dc67f3ade1503ad33e20e6ad86d0f6d).

## Final words

The paid session can run out. A local fx session, on a free model like flint-v1.1, can claim the next issue, and the console app still decides what is claimed, what is blocked, and what the worker is told about its PR. Same rule as [Part 1](/blog/yet-another-software-factory-post). The model writes the code. The orchestrator stays boring.

Don't stop coding!
