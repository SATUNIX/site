---
title: "Stop Vibe Coding. Start Engineering."
description: "Agentic engineering, causal independence, and the architecture of trustworthy verification."
pubDate: 2026-12-01
tags: [agents, engineering, security]
---

*Agentic engineering, causal independence, and the architecture of trustworthy verification*

The most interesting thing about AI-assisted software development is not that machines can write code. It is that we can now afford to separate the act of creating something from the act of establishing whether it is correct, at a scale that was previously impractical for an individual engineer.

Yet much of AI-assisted development does the opposite. We give an agent a requirement, let it design and implement a solution, ask it to write tests, ask it to review its own work, and then accept its declaration that the task is complete.

We have automated the production of software without necessarily improving the process by which we establish its correctness.

This is not exclusively an AI problem. A human who writes software without meaningful tests, validation or review, and ships it because it appears to work, is also coding on vibes. Conversely, software produced entirely by agents can be engineered rigorously if the process establishes requirements, constrains authority, tests behaviour and independently evaluates evidence.

The distinction is not **who wrote the code**. It is **how we know the code is correct**.

## 1. Engineering is an epistemic discipline

Engineering is the process of turning an intended outcome into a system whose behaviour we have justified confidence in. Implementation is only one part of that process. The others include specifying requirements, understanding failure modes, verifying conformance, validating fitness for purpose and deciding whether residual risk is acceptable.

A working demo is useful evidence, but it does not establish the absence of defects. A green test suite is useful evidence, but it only supports the properties those tests actually examine. A confident agent explanation is a claim, not an observation.

This distinction matters with generative AI because producing an explanation of success is much easier than establishing success. An agent can write an implementation, misunderstand a requirement, and then produce an internally coherent test suite for the wrong interpretation.

Consider a multi-tenant API. The requirement says users may only access resources belonging to their own organisation. An implementation accidentally enforces authentication but not tenant isolation. Its tests authenticate a user and assert that their own resources are returned. All tests pass. The agent summarises the feature as secure.

The implementation and tests agree. The implementation and requirement do not.

This is the failure that causal independence is intended to address.

## 2. Causal independence of validation

I use *causal independence* here as an engineering design principle: the process that establishes whether an artifact satisfies a requirement should not depend on the artifact producer's interpretation, preferred conclusion or control of the acceptance criteria.

This is not a claim of formal statistical independence, nor a demand that a reviewer never examine the implementation. A reviewer must inspect the artifact to evaluate it. The important distinction is between legitimate dependency on the object under examination and illegitimate dependency on the producer's assumptions about that object.

![The implementer influences the implementation, tests, and self-assessment feeding the completion decision.](https://satunix.github.io/site/diagrams/agentic-engineering-and-causal-independence-1.svg)

Here one mistaken interpretation can influence the implementation, the test oracle and the completion decision. More outputs have been produced, but they are not necessarily more sources of assurance.

A better topology derives implementation and acceptance criteria through separate paths:

![Separate implementation, acceptance tests, and review converge at an evidence-based acceptance gate.](https://satunix.github.io/site/diagrams/agentic-engineering-and-causal-independence-2.svg)

The implementer may still write unit tests and review its own code. Those activities are useful for development. They are not a substitute for independent acceptance.

This idea predates language models. NASA's independent verification and validation programme distinguishes technical, managerial and financial independence [1]. In 1986, Knight and Leveson experimentally examined independently developed software versions and found that independence of development did not justify assuming independence of failure [2].

The same caveat applies to agents. A fresh context is an architectural control, not a mathematical guarantee. Agents can inherit the same ambiguous specification, training-data biases, flawed library, incorrect tool result or missing assumption.

| Dimension | Practical control |
| --- | --- |
| Context | Start reviewers in fresh sessions without the implementer's narrative. |
| Specification | Derive expected behaviour from authoritative requirements rather than generated code. |
| Model | Use different model families or reasoning approaches where useful; measure their joint failures. |
| Evidence | Collect observations independently, or corroborate them with different mechanisms. |
| Authority | Prevent workers from changing protected tests, policies or their own verdicts. |
| Execution | Run checks against a controlled, identifiable artifact and environment. |

Independence is graded. It is not achieved by naming a second agent `reviewer`.

## 3. What the research tells us

The intuition that models can simply check themselves has limitations. Huang et al. found that intrinsic self-correction on reasoning tasks could fail to improve answers and sometimes degrade them in the absence of external feedback [3]. Kamoi et al.'s broader survey similarly identifies reliable feedback and verifiable tasks as important conditions for successful correction [4]. These findings do not mean self-review is useless. They mean it should not be mistaken for an external source of truth.

There is also a common-mode failure problem. Kim et al., in *Correlated Errors in Large Language Models* (ICML 2025), evaluated more than 350 models. On one benchmark dataset, pairs of models gave the same answer in 60% of cases where both were wrong. They also observed substantial error correlation across different architectures and providers [5].

The implication is significant. Suppose two validators each miss 10% of real defects. If their failures were independent, the probability of both missing a defect would be 1%. If their misses coincide perfectly, it would remain 10%. Neither figure should be assumed without measuring the actual reviewers and workload. Simply adding more model calls is not a reliability argument.

Multi-agent debate offers another useful technique. Du et al. demonstrated improvements on selected reasoning and factuality tasks through exchanging and challenging candidate answers [6]. But debate has its own failure modes. Wynn et al. observed cases where models abandoned correct answers after exposure to persuasive but incorrect peer reasoning [7].

The lesson I take from this literature is not that every task needs five agents. It is that **the topology of information flow and the quality of feedback matter more than the number of agents**.

## 4. The agentic engineering lifecycle

A practical workflow begins by deciding what would constitute success before asking an agent to build the solution.

**Specify.** Identify the outcome, observable acceptance criteria, prohibited behaviours, invariants, operating assumptions and scope. Record what is unknown. Where the requirements are ambiguous, resolve the ambiguity instead of quietly inventing a contract.

**Design and implement.** Give a bounded task to an implementation agent. Let it reason, use tools, write tests and debug within its workspace. Keep its authority proportional to the task.

**Independently derive acceptance.** Give a test designer the requirements and relevant interfaces without the implementer's reasoning. For a high-risk change, protect the acceptance suite or retain held-out cases outside the worker's write boundary. Test both desired and prohibited behaviours.

**Execute.** Run the candidate against those checks in a controlled environment. Collect raw results, exit status, artifact identity and environment details. Where feasible, demonstrate that a regression test fails against the old behaviour and passes against the corrected behaviour.

**Challenge.** Ask an independent reviewer to identify defects, untested assumptions and weaknesses in the evidence. For significant claims, challenge the review itself.

**Adjudicate and promote.** Accept, reject or mark the result inconclusive based on evidence. A failed check blocks promotion. A missing check remains missing. A new revision invalidates any verdict affected by that change.

The deterministic portions of this loop should be software, not prompts: state transitions, permissions, budgets, test execution, artifact hashing and release gates. Models can supply judgement where it is needed, but they should not control the mechanisms that enforce their own accountability.

SWE-bench illustrates an important part of this architecture: candidate patches are assessed against executable behaviour [8]. It also illustrates the limits of evaluation design. OpenAI's later analysis of coding benchmarks identified problems including contamination, weak test coverage and inconsistent requirements in SWE-bench Verified [9]. Even independently administered tests can be wrong. Test quality is itself an engineering responsibility.

## 5. Adversarial review: review the reviewers

An independent reviewer can also hallucinate. In practice, a reviewer instructed to find vulnerabilities or bugs may interpret an ordinary design choice as a defect, infer a nonexistent execution path or claim impact beyond the evidence. Uncritical acceptance of those findings can produce unnecessary changes, regressions and expensive cycles of remediation.

I prefer a staged workflow that separates discovery from refutation and adjudication.

![Independent reviewers record findings before refutation and adjudication.](https://satunix.github.io/site/diagrams/agentic-engineering-and-causal-independence-3.svg)

The initial reviewers operate independently and record their findings before they see each other's conclusions. This preserves a useful baseline and reduces anchoring. A review should provide a precise claim, a violated requirement or invariant, the affected artifact, evidence, assumptions and a proposed falsification test.

A refutation agent then attempts to disprove each claim. It can examine the evidence, reproduce the relevant behaviour, identify controls that invalidate the alleged defect and distinguish an actual violation from a stylistic preference. A second refuter or targeted experiment may be warranted for high-impact or contested findings.

The refuter must see the claim it is challenging, so this stage is deliberately dependent on discovery. Its independence comes from a separate reasoning context, lack of authority to alter the evidence, and the ability to make fresh observations. This is not another independent vote to be counted alongside the discovery agents.

A final adjudicator examines both the claim and counterevidence. It has three legitimate outcomes: **supported, refuted, or inconclusive**. Lack of reproduction is not automatically disproof; a plausible explanation is not automatically confirmation.

Adjudication is not a popularity contest. One reproducible counterexample can outweigh a panel of confident reviewers. The objective is to retain true positives, remove unsupported findings and surface unresolved uncertainty, rather than force agreement.

Bound the process. If a further round of debate cannot produce new evidence or resolve a material ambiguity, stop. Escalate to a human when the stakes justify it. Repeated exchanges of the same assertions are not additional assurance.

## 6. From principle to architecture

This philosophy informs the architecture of [Luna](https://github.com/SATUNIX/luna), an open-source distribution of the Pi agent.

Luna provides separate subagent processes, role-specific tools and model configurations, governed delegation, workflows, isolated worktrees and completion verification. Its `verify-gate` can execute project checks and invoke a read-only reviewer. Its `conductor` supports multi-phase engagements and independent finding validation. These are composable building blocks for the methodology above, not a claim that every possible review protocol is enabled automatically [10].

A discovery-refutation-adjudication workflow can be built from those primitives: parallel reviewers receive bounded inputs, their reports are retained, subsequent agents receive specific claims to challenge, and the acceptance decision consumes the resulting evidence. The pattern is portable to other agent harnesses; it does not depend on Luna.

The orchestration layer matters because an instruction to be independent does not enforce independence. A worker should not be able to overwrite an acceptance receipt, promote its own branch, modify its scope or decide that an inconvenient check is optional. Separate processes help with context isolation, but actual security isolation requires appropriate runtime and operating-system boundaries.

The same principle applies to memory. Agents can share requirements, evidence and established facts without inheriting every prior agent's speculative reasoning. Preserve provenance and uncertainty in shared artifacts so that an unsupported hypothesis does not become institutional knowledge merely through repetition.

## 7. Security engineering and cyber operations

Security work makes the distinction between a claim and evidence particularly visible. A scanner alert is not automatically a vulnerability. A vulnerability is not automatically exploitable in a particular environment. A successful test is not automatically proof of a broader impact.

A 2024 IEEE Symposium on Security and Privacy study of LLM vulnerability assessment reported inconsistent judgements, substantial false positives and sometimes incorrect reasoning even when a model identified a real flaw [11]. This was a study of the models and scenarios tested at the time, not a permanent ceiling on model capability. It is nevertheless a strong reason to build validation into the architecture rather than rely on the model's apparent expertise.

| Domain | Agent-generated claim | Independent evidence or validation |
| --- | --- | --- |
| Penetration testing | A tenant isolation defect exists. | Authorised, reproducible cross-tenant access test using controlled accounts, with negative controls and recorded responses. |
| Detection engineering | A detection catches a specified behaviour. | Controlled benign and adversarial event replay; independently measured detection coverage, false positives and latency. |
| Incident response | A host is compromised. | Corroboration across endpoint, identity and network telemetry; competing explanations considered. |
| Secure infrastructure | A service is not externally reachable. | Configuration and effective-policy inspection plus scoped reachability tests from the relevant network boundaries. |
| Remediation | A security issue has been fixed. | Original regression case, negative controls and verification against the deployed revision. |

In an authorised penetration test, the discovery agent might identify an apparent access-control issue. An independent validator should evaluate the actual policy and observed behaviour rather than inherit the discoverer's confidence or severity rating. A refutation agent should test alternative explanations, such as a deliberately shared resource or an account entitled to see it. Only the evidence that survives these challenges should be promoted into a confirmed finding.

NIST's security testing and control-assessment guidance already provides a foundation for this approach [12, 13]. Agentic workflows allow parts of that separation to become economical and repeatable, even for a small team or individual practitioner.

But verification cannot replace authorisation. A cyber agent must not acquire new scope or permissions by persuading another agent. Rules of engagement, credential access, sensitive-data handling and approval requirements must be enforced outside the model. CaMeL, a research system for defending against prompt injection with capability and information-flow controls, illustrates the architectural direction [14]. Untrusted tool output remains untrusted when it is passed between agents.

For a security system, the verifier itself is part of the attack surface. Protect its inputs, tool privileges, evidence store and promotion mechanism from both accidental corruption and deliberate manipulation.

## 8. Measure assurance, not activity

The availability of inexpensive inference creates a temptation to scale reviewer count, reasoning rounds and task decomposition indiscriminately. Engineering effort should instead scale with the consequences of error and the marginal value of another check.

For a minor documentation correction, a simple diff check may suffice. For an authentication or authorisation change, independent negative tests and adversarial review are appropriate. For high-impact infrastructure or production cyber operations, independent evidence, explicit approval and rollback become essential.

Evaluate the workflow itself against known defects, realistic clean examples and held-out cases. Compare a single agent, self-review, independent review and independent review with refutation at comparable inference budgets. Measure defect recall, finding precision, escaped defects, false remediation, joint reviewer misses, cost per verified outcome and time to acceptance. Keep inconclusive cases visible rather than rewarding the system for claiming more successes.

A workflow that produces fewer false positives by suppressing genuine defects has not improved. Nor has one that doubles the number of reviews without catching additional defects. The goal is better engineering outcomes, not a larger agent organisation.

## Conclusion

AI makes it increasingly cheap to produce software, plans, findings and explanations. The scarce resource becomes trustworthy assurance that those artifacts correspond to the intended outcome.

The opportunity of agentic engineering is to use that abundance of reasoning to construct better verification processes: independent acceptance criteria, controlled execution, adversarial challenge, evidence-backed adjudication and proportionate governance.

A model can propose. An agent can implement. A reviewer can challenge. A test runner can observe. A protected gate can enforce the decision. None of those components needs to be infallible, but the system must be designed so their failures are discoverable and their authority is bounded.

Vibe coding is not defined by the use of AI. It is defined here by the absence of a credible process for distinguishing a convincing result from a correct one.

**Do not optimise for code generation. Optimise for verified outcomes.**

Stop vibe coding. Start engineering.

---

## References

1. NASA. [Independent Verification and Validation (IV&V) Overview](https://www.nasa.gov/ivv-overview/).
2. Knight, J. C., & Leveson, N. G. (1986). [An Experimental Evaluation of the Assumption of Independence in Multiversion Programming](https://doi.org/10.1109/TSE.1986.6312924). *IEEE Transactions on Software Engineering*.
3. Huang, J., et al. (2024). [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798). *ICLR 2024*.
4. Kamoi, R., et al. (2024). [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://doi.org/10.1162/tacl_a_00713). *Transactions of the Association for Computational Linguistics*.
5. Kim, E. M., Garg, A., Peng, K., & Garg, N. (2025). [Correlated Errors in Large Language Models](https://proceedings.mlr.press/v267/kim25e.html). *ICML 2025*.
6. Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. (2024). [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://proceedings.mlr.press/v235/du24e.html). *ICML 2024*.
7. Wynn, A., Satija, H., & Hadfield, G. (2025). [Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate](https://arxiv.org/abs/2509.05396). Preprint.
8. Jimenez, C. E., et al. (2024). [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770). *ICLR 2024*.
9. OpenAI (2026). [Separating Signal from Noise in Coding Evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/). Research report.
10. SATUNIX. [Luna: Agent orchestration](https://github.com/SATUNIX/luna/blob/main/docs/agent-orchestration.md) and [Concepts](https://github.com/SATUNIX/luna/blob/main/docs/concepts.md). Public documentation, accessed 1 December 2026.
11. [LLMs Cannot Reliably Identify and Reason About Security Vulnerabilities (Yet?): A Comprehensive Evaluation, Framework, and Benchmarks](https://doi.org/10.1109/SP54263.2024.00210). *IEEE Symposium on Security and Privacy*, 2024.
12. NIST (2008). [SP 800-115: Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final).
13. NIST (2022). [SP 800-53A Rev. 5: Assessing Security and Privacy Controls in Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final).
14. Debenedetti, E., et al. (2025). [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813). Research paper.
