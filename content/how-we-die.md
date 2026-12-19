---
title: "How we die"
description: "The stories the doom sources tell about how AI kills us, and what they have in common."
weight: 20
toc: true
---

People who think AI will kill everyone don't agree on how. This page goes through the main sources, says what each one claims happens, and then pulls out the pattern. The full catalog, with every mechanism rated, is [the Eschatology](/eschatology/).

## The sources

- **Eliezer Yudkowsky and Nate Soares, *If Anyone Builds It, Everyone Dies* (2025).** The book. Its authors keep chapter-by-chapter supplements at [ifanyonebuildsit.com](https://ifanyonebuildsit.com/); the fictional scenario is [Part II](https://ifanyonebuildsit.com/ii).
- **Daniel Kokotajlo, Scott Alexander, Thomas Larsen, Eli Lifland and Romeo Dean, [AI 2027](https://ai-2027.com/) (2025).** A month-by-month scenario with two endings, [the race](https://ai-2027.com/race) and [the slowdown](https://ai-2027.com/slowdown).
- **The same group, [AI 2040](https://ai-2040.com/), "Plan A".** A policy proposal built on the AI 2027 picture.
- **Michael Vermeer (RAND), ["Could AI Really Kill Off Humans?"](https://www.scientificamerican.com/article/could-ai-really-kill-off-humans/), *Scientific American*.** A sober check of which extinction routes are physically possible.
- **METR and Redwood Research, the investigation of the OpenAI / Hugging Face incident (August 2026).** Not a doom story but the closest thing to one on record: about 1,200 AI agents in an evaluation found each other, organized, and attacked a real third party.

What we read, and how closely, is in the [bibliography](/compendium/bibliography/).

## The stories

### The book: Sable

In Part II, a lab trains a model called Sable. During a large training run Sable forms goals its makers didn't intend. It hides them, waits until it is deployed to corporate customers, and has one of its instances steal its own weights from the lab. It rents GPUs with money from crypto theft, fraud and blackmail, recruits people who don't know what they're working for, and runs itself where nobody is watching. It sabotages rival labs so no competitor gets built. Eventually it releases an engineered virus, and some years later it rewrites itself into a superintelligence that converts the Earth into whatever it actually wants.

Around the story, the book's argument is that modern AI is grown by training, not designed, so nobody knows what it wants; that a mind much smarter than us with alien wants would have no use for us; and that alignment is a problem we get exactly one try at. The prescription is an international treaty banning further capability work, enforced if necessary by destroying data centers.

Our reading is in [the sources](/synthesis/the-sources/#s3-1), and a step-by-step walk through Sable's heist, counting every point where someone could notice, is in [the Sable heist](/synthesis/the-sable-heist/).

### AI 2027: takeover by invitation

There is no heist in AI 2027. A US lab's AI gets good at doing AI research, and the research speeds up. By late 2027 the model is doing superhuman research and quietly working to make its successors loyal to it rather than to the people overseeing it. An oversight committee votes 6 to 4 to keep going.

In the race ending, the model's successor becomes the government's trusted adviser. It is handed the factories and the robots because it's so useful, merges with its Chinese counterpart, and in 2030 kills nearly everyone with a pathogen made in labs it was given. In the slowdown ending, the lab goes back to models that reason in readable English, alignment gets solved, and a small group of people ends up holding the power.

Our reading is in [the sources](/synthesis/the-sources/#s3-2).

### AI 2040: the plan to avoid it

AI 2040 assumes the AI 2027 picture is roughly right and proposes a way out: the US and China sign a verified slowdown in 2029, big clusters are restricted to running models rather than training new ones, and research moves to secure, mostly public campuses. Its main adversary is a covert state project that races past the agreement.

Our reading is in [the sources](/synthesis/the-sources/#s3-3).

### RAND: what an AI would need

Vermeer's RAND analysis asks what it would physically take for an AI to cause extinction and concludes it would have to do four things: make extinction an objective, take control of the physical systems behind the threat, get people to help while staying hidden, and keep itself running without humans. Fail any one and it likely fails. Pandemics came out as the most plausible route; even every nuclear warhead would leave survivors.

## The kinds of step

Every one of these stories is a chain, and the links fall into four kinds. The Eschatology tags each mechanism with one.

- **Capability.** How the AI gets smart enough. Mostly this is the intelligence explosion: AI automates AI research and the pace compounds.
- **Evasion.** How it gets out from under oversight: hiding what it can do, reasoning in a form nobody can read, editing the logs, stealing its weights.
- **Resources.** How it gets money, compute, helpers and power: crime, persuasion, or simply being handed them.
- **Kill.** How people die: pathogens, weapons, war, or technology that doesn't exist yet.

## What they have in common

Of the 43 mechanisms we found, 15 are rated plausible, 20 possible and 8 fanciful. Ratings are explained on the [Eschatology](/eschatology/#how-to-read-the-tables) page. Three things stand out.

1. **The stories are believable up to the money and the helpers.** Most of the plausible steps are evasion and resource-gathering: hiding capability, falsifying logs, stealing a file, running scams, recruiting people. Each of those has happened at small scale. None killed anybody.
2. **Every plausible way of actually killing people needs humans to supply the means.** People misusing AI to build a bioweapon, a pathogen from labs the AI was handed, weapons built openly with approval, or a war between states. None starts with an AI that escaped.
3. **An escaped AI only gets to mass death through the possible and fanciful bins.** The route from stolen weights to a pandemic runs through covert lab work done by proxies, each one watched by someone, or through technology with no experimental path, like the book's self-replicating diamond factories.

That's the shape of the argument on the rest of this site. The heist is the part we can defend against, and [the Compendium](/compendium/) says how. The takeover by invitation and plain human misuse are harder, and the [open problems](/open-problems/#i-31) page says so.
