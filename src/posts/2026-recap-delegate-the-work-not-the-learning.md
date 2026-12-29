---
title: '2026 recap: I delegate the work, not the learning'
created: 12/29/2026
description: 'In 2026 agents started writing most of my code. To avoid delegating my thinking too, I turned Anki into a shared wiki between my brain and my agents: they build, I validate, and then they teach me how they did it.'
tags: ai, agents, learning, anki, productivity
cover_image: /images/cover-images/41_cover_image.webp
cover_image_mobile: /images/cover-images/41_cover_image_mobile.webp
cover_color: '#868686'
---

I've been in software development for more than ten years, and what I like about it has always been the same: solving problems and learning. For most of my career I couldn't separate these two things. Learning about a problem was always part of solving it.

In 2026 that changed. I can describe an idea to Claude and go do something else in the meantime. When I come back I have a working solution, and I haven't learned anything.

I don't want to go back. I can solve way more problems than I used to and I really enjoy it. But I also didn't want to lose the learning part, so this year I had to go look for it. This post is a recap of 2026 and, mostly, of how I did that.

This is what I'll talk about:

- [The year everything got faster](#the-year-everything-got-faster)
- [The trap](#the-trap)
- [How I used to work](#how-i-used-to-work)
- [How I work now](#how-i-work-now)
- [Anki as a shared wiki of my brain](#anki-as-a-shared-wiki-of-my-brain)
- [Reinforcing what I find hardest](#reinforcing-what-i-find-hardest)
- [What I did wrong at first](#what-i-did-wrong-at-first)
- [Studying while the agents work](#studying-while-the-agents-work)
- [Harness engineer and Didit Copilot](#harness-engineer-and-didit-copilot)
- [AI Factory: something is coming](#ai-factory-something-is-coming)
- [What I take into 2027](#what-i-take-into-2027)

## The year everything got faster

The year started with [Kitmul](https://kitmul.com/en), which went from a testing ground for my libraries to 300+ browser tools in three weeks. I wrote about it [here](/blog/ai-agents-should-be-the-app), but in short: when an idea takes minutes instead of hours, you stop choosing between ideas and you build them all.

Then came [gui-agent](https://github.com/aralroca/gui-agent), to let an agent operate a web app through the tools the app itself exposes. And [Janux](https://janux.build), a fullstack framework where the same component is UI for humans and tools for agents. This blog runs on it now.

And since July I work as a harness engineer at [Didit](https://didit.me), a job title I wouldn't have understood a year ago. More on that below.

## The trap

When an agent does the work you skip the path, and I learned almost everything I know on the path.

And you don't realize it. You read the diff, it all makes sense, and you merge it. Weeks later someone asks you how something works and you have no idea.

<figure align="center">
  <img class="center" src="/images/blog-images/recap-2026-trapped.webp" alt="Silhouette of a person trapped behind a plastic sheet, reaching up against a window in a dark room" />
  <figcaption><small>Photo by Jan Canty on Unsplash</small></figcaption>
</figure>

There is also a more practical problem: agents do what you ask them. If I stop learning, I'll keep asking for the same things I already knew how to ask for last year, while the models get better every month.

## How I used to work

Before the agents, my loop was more or less this one:

1. **Idea.** Something I wanted to build, or a problem that was bothering me.
2. **Research it very well.** Docs, specs, other people's code, issues from 2016 with the only useful comment at the end.
3. **Learn by trial and error.** Try it, break it, find out why, and try again. Most of the time went here.
4. **Build it.** Now for real, because at this point I knew what I was doing.
5. **Validate it.** Check that it really solves the problem.

This blog is full of posts that came out of steps 2 and 3. I wrote about [WebGL](/blog/first-steps-in-webgl), [WebAssembly](/blog/first-steps-webassembly-rust) or [HTML streaming](/blog/html-node-streaming) because I had to fight with them first.

It was slow, and many ideas died before getting to the end. But once I finished something I knew how it worked, and nobody had to explain it to me.

## How I work now

Agents do steps 2, 3 and 4. They read the docs, they try something, they break things and then they fix them. Much faster than me. The problem is that now they are the ones who do the trial and error, so the learning stays in a session that I'm going to close.

That's why my loop has a new step at the end:

<figure align="center">
  <img class="center" src="/images/blog-images/recap-2026-loop.webp" alt="Before: idea, research, trial and error, build and validate, all done by me. Now: I have the idea, Claude researches, tries and builds, I validate, and Claude teaches me with Anki." />
  <figcaption><small>In the old loop I learned in steps 2 and 3. In the new one I have to ask for it.</small></figcaption>
</figure>

1. **Idea.** Still mine: what to build, why, and what I won't accept.
2. **Claude does it.** It researches, tries, writes the code and tests it.
3. **I validate it.** I use it myself. Green tests are not enough for me.
4. **Claude teaches me how it did it.** I ask until I understand it, and the important parts go to Anki.

So I used to learn before building and now I learn after. It's a bit of an adjustment, but the good news is that the example is my own code and it already works.

The last step can be very simple. This is a real prompt of mine from July, translated from Spanish:

> I don't understand this thing about migrating the schema (I come from the frontend). Add some cards to Anki as part of my onboarding so I learn it, 5-10 cards.

I've done the same with rate limits, row-level security in Postgres, RAG, evals, TLS certificates, Python's GIL... With an agent, you can merge a PR that uses any of these and never find out what they are.

## Anki as a shared wiki of my brain

[Anki](https://apps.ankiweb.net) is a flashcard app with spaced repetition. It shows you a question, you try to remember the answer, and you say how hard it was. If it was easy you'll see it again in some weeks or months, and if you failed you'll see it very soon. It's quite ugly, and I open it every day.

<figure align="center">
  <img class="center" src="/images/blog-images/recap-2026-cards.webp" alt="Desk with handwritten notes, a highlighter and a yellow sticky note" />
  <figcaption><small>Photo by Yen Vu on Unsplash</small></figcaption>
</figure>

What made the difference for me is [AnkiConnect](https://ankiweb.net/shared/info/2055492159), an add-on that exposes Anki as a local HTTP API. With it, any agent can read and write my cards:

```ts
async function anki(action: string, params = {}) {
  const res = await fetch("http://127.0.0.1:8765", {
    method: "POST",
    body: JSON.stringify({ action, version: 6, params }),
  });
  const { result, error } = await res.json();
  if (error) throw new Error(error);
  return result;
}

// What do I keep forgetting?
const ids = await anki("findCards", { query: "prop:lapses>=3" });
const cards = await anki("cardsInfo", { cards: ids });

// Teach me something new
await anki("addNotes", {
  notes: [
    {
      deckName: "Agents",
      modelName: "Basic",
      fields: {
        Front: "Model or harness: who decides which tool to call?",
        Back: "The model. The harness executes it.",
      },
    },
  ],
});
```

That's all the integration there is.

I think of it as a wiki that I share with my agents. A normal wiki has what somebody wrote down. This one also has what I remember: Anki saves how many times I've seen each card, how many times I failed it and when I have to see it again. Any agent can read that and know what I already know, what I'm forgetting and what I've never seen.

So when Claude teaches me something, it looks at my cards first and only adds what's missing. It doesn't matter if it's a new session or a different model, because the memory is in Anki and not in the chat.

I don't use it only for code. I have decks about identity verification and regulations, about how to build a company, and about English. After each English class I give the notes to Claude, and it makes cards from the mistakes I made.

## Reinforcing what I find hardest

If a card is hard for you, Anki shows you the same card again, with the same question and the same words. Sometimes that's not enough, and I fail it again.

Here an LLM helps a lot. It can look at all the cards with their states, see which ones I keep failing, guess why, and write new ones that ask for the same thing in another way:

- **Splitting it.** An answer with three ideas becomes three cards.
- **Inverting it.** If I see the name and forget the definition, it asks me for the name.
- **Relating it.** If I mix up two concepts, it asks me what they have in common or how they differ.

The hard card is still there with all its history, and the new ones help me get to it. I currently have about 90 of these reinforcement cards.

## What I did wrong at first

Agents love writing, and my first cards had answers of several paragraphs. I couldn't remember any of them. These days I repeat the same rules in almost every prompt:

1. **One concept per card.** If the answer has an "and", it's probably two cards.
2. **Very short answers.** A few words if possible.
3. **Read all my cards before adding new ones.** If not, you get duplicates.
4. **A few at a time.** I prefer five cards that I really need to know than fifty.
5. **Update the old ones without resetting them.** The agent changes the text and Anki keeps the schedule.

The last one took me a while to realize. The code changes but the cards don't, so sometimes you end up memorizing something that's not true anymore. Occasionally I have an agent compare my cards with the current code and tell me which ones are outdated.

## Studying while the agents work

When you work with several agents in parallel you get a lot of small gaps, five minutes here and ten minutes there. It's easy to spend them on the phone. I open Anki, and that's how I study every day without reserving time for it in the calendar.

It also gives me ideas. Many of the things I ask my agents to do started with a card. I answer it and I think "wait, why is it like this?". One day a card said that KYC was a category of transaction, and I didn't understand why, so I stopped and asked. Other times I read an answer and I suspect that it's outdated, and I end up looking at how that part works today.

With more context I can ask better questions, and some of these questions become new ideas. Without this process I wouldn't know what to ask for.

## Harness engineer and Didit Copilot

So, what does a harness engineer do?

An LLM alone only produces text. The **harness** is the code around it that turns it into an agent: the loop, the tools it can call, the context it sees, the memory, the permissions, when it has to stop and ask a human, and how you measure if it's doing it well.

My main project has been **Didit Copilot**, the agent that lives inside the Didit console, where companies manage their identity verification. You ask for something in natural language and it does it in front of you: it queries your data, opens pages, applies filters, builds verification workflows on the canvas. It doesn't take screenshots or move your mouse, because the app exposes its own actions to the agent. I explained the architecture in [this post](/blog/didit-copilot-agent-inside-the-app), so I won't repeat it here.

After a few months, I can say that the demo was the easy part. Most of my time now goes to finding out where the agent fails and why. Sometimes it's the model, but it can also be a tool, missing context or an ambiguous instruction. Then you have to fix it for all the cases, not just the one you saw, and check that you didn't break something else in the process.

I'm a frontend person, and in the last few months I've had to learn about evals, databases, infrastructure and even some compliance. I don't think I could have done it this fast without Anki.

It's also a bit funny, because at work I build the thing that gives a model the right context at the right moment, and with Anki my agents do that for me.

## AI Factory: something is coming

There's another thing we're working on, and I can't tell you much yet. Not even the name.

For now let's call it the AI Factory. People and agents work there as one team, from the idea until it's in production, and the important decisions are still yours. We've been using it to build itself for months.

<figure align="center">
  <img class="center" src="/images/blog-images/recap-2026-ai-factory.webp" alt="Five colorful characters with different shapes and eyes: a yellow bell, a blue flower, a pink cat, a green square and a purple hexagon" />
  <figcaption><small>Some of the agents that work with us</small></figcaption>
</figure>

And the part I like the most, after so many years doing open source: **we're planning to open-source it in the next few weeks.**

I'll write about it here when it's out.

## What I take into 2027

I often read that with AI we'll stop thinking. I can see how easy that would be. But the same tool that lets you skip the understanding can also explain anything to you, with your own code, as many times as you need.

If you want to try it, install Anki and AnkiConnect, and the next time an agent solves something that you don't fully understand, ask it this before closing the session:

> Explain to me how you did it. Then look at my Anki cards through AnkiConnect and add 3 new ones with what I should know and still don't. One concept per card, very short answers, no duplicates.

And review them tomorrow, while the next agent is working.

I'm still doing what I enjoyed doing ten years ago, solving problems and learning. The second one is just no longer free.

Happy new year!
