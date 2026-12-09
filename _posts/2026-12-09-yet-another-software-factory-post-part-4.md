---
title: 'Yet another "I build a software factory" post. Part 4'
tags: ai dotnet vercel
permalink: /blog/yet-another-software-factory-post-part-4
hero: /img/yet-another-software-factory-post-part-4/hero.png
hero_dark: /img/yet-another-software-factory-post-part-4/hero-dark.png
image: /img/yet-another-software-factory-post-part-4/hero.png
---

I restarted the orchestrator in the middle of a local session, and the worker just sat there at 0% CPU, waiting for me to type "continue". Let me tell you how the factory now starts that session itself, and how it notices when a turn never comes back.

In [Part 3](/blog/yet-another-software-factory-post-part-3) I start [fx](https://fx.sh) by hand. It claims an issue on the loopback MCP server, and then it has to call `get_messages`, because the orchestrator cannot push into a terminal I opened the way it can message a cloud session. [ACP](https://fx.sh/docs/using-fx/acp) is how the orchestrator got a handle on the local one, so it can start it, send to it, and read what it does.

The repo is still [hardkoded/oss-orchestrator](https://github.com/hardkoded/oss-orchestrator).

## The orchestrator runs fx

`fx acp` runs fx as a server, and the .NET agent talks to it over stdin and stdout. A profile on the Agents tab is the setup I used to type into a terminal: the repo, the folder, the model, the provider, the effort, and the permission mode. One enabled profile runs one live session. On a pass the agent claims the next free issue, the same claim the MCP tool uses, creates a worktree on `fix/<issue>`, starts fx there, and sends the worker prompt. The worker is told the worktree already exists, and that the orchestrator removes it when the issue is finished. A failed launch rolls the claim back, so the issue stays free.

I can type a message on that session. While fx is up it goes over ACP, and a turn that is already running takes it as steering and finishes with it. If the process is down, the message waits in the Part 3 queue. The same box also reaches a cloud session, through `claude -p --cloud`.

The model, the provider, the effort, and the permission mode can change on that live session between turns ([f667570](https://github.com/hardkoded/oss-orchestrator/commit/f667570777c32c35e101db13525bd4dd55740858)). The default mode is `full-access`, so the worker runs commands on my machine without asking, which is what I want from something I leave running, and it is a real grant. A profile set to `ask` would not stop either, because the client answers a permission request with the first allow option.

The launch path is [c29cc4e](https://github.com/hardkoded/oss-orchestrator/commit/c29cc4ed8b5d6b3e6ff63bb9d6868ceeb1d42558). I looked at Claude as the other agent, and on this machine `claude acp` is parsed as a prompt, so for now the orchestrator speaks fx.

## The turn that never came back

The first one was [e2e-dotnet#3092](https://github.com/hardkoded/e2e-dotnet/issues/3092). I restarted the agent mid-turn, the fx log ended `turn_interrupted`, and `session/resume` brought the session back. Then it sat there, with a clean worktree, no pull request, and 0% CPU, and I was the one who noticed, so I typed "continue".

Resume reconnects to the saved session, and the turn that was cut off stays cut off until a new prompt arrives. After a resume the orchestrator sends one, from [7424cdc](https://github.com/hardkoded/oss-orchestrator/commit/7424cdc34bc31666bcb2aaee024b7b8bb95f1af2):

> The orchestrator restarted and your previous turn was interrupted. Continue working on this issue. If you were waiting for my reply to a question, do not proceed without it: restate the question if needed and wait.

That second sentence is the one I care about. If the worker was waiting on my answer, a restart is not permission to guess.

A restart is not the only way a turn dies, so there is a watchdog too, in [e1146b9](https://github.com/hardkoded/oss-orchestrator/commit/e1146b908a03d358bd0dfdca1c1189cce81606da). A live session that is not mid-turn, has no question pending, and has been quiet for 5 minutes gets a nudge, three times at most, and any activity resets the count. The nudge tells it to restate the question if it is waiting on me, and to keep polling `get_messages` if it is waiting on other issues or on a PR. A session that is quietly polling should not invent work because I went to make coffee.

## A transcript I can read

The first version on the dashboard showed "Running", or a call id like `call_01a25b…`, and I was correlating ids in the fx log again. The update already has the kind, the name, and the command, so the line is the command, from [1bf89a2](https://github.com/hardkoded/oss-orchestrator/commit/1bf89a259c933cf26adffa46dbde62a1160193bd):

```
· execute - shell: gh issue view 3092 --repo hardkoded/e2e-dotnet --comments
```

The completion update only carries the call id, so the runner remembers the label and appends `(completed)` or `(failed)`. Those updates were already streaming for the turn, so the page spends no extra model tokens on them.

## What the fake server was too polite about

The first real `session/new` came back `-32602`, "Each HTTP MCP server requires headers". fx wants that field even when the list is empty. On that error the client retries the launch with no MCP servers, which would have given me a worker that could not claim, report, or read messages, looking like it was thinking, so it now sends `"headers": []`. Smoke the server you will actually run.

The other one had been sitting in the database since the config was seeded on Windows, as `C:\Source\hardkoded\e2e-dotnet`, and a Mac worker still received that path. The fx log shows it mapping the folder itself. On load, a `<drive>:\Source\…` path is rewritten to `~/Code/…` when that directory exists, and the healed path is saved back, in [e1c9139](https://github.com/hardkoded/oss-orchestrator/commit/e1c9139fae958cc8643ef2ed87c2afefacf3e135). The database was remembering a machine I was not sitting at.

## Final words

Part 3 was a session I start, and a queue it has to poll. Part 4 is the orchestrator starting fx, sending the next prompt, and poking a session that went quiet. The model still writes the code. The console app still decides what is claimed, what the worker is told, and when quiet means stuck. Same rule as [Part 1](/blog/yet-another-software-factory-post).

Don't stop coding!
