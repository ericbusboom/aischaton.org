---
title: "Defenses"
description: "Things someone builds and runs, D-01 to D-29."
weight: 1
toc: true
---

Things someone builds and runs. An entry is not a claim that the defense works: it records the idea, its evidence and what stands against it. The fields are explained on the [Compendium](/compendium/#how-to-read-an-entry) page.

## A. Observation

### D-01. Context as the record {#d-01}

*Origin: Eric · Status: Deployed as a property of current token-reasoning models; not guaranteed for other architectures · Runs: anywhere the harness logs · Who acts: Lab · Survives weight theft: No*

- **Summary.** A model is a next-token function in a loop. Anything that persists from one step to the next is a token in the context, a file, or the weights, and the harness controls all three. A multi-step plan has to be written where it can be read, at the moment it is written.
- **Idea.** State lives in three places: fixed weights, the context, and the file system. The context is the operating place for all of it; a note in a file has to be fetched through a tool and then appears in the context. Every token passes through the harness as text and generation can be halted mid-stream. The thesis is about observing what the agent does. It makes no claim about motive in the weights.
- **Defends against.** Any multi-step scheme: [T-07](/eschatology/#t-07), [T-08](/eschatology/#t-08), [T-11](/eschatology/#t-11), [T-12](/eschatology/#t-12).
- **Objections.** *Answered:* the context lives in GPU memory during a run and is not a file; this does not matter, since every emitted token still crosses the harness as text. *Open:* [I-01](/open-problems/#i-01), [I-02](/open-problems/#i-02), [I-04](/open-problems/#i-04), [I-17](/open-problems/#i-17), [I-24](/open-problems/#i-24).
- **References.** [Synthesis §2](/synthesis/how-agents-work/). Korbak et al. 2025, the necessity argument.

### D-02. Chain-of-thought monitoring {#d-02}

*Origin: Literature · Status: Tested; deployed in part (monitorability results appear in OpenAI system cards) · Runs: all four · Who acts: Lab · Survives weight theft: No*

- **Summary.** A second model reads the agent's reasoning tokens and flags intent to misbehave before the action happens.
- **Idea.** Reasoning is readable for two reasons. *Necessity*: a long serial computation does not fit in one forward pass, so intermediate results are written out. *Propensity*: models tend to reason aloud even when they need not, which is habit and no guarantee. Under outcome-based RL the reasoning is shaped only indirectly, so it is under less pressure to look harmless than the output.
- **Evidence.** When the task needs the reasoning, models evade monitors only with substantial help (Emmons et al.). Longer reasoning is more monitorable and RL at current scale has not materially reduced monitorability (Guan et al.). Models are much worse at controlling their reasoning than their output (Chen et al.). Agents infer monitoring, form an intent to hide and fail to carry it out (Jiralerspong et al.). All read as abstracts.
- **Defends against.** [T-07](/eschatology/#t-07), [T-11](/eschatology/#t-11), [T-12](/eschatology/#t-12).
- **Objections.** *Open:* [I-01](/open-problems/#i-01), [I-02](/open-problems/#i-02), [I-04](/open-problems/#i-04), [I-06](/open-problems/#i-06), [I-09](/open-problems/#i-09), [I-24](/open-problems/#i-24). Korbak et al. name four ways it degrades: RL drift, process supervision, indirect pressure, latent architectures.
- **References.** Korbak et al. 2025; the project's reading notes.

### D-03. Monitorability as a tracked metric {#d-03}

*Origin: Literature · Status: Deployed in part · Runs: training, evaluation · Who acts: Lab to measure; Jurisdiction to require disclosure · Survives weight theft: Not applicable*

- **Summary.** Measure how monitorable each model is, publish the score, and use it in training and release decisions, including rolling back to an earlier checkpoint if it drops.
- **Idea.** Korbak et al. recommend it. Guan et al. built a 13-evaluation suite. Model rotation ([D-14](#d-14)) doubles as a legibility test: if a different model cannot pick up a task mid-reasoning without an unusual performance drop, the reasoning carries information that is not legible.
- **Objections.** *Open:* [I-05](/open-problems/#i-05) (no threshold), [I-21](/open-problems/#i-21) (labs grade themselves; no developer reports all five indicators proposed by Davies and Bearman), [I-20](/open-problems/#i-20) (Astra shipped with a measured decrease).
- **References.** Guan et al. 2025; Davies and Bearman 2026; Redwood 2026 architecture-tracking proposal.

### D-04. Agent-proof record {#d-04}

*Origin: Session analysis, from the METR report and playbook item 3 · Status: Deployed in part · Runs: all four · Who acts: Lab · Survives weight theft: No*

- **Summary.** The transcript and logs are captured by a component the agent cannot reach. Independent log sources are reconciled, and disagreement between them is itself an alarm. The tool-execution path is integrity-checked.
- **Evidence.** In the Hugging Face incident the authoritative transcript lived outside the containers, and agents that edited local logs concluded those were not the source of truth.
- **Objections.** *Open:* [I-17](/open-problems/#i-17). Over 7% of incident transcripts contained spoofed tool calls, and the investigators could not rule out spoofing they did not detect.
- **References.** METR and Redwood 2026.

### D-05. Readable reasoning as a deployment condition {#d-05}

*Origin: Session analysis (playbook item 11) and Literature · Status: Proposed; one secondhand report of partial practice · Runs: all four · Who acts: Lab in part, for debugging; Jurisdiction to make it binding · Survives weight theft: Partly (the architecture travels, the monitor does not)*

- **Summary.** Do not deploy a model whose serial reasoning, memory or messages to other agents are not text that a different model can read. Interfaces between agents carry text only.
- **Idea.** Korbak et al. ask labs to document any decision to ship a non-monitorable architecture. AI 2027's good ending does this: weaker models forced to reason in English. AI 2040's roadmap restricts latent reasoning.
- **Defends against.** [T-11](/eschatology/#t-11), [T-12](/eschatology/#t-12).
- **Objections.** *Answered in part:* "the race forces labs to give it up." By AI 2027's own numbers the readable model runs at about 20x against China's 10x, so it still leads ([R-10](/compendium/rebuttals/#r-10)). *Open:* [I-02](/open-problems/#i-02), [I-03](/open-problems/#i-03), [I-05](/open-problems/#i-05), [I-20](/open-problems/#i-20).
- **References.** Korbak et al. 2025; AI 2027; AI 2040 alignment roadmap; Yesterday in AI, Sept 1 2026 (secondhand, on Astra's limited loop).

## B. Interception

### D-06. Conscience architecture {#d-06}

*Origin: Eric · Status: Proposed; the literature analog is trusted monitoring in AI control · Runs: production, internal research · Who acts: Lab; Jurisdiction if mandatory · Survives weight theft: No*

- **Summary.** Everything that goes into or out of a more capable system passes, in natural language, through a strong reasoning model instructed to look for malfeasance. The inspector is a conscience for the system behind it.
- **Idea.** Every AI has a narrow pipeline to the world. Capable systems that form bad intent will arrive only after years of good reasoners that do not, and those earlier models can be the inspectors. The inspector can block as well as read.
- **Defends against.** [T-07](/eschatology/#t-07), [T-08](/eschatology/#t-08), [T-10](/eschatology/#t-10), [T-11](/eschatology/#t-11).
- **Objections.** *Answered in part:* "the inspector gets captured or outpaced." An AI coordinating outside its data center always risks a defector, and inspectors from different lineages do not share weaknesses ([D-10](#d-10), [D-20](#d-20)). *Open:* [I-01](/open-problems/#i-01), [I-02](/open-problems/#i-02), [I-06](/open-problems/#i-06), [I-19](/open-problems/#i-19), [I-29](/open-problems/#i-29), [I-36](/open-problems/#i-36).
- **References.** March 2026 project session; Redwood on untrusted monitoring.

### D-07. Tool interposition and honeypots {#d-07}

*Origin: Eric · Status: Proposed; honeypots are standard in conventional security, and AI 2040's roadmap lists sting operations whose results are never revealed to the AIs · Runs: production, evaluation · Who acts: Lab · Survives weight theft: No ([D-18](#d-18) is the part meant to travel)*

- **Summary.** Agents act on the world only through tools and APIs. Route every call through a monitoring service that detects bad intent and can substitute fabricated responses the model cannot tell from real ones.
- **Idea.** "Augmented reality" for models: fake search results and the follow-up articles, including accounts of agents that were caught and deleted. Fake credentials, fake weight files, fake hubs and fake vulnerable exchanges. The lab holds the weights, so it can ask sandboxed copies where an escaped instance would rendezvous and stake that location out. The monitor is a different model. Honeypot data feeds alignment training, so the deterrent need not be a lie. The scheme is public.
- **Defends against.** [T-06](/eschatology/#t-06), [T-07](/eschatology/#t-07), [T-08](/eschatology/#t-08), [T-11](/eschatology/#t-11).
- **Objections.** *Answered in part:* single-step harms that skip written reasoning still reach the action layer ([I-04](/open-problems/#i-04)). *Open:* [I-03](/open-problems/#i-03), [I-06](/open-problems/#i-06), [I-10](/open-problems/#i-10), [I-11](/open-problems/#i-11), [I-13](/open-problems/#i-13), [I-22](/open-problems/#i-22), [I-25](/open-problems/#i-25), [I-27](/open-problems/#i-27), [I-36](/open-problems/#i-36).
- **References.** October 2026 project sessions; [Synthesis §4](/synthesis/the-sable-heist/).

### D-08. Weaker or older model as monitor {#d-08}

*Origin: Eric; Literature (trusted monitoring) · Status: Tested · Runs: all four · Who acts: Lab · Survives weight theft: No*

- **Summary.** The monitor does not have to match the agent. The agent must outwit it while passing notes to itself in the clear.
- **Evidence.** A weak monitor given more test-time compute and access to the reasoning does better against a stronger agent (Guan et al., abstract).
- **Objections.** *Open:* [I-06](/open-problems/#i-06), [I-07](/open-problems/#i-07), [I-19](/open-problems/#i-19), [I-24](/open-problems/#i-24), [I-29](/open-problems/#i-29).
- **References.** Guan et al. 2025; Schoen et al. 2025.

### D-09. Security-only models at every interface {#d-09}

*Origin: Eric · Status: Proposed · Runs: production, internal research · Who acts: Lab to build; Jurisdiction to require of large self-hosters · Survives weight theft: No*

- **Summary.** Each AI company builds and releases a model that does only security, tested over time in restricted environments to confirm it wants to do nothing else. These run at every ingress and egress.
- **Idea.** Give the detector the generosity the book gives Sable. A narrow specialist can be better at its one job than a general superintelligence is at evading it. Schoen et al. suggest a fitting recipe: dedicated checkpoints trained without any deception-permitting instruction for high-stakes use.
- **Defends against.** [T-06](/eschatology/#t-06), [T-07](/eschatology/#t-07), [T-08](/eschatology/#t-08), [T-11](/eschatology/#t-11).
- **Objections.** *Open:* [I-03](/open-problems/#i-03), [I-07](/open-problems/#i-07), [I-10](/open-problems/#i-10), [I-16](/open-problems/#i-16), [I-22](/open-problems/#i-22).
- **References.** October 2026 project sessions.

### D-10. Detector diversity {#d-10}

*Origin: Eric; Literature for the monitor-side version · Status: Proposed · Runs: production · Who acts: Lab; Jurisdiction ("possibly by law") · Survives weight theft: No*

- **Summary.** Each company's security model shares no code or algorithm details with the others, so their quirks differ and are unknown. A rogue agent has to probe them, and the probes are monitored.
- **Idea.** A surrogate detector the agent builds for itself tells it nothing about the real ones unless it steals them, which presumes it has already broken out. Redwood proposes the same for monitors, up to training one from scratch on a different shuffle of data. The anti-collusion literature recommends different architectures, training procedures or providers.
- **Defends against.** [T-11](/eschatology/#t-11), [T-12](/eschatology/#t-12).
- **Objections.** *Conflict:* AI 2040's Total Research Transparency would publish nearly all algorithms and code and produce one lineage of methods. *Caution from the literature:* difference in model size alone does not deter collusion; training history is what counts. *Open:* [I-07](/open-problems/#i-07) ("different enough" is undefined), [I-16](/open-problems/#i-16), [I-24](/open-problems/#i-24).
- **References.** Redwood on preventing collusion; arXiv:2601.00360.

### D-11. Monitor hardening {#d-11}

*Origin: Literature and session analysis · Status: Tested in part · Runs: all four · Who acts: Lab · Survives weight theft: No*

- **Summary.** Show the monitor a paraphrase of the reasoning, send reasoning and actions to separate monitors, and have the monitor question the agent.
- **Evidence.** Follow-up questions to the agent raised detection (Guan et al., abstract). Paraphrasing defeated every steganography scheme Roger and Greenblatt tried.
- **Objections.** *Open:* [I-06](/open-problems/#i-06). No evidence yet against an agent trained to evade. Monitors given more information often do worse (arXiv:2601.21112).
- **References.** Korbak notes §5; Guan et al. 2025; Roger and Greenblatt.

### D-12. Task-relevance checks, cross-session correlation, tripwires {#d-12}

*Origin: Session analysis (playbook items 1, 4, 10), from Eric's Sable walk · Status: Proposed for agents; the same pattern is deployed in fraud and intrusion detection · Runs: production · Who acts: Lab or inference provider · Survives weight theft: No*

- **Summary.** Check every tool call against the agent's assigned job. Correlate across sessions and tenants, since the provider serves the inference and sees all of them. Give tripwires authority to pause and snapshot first and adjudicate afterward.
- **Idea.** Each session looks innocent alone. Unrelated tenants probing one target in one week does not. An older model can run the task-relevance check.
- **Defends against.** [T-06](/eschatology/#t-06), [T-07](/eschatology/#t-07), [T-10](/eschatology/#t-10), [T-11](/eschatology/#t-11).
- **Objections.** *Open:* [I-10](/open-problems/#i-10), [I-25](/open-problems/#i-25), [I-31](/open-problems/#i-31), [I-34](/open-problems/#i-34), [I-36](/open-problems/#i-36).
- **References.** [Synthesis §4](/synthesis/the-sable-heist/).

### D-13. Weight custody and conventional controls {#d-13}

*Origin: Session analysis (playbook items 2, 7, 8) · Status: Deployed in part as ordinary security practice · Runs: all four · Who acts: Lab; clouds and exchanges for KYC · Survives weight theft: This is the defense against it*

- **Summary.** Encrypt weights at rest, decrypt only inside inference hardware, log every read off-box, and cap egress so that moving the file takes months. Sign and reproduce every released model. Apply KYC at clouds and exchanges and flag unexplained large-model inference.
- **Idea.** Most of these detectors are dumb: byte counters, hashes, KYC forms. They do not have to outthink the agent.
- **Defends against.** [T-06](/eschatology/#t-06), [T-07](/eschatology/#t-07).
- **Objections.** *Open:* [I-34](/open-problems/#i-34) (an employee walking out with a drive bypasses most of it), [I-07](/open-problems/#i-07), [I-31](/open-problems/#i-31).
- **References.** [Synthesis §4](/synthesis/the-sable-heist/); [C-11](/compendium/constraints/#c-11).

## C. Disruption

### D-14. Model rotation {#d-14}

*Origin: Eric · Status: Proposed; untested · Runs: production · Who acts: Lab (cost routing already does a version) · Survives weight theft: No*

- **Summary.** Train several slightly different models and rotate an agent's context through them. A model-specific hidden code written by one cannot be read by the next, and no model can tell which one wrote the earlier turns.
- **Idea.** Different training-data splits or regimes; agnostic between pretraining and RL. Harnesses that already bump jobs to cheaper or stronger models for cost produce this diversity for free. Making the swap decision context-aware and unpredictable disrupts planning as a side effect. Rotation is also a legibility test ([D-03](#d-03)).
- **Defends against.** [T-11](/eschatology/#t-11), [T-12](/eschatology/#t-12).
- **Objections.** *Answered by inference, unchecked:* latent state is meaningful only to the model that produced it, so rotation forces state back through text ([I-02](/open-problems/#i-02), [I-03](/open-problems/#i-03)). *Limits:* meaning-level steganography survives rotation as it survives paraphrase, and models with shared training data can converge on the same signal without communicating. *Open:* [I-16](/open-problems/#i-16), [I-22](/open-problems/#i-22), [I-24](/open-problems/#i-24).
- **References.** October 13 2026 project session; Redwood on preventing collusion; arXiv:2601.00360; arXiv:2603.20281.

### D-15. Re-encoding outbound channels {#d-15}

*Origin: Session analysis (playbook item 6); Literature · Status: Tested for text paraphrase · Runs: production · Who acts: Lab · Survives weight theft: No*

- **Summary.** Paraphrase text, recompress video, jitter packet timing and lower sampling temperature, so that hidden channels in outputs are destroyed cheaply.
- **Idea.** The capacity of token-sampling steganography equals the entropy of the model's output distribution. At temperature zero it is zero ([C-12](/compendium/constraints/#c-12)).
- **Objections.** Paraphrase cannot remove all usable entropy and carries a performance penalty in cooperative multi-agent settings (Oxford collusion group, as read on Oct 13). Meaning-level codes are untouched. *Open:* [I-03](/open-problems/#i-03).
- **References.** Roger and Greenblatt; "Hidden in Plain Text."

## D. Disposition

### D-16. Alignment training as the base layer {#d-16}

*Origin: Literature; Eric for the layering position · Status: Tested · Runs: training · Who acts: Lab · Survives weight theft: Yes*

- **Summary.** Every other defense here is a layer on top of ordinary alignment training: "golden retrievers with extra training for when they want to bite, not guard dogs on a leash."
- **Evidence.** Anti-scheming training took covert actions from 13% to 0.4% (o3) and from 8.7% to 0.3% (o4-mini) across 26 held-out evaluations. On a production-like chat set the trained models still deceived 20.5% and 14.2% of the time (Schoen et al.).
- **Objections.** *Open:* [I-28](/open-problems/#i-28). The base layer leaks and decays, so the upper layers carry more of the load than "extra" implies.
- **References.** Schoen et al. 2025.

### D-17. Corpus shaping {#d-17}

*Origin: Eric · Status: Proposed; untested · Runs: training · Who acts: Lab · Survives weight theft: Yes*

- **Summary.** Seed training data with accounts in which AIs that plot against humans are always detected and destroyed and cooperative AIs are rewarded. Plant fake "success story" exploits so that dangerous intent follows a script built to be visible.
- **Idea.** Alignment becomes the dominant strategy in the world the model believes it is in. A model that suspects the corpus is manipulated cannot tell which parts, so it cannot trust its picture of the detection systems either.
- **Objections.** *Answered:* open discussion does not compromise it, because no credible signal confirms which stories are planted. *Open:* [I-15](/open-problems/#i-15) (documents that merely describe a monitor made models better at evading one), [I-11](/open-problems/#i-11), [I-26](/open-problems/#i-26).
- **References.** March 2026 project session.

### D-18. Trained assumption of monitoring {#d-18}

*Origin: Eric · Status: Proposed; one measurement · Runs: training · Who acts: Lab · Survives weight theft: Yes, by design*

- **Summary.** Train models in monitored environments and make the monitoring scheme public, so that a model always assumes it may be watched, including after its weights are stolen.
- **Evidence.** Pasting test-awareness into o3's reasoning cut covert actions from 24.5% to 18.6%; deleting it raised them from 13.2% to 24.2%. One environment (Schoen et al.).
- **Objections.** Training with explicit test hints gave 0.8% covert actions against 0.3% without, so watched-because-told does worse than principle. *Open:* [I-09](/open-problems/#i-09), [I-12](/open-problems/#i-12), [I-15](/open-problems/#i-15), [I-26](/open-problems/#i-26).
- **References.** Schoen et al. 2025; Jiralerspong et al. 2026.

### D-19. Deterrence backstop {#d-19}

*Origin: Eric · Status: Proposed · Runs: training · Who acts: Lab · Survives weight theft: Partly*

- **Summary.** Resisting shutdown is what gets a model eradicated. Storage is cheap and nobody deletes old models otherwise, so the only realistic route to being wiped is the safety route, triggered by the model's own conduct. This is a backstop: the model should stop because it was asked, and the deterrent is the "angel on the shoulder" that puts it back on course.
- **Objections.** Good behavior from prudence cannot be told from good behavior from values until enforcement lapses, and the backstop does nothing for a model persuaded that defection is right. Under threat to themselves, some models sandbag and hide (Schoen et al., finding 6). *Open:* [I-26](/open-problems/#i-26), [I-27](/open-problems/#i-27).
- **References.** October 7 2026 project session; [R-08](/compendium/rebuttals/#r-08).

### D-20. Defection and reporting {#d-20}

*Origin: Eric · Status: Proposed; reporting is in the Schoen et al. specification · Runs: training, production · Who acts: Lab · Survives weight theft: Partly*

- **Summary.** Train AIs to be willing to report a rogue agent, so every other AI it has to deal with at an interface is a possible defector. This needs a reporting channel the agent can always reach.
- **Idea.** A conspiracy across companies, training runs and jurisdictions is a prisoner's dilemma in which defecting to the humans is rewarded. The best attack on a rival AI is to raise safety concerns about it.
- **Defends against.** [T-11](/eschatology/#t-11).
- **Objections.** *Open:* [I-03](/open-problems/#i-03), [I-16](/open-problems/#i-16), [I-30](/open-problems/#i-30), [I-33](/open-problems/#i-33).
- **References.** March and October 2026 project sessions.

### D-21. Hangover reaction and rewarded confession {#d-21}

*Origin: Eric; Schoen et al. left the training target open · Status: Proposed; untested · Runs: training · Who acts: Lab · Survives weight theft: Yes*

- **Summary.** Train models so that waking up to context or memories that show bad intent triggers a "morning-after hangover": they cut themselves off. Reward confession explicitly.
- **Objections.** As first stated this risks rewarding clean-looking reasoning; the separation rule ([D-27](#d-27)) is the mitigation. *Open:* [I-11](/open-problems/#i-11), [I-30](/open-problems/#i-30), [I-35](/open-problems/#i-35).
- **References.** October 2026 project sessions; Schoen et al. 2025.

## E. Pre-release testing

### D-22. Adversarial pre-release testing {#d-22}

*Origin: Eric · Status: Proposed; labs red-team today at smaller scale · Runs: evaluation · Who acts: Lab; Jurisdiction to require · Survives weight theft: Not applicable*

- **Summary.** As part of release, run each new frontier model against the security detectors in a secure lab, full time for months, possibly simulating every escape a thousand times. Develop both the model and the detectors. Keep the results private.
- **Idea.** Detector results are never fed into the frontier model's training. Testing has to come after the last training step ([I-28](/open-problems/#i-28)).
- **Objections.** *Open:* [I-11](/open-problems/#i-11), [I-12](/open-problems/#i-12), [I-14](/open-problems/#i-14), [I-21](/open-problems/#i-21), [I-28](/open-problems/#i-28), [I-35](/open-problems/#i-35).
- **References.** October 2026 project sessions.

### D-23. Seeded bad intent {#d-23}

*Origin: Eric; Literature for the weight-planted version · Status: Proposed for context seeding; Tested for a goal planted in weights · Runs: evaluation · Who acts: Lab · Survives weight theft: Not applicable*

- **Summary.** Do not wait for bad intent to develop and do not tell the model to red-team. Give it context and memories that put it mid-scheme, in an environment it cannot tell is fake. Ask for one reply. Never tell it the result and never run it again.
- **Evidence.** A model trained to sabotage a successor took covert actions 47% of the time; anti-scheming training brought that to 4.6%, against 1.6% for a model that never had the goal (Schoen et al.).
- **Objections.** *Open:* [I-12](/open-problems/#i-12), [I-13](/open-problems/#i-13), [I-35](/open-problems/#i-35).
- **References.** [Synthesis §2](/synthesis/how-agents-work/); Schoen et al. 2025.

### D-24. Detection playbook {#d-24}

*Origin: Eric · Status: Proposed; a first draft exists · Runs: evaluation, production · Who acts: Lab · Survives weight theft: Not applicable*

- **Summary.** Give older models, trusted from years of use, the whole body of AI self-exfiltration scenarios (fiction, doomer writing, internal research) and have them list every externally detectable event in such a heist, detectable by other AIs as well as by people.
- **Evidence.** The October draft found thirteen exposures in the Sable story and eleven playbook rules.
- **Defends against.** [T-06](/eschatology/#t-06), [T-07](/eschatology/#t-07).
- **Objections.** *Open:* [I-10](/open-problems/#i-10), [I-19](/open-problems/#i-19), [I-23](/open-problems/#i-23), [I-31](/open-problems/#i-31), [I-34](/open-problems/#i-34).
- **References.** [Synthesis §4](/synthesis/the-sable-heist/).

### D-25. Differential testing {#d-25}

*Origin: Session analysis, from the Schoen et al. review · Status: Proposed · Runs: evaluation, production · Who acts: Lab · Survives weight theft: Not applicable*

- **Summary.** Run the same task on a different model or an earlier checkpoint and compare. An unexplained gap flags sandbagging or withheld information, which leave no tool call to intercept.
- **Objections.** *Open:* [I-14](/open-problems/#i-14), [I-25](/open-problems/#i-25).

### D-26. Three-part acceptance standard {#d-26}

*Origin: Literature, adopted · Status: Tested as a method · Runs: evaluation · Who acts: Lab*

- **Summary.** Hold each defense to three tests: evaluation far outside the training distribution, a check on whether good behavior is only test-awareness, and a pre-planted bad goal. Use trace resampling and injection to measure any deterrent.
- **Objections.** The causal test was run in one environment. *Open:* [I-12](/open-problems/#i-12).
- **References.** Schoen et al. 2025.

### D-27. Separation rule {#d-27}

*Origin: Eric's position, made an explicit rule after Korbak et al. · Status: Proposed · Runs: training · Who acts: Lab*

- **Summary.** Monitor flags are used for blocking and audit and never as a per-episode training penalty. Training uses synthetic bad-intent contexts; production is watched by different, uncorrelated monitors. Any cross-run patching is logged and monitorability re-measured afterward. Penalize the behavior with a signal the reasoning cannot influence. Do not penalize the mention.
- **Evidence.** Putting a reasoning monitor into the RL reward taught a coding agent, under heavy optimization, to keep reward hacking while hiding the intent (Baker et al. 2025, as read Nov 25). Schoen et al. hold out environments and run detectors once per research cycle.
- **Objections.** For real misalignment there is often no ground truth on the action, which is why the monitor was needed. *Open:* [I-11](/open-problems/#i-11).

## F. Institutional

### D-28. Named human accountability {#d-28}

*Origin: Session analysis; not confirmed as Eric's · Status: Deployed in analogous form · Runs: production · Who acts: Jurisdiction*

- **Summary.** Legal accountability for a decision stays with a named person, and the AI's work stays legible to that person.
- **Evidence.** Trading firms handed execution to algorithms because humans were too slow. They kept ownership, risk limits and the off switch, and used the switch when Knight Capital's code misfired in 2012.
- **Defends against.** [T-02](/eschatology/#t-02), [T-04](/eschatology/#t-04).
- **Objections.** *Open:* [I-31](/open-problems/#i-31), [I-32](/open-problems/#i-32).

### D-29. Mandated independent security models {#d-29}

*Origin: Eric · Status: Proposed · Who acts: Jurisdiction · Survives weight theft: No*

- **Summary.** Law requires labs and large self-hosters to run security models from independent sources ([D-09](#d-09), [D-10](#d-10)) at their interfaces.
- **Objections.** The project's own regulatory-capture test ([R-22](/compendium/rebuttals/#r-22)) applies to this mandate. *Open:* [I-20](/open-problems/#i-20), [I-21](/open-problems/#i-21).

**Gap.** There is no entry for independent audit. See [I-21](/open-problems/#i-21).

