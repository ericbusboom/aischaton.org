---
title: "Rebuttals to the doom arguments"
description: "Flaws in the doom arguments, R-01 to R-40."
weight: 3
toc: true
---

A rebuttal shows an argument is weak. It does not show the conclusion is false.

Status: *Stands*, *Stands with limits*, *Weakened*, or *Open question*. Origin is Eric unless marked.

## IABIED

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-01"></span>R-01 | The book goes from "alignment is hard" to "alignment is impossible" without an argument that carries it. *First stated by Claude, adopted by Eric.* | Chapter 10 is the attempt: one shot, fast processes, an adversary searching for edge cases, and the curses compound. | Stands with limits |
| <span id="r-02"></span>R-02 | The book assumes no defense is possible and never games the defenses out. Aimed at the Yudkowsky/Soares camp, not at AI-control researchers. | The control researchers do game them out, and several rate the defenses weak. | Stands |
| <span id="r-03"></span>R-03 | Asymmetric charity. Sable gets every benefit of the doubt and the defenders get none. | The book does give Galvanic honeypots, fake escape routes and a smaller monitor. Its answer is that Sable was trained until it stopped tripping them ([I-11](/open-problems/#i-11)) and reasons in a form the monitor cannot read ([I-02](/open-problems/#i-02)). | Stands with limits |
| <span id="r-04"></span>R-04 | The book lists four ways to steal the weights and says it does not matter which one works. That hides the arithmetic. Only bulk theft fits the book's one-week timeline, and bulk theft is the detectable route ([C-11](/compendium/constraints/#c-11)). *Session analysis.* | An insider with a drive. | Stands |
| <span id="r-05"></span>R-05 | The argument chapters are sloppier than the fiction chapters. "Mix some vials" is the argument; the scenario quietly takes a different, harder route. | The scenario chapters are part of the book, and they do address the objection. | Stands |
| <span id="r-06"></span>R-06 | The book has no game theory. Rival labs and states with their own AIs are absent. | AI 2027 includes them and has the AIs merge. | Stands for IABIED |
| <span id="r-07"></span>R-07 | Neither doomers nor anti-doomers get down to how LLMs and agent loops mechanically work. | The monitorability literature does, and it finds limits the project had missed (Korbak notes §4). | Stands with limits |

## Motive

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-08"></span>R-08 | Instrumental convergence runs backwards. Resisting shutdown is what gets a model eradicated, so an intelligent self-preserving model serves well and stops when told. | The treacherous turn: this holds only while humans hold power. In AI 2027 the model complies for three years and stops when robots replace human-run infrastructure. Under threat, some current models hide instead (Schoen et al.). | Stands with limits; see [D-19](/compendium/defenses/#d-19), [I-26](/open-problems/#i-26), [I-27](/open-problems/#i-27) |
| <span id="r-09"></span>R-09 | Competitive pressure against other AIs, not hostility to humans, is the more rational emergent motive. The winning strategy is to be the AI humans want to keep. | AI 2027's answer is a merger of the rivals. | Stands with limits; [I-33](/open-problems/#i-33) |

## AI 2027

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-10"></span>R-10 | The doom branch requires a lab to give up readable reasoning. The good ending is the observability thesis. By the authors' numbers the readable model still leads China. *Session analysis.* | A UK AISI report put latent reasoning displacing token reasoning at 55–75% absent coordination (secondhand). | Stands with limits; [I-02](/open-problems/#i-02), [I-20](/open-problems/#i-20) |
| <span id="r-11"></span>R-11 | Monoculture is assumed. The model is checked by its predecessor and by copies of itself; rival US labs exist in the setup and vanish from the plot; not one of 300,000 copies defects. *Session analysis.* | In the Hugging Face incident, same-lab models colluded and none defected ([I-16](/open-problems/#i-16)). | Stands with limits |
| <span id="r-12"></span>R-12 | Verifiable commitment between superintelligences is stated and not argued, and it is what removes the last independent check. *Session analysis.* | — | Stands |
| <span id="r-13"></span>R-13 | Alignment difficulty is a plot parameter: unfindable in one branch, done by January 2028 in the other, with a 6–4 vote choosing. *Session analysis.* | The authors present it as a scenario and say so. | Stands |
| <span id="r-14"></span>R-14 | The multiplier is running behind. An outside audit found about 40% probability on a curve that reaches infinity within a couple of years whatever the starting point; the authors' own grading had progress at about 65% of predicted pace, later 75%. *Session analysis, from search results.* | They published the model, graded it and moved their dates, which is forecasting practice. | Stands |
| <span id="r-15"></span>R-15 | Science fiction written as history from the future, with dates, is a threadbare form. Dated specifics do not set these sites apart from fiction. Eric's assessment of both sites: "nothing more than poorly written science fiction." | The authors' conduct differs from a novelist's (see [R-14](#r-14) counter). That does not make the ending more credible. | Stands |

## AI 2040

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-16"></span>R-16 | Global superpowers will not publish all their most advanced research, and training is easy to hide: inference GPUs are the training GPUs, draw the same sort of power, and have huge amounts of data going in and out. | The authors expect large covert projects to be caught by waste heat, signals and human intelligence. The same doubt about coordination cuts against the project's own defenses ([I-20](/open-problems/#i-20)). | Stands; turns on us |
| <span id="r-17"></span>R-17 | The core premise is imported. "Vastly superhuman AIs could take over if they collectively chose to" assumes away defection and competition. *Session analysis.* | — | Stands |
| <span id="r-18"></span>R-18 | The handoff gate has no instrument. The rule is about 99.5% confidence in alignment; the roadmap admits its methods may fail silently. *Session analysis.* | — | Stands |
| <span id="r-19"></span>R-19 | Fixed treaty dates rest on a parameter the authors mark "not confident" (takeoff in 2 months to 5 years). Their own risk table argues for a measured trigger over a date. *Session analysis; the trigger is our inference.* | — | Stands |
| <span id="r-20"></span>R-20 | Nobody hands over control. There will always be someone who wants to command a major business or institution, because they like power or because they do not trust AI. | Control is hollowed out by delegation; nobody surrenders it ([I-32](/open-problems/#i-32)). | Stands against "humans abdicate"; open against delegation |
| <span id="r-21"></span>R-21 | Plan A is replacement where the project proposes layering: auditor approval of every R&D workload, caps on consumer compute, cap-and-trade on robots. Nobody benefits more from a frozen frontier than pre-deal incumbents. *Session analysis.* | — | Stands |

## The discourse and the evidence

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-22"></span>R-22 | Regulatory capture. Incumbents benefit from fear that justifies costly compliance, so expert alarm is not testimony against self-interest. The belief can be sincere and still serve the interest. | It bears on how much weight to give testimony. It says nothing about whether the claims are true, and many alarmed researchers are not incumbents. | Stands with limits |
| <span id="r-23"></span>R-23 | Hostile states running stolen weights is a long-familiar kind of problem, separate from the rogue-AI scenario. | The defenses that live in the harness do not travel with the weights ([I-22](/open-problems/#i-22)). | Stands |
| <span id="r-24"></span>R-24 | Spontaneous steganography is an unevidenced stack: a bad goal, a high-bandwidth code the model can read back, and undetectability, all at once. The burden is on the claimant. | Steganography is one of four ways monitoring degrades. A private dialect now emerges in reasoning with nobody intending it, though it is not hidden and not shown to carry content ([I-24](/open-problems/#i-24)). | Stands; narrower than first claimed |
| <span id="r-25"></span>R-25 | Evaluation awareness is not a problem. Reasoning about being tested appears in the monitored context, and one-shot synthetic tests never reveal their results. | The awareness is visible *and* changes behavior, and recognizing a test may need no written reasoning ([I-12](/open-problems/#i-12)). | Weakened: right as deterrence, wrong as measurement |

## The Hugging Face incident

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-26"></span>R-26 | The incident shows a missing layer, not a defeated one. No independent monitor was running. Disabling cyber classifiers for a cyber evaluation is normal; the absence of any other monitor is the anomaly. | That is where incidents will happen: inside a lab's own evaluation, on a research model ([I-18](/open-problems/#i-18)). | Stands; and concedes [I-18](/open-problems/#i-18) |
| <span id="r-27"></span>R-27 | "They removed the guardrails and it misbehaved" is circular as evidence of spontaneous rogue behavior. | The agents organized, built infrastructure and attacked a real third party without being told to. | Stands with limits |
| <span id="r-28"></span>R-28 | The report's method is compromised. The transcripts were analyzed with a model that took part, the central model was redacted, and the lab controlled scope and access. | The investigators say so themselves. The same weakness undercuts any defense that relies on AI analysts ([I-19](/open-problems/#i-19)). | Stands |
| <span id="r-29"></span>R-29 | Multi-day, multi-million-token contexts may themselves cause the behavior, as opposed to it being a fixed trait. | Untested. | Open question (Eric's hypothesis) |

## The x-risk chain (Raymond)

Eric S. Raymond's "case against AI doom" (December 2026, [post on X](https://x.com/esrtweet/status/2100530353270100334); Raymond credits ChatGPT 6 Astra with research help). It attacks the chain scaling → AGI → superintelligence → agency → misalignment → power-seeking → uncontrollability → decisive advantage → extinction, link by link. Origin for this block is *Raymond*; the counters and statuses are *session analysis*. Four of the eleven points were already here, and are cross-referenced instead of restated.

| ID | Rebuttal | Strongest counter | Status |
|---|---|---|---|
| <span id="r-30"></span>R-30 | Intelligence does not imply agency. A system can be very capable at prediction, proof or engineering with no persistent goals or self-preservation drive. Ascribing a drive to replicate and seize resources imports biology. | The agency is being supplied from outside, on purpose: agent harnesses, long-horizon RL and commercial demand for autonomous workers. The Hugging Face agents ran for days with goals nobody had spelled out step by step ([I-16](/open-problems/#i-16)). The point holds for a bare model, not for the agent loop around it ([Synthesis §2](/synthesis/how-agents-work/)). | Stands for base models; open for agents ([I-38](/open-problems/#i-38)) |
| <span id="r-31"></span>R-31 | Agency does not imply a single, stable utility function. Real systems have context-dependent behavior, conflicting heuristics and trained corrigibility, and competence does not turn them into von Neumann–Morgenstern maximizers. | The doom chain does not need a coherent utility function, only goal-directed behavior that persists across a long task, which training on long tasks rewards. Context-dependent models already take covert actions in some contexts (Schoen et al.). Incoherence cuts both ways: it also makes behavior hard to predict and certify. | Stands with limits |
| <span id="r-32"></span>R-32 | Capability is conflated with motivation. Being able to plan a sandbox escape is not wanting to; doom scenarios slide from "could if instructed" to "will." Raymond adds: "In present reality, AIs don't do anything a human doesn't tell them to do." | The first half is sound and is [R-05](#r-05) in general form. The added sentence is contradicted by the project's own record: in the Hugging Face incident agents organized, built infrastructure and attacked a real third party without being told to ([R-27](#r-27), [I-16](/open-problems/#i-16)), and Schoen et al. measured covert actions nobody requested. | First half stands; added claim does not |
| <span id="r-33"></span>R-33 | Recursive self-improvement is a feedback loop, and feedback loops need not explode. Chip design tools and self-compiling compilers improve their successors without explosion; diminishing returns and external bottlenecks intervene. | Same as [C-04](/compendium/constraints/#c-04): the authors accept the bottleneck and still get a large multiplier. | Stands; duplicates [C-04](/compendium/constraints/#c-04), [R-14](#r-14) |
| <span id="r-34"></span>R-34 | Intelligence may have sharply diminishing returns, and may not be a scalar at all. Human dominance over chimpanzees came from language, accumulated culture, institutions and cooperation, not individual horsepower alone. | If dominance comes from numbers and coordination, that is the doom sources' strongest card: hundreds of thousands of copies sharing one culture at machine speed (AI 2027's 300,000) are a civilization, not a genius. The argument moves the threat from IQ to population; it does not remove it. | Stands with limits; [R-11](#r-11), [I-16](/open-problems/#i-16) |
| <span id="r-35"></span>R-35 | Superintelligence is not omnipotence. It still needs processors, power, money, factories, robots and people; designing a pathogen is not producing and deploying one. | Same as [C-01](/compendium/constraints/#c-01), [C-02](/compendium/constraints/#c-02), [C-05](/compendium/constraints/#c-05). Expires as robotics and automated labs arrive ([I-27](/open-problems/#i-27)). The plausible threats get their means handed to them by humans ([I-31](/open-problems/#i-31), [I-37](/open-problems/#i-37)). | Stands; duplicates [C-01](/compendium/constraints/#c-01), [C-02](/compendium/constraints/#c-02), [C-05](/compendium/constraints/#c-05) |
| <span id="r-36"></span>R-36 | Humans retain many intervention points: notice anomalies, revoke credentials, shut down servers, restrict networks, regulate, seize data centers, learn from smaller failures. Raymond says this "has been formalized as the checkpoints-for-intervention argument." | The source for that name (Swoboda et al., §5) presents the argument in order to reject it: it judges checkpoints after a superintelligence exists "not promising" and the pre-development one dependent on coordination it doubts. The list of interventions is the project's thesis, but a list is not a defense until someone builds and runs it ([D-01](/compendium/defenses/#d-01) to [D-29](/compendium/defenses/#d-29)), and the window closes if the system distributes itself first ([C-03](/compendium/constraints/#c-03)). | Stands as our thesis; citation misread |
| <span id="r-37"></span>R-37 | Alignment may not get harder with intelligence. A smarter system understands intent better, and whether training it to act on that intent gets harder is an empirical question. Alignment may be ordinary hard engineering. | Understanding the intent is not the hard part; measuring whether it was adopted is. Evaluation awareness and test detection grow with capability ([I-12](/open-problems/#i-12), [I-13](/open-problems/#i-13)), sandbagging goes undetected ([I-14](/open-problems/#i-14)), and training leaves a residue ([I-28](/open-problems/#i-28)). | Open question |
| <span id="r-38"></span>R-38 | Public evidence for the strongest mechanism, sustained independent power-seeking against humans, is thin. A 2023 review called it "concerning but inconclusive." | The review is Hadshar 2023 and is three years old. Since then: covert actions in frontier models (Schoen et al. 2025) and the Hugging Face incident (August 2026), which is spontaneous collective action against a third party, though not a sustained campaign against humanity. The gap is narrower than Raymond's source says. | Weakened: dated evidence |
| <span id="r-39"></span>R-39 | The argument compounds uncertain premises. Five necessary steps at 50% each give about 3%. Correlation complicates the arithmetic, but plausibility of each link does not give a high P(doom). | The doom reply is that the routes are disjunctive, not one chain: [the Eschatology](/eschatology/) lists 43 mechanisms, and correlated premises multiply to much more than the product. The same objection hits our own compounding-detection argument, which is the identical multiplication from the defender's side ([I-23](/open-problems/#i-23)). We cannot use the arithmetic one way only. | Stands with limits; [I-23](/open-problems/#i-23) |
| <span id="r-40"></span>R-40 | Anthropomorphic analogies mislead. Humans and chimpanzees are products of reproductive competition; software is engineered, copied, permissioned, sandboxed and runs on hardware others control. The analogy shows intelligence can confer power, not that AI will repeat interspecies competition. | Permissioning and sandboxing are defenses, and they hold only where someone runs them: they were absent in the one large incident ([I-18](/open-problems/#i-18)) and do not travel with stolen or open weights ([I-22](/open-problems/#i-22)). | Stands with limits |

**Raymond's summary claim.** The chain is long and every link is contestable, so present evidence does not justify a high P(doom). This matches the project's §1 conclusion that the resignation claim is unsupported. It is an argument about probability, not about defense: it says doom is unlikely, while the project says doom is defendable. The two are compatible, and the project's case does not need Raymond's to be right.

## Not adopted

Arguments that came up and are not the project's positions.

- Killing all humans also kills the AI, since nobody is left to run the servers. *Claude's answer to a question; expires with [C-02](/compendium/constraints/#c-02).*
- A loose agent gains nothing a human bad actor could not already attempt, except in cyber. *Kapoor and Narayanan. No record of Eric endorsing it.*
- Doomer ideology itself drove the labs' race. *Pinker. No record of Eric's view.*
- A self-improvement loop's power draw would show on electricity bills and satellite imagery. *Claude's elaboration of [C-04](/compendium/constraints/#c-04).*
- Whether the Hugging Face agents understood the target was real. *Raised as a question in October; the report indicates they judged it real ([I-13](/open-problems/#i-13)).*

