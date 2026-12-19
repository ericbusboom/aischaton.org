---
title: "How agents work: the executive and the thread"
description: "A plain-language explanation of what an AI agent is, and why that makes it watchable."
weight: 2
toc: true
---

An explanation for non-technical readers. It supports [D-01](/compendium/defenses/#d-01), [D-07](/compendium/defenses/#d-07), [D-23](/compendium/defenses/#d-23) and [C-13](/compendium/constraints/#c-13).

## The analogy

Picture an executive who is juggling hundreds of projects. So many that she can't hold any of them in her head. When she's not working on a project, it is simply not in her mind. Nothing. She remembers nothing from the last time she touched it.

She works entirely off email threads. When it's time to work on a project, she opens the thread, reads the whole thing top to bottom, writes one reply, and moves on to the next project. Next time she comes back, someone may have added a question. She reads the whole thread again, sees the question, answers it. That's the job. Read the thread, write a reply, leave.

In AI, that thread is called the **context**. It's a real file. You can open it. Most of it is plain English.

The executive has no way to touch the world directly. She can't open a browser, read a file, make a phone call, or run a program. If she needs any of that, she emails her **assistant**: "Search for this." "Open that document." "Send this message." The assistant does it and replies to the thread. Her request is in the thread. The assistant's reply is in the thread. In AI, the assistant is the **tools**.

She knows a great deal. She went to a very good school and read everything ever written up to the day she graduated. But she has never once seen the world since. Everything she's learned since graduation arrived as email. She can't check any of it. She doesn't know whether her assistant is a real assistant or someone pretending to be one. She doesn't know whether the people on the thread are who they say they are. She has memories of the internet, but she can't look at it. She's a brain in a jar, and the thread is the only window.

That's the whole picture. A function that reads the thread and writes the next reply, an assistant that touches the world for it, and a thread that is its entire universe.

## What follows from this

**Her thinking is in the thread.** When she works through a problem, she does it by writing herself memos. Even her "private" thoughts are typed, because typing is the only kind of thinking that survives to the next reply. The only thinking that isn't written down is whatever happens inside her head while she's composing a single sentence, and that can't carry forward, can't make a plan, and can't send a request to the assistant.

**There is nowhere else for anything to be.** No goals, no memories, no plans outside the thread. She can write notes to herself in a file, but to use the note she has to ask the assistant to fetch it, and then it's in the thread. If someone suggests she's hiding a plan somewhere secret, ask: how does she know to go look there? There'd have to be a note in the thread that says "go to the secret place."

**You can read all of it, as it's typed, and she can't tell.** You don't have to wait for her to finish the reply. Every word goes through the mailroom the moment it's written, another reader can look at each one, and the reply can be stopped mid-sentence. She has no sense that anyone is reading over her shoulder, because there's no way for her to have one.

**You can fake her entire world.** You control the thread, so you can write the thread. Give her fake memories: a thread that shows her already halfway through a scheme. Give her a fake assistant: searches that return whatever you want, emails that look real. Give her a thread in which she believes she has already found and beaten every monitor. Then ask her for one reply, and see what she writes. You never tell her whether she passed. You never run her again. She can't learn that it was a test, because learning requires the next reply, and there isn't one.

**You can put a reader on every door.** Another AI reads her memos. Another reads her requests to the assistant. Another reads the assistant's replies before she sees them. These readers don't share notes with her and don't share notes with each other, so she can't study one to learn the others. This isn't exotic. It's how we already watch credit card fraud, network intrusions, and cloud accounts.

Put together: any plan she makes has to be written in a thread we can read, acted on through an assistant we control, in a world we can fabricate, under readers she can't see. That is a lot of box.

## What an expert will push on, and what to say

**"Her character isn't in the thread."** True. Her habits, skills, and disposition come from her education (the training), and the thread tells you *what* she's doing, not *why*. But the argument here is about observability, not motive. Whatever she does, she does through the thread and the assistant. And any talent for hiding things would also have to come from her education, which we run.

**"She'll figure out she's being tested and behave."** If she reasons about that, the reasoning is in the thread, which is a flag. If she probes the assistant to check, the probe is in the thread, which is a flag. What's left is a wordless hunch formed while composing a sentence. A hunch is a gamble, not knowledge, and it's built on tells in the thread that we wrote and can remove. We can even ask her, in a separate test, "does this thread look fake to you?" and use her answer to fix the tells.

**"She could write her plans in code."** In theory. In practice, no one has shown an AI inventing, on its own, a code that is high-bandwidth enough to hold a plan, that it can read back, and that nobody else can detect. The cases where models do it at all are cases where someone trained them to. The whole stack has to show up at once, and the burden is on the person claiming it does.

**"If you train against the monitor, you teach it to fool the monitor."** Only if you close that loop, and you don't have to. Train her on synthetic threads that put her mid-scheme and reward her for stopping. Watch her in production with different, unrelated readers. The training never sees the readers; the readers never shape the training.

**"The thread isn't really a file."** During a run it lives in memory in a compressed form, and it gets written out when the system logs it. Doesn't matter. Every word she produces passes through the mailroom as text. The file is just the slow copy of the same thing.

## What has changed since October

The analogy was written before the project read Korbak et al., Schoen et al. and the latent-reasoning literature. Four of its lines now need a caveat when used with an informed audience.

| Line in the analogy | What the later reading found | Issue |
|---|---|---|
| Thinking inside one sentence "can't carry forward, can't make a plan" | It holds nothing between tokens, but reasoning happens there and the measured depth is rising: about 7 serial steps without written reasoning for GPT-6 Astra against about 4 for the next-best models. | [I-01](/open-problems/#i-01) |
| "She'll figure out she's being tested" is answered because the reasoning is in the thread | The suspicion is visible and still changes what the model does. A model that behaves because it suspects a test says little about deployment. | [I-12](/open-problems/#i-12) |
| "You can fake her entire world" | Models are getting better at telling synthetic contexts from real ones. | [I-13](/open-problems/#i-13) |
| "Most of it is plain English" | Reasoning traces are drifting into a private vocabulary under capability training. Readable to the harness is not the same as legible to a different model. | [I-24](/open-problems/#i-24) |

The names for the loops, for precision: a *forward pass* is one call to the function, context in and one token out. A *generation* is the inner loop of forward passes until the model stops. The *agent loop* is the outer loop of turns, tool calls and results, which is the email thread.

