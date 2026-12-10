---
title: 'Yet another "I build a software factory" post. Part 4'
tags: ai dotnet vercel
permalink: /blog/yet-another-software-factory-post-part-4
hero: /img/yet-another-software-factory-post-part-4/hero.png
hero_dark: /img/yet-another-software-factory-post-part-4/hero-dark.png
image: /img/yet-another-software-factory-post-part-4/hero.png
---

In [Part 3](/blog/yet-another-software-factory-post-part-3) I ran out of tokens, the cloud workers stopped, and I started [fx](https://fx.sh) by hand on a free model so the factory wouldn't just sit there for the afternoon. That got issues moving, but I was still the one opening the terminal, and the one who had to notice when a session was doing nothing. Let me tell you how the orchestrator learned to run fx itself, on this PC and on the other machines I have on my network.

## I got tired of opening the terminal

When the paid side is empty I open fx, Vercel's local agent, and I use [`recursive/flint-v1.1`](https://vercel.com/changelog/flint-v1-1-now-available-on-ai-gateway-for-free), the free model they put on the AI Gateway. In Part 3 I picked it inside the session with `/model`. It works, and it also means I built an orchestrator and then stood there starting the worker myself. Pretty lame, right?

A cloud session I can message, but a local fx I start myself only hears the orchestrator if it remembers to call `get_messages`, so the dashboard knew the build was red and the terminal found out when I went and told it. [ACP](https://fx.sh/docs/using-fx/acp), the Agent Client Protocol, is how that stopped being my job. The .NET agent in [oss-orchestrator](https://github.com/hardkoded/oss-orchestrator) runs `fx acp`, which is just fx where the orchestrator can start it, send the next prompt, and read what it's doing. A profile on the Agents tab holds what I used to type, the repo, the folder, and the model, so when the tokens are gone I can point that profile at flint instead of opening a terminal and remembering `/model`. Each profile I leave on runs one session: it claims the next free issue, makes a worktree, and starts fx there with the prompt. If that launch fails, the claim comes off, because I already had two workers almost share an issue in [Part 1](/blog/yet-another-software-factory-post), and once was enough.

I can still send a message from the dashboard, and if fx is down it waits in the Part 3 inbox, so starting one by hand didn't go away. Claude has no ACP mode on this machine, `claude acp` is just another prompt, so it's fx. Don't judge me, the free model was the reason I opened this door.

## The one that sat at 0% CPU

The first session I trusted with this was [e2e-dotnet#3092](https://github.com/hardkoded/e2e-dotnet/issues/3092). I restarted the orchestrator in the middle of the turn, the session came back, and then it sat there with a clean worktree, no pull request, and the process at 0% CPU.

I thought the bot was working. It was waiting for me to type "continue".

The session comes back, and the turn that got cut does not, not until a new prompt shows up. Nothing in the system noticed except me. So after a restart the orchestrator sends the line I had to type: keep going on this issue, and if you were waiting for my answer, ask again and wait. **A restart is not permission to guess what I would have said.**

I also leave to make coffee, so if a session has been quiet for five minutes, and it isn't waiting on a question from me, it gets a nudge, three times, and then I leave it alone. That nudge tells it to keep polling if it's waiting on a PR, not to invent work because I walked to the kitchen.

## A machine that isn't this one

Then I wanted a worker on another machine in the network, and a second copy of the orchestrator was a bad idea, because nothing elects a leader and the two of them would race for the same issues. There is still one orchestrator, and the profile says which machine the session runs on.

That machine is a Windows box on the LAN. fx doesn't run on Windows, it runs on macOS and Linux, so over there it lives in WSL, in Ubuntu. The orchestrator opens SSH, creates the worktree on that side, starts fx on that side, and forwards the loopback tools back, so the worker still claims an issue and still reads its messages. You put the host on the profile, and on the dashboard it looks like any other one.

The first path I tried went through Windows and then into WSL, and the quoting died on the way, pipes and paths with spaces, before Ubuntu ever saw the command. When a tunnel did come up, it landed on the Windows loopback. I called it from Windows and got an answer. I called it from Ubuntu and got nothing, because those are not the same localhost, and fx was sitting on the one that couldn't see the tools. So I put SSH inside the distro and jumped straight to that. The forward lands next to fx, and the C# doesn't have to know the box is Windows.

The first real session claimed [e2e-dotnet#3166](https://github.com/hardkoded/e2e-dotnet/issues/3166). The worktree was in Ubuntu, fx was running in it, and I was on the other machine looking at the dashboard. When the PR is finished, the orchestrator removes that worktree over there too. If WSL has gone to sleep, which it likes to do when you stop poking it, the session stays and the next pass tries again. I'd rather see a retry in the log than lose an issue because a distro took a nap.

These workers run commands on that machine without asking me each time. I want that if I'm going to leave them on, and it's a real grant, so the choice sits on the profile.

## Final words

Part 3 was me, a terminal, and flint, because I had run out of tokens. Part 4 is the orchestrator running fx over ACP, on this PC and on the other local machines in my network, and noticing when a turn never comes back instead of waiting for me to type "continue". The model still writes the code. The console app still decides what is claimed and what the worker is told. Same rule as [Part 1](/blog/yet-another-software-factory-post).

Don't stop coding!

## The series

| Part | Post | What it's about |
| --- | --- | --- |
| 1 | [Part 1](/blog/yet-another-software-factory-post) | A console app and a dashboard, so launching a worker stays boring code. |
| 2 | [Part 2](/blog/yet-another-software-factory-post-part-2) | Cloud sessions that waited for a repo, and the orchestrator watching the PR. |
| 3 | [Part 3](/blog/yet-another-software-factory-post-part-3) | I ran out of tokens and started fx by hand on a free model. |
| 4 (you are here) | [Part 4](/blog/yet-another-software-factory-post-part-4) | The orchestrator runs fx over ACP, on this PC and on other machines in my network. |
