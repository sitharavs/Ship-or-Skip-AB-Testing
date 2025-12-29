# Ship-or-Skip-AB-Testing
Ship or Skip is a decision engine for experiments and product changes. It helps you design A/B tests (hypothesis, metrics, guardrails, duration) and judge results (ship/iterate/stop) with clear reasoning, risks, and next tests.

# Ship or Skip 🚢✅ / 🪂❌

Ship or Skip is an experiment decision engine that helps you go from “we should test this” to a crisp recommendation:
**Ship / Iterate / Stop** with evidence, risks, and what to do next.

---

## What it does

### 1) Design mode (planning)
Given a goal, Ship or Skip generates an experiment plan:
- Hypothesis
- Primary metric(s)
- Guardrails (things you must not break)
- Segmentation ideas (device, geo, cohort, channel, etc.)
- Duration guidance and sample-size logic (high level)
- Implementation and instrumentation checklist

### 2) Results mode (judging)
Paste summary stats and context, and it returns:
- Decision: **Ship / Iterate / Stop**
- Evidence (what moved, by how much, confidence level framing)
- Tradeoffs and risks
- Follow-up checks to validate (data quality, segments, novelty)
- Recommended next experiment(s)
- Metrics to monitor post-ship

---

## Why it’s useful

Experiments fail in two boring ways:
1) Bad design (wrong metric, no guardrails, underpowered test)
2) Bad interpretation (p-hacking vibes, ignoring tradeoffs)

Ship or Skip helps keep decisions consistent, explainable, and stakeholder-ready.

---

## Example inputs

### Design request
Goal: Increase activation rate without hurting retention.
Context: New onboarding flow idea for mobile users.
Constraints: Keep support tickets flat; run within 2 weeks.

### Results summary
Primary metric: Activation Rate
Control: 19.8% (n=52,100)
Variant: 21.4% (n=51,870)
Guardrail: Day-7 retention down 0.3pp
Notes: Variant launched mid-week; paid spend reduced 15%.

---

## Output format (typical)

- **Decision**: Ship / Iterate / Stop
- **Evidence**: key deltas, confidence framing, caveats
- **Risks**: guardrails, segments, novelty effects
- **Checks to run**: breakdowns, instrumentation validation
- **Next test**: hypothesis + what to change next
- **Monitor**: metrics to watch after rollout

