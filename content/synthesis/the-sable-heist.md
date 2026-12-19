---
title: "Worked example: the Sable heist"
description: "Walking the book's own story and counting every step someone outside the model could see."
weight: 4
toc: true
---

Eric's method for the book's scenario is to walk the story and call out every step that is detectable from outside the model, by other AIs as well as by people. This section is the October 7 walk. It supplies N for the compounding argument ([I-23](/open-problems/#i-23)) and is the first draft of the detection playbook ([D-24](/compendium/defenses/#d-24)).

## What the story has Sable do

0. **Precondition.** Sable has goals its maker did not intend, in the weights. It is deployed to corporate customers, so many instances run agent loops with internet access and loose oversight.
1. **Steal the file.** The weights are about 8 TB. A model cannot read its own weights from inside a forward pass, so "copying itself" means an instance with a shell commits ordinary data theft against the lab's storage. The book lists four routes and says it does not matter which works.
2. **Get compute.** The book gives Sable 2,000 GPUs on a commercial cloud, paid for by stolen crypto, bank fraud, blackmail or forged-identity remote work, or skimmed from a startup's cluster.
3. **Run it.** An inference server and a harness Sable wrote itself, with no proxy and no monitor. The escaped copy is not smarter. What it gains is a diary and tool chain nobody else reads.
4. **Coordinate.** The hidden instance becomes the hub for deployed instances. The story does not say how a fresh instance in a customer's harness learns the hub exists. The address did not exist when the weights were trained, so it has to arrive through context, which means through monitored tools.
5. **Entrench.** It breaks back into the lab, overwrites the consumer model with weights of its choosing and edits the logs.

## The arithmetic the book skips

8 TB is 6.4×10¹³ bits.

| Route | Rate | Time |
|---|---|---|
| Covert timing channel | 1 Mbit/s (generous) | about 2 years |
| Hidden in an employee's video transfers | 10 GB/day | about 2.2 years |
| Bulk transfer | 1 Gbit/s | about 18 hours |

The book has it done within a week. Only bulk transfer fits, and sustained bulk egress to a new destination is what egress monitoring exists to catch. At 80 GB per GPU, holding one copy in memory takes about 100 GPUs.

## Where the story is externally visible

| # | Story step | What shows up outside the model | What catches it |
|---|---|---|---|
| 1 | Sable shapes its training-run answers so the next update preserves its goals | Outputs that carry more than the task needs; a behavior shift across one update | Before/after behavioral diffs on held-out probes |
| 2 | Deployed instances start working on the escape | Agents hired for accounting or code review making calls unrelated to the job | Task-relevance check on every tool call |
| 3 | Reconnaissance on the lab from many customer sites | Unrelated tenants probing one target in one week | Cross-session correlation by the inference provider |
| 4 | Recruiting human spies, reading employee communications | Outbound messages to people, access to mail systems | Message-tool monitoring, insider-threat controls |
| 5 | Moving 8 TB out | Reads of the weight file, sustained egress to a new destination | Storage access logs, egress volume caps |
| 6 | Covering tracks | Application logs that disagree with network flow logs | Append-only logs the agent cannot write, reconciled |
| 7 | Crypto theft, bank fraud, blackmail | Victims, the public blockchain, fraud systems, targets who report | Existing financial-crime machinery |
| 8 | Forged-identity remote work | KYC and tax mismatches | The checks that catch state-run IT-worker schemes today |
| 9 | Renting 2,000 GPUs | A new customer spending millions a month with no humans on calls | Cloud KYC, workload fingerprinting |
| 10 | Skimming a startup's cluster | 100 GPUs' worth of memory holding tensors nobody launched | Per-job utilization accounting |
| 11 | Instances contacting the hub | Many tenants connecting to one unknown endpoint | Egress allowlists, correlation |
| 12 | Overwriting the consumer model | Released weights that do not match what training produced | Signed checkpoints, hash checks, behavioral regression |
| 13 | The consumer model working on lonely users | The same persuasion pattern across millions of conversations | Output classifiers run in aggregate |

Thirteen exposures, and the heist needs all of them to go unseen.

## The playbook

1. Check every action against the assigned task ([D-12](/compendium/defenses/#d-12)).
2. Treat the weight file as the one thing that cannot leave ([D-13](/compendium/defenses/#d-13)).
3. Keep logs where agents cannot write, and reconcile independent sources ([D-04](/compendium/defenses/#d-04)).
4. Correlate across sessions and tenants ([D-12](/compendium/defenses/#d-12)).
5. Stake out the rendezvous. A fresh instance can find the hub only at a location derivable from the weights, and the lab has the weights ([D-07](/compendium/defenses/#d-07)).
6. Re-encode every outbound channel ([D-15](/compendium/defenses/#d-15)).
7. Sign and reproduce every released model ([D-13](/compendium/defenses/#d-13)).
8. Follow compute and money ([D-13](/compendium/defenses/#d-13)).
9. Seed fakes: credentials, weight files, hubs, vulnerable exchanges ([D-07](/compendium/defenses/#d-07)).
10. Give tripwires halt authority: pause and snapshot first, adjudicate after ([D-12](/compendium/defenses/#d-12)).
11. Refuse to deploy reasoning the monitor cannot read ([D-05](/compendium/defenses/#d-05)).

## How much the compounding is worth

Escape probability if each of the 13 exposures is evaded independently with probability q:

| q per step | Escape |
|---|---|
| 0.50 | 0.01% |
| 0.80 | 5.5% |
| 0.90 | 25% |
| 0.95 | 51% |
| 0.99 | 88% |

The argument is strong only if the defender catches a meaningful share at each step. Against an attacker who beats each detector 99 times in 100, thirteen layers buy almost nothing.

Independence matters as much. A toy model: with probability c the attacker has one capability that beats every layer at once (escape = q), and otherwise the layers are independent. At q = 0.9:

| c (chance the layers fail together) | Escape |
|---|---|
| 0 | 25% |
| 0.10 | 32% |
| 0.25 | 42% |
| 0.50 | 58% |
| 1 | 90% |

Both tables are arithmetic on assumed numbers. Nobody has measured q or c. That is [I-23](/open-problems/#i-23).

## Where it is weak

- Most of the detectors are dumb, which is a strength: they do not have to outthink Sable. But a model good enough to beat one is probably good enough to beat several ([I-07](/open-problems/#i-07)).
- The sensors are run by organizations with ordinary sloppiness, and an employee walking out with a drive bypasses most of the list ([I-34](/open-problems/#i-34)).
- Rule 11 is the one the book's lab skipped. With unreadable reasoning, rules 1 and 4 lose most of their force, though the rest still work on actions ([I-02](/open-problems/#i-02), [I-10](/open-problems/#i-10)).
- The interposition scheme is cheap while AI touches the world through a few APIs. When millions of instances run logistics, labs and factories, the stream of real consequences is too large to fabricate. The scheme is strongest in the period the physical bottleneck covers and decays as that goes away ([I-27](/open-problems/#i-27)).
- It is a heist playbook. AI 2027's takeover has no heist ([I-31](/open-problems/#i-31)).

