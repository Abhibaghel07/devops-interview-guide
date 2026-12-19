# 8 SRE Terms: Simple Explanation + What to Say in the Interview

Running example: a pizza shop / food delivery, so anyone can follow.

---

## 1. SLI / SLO / SLA
**Simple:** A pizza shop promises "30 minutes or it's free."
- **SLI** = what it measures: % of pizzas delivered within 30 minutes.
- **SLO** = its internal goal: 99 of 100 pizzas on time.
- **SLA** = the promise to customers with a penalty: late means a free pizza.
The SLO is **stricter** than the SLA, so the shop notices problems before it pays the penalty.

**Technical:** SLI = good events ÷ total events (e.g., % of payment requests that succeed in under 500 ms). SLO = target over a window (99.9% / 30 days). SLA = contract with penalties (e.g., 99.5%).

| SLO | Allowed downtime per 30 days |
|---|---|
| 99% | ~7.2 hours |
| 99.9% | ~43 minutes |
| 99.95% | ~21.6 minutes |
| 99.99% | ~4.3 minutes |

**Say:** "An SLI is what we measure, like the percentage of successful payment requests under 500 milliseconds. An SLO is our internal target, like 99.9% over 30 days. An SLA is the customer contract with penalties, kept looser than the SLO, so our alerts warn us before we breach it. For payments I'd define SLIs around payment success rate and latency, because that's what customers actually feel."

---

## 2. Error budget
**Simple:** Like a monthly leave balance or data plan. The shop is allowed 1 late pizza out of 100. With budget left, it can try new recipes (take risks). Once it's used up, it stops experimenting and fixes the kitchen.

**Technical:** Error budget = 100% − SLO. At 99.9%: ~43 minutes a month, or with 10 million requests, ~10,000 failed requests. **Error budget policy:** when the budget is burned, freeze risky releases and fix reliability. **Burn rate:** how fast the budget is being used; alert on a fast burn.

**Why it matters:** it settles the "speed vs stability" debate with numbers instead of opinions.

**Say:** "The error budget is the unreliability our SLO allows. At 99.9% that's about 43 minutes a month. While we have budget, teams ship normally. If an incident burns most of it, we pause risky changes and fix reliability first. I alert on burn rate, so we know when we're using the budget too fast."

---

## 3. Toil
**Simple:** Washing dishes by hand every day. It needs doing, it doesn't improve the restaurant, and more customers means more dishes. The smart move is to buy a dishwasher (automation).

**Technical:** Work that is manual, repetitive, automatable, reactive, has no lasting value, and grows with scale. Examples: manually restarting pods, renewing certificates by hand, copy-pasting pipeline steps. Google's guideline: SREs spend under 50% of their time on toil.


**Say:** "Toil is manual, repetitive work that can be automated and doesn't permanently improve anything. My rule: if a manual task is done more than twice, it becomes automation or a runbook."

---

## 4. MTTD / MTTA / MTTR
**Simple:** A fire in a building.
- **MTTD (Detect):** how long until the smoke alarm goes off.
- **MTTA (Acknowledge):** how long until a firefighter answers.
- **MTTR (Restore):** how long until the fire is out and the building is usable.
"Mean" = the average across incidents.

**Example:** 10:00 failures start → 10:05 alert (detect = 5 min) → 10:08 acknowledged (acknowledge = 3 min) → 10:30 restored (restore = 30 min).

| Metric | How to reduce it |
|---|---|
| MTTD | Symptom/SLO-based alerts, synthetic checks |
| MTTA | Clear on-call rotation, paging, escalation, no noisy alerts |
| MTTR | Runbooks, fast rollback, automation, good dashboards |

**Say:** "MTTD is how fast we notice, MTTA is how fast someone starts working on it, MTTR is how fast we restore service. I reduce MTTD with alerts on user-facing symptoms, MTTA with a clear on-call and escalation process without noise, and MTTR mainly with fast rollback and good runbooks. Every deployment in our pipelines has a standard rollback step."

---

## 5. Blameless postmortem
**Simple:** After a plane crash, investigators don't just blame the pilot. They ask why the system allowed the mistake and fix it for every future flight. If people fear blame, they hide mistakes.

**Technical:** A document after an incident with impact (in numbers), timeline, root cause (5 Whys), contributing factors, what went well and badly, and action items with owners and dates. "Blameless" = fix systems and processes, not people.

**5 Whys example:** Payments failed → DB connections ran out → new release opened a connection per request → no connection pooling → not caught because there was no load test → the pipeline has no performance check. **Actions:** add pooling, add a load-test stage to the shared pipeline, add an alert on DB connection usage.

**Say:** "After a major incident I write a blameless postmortem: impact, timeline, root cause using 5 Whys, contributing factors, and action items with owners and dates. We fix the system, not blame people, otherwise problems get hidden. When I review an RCA, I don't accept 'human error' as the root cause; I keep asking why. And I make sure the actions actually get closed.

---

## 6. Four golden signals
**Simple:** A doctor checks a few key numbers. A restaurant owner watches: how long customers wait (**latency**), how many come in (**traffic**), how many orders go wrong (**errors**), and how full the kitchen is (**saturation**).

**Technical (payments):**
| Signal | Measure |
|---|---|
| Latency | p95/p99 response time of payment APIs |
| Traffic | Requests / transactions per second |
| Errors | 5xx rate, failed payment %, timeouts |
| Saturation | CPU, memory, DB connection pool usage, queue length |

**Say:** "I monitor the four golden signals. For a payments API that's p99 latency, transactions per second, failed payment rate, and saturation like database connection pool usage and queue depth. I'd also track payment success rate by bank or payment method, because one failing bank can hide in the overall numbers. I alert on symptoms users feel; infrastructure metrics help with diagnosis."

---

## 7. Runbook
**Simple:** A recipe card or car manual: "If this warning light turns on, do these steps." It lets new staff fix common problems without calling the head chef at 2 AM.

**Technical:** For each alert: what it means and its impact, how to check (dashboards, commands), how to fix (exact steps), when and to whom to escalate. Link it from the alert. Update it after incidents, and automate the steps over time.

**Example: Alert "Payment API 5xx > 2% for 5 minutes"**
1. Dashboard: one service or one bank?
2. Deployment in the last 30 minutes? Roll back with `helm rollback`.
3. `kubectl get pods`, `kubectl describe pod`
4. Check DB connections and latency
5. Not fixed in 15 minutes? Escalate to L3 with your findings.

**Say:** "Runbooks are how L1 and L2 solve common issues without escalating everything to L3. Every important alert should link to a runbook: what it means, how to check, how to fix, when to escalate. We update them after incidents and automate repeated steps, which lowers MTTR and reduces escalations."

---

## 8. Mitigate first
**Simple:** A burst pipe: first turn off the main valve to stop the damage, then find out why it burst and repair it. A doctor stops the bleeding before running tests.

**Technical:** Restore service first, then find the root cause. Options: roll back, fail over to another zone or region, scale up, turn off a feature flag, route traffic away from a failing bank or gateway, rate limit. Save logs and metrics as evidence before restarting anything.

**Why:** in payments, every minute down means failed transactions, lost money and the SLA clock running.

**Say:** "During an incident my first priority is to mitigate, not find the root cause. If there was a recent deployment, I roll it back. If one zone or one bank is failing, I fail over or route traffic away. I save logs and metrics first so we can still do a proper RCA. Once service is stable and the customer is updated, we find and fix the real root cause."

---

## All 8 in one answer ("How do you ensure reliability?")
> "For me, reliability starts with SLOs: SLIs that reflect what users feel, like payment success rate and latency, an SLO such as 99.9%, and a looser customer SLA. That gives us an error budget: if we burn it, we pause risky changes and fix reliability first.
>
> We monitor the four golden signals and alert on symptoms, which keeps MTTD low. Every important alert has a runbook, so L1/L2 can act fast and MTTR stays low. During an incident we mitigate first, roll back or fail over, then do a blameless postmortem with real action items.
>
