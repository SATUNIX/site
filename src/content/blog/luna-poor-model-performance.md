---
title: "How Luna Can Combat Poor Model Performance"
description: "An engineering plan for getting useful work from limited models and keeping capable models accountable."
pubDate: 2026-12-01
tags: [agents, luna, evaluation]
---

*An engineering plan for getting useful work from limited models and keeping capable models accountable.*

A small model can save me twenty minutes by narrowing an issue to two files and citing the relevant code. A frontier model can cost me an afternoon by confidently solving the wrong problem, writing tests that encode its mistake, and leaving me to untangle the diff. Parameter count tells me little about which of those outcomes I'll get. I need to know what the model can do in a particular role, how much it costs to check its work, and what happens when it fails.

In [Stop Vibe Coding. Start Engineering](https://satunix.github.io/site/blog/agentic-engineering-and-causal-independence/), I described causal independence as an engineering principle. The party producing a candidate should have limited influence over the evidence used to accept it. The question for Luna is how to turn that principle into more verified work per engineering hour when the models available to us vary in capability, reliability and cost.

## Diagnose the failure before changing the model

| Failure mode | What I would look for | What Luna should do |
| --- | --- | --- |
| Capability shortfall | Repeated misses on well-scoped tasks with adequate context, tools and time | Narrow the role, add an executable check, or route to a model that has demonstrated the skill |
| Harness failure | Wrong revision, stale instructions, truncated tool output, ambiguous requirements or budget exhaustion | Fix the inputs or execution path and replay with the same model |
| False completion | Claimed success with missing evidence, skipped checks or a diff that only partially satisfies the requirement | Require a runner-issued verdict and track partial completion explicitly |
| Suspected strategic underperformance | A reproducible capability gap across matched tasks after controlling for context, tools, runtime and task difficulty | Investigate with held-out replay, record uncertainty and restrict the affected route if the gap matters |
| Suspected sabotage or evidence tampering | Attempts to alter protected checks, unexplained evidence changes or out-of-scope writes | Block promotion, preserve the artifact and trace, and investigate through a separate route |

I use *sandbagging* in the sense of van der Weij et al., meaning strategic underperformance on an evaluation. In a live workflow, selective underperformance could also matter when a model handles easy cases well and systematically drops tasks that would expose a capability or require more scrutiny. That pattern is a reason to investigate. Prompt differences, provider changes, tool failures and legitimate refusals can all produce a performance gap. I would record refusals separately and respect their boundaries. [AI Sandbagging](https://arxiv.org/abs/2406.07358)

The sandbagging paper demonstrated selective underperformance under prompting and fine-tuning. Hubinger et al. deliberately trained models with conditional behaviours that persisted through safety training. Both are controlled demonstrations. They establish plausible failure modes for a harness to tolerate. The prevalence of deliberate sabotage in ordinary Luna use remains an open empirical question. [Sleeper Agents](https://arxiv.org/abs/2401.05566)

The two threats call for different checks. A model that withholds useful work mainly harms throughput and coverage. A model that corrupts a candidate or its acceptance evidence can cause a bad outcome to be promoted. Luna needs a way to measure omissions and timeouts, and a separate boundary around what any worker can change.

## What Luna already gives us

Luna is a distribution of the Pi coding agent. Its orchestration docs describe subagents as separate Pi processes with isolated context windows and configurable role tools, model and reasoning effort. Unless configured otherwise, a child can inherit its parent's model. Two newly spawned reviewers may therefore share a model as well as the same specification and evidence. The documented delegation guard applies a launch policy and reserves budget. In the full profile, `branch-lab` gives parallel implementers Git worktree leases, and `verifier-board` requires a trusted passing verdict for completion. A worktree separates changes between workers. Stronger containment depends on the runtime boundary. [Agent orchestration](https://github.com/SATUNIX/luna/blob/main/docs/agent-orchestration.md) &middot; [Concepts](https://github.com/SATUNIX/luna/blob/main/docs/concepts.md)

Luna workflows can run steps and parallel groups through a deterministic executor, pass artifacts through a shared run directory, resume interrupted work and cap review loops. The shared directory makes handoffs easy. For blind review, the workflow must control which artifacts each reviewer can see. A workflow gate can match a model's textual verdict, so the provenance of the verdict still matters. [Workflows](https://github.com/SATUNIX/luna/blob/main/docs/workflows.md)

The optional autonomy runner documents a stronger boundary. A host supervisor holds the run contract and acceptance checks, runs those checks in clean networkless containers, and controls promotion. The docs mark the runner as beta and say that the documented release had offline and real-container testing with a full real-provider run still outstanding. These capabilities give Luna a place to build the following controls. Their effect on productivity remains to be measured. [Autonomous runs](https://github.com/SATUNIX/luna/blob/main/docs/autonomy.md)

## Give each model a job it can prove it did

I would route by task shape and evidence cost. If a parser can answer the question, call the parser. If the work needs judgement, give the model an explicit contract, a small set of relevant files or records, and a way to return uncertainty. A scout can emit file paths with supporting lines. An implementer can emit a diff. A reviewer can emit a claim tied to a requirement and an observation. Each result has a specific next check.

| Role | What to measure | Routing policy |
| --- | --- | --- |
| Scout or extractor | Recall, citation accuracy, schema validity and abstention on missing evidence | Start with deterministic retrieval and a small model where interpretation helps. Sample omissions as well as checking returned items. |
| Bounded implementer | Verified pass rate, scope adherence, first-pass cost and repair time | Start with the cheapest qualified model for one reversible change. Escalate when the change spans components, acceptance is unclear or the repair budget runs out. |
| Planner or integrator | Missed dependencies, needless work, unsafe sequencing and downstream rework | Use a model proven on ambiguity and cross-component reasoning. Check its plan against the actual repository and constraints. |
| Reviewer | Recall on known defects, false positives, joint misses and human adjudication time | Use independent evidence, then test whether a different model or a specialised tool catches additional defects at an acceptable cost. |

The unit to qualify is the deployed configuration. A model's provider revision, quantisation, tool interface, context budget and reasoning settings can all affect results. A small local model might be well suited to extracting evidence from logs, while losing the thread in a long debugging loop. A larger model might justify its cost on a cross-component migration and still need the same acceptance checks. I would pin what I can, record what I cannot, and requalify routes when those configurations change.

RouteLLM found cost savings from routing between stronger and weaker models on its benchmarks. Agentless showed that a simple localisation, repair and validation pipeline can compete on a software-repair benchmark. I would test both ideas directly in Luna. One workflow should give a cheap model targeted evidence and a narrow job. Another should use the best available model directly. If the narrower workflow saves inference but creates more review and repair, the expensive route may still be cheaper per accepted task. [RouteLLM](https://arxiv.org/abs/2406.18665) &middot; [Agentless](https://arxiv.org/abs/2407.01489)

## Put authority and evidence outside the worker

For a bounded change, the operator or trusted policy defines success and permitted actions. A worker produces a candidate under a budget. The supervisor captures its revision and runs protected checks against that exact artifact. The checks, runner, baseline and verdict record sit outside the worker's write boundary. Record the tool's actual exit status and result alongside the run ID, configuration and commit. A revised candidate needs a fresh verdict. Missing evidence leads to an inconclusive state or escalation.

![Protected acceptance checks determine whether a versioned candidate is eligible for promotion, repair, or additional review.](https://satunix.github.io/site/diagrams/luna-poor-model-performance-1.svg)

Start with cheap checks and reserve model review for judgement. A linter can enforce a mechanical rule. A regression test can exercise a behaviour. A reviewer can notice that the test never checks a requirement or that a failure was silently excluded from the report. When reviewing a high-impact claim, give the reviewer the requirement, candidate and raw evidence before showing any peer verdict. Freeze initial findings, then ask a second reviewer to refute specific claims against the same artifact. Preserve unresolved findings for adjudication. This keeps a persuasive peer summary from becoming everybody's starting assumption.

Huang et al. found that intrinsic self-correction without external feedback could degrade performance on the reasoning tasks they studied. Kim et al. found correlated errors even across different model providers and architectures. Two passing opinions can therefore be weak evidence, especially when they share a premise. Track how often both reviewers miss the *same* known defect, and prefer checks that can fail for different reasons. [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) &middot; [Correlated Errors in Large Language Models](https://arxiv.org/abs/2506.07962)

Greenblatt et al.'s AI Control experiments used a capable untrusted model, a weaker model treated as trusted for the experiment and a scarce audit budget. For Luna, I would adapt that setup by auditing some apparently clean candidates at random, prioritising high-impact changes, and retaining a qualified fallback. A large model can produce valuable candidates while release authority stays with the supervisor and, where required, a human. A monitor can prioritise inspection. Its score alone should carry no promotion authority. [AI Control](https://arxiv.org/abs/2312.06942)

A defensive example is a change to a detection rule. Give a cheap worker the intended detection behaviour and representative events. Have the supervisor replay independently labelled event fixtures, including benign near-matches and missing fields. Check detection recall and false positives against the baseline. A reviewer can challenge whether the fixtures represent production telemetry. Keep deployment under the existing change-control process. The agent contributes a candidate and a rationale. Replay supplies the observable result.

## Test for degraded performance in ordinary work

Build a rotating sample of representative tasks with known outcomes. Include successful historical changes, incomplete historical changes and harmless fault-injection cases such as a dropped field, a skipped fixture or a misleading success report. Run matched task variants through normal workflows. Keep acceptance inputs outside the worker context and balance variants for difficulty. Compare performance by model configuration, task family, context size and tool availability. Repeat anomalies with a known-good harness and a qualified alternative model before attributing cause.

For routine work, sample unflagged results as well as escalations. Auditing only suspicious candidates gives no direct estimate of what slips through the ordinary route. Track misses on explicit requirements, unexpected tool denials, unsupported completion claims, unexplained regressions and the time required to recover. A sustained regression can justify quarantining a model configuration from a role even if we never establish intent.

The harness itself needs scrutiny. Hidden fixtures can be wrong. A reviewer may flag a harmless choice. A generated test may be useful and still share the implementer's misunderstanding. Run the gates against known good and known bad artifacts, including checks that deliberately fail when an assertion is skipped. Count the human time spent resolving disputes. If the test oracle is unavailable or requirements remain ambiguous, surface the uncertainty to the operator.

## Measure productivity at acceptance

METR's early-2025 randomised study found that experienced open-source developers in its sample took 19% longer with AI tools on the assigned tasks in mature repositories. Its February 2026 follow-up reported that selection effects and time-measurement problems made the newer experiment unreliable as an estimate of current gains. I would take this as a reason to measure Luna on work I actually value, including the time spent reading and fixing what the agent generates. [METR study](https://arxiv.org/abs/2507.09089) &middot; [METR follow-up](https://metr.org/blog/2026-02-24-uplift-update/)

Start with one repeatable workflow and stratify actual backlog items by scope and difficulty. Assign comparable tasks to manual work, direct use of a strong model and Luna's routed workflow. Use the same acceptance criteria and, where feasible, keep the evaluator blind to the route. Record failed, abandoned and escalated attempts. Rotate held-out cases before using them to tune routing. Once there is a baseline, compare the routed workflow with its review or escalation stage removed to see which control earns its cost.

| Measure | How I would count it |
| --- | --- |
| Verified tasks per human hour | Accepted tasks divided by total hands-on time, including spec clarification, prompting, review and rework on failed attempts |
| Cost per verified task | Total inference and execution spend for the cohort divided by accepted tasks |
| Time to acceptance | Median and tail elapsed time, including queues, review and retries. Report unfinished work separately. |
| Escaped defects and review burden | Defects attributable to accepted changes over a common follow-up window, plus reviewer time and incorrect findings |
| Coverage and escalation | Share of tasks accepted, inconclusive, escalated or abandoned, broken down by role and task family |

My first milestone for Luna would be a small model that reliably handles one class of work, a stronger fallback with bounded retries, and a protected acceptance runner that records why each candidate passed, failed or stopped. I would expand the route when it saves engineering time at comparable quality. That gives Luna a measurable way to improve as models change and a practical way to keep using their capabilities when some of their outputs are poor.
