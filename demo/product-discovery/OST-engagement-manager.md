# Opportunity Solution Tree — Dayforce Engagement
## Manager Action on Engagement Feedback

**Framework:** Teresa Torres — Continuous Discovery Habits  
**Status:** Opportunity layer complete — pressure-tested, solution layer in progress  
**Last updated:** June 2026

---

## Outcome Node

> **Managers consistently take action after receiving engagement feedback**

### Scope Decisions

**In scope:** The manager experience from results publication through action tracking — interpretation, action selection, and accountability.

**Out of scope (separate outcome):** Survey design and distribution (steps 1–3 of the engagement journey). That work — how to build and target a survey — is a distinct outcome node owned by the same PM but not addressed here.

**Persona:** The manager — spanning frontline team leads, middle managers, and senior leaders. The core job-to-be-done is identical across levels: *I ran a survey to make things better. Now what do I do with the data?* Variance by level surfaces in the solution layer, not the opportunity layer.

**Platform context:** Dayforce HCM — single data model connecting survey responses, employee records, compensation, performance, tenure, org structure, and goals in a unified schema.

---

## Opportunity Layer

Opportunities are organized across three stages of the manager journey: interpreting results, selecting actions, and tracking and sharing progress.

---

### Stage 1 — Interpretation

**1. Managers have no notification or surfacing mechanism**
Engagement results are published into a tab managers did not navigate to. In HCM platforms, managers log in for transactional tasks — approvals, scheduling. Results sitting passively in an Engagement tab follow a known abandonment pattern in enterprise software. The pre-interpretation experience — notification design, first-contact moment, signal that something requires attention — is absent from the current product. Every downstream opportunity is irrelevant if managers never open the results.

**2. Managers cannot assess whether results are statistically meaningful before acting**
Low participation rates and small team sizes create results that feel unreliable. Before interpreting any finding, managers need to know: is this based on enough responses to act on? Without that signal, cautious managers disengage from the data entirely.

**3. Managers in small teams avoid drilling into results**
Frontline managers with 3–8 direct reports frequently believe that sub-scores and comment-level data will allow them to identify which individuals gave which responses — even when the survey is technically anonymous. This confidentiality anxiety creates a chilling effect on interpretation that no dashboard feature resolves. It is a documented pattern in enterprise survey tools and it sits upstream of every other opportunity in this cluster.

**4. Managers don't know what the survey is measuring**
Questions are presented without visible connection to the themes they measure. A manager seeing a score on FAIR_1 does not know whether that question is measuring pay equity, management transparency, or promotion fairness without external reference. The question-to-theme mapping exists in the survey configuration schema at design time — this is a data presentation gap, not a data architecture gap.

**5. Managers can't define and consistently apply their own team population boundary**
The phrase "my team" hides a hard problem. Org structure is represented as a hierarchy, but effective team boundaries for engagement purposes may not match the org chart. Dotted-line relationships, matrix structures, and recently transferred employees all create population ambiguity. The current direct/all-reports toggle addresses the simplest case. The opportunity is more specific: managers need to define, name, and consistently reuse a population boundary that reflects how they actually think about their team — and that boundary must propagate correctly through anonymity threshold enforcement.

**6. Managers can't interpret what a score delta means**
Comparison data (vs. prior survey, vs. org average) is available in the current product. The gap is interpretive: a 4-point drop from the last cycle — is that alarming, normal variance, or within expected range for this team size and response rate? Without interpretive context, comparison data creates anxiety without guidance.

**7. Managers have no internal benchmark context**
Managers want to know how their team compares to peers in the same organization — other departments, similar team sizes, similar tenure distributions. Internal benchmarks are a manageable data problem on a single data model. External benchmarks (cross-tenant or third-party) are a materially different data pipeline investment and are explicitly out of scope for this tree.

---

### Stage 2 — Action Selection

**8. Managers can't identify whether low scores are isolated or systemic, or what people-data factors correlate with them**
This is the opportunity where the single data model creates the most defensible competitive advantage. On a platform where survey responses sit in the same schema as employee tenure, performance ratings, compensation bands, org level, and career conversation history, you can surface correlations that are architecturally impossible for point-solution engagement tools requiring ETL integrations.

Examples of what becomes possible:
- Theme score by tenure cohort
- Score delta for employees who received a compensation adjustment in the prior 6 months vs. those who did not
- Fairness score by time since last performance review cycle

This is not primarily an AI problem — it is an aggregation and segmentation problem the data model already supports. The AI application that is legitimate: anomaly detection across segments at sufficient scale. Small-team managers will not have enough signal for per-manager ML.

**Privacy constraint that shapes solution design:** Connecting survey theme scores to people-data for small populations risks allowing managers to infer individual-level sentiment from workforce data they already know. Anonymity protection must extend beyond response suppression to correlation suppression — evaluating whether any given manager + population + people-data dimension combination could allow individual inference.

**9. Managers can't tell which open-ended comments are representative versus outliers, or whether they reinforce or contradict quantitative scores**
The unmet need is triangulation, not summarization. A manager's Recognition score may be moderate (3.8/5) while open-ended sentiment on that theme is strongly negative — the quantitative score is masking a sharper signal. Surfacing that contradiction is only possible when NLP output is written back into the same schema as structured survey data, enabling cross-reference. On a single data model this is architecturally feasible. On a point solution it requires a separate integration layer.

**Anonymity constraint:** Open-ended responses are the highest de-anonymization risk surface on the platform. NLP processing must operate in aggregate — individual comment-level output must never reach the application layer visible to managers.

---

### Stage 3 — Tracking and Sharing

**10. Managers don't know how to translate a survey theme into a concrete, measurable action goal**
Managers who navigate the full interpretation experience — receive results, understand them, identify themes — regularly stall at this step. The gap is not motivation; it is scaffolding. What does a good action look like in the context of this specific theme, this team size, this platform? A library of action templates keyed to survey theme is a configuration data problem. AI-personalized recommendations using people-data correlation require the architecture in Node 8 to exist first. The scope of this node is bounded to what the product can scaffold in-tool — organizational behavior change outside the product is not a UX problem.

**11. Managers are unclear on which actions are within their authority versus requiring escalation, and who should be accountable for tracking them**
Some actions surfaced by engagement results are within a manager's authority to take immediately — career conversations, expectation-setting, team recognition. Others require escalation — compensation adjustments, structural changes, policy decisions. The product has org data and RBAC already; the opportunity is making authority boundaries visible and providing a clear handoff mechanism when an issue exceeds what the manager can address alone. Multi-level visibility creates shared accountability without requiring the product to own the organizational policy logic.

**12. Managers can't distinguish which themes are ready for action versus which require further investigation**
"Ready for action" has at least three deterministic definitions against data already in the schema: sufficient response volume to be statistically reliable; score outside a configured threshold; theme appearing in multiple consecutive cycles. Managers need the product to make this triage explicit rather than leaving them to decide whether a finding is solid enough to act on.

---

## Discovery Process Notes

### Scope boundary
Steps 1–3 of the engagement journey (survey design, targeting, distribution) are out of scope for this tree. They represent a distinct outcome — *ease of building and distributing a survey to employees* — and are documented separately.

### Pressure testing
The opportunity layer was reviewed by a UX designer subagent (with access to current Dayforce Engagement documentation) and a solution architect subagent (with single data model and enterprise SaaS architecture context), operating independently. Full review notes are in [`OST-review-notes.md`](OST-review-notes.md).

Key additions from review:
- Nodes 1, 2, and 3 were added — all identified as upstream gaps absent from the original 8-node tree
- Node 5 was sharpened from a generic filtering problem to a population definition and anonymity propagation problem
- Node 3 was split into delta interpretation (Node 6) and internal benchmarks (Node 7), with external benchmarks explicitly out of scope
- Node 9 was reframed from summarization to triangulation based on UX designer feedback

### What this tree does not address
- Upward accountability dynamics (manager concern about what their own manager sees) — organizational context, not a product problem
- Manager psychological safety and cultural willingness to engage with results — organizational muscle, shaped by product visibility features but not owned by the product
- External benchmarking — data platform investment outside this team's scope
- The HR leader / organizational intelligence use case — a distinct outcome node for a different persona, prototyped separately in this repo

---

## Connection to This Prototype

This repo prototypes solutions to two nodes:

**Node 8** — The pipeline cross-references survey signal against tenure, compensation history, career conversation flags, and voluntary turnover risk to surface what a score-only view cannot reach. The metadata gap finding — where incorrect question definitions produced entirely wrong recommended actions — demonstrates the Node 8 dependency on native HCM schema context.

**Node 10** — The pipeline output is not a dashboard. It is a prioritized set of specific, named actions tied to identified employee segments, ready to hand to a manager.

The prototype deliberately stops before Nodes 1–7 and 11–12. Those are product problems, not analytics pipeline problems.
