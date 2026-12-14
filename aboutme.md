---
layout: page
title: About me
permalink: /aboutme/
redirect_from:
  - /about/
---

If you got to this page, and you are not a bot, thank you for taking the time to read about me!

And if you **are** a bot: hi. I probably built one of your cousins.

My name is Darío Kondratiuk, and I'm a software developer from [Buenos Aires, Argentina](https://www.google.com/maps/place/Buenos+Aires/@-34.6158037,-58.5033386,12z/data=!3m1!4b1!4m5!3m4!1s0x95bcca3b4ef90cbd:0xa0b3812e88e88e87!8m2!3d-34.6036844!4d-58.3815591). I've spent 25 years teaching computers how to use the software we write. It took me most of those years to notice that's what I was doing.

**Early days**

I may not be able to say that I hacked my Commodore 64 in the 80s, but I can say that I wrote my first lines of C# code back in 2001, when the .NET Framework 1.0 Beta 2 was released.

I worked on enterprise projects for 10+ years. Those were fun days. I started playing with ORMs back in 2004 (Entity Framework wasn't even in alpha). I started using OJB.NET, then turned into [DomainObjects.NET](https://sourceforge.net/projects/domainobjects/), which was a port of [OJB](https://db.apache.org/ojb/). After a few months using it on many projects, I ended up becoming part of the maintainers team. My most important contributions were implementing the Oracle provider and the composite primary key support. I was also an early adopter of [Telerik](https://www.telerik.com/) products. It was super fun playing with Ajax panels a few years before ASP.NET AJAX came to light.

**The public web**

Joining MultiTracks.com in 2015 was a life changer. I started working as a remote developer, which is no small change. MultiTracks.com helped me to get into what I call the real public web. I had to learn how to deal with massive concurrency, hackers, caching, time zones, etc. Internationalization, multi-currency, multi-payment support. Things break in very different ways when the whole world is your user.

**The porting habit**

Somewhere along the way I picked up a habit: something great shows up in JavaScript, and I can't sleep until .NET has it too.

That's how [Puppeteer-Sharp](https://github.com/hardkoded/puppeteer-sharp) was born, a C# port of Google's [Puppeteer](https://github.com/puppeteer/puppeteer). I started it as a side project to see if it was even possible.

* 36M+ downloads on NuGet
* 3.9k+ GitHub stars
* Still shipping, 8 years later

Then 2020 arrived with new challenges: [it's Playwright time!](https://www.hardkoded.com/blog/its-playwright-time) So I did it again with Playwright-Sharp. That one got a better ending than I expected — it went to Microsoft and became the official [.NET version of Playwright](https://github.com/microsoft/playwright-dotnet).

I know what you might be thinking: did I give the project away?

> I didn't give the project away. I gave it a better home.

Somewhere in the middle of all that I wrote a book, [UI Testing with Puppeteer](https://www.amazon.com/Testing-Puppeteer-end-end-automation/dp/180020678X), and Microsoft made me an MVP seven years in a row. I still don't fully believe that second part.

None of this was a solo trip. Puppeteer-Sharp has hundreds of contributors, and plenty of them taught me things about my own project. It's not my project. It's ours.

**Teaching computers to test**

These days I build AI agents that test software at [mabl](https://www.mabl.com). Agents that open a real browser, explore an app the way a person would, write the test, run it, and fix it when it breaks. I also built mabl's MCP integration, so agents like Claude can create, run and debug tests on the platform without a human in the middle.

I also build small tools that make working with coding agents less painful, like [cronito](https://github.com/hardkoded/cronito), and I write about all of it here.

And here's the thing I only noticed recently. In 2004 I wrote code so developers wouldn't have to write SQL by hand. In 2017 I wrote code so .NET developers wouldn't have to write JavaScript to drive a browser. Today I build agents so nobody has to write the same login test for the 40th time.

**It turns out my whole career has been the same job: removing the boring part between what you mean and what the machine does.** Agents are just the next boring part to remove.

**Open-source in the AI era**

I still build open source for the same two reasons, helping the community and learning some technology, but these days there is a third one sitting next to them: learning how to work with agents without losing contact with the code. So I built a small factory. An agent claims the issue and opens the pull request, and the thing that starts the worker, and the thing that watches that pull request, stay boring code. That boring code is a .NET console app, [oss-orchestrator](https://github.com/hardkoded/oss-orchestrator), with a dashboard so I can actually see what is running. I tried skipping all of that and telling a Claude session "you are now an orchestrator". The session forgot. I wrote the story in [yet another "I build a software factory" post](https://www.hardkoded.com/blog/yet-another-software-factory-post), and then it kept going in [part 2](https://www.hardkoded.com/blog/yet-another-software-factory-post-part-2), [part 3](https://www.hardkoded.com/blog/yet-another-software-factory-post-part-3), and [part 4](https://www.hardkoded.com/blog/yet-another-software-factory-post-part-4).

In that series the factory runs on four repos. [Puppeteer-Sharp](https://www.puppeteersharp.com) is still the C# port of Puppeteer. [E2E .NET](https://www.hardkoded.com/e2e-dotnet/) is my port of e2e: you describe a goal, an agent drives the app, and then you check the result with locators. [Vercel AI SDK for .NET](https://www.hardkoded.com/vercel-ai-sdk-dotnet/) is my C# port of Vercel's AI SDK, a toolkit for AI apps and agents. [TypeSafe SDK for .NET](https://www.hardkoded.com/typesafe-sdk-dotnet/) is my .NET client for TypeSafe AI, typed questions and typed answers. E2E, the Vercel SDK, and TypeSafe are community ports, not the official libraries. [Defuddle .NET](https://www.hardkoded.com/defuddle-dotnet/) is another port in that same habit, and the factory posts don't cover it: it pulls the main content out of a page as clean HTML or Markdown.

The agents can take the issues, but I still want to read the code. That's the part I don't want to hand over.

**Final words**

I love the open source community. I love not only contributing to open source projects but also helping developers be part of this great community.

And wrapping up, if we meet in the future, the only thing you'll need to know about me is that I like [IPAs](https://en.wikipedia.org/wiki/India_pale_ale).

Don't stop coding!
