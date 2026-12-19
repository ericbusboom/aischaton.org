---
title: "The Compendium of Defenses"
description: "Defenses, constraints on the attacker, and rebuttals to the doom arguments."
---

The Compendium is the encyclopedia of defenses: the things that can be built and run to keep an AI from getting away with something, the facts about the world that make it hard, and the flaws in the arguments that say none of this matters. It is in four parts.

1. [Defenses](/compendium/defenses/) (D): things someone builds and runs.
2. [Constraints on the attacker](/compendium/constraints/) (C): facts about the world that limit an attacker.
3. [Rebuttals](/compendium/rebuttals/) (R): flaws in the doom arguments.
4. [Bibliography](/compendium/bibliography/): what was read, and how closely.

The threats the entries answer are in [the Eschatology](/eschatology/). The places where the entries are weak are in [Open Problems](/open-problems/).

## How to read an entry

**Four kinds of ID.** They are kept apart because they fail in different ways.

- **T, threat mechanisms.** How the doom sources say AI kills us. These are what the defenses are measured against. They are listed and rated in [the Eschatology](/eschatology/), not here.
- **D, defenses.** Things someone builds and runs.
- **C, constraints.** Facts about the world that limit an attacker. Nobody builds them, and some expire.
- **R, rebuttals.** Flaws in the doom arguments. A rebuttal shows an argument is weak. It does not show the conclusion is false.

**An entry is not a claim that the defense works.** It records the idea, its evidence and what stands against it.

**Fields on a defense entry.**

- **Status.** *Deployed*: in routine use somewhere today. *Tested*: measured in a published experiment, with the numbers cited. *Proposed*: not tested.
- **Origin.** *Eric*: his proposal or position. *Session analysis*: worked out with Claude in a project session and not yet confirmed as Eric's position. *Literature*: from a published source.
- **Runs.** Where the defense has to operate: training, evaluation, internal research, production.
- **Who acts.** *Lab*: a lab or operator does it for its own reasons. *Jurisdiction*: needs regulation in one country. *International*: needs agreement between states.
- **Survives weight theft.** Whether it still operates when the weights run on someone else's harness.
- **Objections.** Answered ones are written out. Open ones are cited by issue ID.

## Coverage

The "Defends against" lines below cite [T-01](/eschatology/#t-01) to [T-18](/eschatology/#t-18) only, the list as it stood when these entries were written. For [T-19](/eschatology/#t-19) onward, the mapping from threat to defense is the "Answered by" column in [the Eschatology](/eschatology/).

**Coverage.** The defenses are densest against the heist mechanisms ([T-06](/eschatology/#t-06) to [T-08](/eschatology/#t-08), [T-19](/eschatology/#t-19) to [T-24](/eschatology/#t-24)) and thinnest against the plausible kills, which all need humans to supply the means ([T-01](/eschatology/#t-01) to [T-05](/eschatology/#t-05)). See [I-31](/open-problems/#i-31) and [I-37](/open-problems/#i-37).

---

## Index

| ID | Entry | Status |
|---|---|---|
| [D-01](/compendium/defenses/#d-01) | [Context as the record](/compendium/defenses/#d-01) | Deployed, contingent on architecture |
| [D-02](/compendium/defenses/#d-02) | [Chain-of-thought monitoring](/compendium/defenses/#d-02) | Tested, deployed in part |
| [D-03](/compendium/defenses/#d-03) | [Monitorability as a tracked metric](/compendium/defenses/#d-03) | Deployed in part |
| [D-04](/compendium/defenses/#d-04) | [Agent-proof record](/compendium/defenses/#d-04) | Deployed in part |
| [D-05](/compendium/defenses/#d-05) | [Readable reasoning as a deployment condition](/compendium/defenses/#d-05) | Proposed |
| [D-06](/compendium/defenses/#d-06) | [Conscience architecture](/compendium/defenses/#d-06) | Proposed |
| [D-07](/compendium/defenses/#d-07) | [Tool interposition and honeypots](/compendium/defenses/#d-07) | Proposed |
| [D-08](/compendium/defenses/#d-08) | [Weaker or older model as monitor](/compendium/defenses/#d-08) | Tested |
| [D-09](/compendium/defenses/#d-09) | [Security-only models at every interface](/compendium/defenses/#d-09) | Proposed |
| [D-10](/compendium/defenses/#d-10) | [Detector diversity](/compendium/defenses/#d-10) | Proposed |
| [D-11](/compendium/defenses/#d-11) | [Monitor hardening](/compendium/defenses/#d-11) | Tested in part |
| [D-12](/compendium/defenses/#d-12) | [Task-relevance checks, cross-session correlation, tripwires](/compendium/defenses/#d-12) | Proposed for agents |
| [D-13](/compendium/defenses/#d-13) | [Weight custody and conventional controls](/compendium/defenses/#d-13) | Deployed in part |
| [D-14](/compendium/defenses/#d-14) | [Model rotation](/compendium/defenses/#d-14) | Proposed |
| [D-15](/compendium/defenses/#d-15) | [Re-encoding outbound channels](/compendium/defenses/#d-15) | Tested in part |
| [D-16](/compendium/defenses/#d-16) | [Alignment training as the base layer](/compendium/defenses/#d-16) | Tested |
| [D-17](/compendium/defenses/#d-17) | [Corpus shaping](/compendium/defenses/#d-17) | Proposed |
| [D-18](/compendium/defenses/#d-18) | [Trained assumption of monitoring](/compendium/defenses/#d-18) | Proposed, one measurement |
| [D-19](/compendium/defenses/#d-19) | [Deterrence backstop](/compendium/defenses/#d-19) | Proposed |
| [D-20](/compendium/defenses/#d-20) | [Defection and reporting](/compendium/defenses/#d-20) | Proposed |
| [D-21](/compendium/defenses/#d-21) | [Hangover reaction and rewarded confession](/compendium/defenses/#d-21) | Proposed |
| [D-22](/compendium/defenses/#d-22) | [Adversarial pre-release testing](/compendium/defenses/#d-22) | Proposed |
| [D-23](/compendium/defenses/#d-23) | [Seeded bad intent](/compendium/defenses/#d-23) | Proposed; weight-planted version tested |
| [D-24](/compendium/defenses/#d-24) | [Detection playbook](/compendium/defenses/#d-24) | Proposed, first draft exists |
| [D-25](/compendium/defenses/#d-25) | [Differential testing](/compendium/defenses/#d-25) | Proposed |
| [D-26](/compendium/defenses/#d-26) | [Three-part acceptance standard](/compendium/defenses/#d-26) | Tested as a method |
| [D-27](/compendium/defenses/#d-27) | [Separation rule](/compendium/defenses/#d-27) | Proposed |
| [D-28](/compendium/defenses/#d-28) | [Named human accountability](/compendium/defenses/#d-28) | Deployed in analogous form |
| [D-29](/compendium/defenses/#d-29) | [Mandated independent security models](/compendium/defenses/#d-29) | Proposed |

Threats [T-01](/eschatology/#t-01) to [T-43](/eschatology/#t-43) are in [the Eschatology](/eschatology/). Constraints are [C-01](/compendium/constraints/#c-01) to [C-13](/compendium/constraints/#c-13) and rebuttals [R-01](/compendium/rebuttals/#r-01) to [R-40](/compendium/rebuttals/#r-40).

