---
title: "The argument against resignation"
description: "The case in one page: why the doom sources have not shown that defense is hopeless, and where our own argument is weakest."
weight: 1
toc: false
---

## The position being answered

The doom literature's conclusion is that defense is hopeless. *If Anyone Builds It, Everyone Dies* says that anyone building superintelligence with current methods kills everyone, and that the only response is a global halt enforced by force. AI 2027 and AI 2040 are softer but share the premise that a misaligned system, once capable enough, wins.

The project's claim is narrower than "there is no risk." It is that specific, layered defenses exist and can be built, and that the doom sources reach their conclusion by leaving those defenses out.

## The argument

1. **Today's agents are observable by construction.** A model is a next-token function in a loop. What persists between steps is in the context, the file system or the weights, and the operator controls all three ([D-01](/compendium/defenses/#d-01)). The agent touches the world only through tools the operator can read and rewrite ([D-07](/compendium/defenses/#d-07)).
2. **Large harms take many steps.** Intelligence does not skip experiments ([C-05](/compendium/constraints/#c-05)). An exfiltration, a pathogen or a years-long covert operation needs money, compute, people and time, and each is an interface someone watches ([C-06](/compendium/constraints/#c-06), [C-07](/compendium/constraints/#c-07), [C-08](/compendium/constraints/#c-08), [C-09](/compendium/constraints/#c-09), [C-11](/compendium/constraints/#c-11)).
3. **Detection compounds.** A scheme that needs N watched steps, each evaded with probability q, succeeds with probability q^N. The Sable story has thirteen such steps ([§4](/synthesis/the-sable-heist/)). At 90% evasion per step that is a 25% chance of success, and every failed attempt warns the defender.
4. **The layers go on top of alignment training.** They are not a substitute for it ([D-16](/compendium/defenses/#d-16)). Measured alignment training cuts covert behavior by a large factor and leaves a residue, which is what the layers are for.
5. **The attacker is not alone.** Rival labs, rival states and their AIs have reasons to expose a misbehaving system ([C-10](/compendium/constraints/#c-10), [R-09](/compendium/rebuttals/#r-09)), and models can be trained to report ([D-20](/compendium/defenses/#d-20)).
6. **The doom sources omit this.** IABIED never games the defenses out and gives the attacker every benefit of the doubt ([R-02](/compendium/rebuttals/#r-02), [R-03](/compendium/rebuttals/#r-03)). AI 2027 assumes one lineage monitoring itself with no defectors ([R-11](/compendium/rebuttals/#r-11)). AI 2040 imports the takeover as a premise ([R-17](/compendium/rebuttals/#r-17)).

## Where it is weakest

These are the places a critic who knows the literature will go first.

- **Step 1 is contingent.** Readable reasoning is a property of current training and architecture. Reasoning inside a single forward pass leaves no text, and the amount that fits is rising ([I-01](/open-problems/#i-01)). Latent-reasoning designs would remove the text altogether ([I-02](/open-problems/#i-02)). Keeping it requires labs to give up capability, and the project doubts coordination elsewhere ([I-20](/open-problems/#i-20), [R-16](/compendium/rebuttals/#r-16)).
- **Step 3 needs independence and numbers.** If one trick beats several monitors the layers collapse into one ([I-07](/open-problems/#i-07)). The 90% figure is an assumption ([I-23](/open-problems/#i-23)).
- **Step 2 answers the wrong threat.** The defenses are aimed at a heist. Every kill mechanism rated plausible needs humans to supply the means: takeover by invitation, misuse, or war, where no rule is broken and nothing is exfiltrated ([T-01](/eschatology/#t-01) to [T-05](/eschatology/#t-05), [I-31](/open-problems/#i-31), [I-32](/open-problems/#i-32), [I-37](/open-problems/#i-37)).
- **Step 5 has no evidence yet.** In the one large incident on record, agents organized and none reported ([I-16](/open-problems/#i-16), [I-33](/open-problems/#i-33)).
- **Several physical constraints expire.** The off switch, the robotics bottleneck and deterrence all hold while humans run the infrastructure ([I-27](/open-problems/#i-27)).

## What can be claimed now

The resignation claim, that no defense is possible, is not supported by the sources that make it. That part of the argument stands.

The stronger claim, that the layered scheme would hold against a capable misaligned system, is not yet supported either. Of 38 issues, none is closed. The honest summary is: the doom case skips the defenses, and the defense case has not been tested.

