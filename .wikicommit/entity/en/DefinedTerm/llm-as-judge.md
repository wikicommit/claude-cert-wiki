---
title: "LLM-as-judge"
type: "schema:DefinedTerm"
lang: en
tags: [evaluation]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf'
    hash: sha256:8393e9e3f8422b175d2e013cefa04a901e37f1c52520c1a7b79fb2de8e05c4f5
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:1c1bc243f892aff26f325c693e6ab7d0ff242dcd64cc496445f0e56aebdcf8f2
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "An evaluation approach in which a language model grades the outputs of a Claude application. Its verdicts are trustworthy only once they have been calibrated against human-labeled data."
---

LLM-as-judge is an evaluation approach in which a language model acts as the evaluator, scoring or comparing the outputs of a Claude application. The [[EducationalOccupationalCredential/claude-certified-developer-professional|Claude Certified Developer – Professional]] exam guide treats it as part of evaluation engineering, where judges sit inside evaluation pipelines and CI/CD gates that decide whether a prompt, model or agent change ships. The [[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]] exam guide also covers it, alongside rubric-based evaluation, under evaluation design and bias.

## What makes a judge trustworthy

The Developer – Professional guide's central point is that a judge's verdicts must be checked against human-labeled data before they are relied on. When analysing an evaluator's quality against that data, it names five things to examine: calibration, rubric design, bias and position effects (such as favouring whichever response is shown first, as in the example below), inter-rater reliability, and judge drift across model versions.

The Architect – Professional guide approaches the same problem from the symptom: an LLM-as-judge or rubric-based evaluation whose results disagree with human review. It asks candidates to pick the correction that addresses the bias responsible, and names four: position, verbosity, self-preference and judge drift. Position bias is the one in the Developer – Professional guide's example below, and judge drift appears in both guides; the Developer – Professional guide speaks of it across model versions.

## An example of a miscalibrated judge

The Developer – Professional guide's sample question describes a team that gates prompt releases with a pairwise judge, which compares each new response with the current production response and picks the better one. Every candidate prompt passes for weeks, yet users report no improvement. A sample of verdicts shows that the judge agrees with human raters on only a little over half the pairs and picks whichever response comes first far more often than the humans do.

That guide reads this as position bias combined with poor agreement with human labels, and its recommended first step has three parts: randomize or swap the order of the responses, measure agreement against the human-labeled set again, and take away the judge's gating authority until agreement is acceptable. It sets this against other responses that do not establish calibration — switching to absolute scoring on a fixed rubric, or to a larger judge model, may help later — and against lowering the pass threshold, which only makes an uncalibrated gate let more through.

## Where it is used

The Developer – Professional guide places calibrated LLM-as-judge pipelines alongside regression suites and CI/CD evaluation gates as the evaluation systems a Professional candidate engineers. Both Professional guides list calibrating a judge against human labels or human review among the competencies to practise.
