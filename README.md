# MJ Agentic Transformation Intelligence

![Original 54 skills for UiPath Autopilot. Examples show 3 excess invoice units, 25% decision drift and $1.50 per successful case.](assets/skills.gif)

**78 standalone skills for UiPath Autopilot** · [Quick start](#quick-start) · [Browse by task](#browse-by-task) · [Validation](#validation) · [MIT license](LICENSE)

Find invoice discrepancies, measure changes in agent decisions and estimate automation costs using your own records. Each skill is a single Markdown file. No Python installation or API key is required by the skills.

## Quick start

1. Open [Three-way match analysis](skills/mj-three-way-match-analysis/SKILL.md) and select **Download raw file**.
2. In a UiPath Studio Web project, choose **Autopilot → Settings → Skills → Import**. Select the downloaded `SKILL.md` and check that it’s enabled.
3. Start a new conversation and paste this synthetic example.

```text
Use mj-three-way-match-analysis for PO line 7.
Ordered 60 units. Received 52. Reversed 4. Previously billed 11.
The new invoice bills 40 units. Quantity tolerance is zero.
Show the available quantity, any excess and the next review step.
```

**Expected result** · 52 received − 4 reversed − 11 previously billed = **37 available**. The invoice exceeds that by **3 units**. Flag it for review.

Once you’ve tried the example, use redacted records and check the source evidence before acting. The skills provide analysis and recommendations. They do not post transactions or deploy robots.

[Download the full collection](https://github.com/MJ-Tech-Nexus/mj-agentic-transformation-intelligence/archive/refs/heads/main.zip) · [UiPath import guide](https://docs.uipath.com/autopilot/other/latest/user-guide/custom-skills)

## Browse by task

| I want to… | Category | Skills |
|---|---|---:|
| Find steps that require human judgment | [Transformation](#transformation) | 7 |
| Check drift, consistency and confidence | [Agent reliability](#agent-reliability) | 7 |
| Compare spend per successful transaction | [Cost optimization](#cost-optimization) | 8 |
| Discover duplicate workflows and shared dependencies | [Portfolio](#portfolio) | 8 |
| Forecast workload and backlog | [Operations](#operations) | 4 |
| Investigate supplier invoices and reconcile payments | [Finance](#finance) | 8 |
| Measure savings against the business case | [Value realization](#value-realization) | 6 |
| Check migration effort and business outcomes | [Migration](#migration) | 6 |
| Inspect agent waits, memory, permissions and exits | [Agent runtime assurance](#agent-runtime-assurance) | 12 |
| Check retries, recovery and failure scenarios | [Transaction resilience](#transaction-resilience) | 6 |
| Review configuration, recovery objectives and releases | [Operational assurance](#operational-assurance) | 6 |

<details>
<summary><strong>Two more prompts to try</strong></summary>

```text
Use mj-agent-drift-detector. Two versions processed 16 identical inputs.
Four labels changed. Five additional cases have no pair.
Report the drift rate and exclusions.
```

Expected result · **25%** of paired decisions changed. Exclude the five unpaired cases. Correctness requires reference labels.

```text
Use mj-automation-unit-economics. Total cost was $90 for 75 distinct
attempted cases. 60 succeeded. Calculate both unit costs.
```

Expected result · **$1.50 per success** and **$1.20 per attempted case**.

</details>

## Transformation

|Skill|Purpose|
|---|---|
|[mj-rpa-agentic-assessor](skills/mj-rpa-agentic-assessor/SKILL.md)|Find judgment steps in existing XAML|
|[mj-agentic-suitability](skills/mj-agentic-suitability/SKILL.md)|Choose execution mode for one business decision|
|[mj-automation-modernization](skills/mj-automation-modernization/SKILL.md)|Prioritize legacy process redesign by avoidable effort|
|[mj-agentic-conversion-planner](skills/mj-agentic-conversion-planner/SKILL.md)|Plan a controlled transition from RPA to assisted decisions|
|[mj-human-decision-mining](skills/mj-human-decision-mining/SKILL.md)|Mine repeated reviewer interventions|
|[mj-deterministic-boundary](skills/mj-deterministic-boundary/SKILL.md)|Separate fixed controls from model interpretation|
|[mj-automation-decommission](skills/mj-automation-decommission/SKILL.md)|Identify retirement candidates using evidence of disuse|

## Agent reliability

|Skill|Purpose|
|---|---|
|[mj-agent-drift-detector](skills/mj-agent-drift-detector/SKILL.md)|Measure changes in agent output between versions|
|[mj-agent-consistency](skills/mj-agent-consistency/SKILL.md)|Measure repeatability on identical agent inputs|
|[mj-decision-evidence](skills/mj-decision-evidence/SKILL.md)|Audit evidence behind individual agent claims|
|[mj-confidence-calibrator](skills/mj-confidence-calibrator/SKILL.md)|Measure confidence against adjudicated accuracy|
|[mj-agent-disagreement](skills/mj-agent-disagreement/SKILL.md)|Locate conflicting agent decisions|
|[mj-agent-failure-patterns](skills/mj-agent-failure-patterns/SKILL.md)|Find concentrations of agent failure across cohorts|
|[mj-agent-reliability-score](skills/mj-agent-reliability-score/SKILL.md)|Measure end-to-end business reliability|

## Cost optimization

|Skill|Purpose|
|---|---|
|[mj-token-cost-analyzer](skills/mj-token-cost-analyzer/SKILL.md)|Allocate model usage cost to business transactions|
|[mj-model-routing-advisor](skills/mj-model-routing-advisor/SKILL.md)|Select models by validated task performance and cost|
|[mj-agent-cost-forecast](skills/mj-agent-cost-forecast/SKILL.md)|Estimate monthly agent spend under volume scenarios|
|[mj-automation-unit-economics](skills/mj-automation-unit-economics/SKILL.md)|Calculate fully loaded cost per successful business outcome|
|[mj-agent-vs-robot-cost](skills/mj-agent-vs-robot-cost/SKILL.md)|Compare human, robot and agent costs on a common workload|
|[mj-context-cost-optimizer](skills/mj-context-cost-optimizer/SKILL.md)|Measure savings from shorter agent context|
|[mj-retry-cost-analyzer](skills/mj-retry-cost-analyzer/SKILL.md)|Quantify incremental spend on repeated attempts|
|[mj-agent-budget-simulator](skills/mj-agent-budget-simulator/SKILL.md)|Compute sustainable case volume under a budget|

## Portfolio

|Skill|Purpose|
|---|---|
|[mj-portfolio-analyzer](skills/mj-portfolio-analyzer/SKILL.md)|Map portfolio exposure to business dependencies|
|[mj-duplicate-automation](skills/mj-duplicate-automation/SKILL.md)|Identify redundant business flows across repositories|
|[mj-reusability-miner](skills/mj-reusability-miner/SKILL.md)|Discover reusable components across unrelated projects|
|[mj-technical-debt-scoring](skills/mj-technical-debt-scoring/SKILL.md)|Quantify portfolio debt in maintenance hours|
|[mj-dependency-impact](skills/mj-dependency-impact/SKILL.md)|Estimate downstream exposure to a proposed application change|
|[mj-automation-health-index](skills/mj-automation-health-index/SKILL.md)|Compute an enterprise portfolio health index|
|[mj-automation-consolidation](skills/mj-automation-consolidation/SKILL.md)|Assess whether duplicate processes should share an implementation|
|[mj-portfolio-prioritization](skills/mj-portfolio-prioritization/SKILL.md)|Sequence modernization under resource constraints|

## Operations

|Skill|Purpose|
|---|---|
|[mj-recurring-exception](skills/mj-recurring-exception/SKILL.md)|Rank repeated business exceptions by avoidable reviewer effort|
|[mj-queue-demand-forecast](skills/mj-queue-demand-forecast/SKILL.md)|Forecast incoming work by comparable calendar periods|
|[mj-robot-capacity-simulator](skills/mj-robot-capacity-simulator/SKILL.md)|Simulate backlog for alternative robot counts|
|[mj-business-impact-analyzer](skills/mj-business-impact-analyzer/SKILL.md)|Measure business exposure from failed processing|

## Finance

|Skill|Purpose|
|---|---|
|[mj-ap-exception-intelligence](skills/mj-ap-exception-intelligence/SKILL.md)|Triage accounts payable exceptions using documentary evidence|
|[mj-three-way-match-analysis](skills/mj-three-way-match-analysis/SKILL.md)|Explain invoice, order and receipt differences per line|
|[mj-duplicate-payment-analysis](skills/mj-duplicate-payment-analysis/SKILL.md)|Identify possible repeated supplier payments|
|[mj-vendor-dispute-analysis](skills/mj-vendor-dispute-analysis/SKILL.md)|Reconstruct a supplier dispute timeline|
|[mj-reconciliation-intelligence](skills/mj-reconciliation-intelligence/SKILL.md)|Explain unmatched financial ledger entries|
|[mj-month-end-bottleneck](skills/mj-month-end-bottleneck/SKILL.md)|Identify recurring delays on the financial close critical path|
|[mj-cash-application-analysis](skills/mj-cash-application-analysis/SKILL.md)|Propose allocation of receipts to open invoices|
|[mj-finance-control-evidence](skills/mj-finance-control-evidence/SKILL.md)|Build an evidence register for a finance control sample|

## Value realization

|Skill|Purpose|
|---|---|
|[mj-realized-roi](skills/mj-realized-roi/SKILL.md)|Reconcile realized return with the approved business case|
|[mj-fte-realization](skills/mj-fte-realization/SKILL.md)|Measure released capacity in full-time equivalents|
|[mj-automation-tco](skills/mj-automation-tco/SKILL.md)|Construct a multi-period automation cost ledger|
|[mj-agentic-break-even](skills/mj-agentic-break-even/SKILL.md)|Find volume where assisted execution covers added fixed costs|
|[mj-benefit-leakage](skills/mj-benefit-leakage/SKILL.md)|Explain variance between planned and actual net benefit|
|[mj-operating-model-simulator](skills/mj-operating-model-simulator/SKILL.md)|Compare central, federated and hybrid delivery capacity|

## Migration

|Skill|Purpose|
|---|---|
|[mj-blueprism-assessment](skills/mj-blueprism-assessment/SKILL.md)|Inventory Blue Prism migration blockers|
|[mj-aa-assessment](skills/mj-aa-assessment/SKILL.md)|Assess Automation Anywhere dependency portability|
|[mj-power-automate-assessment](skills/mj-power-automate-assessment/SKILL.md)|Assess Power Automate migration blockers|
|[mj-cross-platform-comparison](skills/mj-cross-platform-comparison/SKILL.md)|Compare equivalent processes across automation platforms|
|[mj-migration-effort-estimator](skills/mj-migration-effort-estimator/SKILL.md)|Estimate conversion effort from measured migration history|
|[mj-migration-parity-validator](skills/mj-migration-parity-validator/SKILL.md)|Verify business outcome parity across source and target runs|

## Agent runtime assurance

|Skill|Purpose|
|---|---|
|[mj-multi-agent-deadlock-detector](skills/mj-multi-agent-deadlock-detector/SKILL.md)|Detect blocked agents waiting on each other|
|[mj-circular-delegation-detector](skills/mj-circular-delegation-detector/SKILL.md)|Find delegation cycles in agent call chains|
|[mj-infinite-execution-loop-detector](skills/mj-infinite-execution-loop-detector/SKILL.md)|Find repeated execution without measurable progress|
|[mj-agent-handoff-failure-analyzer](skills/mj-agent-handoff-failure-analyzer/SKILL.md)|Locate failed transfers between agents|
|[mj-agent-delegation-depth-validator](skills/mj-agent-delegation-depth-validator/SKILL.md)|Check nested delegation against a depth limit|
|[mj-agent-memory-integrity](skills/mj-agent-memory-integrity/SKILL.md)|Check memory freshness, scope and provenance|
|[mj-agent-memory-contradiction-detector](skills/mj-agent-memory-contradiction-detector/SKILL.md)|Find incompatible facts in agent memory|
|[mj-agent-context-contamination-detector](skills/mj-agent-context-contamination-detector/SKILL.md)|Trace unauthorized context entering agent prompts|
|[mj-agent-authority-boundary-validator](skills/mj-agent-authority-boundary-validator/SKILL.md)|Check tool use and delegated permissions|
|[mj-agent-execution-termination-validator](skills/mj-agent-execution-termination-validator/SKILL.md)|Validate run exits and stop conditions|
|[mj-multi-agent-transaction-integrity](skills/mj-multi-agent-transaction-integrity/SKILL.md)|Reconcile business effects across multiple agents|
|[mj-agent-recovery-path-validator](skills/mj-agent-recovery-path-validator/SKILL.md)|Validate recovery routes from failed agent steps|

## Transaction resilience

|Skill|Purpose|
|---|---|
|[mj-idempotency-validator](skills/mj-idempotency-validator/SKILL.md)|Review XAML and retry paths for duplicate writes|
|[mj-transaction-recovery-intelligence](skills/mj-transaction-recovery-intelligence/SKILL.md)|Triage incomplete transactions after an outage|
|[mj-transaction-compensation-designer](skills/mj-transaction-compensation-designer/SKILL.md)|Design compensating actions for partial commits|
|[mj-selector-resilience-analyzer](skills/mj-selector-resilience-analyzer/SKILL.md)|Assess selector stability across UI versions|
|[mj-automation-chaos-engineering](skills/mj-automation-chaos-engineering/SKILL.md)|Design isolated failure tests for automation workflows|
|[mj-production-incident-replay](skills/mj-production-incident-replay/SKILL.md)|Reconstruct an incident as an offline replay plan|

## Operational assurance

|Skill|Purpose|
|---|---|
|[mj-environment-configuration-drift](skills/mj-environment-configuration-drift/SKILL.md)|Compare UiPath environment configuration against an approved baseline|
|[mj-disaster-recovery-readiness](skills/mj-disaster-recovery-readiness/SKILL.md)|Assess recovery evidence against RTO and RPO|
|[mj-human-review-effectiveness](skills/mj-human-review-effectiveness/SKILL.md)|Measure human review quality and overrides|
|[mj-automation-data-lineage](skills/mj-automation-data-lineage/SKILL.md)|Trace a business field through workflow transformations|
|[mj-business-rule-conflict-detector](skills/mj-business-rule-conflict-detector/SKILL.md)|Find incompatible rules across automation projects|
|[mj-automation-release-readiness](skills/mj-automation-release-readiness/SKILL.md)|Evaluate deployment gates from release evidence|

## Validation

The 24 additions and the revised drift, retry cost and capacity skills have synthetic checks. Their current versions have not been tested in Studio Web. For each imported skill, run the example, its boundary or negative case and an empty-input request in separate chats. Verify calculations and source references. The historical results below do not cover these revisions.

### Historical results


The original 54 ZIPs imported and loaded successfully in Studio Web Autopilot. In five batches of synthetic cases in one conversation, 48 of 54 initial answers met the primary evaluation criterion. Six needed clarification. All six passed the clarified cases and six additional scenarios. These were named invocations, with manual review of the key decision or number.

The earlier revision strengthened those six procedures and removes references to external scripts. Local checks cover metadata, procedure presence, examples and links. The prior live results apply to the original prompts. Automatic selection, production integrations and independent-session reliability remain unverified.

|Revised skill|What the retest established|
|---|---|
|mj-human-decision-mining|Repeated saves collapsed to one decision per resolved case|
|mj-confidence-calibrator|Weighted calibration error of 24%, then 5% on new data|
|mj-agent-reliability-score|Reliability bounds of 80–90%, then 70–80%|
|mj-dependency-impact|Changed roots separated from downstream consumers|
|mj-reconciliation-intelligence|No confirmed matches for ambiguous debit or credit pairs|
|mj-power-automate-assessment|Positive and negative tests for skipped and timeout conditions|

## Contribute

Found a case where a skill missed something? [Open an issue](https://github.com/MJ-Tech-Nexus/mj-agentic-transformation-intelligence/issues/new) with the skill name, synthetic input, expected outcome and actual response. Please keep customer data and credentials out of public issues.

If a skill helped you, **star this repository** so you can find it again.

Built by **Manikandan J | PowerofMJ** · [MJ-Tech-Nexus](https://github.com/MJ-Tech-Nexus) · [MIT](LICENSE)

Independent community project. No UiPath endorsement is implied.
