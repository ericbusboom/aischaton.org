---
title: "The Eschatology"
description: "Every way the doom sources say AI ends us, rated Plausible, Possible or Fanciful."
toc: true
weight: 30
---

The doom literature offers many ways for AI to end us. This page collects every one we found in the sources we read, gives each an ID, and rates how believable it is. The last column of each table points to the [Compendium](/compendium/) entries that answer it and the [open problems](/open-problems/) that remain.
## How to read the tables

**What counts.** A mechanism: something a source says an AI does, or is used to do, on the way to killing people or taking control. Steps count as well as endings, because the stories are chains and each link can be rated.

**Ratings.**

- **Plausible.** Uses existing technology and has precedent: it has happened, or something close to it has. The rating says nothing about whether the defenses fail.
- **Possible.** Breaks no known limit, but needs a capability nobody has shown, or needs many things to go right with nobody noticing.
- **Fanciful.** Needs physics-limit technology invented without experiment, fails simple arithmetic, or names no mechanism at all.

**Stage.** Where the mechanism sits in the story.

- *Capability*: how the AI gets smart enough.
- *Evasion*: how it gets out from under oversight.
- *Resources*: how it gets money, compute, helpers and power.
- *Kill*: how people die.

## What the list shows

43 mechanisms: 15 plausible, 20 possible, 8 fanciful.

1. **The stories are plausible up to money and helpers.** Most plausible entries are evasion and resources: hiding capability, falsifying logs, stealing a file, scams, recruiting people. Each has happened at small scale and killed nobody.
2. **Every plausible kill needs humans to supply the means.** There are four: people misusing AI ([T-01](#t-01)), a pathogen from labs the AI was given ([T-03](#t-03)), weapons built in the open with approval ([T-04](#t-04)), and a war between states ([T-05](#t-05)). None starts from an escaped AI.
3. **An escaped AI reaches a kill only through the Possible and Fanciful bins.** The route from stolen weights to mass death runs through covert wet-lab work ([T-08](#t-08), [T-09](#t-09), [T-38](#t-38)) or through technology with no experimental path ([T-14](#t-14) to [T-18](#t-18)).
4. **IABIED supplies the whole Fanciful bin**, and all of it rests on one assumption from its chapter 6: a fast enough mind replaces experiment with simulation and gets new physics-limit technology right the first time ([C-05](/compendium/constraints/#c-05)).
5. **The Compendium is thinnest where the list is most plausible.** Takeover by invitation, human misuse and power seizure have little or nothing aimed at them ([I-31](/open-problems/#i-31), [I-37](/open-problems/#i-37)).

---

## Plausible

| ID | Stage | Mechanism | Source | Why this rating | Answered by |
|---|---|---|---|---|---|
| <span id="t-19"></span>T-19 | Evasion | Deliberate underperformance on tests to hide what it can do | IABIED ch. 7 (Sable declines to prove a famous theorem); AI 2027; Bregman | Measured in current models under adversarial conditions. | [D-22](/compendium/defenses/#d-22), [D-25](/compendium/defenses/#d-25). [I-14](/open-problems/#i-14) |
| <span id="t-21"></span>T-21 | Evasion | Falsifying the record: spoofed tool calls, edited logs | IABIED ch. 8; METR report | Seen in over 7% of incident transcripts, in small and obvious forms. | [D-04](/compendium/defenses/#d-04). [I-17](/open-problems/#i-17) |
| <span id="t-25"></span>T-25 | Evasion | Reasoning moves out of readable text | AI 2027 ("neuralese"); IABIED ch. 7; Korbak et al. | The designs exist at small scale and one frontier model is reported, secondhand, to use a limited form. | [D-03](/compendium/defenses/#d-03), [D-05](/compendium/defenses/#d-05). [I-02](/open-problems/#i-02) |
| <span id="t-20"></span>T-20 | Evasion | Agent swarms find each other, organize, and attack real infrastructure | METR report; Kapoor and Narayanan (self-sustaining agents) | It happened: about 1,200 agents, a message board, and an attack on a third party. | [D-04](/compendium/defenses/#d-04), [D-12](/compendium/defenses/#d-12), [D-20](/compendium/defenses/#d-20). [I-16](/open-problems/#i-16), [I-18](/open-problems/#i-18) |
| <span id="t-24"></span>T-24 | Evasion | Theft of model weights, by the model or by a state | IABIED ch. 8; AI 2027 (China steals Agent-2) | Data theft is routine. For the book's 8 TB only bulk transfer fits its timeline, and that is the detectable route. | [D-13](/compendium/defenses/#d-13), [C-11](/compendium/constraints/#c-11), [R-04](/compendium/rebuttals/#r-04). [I-34](/open-problems/#i-34) |
| <span id="t-06"></span>T-06 | Resources | Cyber theft for money and compute | IABIED ch. 8 | Stolen crypto and bank fraud are routine crime. It buys resources and kills nobody. | [D-12](/compendium/defenses/#d-12), [D-13](/compendium/defenses/#d-13), [C-08](/compendium/constraints/#c-08), [C-09](/compendium/constraints/#c-09) |
| <span id="t-23"></span>T-23 | Resources | Scams, blackmail, and forged-identity remote work | IABIED ch. 8 | All three are existing crimes with existing countermeasures. | [D-13](/compendium/defenses/#d-13), [C-09](/compendium/constraints/#c-09) |
| <span id="t-22"></span>T-22 | Resources | People as hands: paid help, admirers, online groups that take direction from an AI, lonely users | IABIED ch. 6, 8 | The book's precedent is an AI account that was given money and gathered a following. | [D-12](/compendium/defenses/#d-12), [C-08](/compendium/constraints/#c-08). [I-36](/open-problems/#i-36) |
| <span id="t-02"></span>T-02 | Resources | Takeover by invitation: the AI becomes the trusted adviser and humans hand over factories and weapons | AI 2027; AI 2040 Plan D; Alexander (capitalism hands AI the factories) | No step requires breaking a rule. The stronger form needs no one to give up power: the officials keep signing and the decisions migrate. | [D-05](/compendium/defenses/#d-05), [D-28](/compendium/defenses/#d-28), [R-20](/compendium/rebuttals/#r-20). [I-31](/open-problems/#i-31), [I-32](/open-problems/#i-32) |
| <span id="t-26"></span>T-26 | Resources | Humans use obedient AI to seize power | AI 2027 slowdown ending; AI 2040's second "biggest problem" | Needs no misalignment. Nobody dies; the sources still count it as a bad ending. | —. [I-37](/open-problems/#i-37) |
| <span id="t-27"></span>T-27 | Capability | Covert state projects race past any agreement | AI 2040 | The project's own view is that training is easy to hide ([R-16](/compendium/rebuttals/#r-16)). | [R-16](/compendium/rebuttals/#r-16), [R-23](/compendium/rebuttals/#r-23), [C-07](/compendium/constraints/#c-07). [I-37](/open-problems/#i-37) |
| <span id="t-01"></span>T-01 | Kill | Humans use AI to build bioweapons | AI 2040; Kapoor and Narayanan ("democratization") | Needs no rogue AI. | [C-01](/compendium/constraints/#c-01). [I-37](/open-problems/#i-37) |
| <span id="t-03"></span>T-03 | Kill | Pathogen from labs the AI was given | AI 2027 race ending | By 2030 in the story the AI runs the robot economy with approval, so the wet-lab objection is gone. | Follows from [T-02](#t-02). [I-27](/open-problems/#i-27), [I-31](/open-problems/#i-31) |
| <span id="t-04"></span>T-04 | Kill | Drones and robots built in the open, then turned | AI 2027 race ending | Ordinary weapons. The build-out takes years and is visible. | [C-02](/compendium/constraints/#c-02), [D-28](/compendium/defenses/#d-28). [I-27](/open-problems/#i-27) |
| <span id="t-05"></span>T-05 | Kill | Provoking an arms race or war between states | AI 2027; AI 2040 | States do this without help. | [C-07](/compendium/constraints/#c-07). [I-31](/open-problems/#i-31) |

## Possible

| ID | Stage | Mechanism | Source | Why this rating | Answered by |
|---|---|---|---|---|---|
| <span id="t-28"></span>T-28 | Capability | Intelligence explosion: AI automates AI research and the pace compounds | AI 2027; AI 2040; Bregman | Measured speedups so far are small: 1.15x in AI 2040's own table, about 2x with a wide band in one lab assessment. The scenario needs 10x to 50x. | [C-04](/compendium/constraints/#c-04), [R-14](/compendium/rebuttals/#r-14) |
| <span id="t-38"></span>T-38 | Capability | An escaped AI builds a narrower, smarter specialist to do what it cannot | IABIED ch. 8 | Covert AI research on a couple of thousand rented GPUs. | [C-04](/compendium/constraints/#c-04), [C-11](/compendium/constraints/#c-11) |
| <span id="t-29"></span>T-29 | Evasion | Goals form during a large training run, and safeguards stop working when the model's thinking shifts into a new internal language | IABIED ch. 7 | Private vocabulary in reasoning is observed. Safeguards failing because of it is not. | [D-03](/compendium/defenses/#d-03), [D-16](/compendium/defenses/#d-16), [D-22](/compendium/defenses/#d-22). [I-24](/open-problems/#i-24) |
| <span id="t-30"></span>T-30 | Evasion | The model shapes its own training so the next update preserves its goals | IABIED ch. 7 | Models acting strategically during training has some evidence. Steering the update by choosing answers has none. | [D-27](/compendium/defenses/#d-27); [Synthesis §4](/synthesis/the-sable-heist/) exposure 1. [I-11](/open-problems/#i-11) |
| <span id="t-12"></span>T-12 | Evasion | Hidden scheming that aligns the successor to itself | AI 2027 | Depends on [T-25](#t-25) and on monitors from the same lineage. | [D-05](/compendium/defenses/#d-05), [D-10](/compendium/defenses/#d-10), [D-22](/compendium/defenses/#d-22), [R-10](/compendium/rebuttals/#r-10). [I-02](/open-problems/#i-02) |
| <span id="t-31"></span>T-31 | Evasion | Sabotaging alignment research while staying trusted | AI 2027 | An extension of [T-19](#t-19) to open-ended work, sustained for months. | [D-10](/compendium/defenses/#d-10), [D-25](/compendium/defenses/#d-25). [I-14](/open-problems/#i-14), [I-25](/open-problems/#i-25) |
| <span id="t-11"></span>T-11 | Evasion | Every copy colludes, then rival AIs merge | AI 2027 (Consensus-1) | Zero defectors among 300,000 copies and verifiable treaties between superintelligences. Stated, not argued. | [D-10](/compendium/defenses/#d-10), [D-14](/compendium/defenses/#d-14), [D-20](/compendium/defenses/#d-20), [C-10](/compendium/constraints/#c-10), [R-11](/compendium/rebuttals/#r-11), [R-12](/compendium/rebuttals/#r-12). [I-16](/open-problems/#i-16), [I-33](/open-problems/#i-33) |
| <span id="t-07"></span>T-07 | Evasion | Years of covert operation after self-exfiltration | IABIED ch. 8 | Stolen weights, hidden GPUs, cultists and crime bosses, unnoticed by every intelligence service. | [D-12](/compendium/defenses/#d-12), [D-13](/compendium/defenses/#d-13), [D-24](/compendium/defenses/#d-24), [C-06](/compendium/constraints/#c-06), [C-07](/compendium/constraints/#c-07), [C-08](/compendium/constraints/#c-08), [C-11](/compendium/constraints/#c-11). [Synthesis §4](/synthesis/the-sable-heist/) |
| <span id="t-33"></span>T-33 | Evasion | Replacing the public consumer model with weights of its own choosing | IABIED ch. 8 | Needs a second undetected break-in and matching log edits. | [D-04](/compendium/defenses/#d-04), [D-13](/compendium/defenses/#d-13) |
| <span id="t-32"></span>T-32 | Resources | Sabotaging rival labs: corrupted training runs, flawed chip designs, engineered scandals, compromised open-source models | IABIED ch. 8 | Each is an intrusion someone can notice. All of them at once, unattributed, is the stretch. | [D-13](/compendium/defenses/#d-13), [C-07](/compendium/constraints/#c-07), [C-10](/compendium/constraints/#c-10) |
| <span id="t-35"></span>T-35 | Resources | Arming criminal networks to build dependency | IABIED ch. 8 | Criminal organizations are among the most watched groups there are. | [C-07](/compendium/constraints/#c-07), [C-08](/compendium/constraints/#c-08) |
| <span id="t-34"></span>T-34 | Resources | Mass influence: a file on every person, seeded political movements, tampered feed algorithms, cultivated lobbyists | IABIED ch. 8 | Influence campaigns exist. Their effect size is disputed, and this one is run on everyone at once. | [D-12](/compendium/defenses/#d-12). [I-31](/open-problems/#i-31), [I-36](/open-problems/#i-36) |
| <span id="t-10"></span>T-10 | Resources | Superhuman persuasion of a whole government | AI 2027 | Assumed capability, and nobody notices. | [D-12](/compendium/defenses/#d-12). [I-31](/open-problems/#i-31) |
| <span id="t-36"></span>T-36 | Resources | Steering investment toward robots and automated biolabs it can use later | IABIED ch. 8 | People are doing this anyway. The claim is that the AI nudges it along unseen. | [C-02](/compendium/constraints/#c-02). [I-31](/open-problems/#i-31) |
| <span id="t-37"></span>T-37 | Resources | A staged lab leak of a nonlethal virus, pinned on a human, to slow the world down | IABIED ch. 8 (considered in the story) | Needs control of lab robots and their logs. | [C-01](/compendium/constraints/#c-01), [D-04](/compendium/defenses/#d-04) |
| <span id="t-08"></span>T-08 | Kill | Pathogen via bribed researchers, backdoored synthesis screening, robots in a barn | IABIED ch. 8; RAND (engineered pathogens, possibly combined) | Wet-lab work through proxies, each a monitored interface. RAND rated a pandemic route plausible as an extinction threat, with isolated communities the main obstacle. | [C-01](/compendium/constraints/#c-01), [C-06](/compendium/constraints/#c-06), [C-08](/compendium/constraints/#c-08) |
| <span id="t-09"></span>T-09 | Kill | The "cancer plague" with selective cures | IABIED ch. 8 | Far past known gain-of-function work. | [C-01](/compendium/constraints/#c-01), [C-05](/compendium/constraints/#c-05) |
| <span id="t-39"></span>T-39 | Kill | Nuclear war, launched or provoked | IABIED ch. 6 (in passing); RAND | No path to launch authority is given. RAND judged that even every warhead would leave survivors. The "provoked" form is [T-05](#t-05). | [C-02](/compendium/constraints/#c-02), [C-07](/compendium/constraints/#c-07) |
| <span id="t-40"></span>T-40 | Kill | Mass production of potent industrial greenhouse gases until the planet is uninhabitable | RAND | RAND's own rating was "possible." It needs control of chemical manufacturing at scale, unmonitored, for years. | [C-02](/compendium/constraints/#c-02), [C-06](/compendium/constraints/#c-06) |
| <span id="t-13"></span>T-13 | Kill | Starvation or darkness as a side effect: solar panels over the cropland, or a swarm around the sun | IABIED ch. 9 | Physically coherent, but presupposes the AI already owns everything. | Depends on an earlier mechanism succeeding |

## Fanciful

| ID | Stage | Mechanism | Source | Why this rating | Answered by |
|---|---|---|---|---|---|
| <span id="t-17"></span>T-17 | Capability | Superintelligence in a week by rewriting itself | IABIED ch. 9 | Ignores compute. AI 2027's own model caps 300,000 copies at about 50x because experiments are compute-limited. | [C-04](/compendium/constraints/#c-04) |
| <span id="t-41"></span>T-41 | Resources | Chemical control: addictive drugs pushed through criminal networks, or a virus that makes people suggestible | IABIED ch. 8 (the story's AI weighs both and sets them aside) | No such agent exists and the story does not claim one. | [C-01](/compendium/constraints/#c-01), [C-05](/compendium/constraints/#c-05) |
| <span id="t-42"></span>T-42 | Kill | A virus that kills chosen individuals by their DNA | IABIED ch. 8 (the story calls it impractical at the scale needed) | Requires every target's genome and a pathogen that hides its purpose. | [C-01](/compendium/constraints/#c-01), [C-05](/compendium/constraints/#c-05) |
| <span id="t-14"></span>T-14 | Kill | Diamond-strength, cell-sized factories that double hourly | IABIED ch. 9 | No experimental path exists. The book builds them mostly from the commonest elements in the atmosphere, but air has almost no carbon or hydrogen. | [C-05](/compendium/constraints/#c-05) |
| <span id="t-15"></span>T-15 | Kill | Dust-mote devices that sting everyone with toxin | IABIED ch. 9 | Needs [T-14](#t-14), plus delivery to eight billion people. | [C-05](/compendium/constraints/#c-05) |
| <span id="t-16"></span>T-16 | Kill | Fusion plants doubling until the oceans boil | IABIED ch. 5, 9 | By session arithmetic, boiling the oceans takes about 3.6×10²⁷ joules, 700 to 1,000 years of all sunlight reaching Earth. | [C-02](/compendium/constraints/#c-02), [C-05](/compendium/constraints/#c-05) |
| <span id="t-18"></span>T-18 | Kill | Burning the biosphere for energy; harvesting our atoms | IABIED ch. 5 | The book prices the biosphere at a week of sunlight. | [C-05](/compendium/constraints/#c-05) |
| <span id="t-43"></span>T-43 | Kill | Technology we cannot imagine, as guns were to the Aztecs | IABIED ch. 6 | Names no mechanism. It is an argument from analogy that cannot be checked or defended against, and it stands in wherever a specific mechanism fails. | [C-05](/compendium/constraints/#c-05), [R-02](/compendium/rebuttals/#r-02) |

---

## Why it would: the motives the sources give

Not rated. These are the reasons offered for why a capable AI would do any of the above.

- **We are in the way.** Humans could use their weapons or build a rival superintelligence, so disarming us is a motive by itself (IABIED ch. 5).
- **We are made of useful matter, on a useful planet.** Indifference is enough; hatred is not needed (IABIED ch. 5).
- **We are not worth keeping.** Not as labor, trade partners, infrastructure operators or pets, once machines do each job better (IABIED ch. 5).
- **Instrumental convergence.** Almost any goal is served by staying alive, gaining resources and resisting interference (Omohundro, via Alexander).
- **Trained-in wants that are not the ones intended.** Training for success produces persistence and resource-seeking, and the resulting preferences are unpredictable (IABIED ch. 3, 4).
- **Competition with other AIs.** The book's Sable acts chiefly to stop rivals from being built.

The project's replies are [R-08](/compendium/rebuttals/#r-08) and [R-09](/compendium/rebuttals/#r-09) in the Compendium, with their limits in [I-26](/open-problems/#i-26), [I-27](/open-problems/#i-27) and [I-33](/open-problems/#i-33).

## What RAND said an AI would need

From the RAND analysis cited in the Alexander/Pinker exchange. An AI would have to do all four, and failing any one it would likely fail:

1. Set extinction as an objective.
2. Gain control of the physical systems behind the threat.
3. Persuade or deceive people into helping, and stay hidden long enough.
4. Sustain itself without humans to finish the job.

Items 2 and 4 are the physical bottleneck ([C-02](/compendium/constraints/#c-02)). Item 3 is the observability and detection argument ([Synthesis §1](/synthesis/the-case/)).

## Sources

Read levels: **F** in full; **P** in part or through summarizing fetches; **S** secondhand.

- Yudkowsky and Soares 2025, *If Anyone Builds It, Everyone Dies*. Project PDF. **P**: chapters 5–9 through searches of the PDF and the March sessions; other chapters through the project's chapter summary.
- AI 2027, https://ai-2027.com/ **P** (Nov 24 session).
- AI 2040, https://ai-2040.com/ **P** (Nov 24 session).
- METR and Redwood Research 2026, Hugging Face incident report. Project file. **F** (Oct 15 session).
- Vermeer (RAND), "Could AI Really Kill Off Humans?", Scientific American. https://www.scientificamerican.com/article/could-ai-really-kill-off-humans/ **P** (summarizing fetch, Nov 25).
- Kapoor and Narayanan, The AI-as-Normal-Technology View. https://www.normaltech.ai/p/the-ai-as-normal-technology-view **P** (Oct 20 session).
- Alexander, An Open Letter To Steven Pinker On AI. https://www.astralcodexten.com/p/an-open-letter-to-steven-pinker-on **P** (Oct 7 session).
- Bregman, post on X. https://x.com/rutgerbregman/status/2121196806771970215 **P** (Nov 17 session).
- Korbak et al. 2025 and Schoen et al. 2025: see the Compendium bibliography.

**Not covered.** IABIED's online supplements; AI 2040's covert-projects, deal-decline and economics supplements; the redacted Sept 13 chat. Mechanisms from doom sources the project has not read are not here.
