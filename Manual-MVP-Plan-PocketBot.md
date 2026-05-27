# Manual MVP Plan: PocketBot — 21 Days, 10 Users

## Who We Are Recruiting

**Segment:** Young working professionals aged 18-28, tech sector, tier-1 Indian city, ₹5-18 LPA, living alone, who have tried and abandoned at least one expense tracking tool.

**Sources (in priority order):**
1. 100xEngineers cohort (highest activation energy, self-aware builders)
2. Close friends (honest feedback, will not be polite)
3. Past and current Singtel colleagues (warm but may be too polite — use as backup)

**Outreach target:** 15-20 messages to get 10 confirmed, paid users. Expect 30-50% drop between "sounds interesting" and actual payment.

**Filter question (behavioral, not demographic):**
"Have you ever tried tracking your expenses and stopped? Walk me through what happened."

Priya answer: tried, failed, still bothered by it. Onboard.
Rohit answer: tried, failed, stopped caring. Do not onboard for Cohort 1.

**Cohort 1 size:** 10 users.

## What We Are Delivering

**Day 0 (before Day 1):** Collect ₹99 via UPI. No payment, no onboarding. Send welcome message on WhatsApp explaining: the 21-day plan, what to send (amount + category + merchant name, e.g. "350 food Swiggy"), how frequently (daily or as it happens), and what they will receive in return (weekly plain text summary every Saturday + one response loop question).

**Days 1-21 (daily):** User sends bill snapshots or text descriptions of expenses via WhatsApp. Founder manually logs each entry into Excel the same day. If a user sends nothing for 2 consecutive days, send a warm nudge at 8pm: "Hey, how was your day? Any expenses to log?"

**Every Saturday (Days 7, 14, 21):** Send a plain text weekly summary to each user covering total spend, breakdown by category, and one behavioral observation (e.g. "you spent 40% of your week's budget on food, mostly between 8-10pm on weekdays"). Follow immediately with one response loop question: "What did you feel seeing this?"

**Day 21:** Send final month-end summary with the full 21-day picture. Conduct exit survey with two questions: "Did WhatsApp logging feel lighter than your previous method? (yes/no + one sentence)" and "How useful was the month-end summary? (1-5 rating)."

## What We Are Measuring

Track the following per user in Excel, updated daily:

| Metric | What to Track | Maps to Falsification Condition |
|--------|---------------|--------------------------------|
| Logging frequency | Number of messages logged per user per week | Condition 1: 5+ per week average |
| Retention | Last date user logged without being chased | Condition 2: still logging in week 3 |
| Usefulness rating | Post-summary rating 1-5, asked after each Saturday summary | Condition 3: 6 of 10 rate as useful |
| Effort perception | Day 21 exit survey: did WhatsApp feel lighter? | Condition 4: 6 of 10 say yes |
| Unprompted logging | Flag each log as prompted (after nudge) or unprompted | Condition 5: 5 of 10 log unprompted at least once |
| Surprise reaction | Did user express surprise at any category? Capture exact words. | Qualitative signal for awareness hypothesis |

## What We Are Charging

**Price:** ₹99 upfront via UPI, paid before Day 1 onboarding.

**Refund policy:** Full refund if requested within the first 7 days. No refunds after Day 7.

**Why ₹99:** Roughly the cost of one Swiggy order. Proportionate for the subject's income level. Small enough not to be a barrier for Priya. Large enough to filter out Rohit, who will not pay even ₹99 for something he is not committed to.

## 21-Day Timeline

| Phase | Days | Action | Output |
|-------|------|--------|--------|
| Recruitment | Days 1-2 | Send 15-20 outreach messages, collect ₹99 UPI payments, onboard 10 confirmed users with welcome message | 10 paid users onboarded |
| Week 1 | Days 3-9 | Daily logging via WhatsApp, manual Excel update, 8pm nudge after 2 consecutive silent days | Raw expense data, logging frequency data |
| Week 1 summary | Day 9 (Saturday) | Send week 1 plain text summary to all 10 users, ask response loop question | 10 summaries sent, qualitative reactions captured |
| Week 2 | Days 10-16 | Same cadence as week 1 | Retention data emerges here |
| Week 2 summary | Day 16 (Saturday) | Send week 2 plain text summary, ask response loop question | Week 2 reactions captured |
| Week 3 | Days 17-20 | Same cadence, flag unprompted logs carefully | Retention and unprompted logging data |
| Final summary | Day 21 | Send month-end summary, conduct exit survey (effort perception + usefulness rating) | All 5 falsification condition data collected |
| Decision day | Day 22 | Evaluate all 5 falsification conditions against thresholds. Make go/iterate/stop call. | Verdict: strong / mixed / weak signal |

## Success Criteria (translated from Phase 5 falsification conditions)

Evaluated ONCE, at the END of the pilot (Day 22). Not during.

| # | Falsification Condition | Restated at n=10 | Weak | Mixed | Strong |
|---|------------------------|------------------|------|-------|--------|
| 1 | Logging frequency 5+ per week average | Average weekly logs per user across 21 days | Below 5 | 5 | Above 5 |
| 2 | 7 of 10 still logging in week 3 | Count of users who logged at least once in days 17-21 without being chased | Below 7 | 7 | Above 7 |
| 3 | 6 of 10 rate summary as genuinely useful | Count of users who rated 4 or 5 out of 5 on exit survey | Below 6 | 6 | Above 6 |
| 4 | 6 of 10 say WhatsApp felt lighter | Count of users who answered yes on Day 21 effort question | Below 6 | 6 | Above 6 |
| 5 | 5 of 10 log unprompted at least once | Count of users with at least one unprompted log across 21 days | Below 5 | 5 | Above 5 |

**Grouping rule:**
- **Strong signal:** All 5 conditions met. Proceed to building PocketBot v1. Write a PRD and run it through prd-validation-coach.
- **Mixed signal:** 3 to 4 conditions met. Identify which conditions failed and why. Revise the playbook. Run Cohort 2 before building any software.
- **Weak signal:** 2 or fewer conditions met. Go back to the problem. The load-bearing assumption (people will log consistently) is likely broken. Do not build.

## Kill Conditions (evaluated DURING the pilot)

Stop the pilot early if any of the following trigger. Document what happened before moving on.

| Kill Condition | Threshold | Evaluated When |
|----------------|-----------|----------------|
| Recruitment failure | Fewer than 7 paid users onboarded | Day 2 |
| Week 1 collapse | Fewer than 4 of 10 users log anything in week 1 | Day 9 |
| Refund spike | 3 or more refund requests in first 7 days | Day 7 |
| Total silence | Any user sends zero logs and zero responses to nudges for 5 consecutive days | Rolling, checked daily |

## Cohort 2 Plan (Founder-as-product test)

**When:** Immediately after Cohort 1 decision day (Day 22), if signal is strong or mixed.

**Who delivers:** A close friend (already identified and agreed before Day 1 of Cohort 1). Not the founder.

**What changes:** Same playbook, same Excel tracking, same Saturday summaries. The only change is the person delivering it.

**What to measure:** Compare the 5 falsification condition outcomes between Cohort 1 and Cohort 2. If any metric drops more than 20% (e.g. retention falls from 7 to 5), the founder was the product, not the playbook. Do not build software until the playbook works without the founder.

**Cohort 2 user rule:** Cohort 2 users must not know Cohort 1 users personally. Clean signal, no social contamination.

## What We Are Explicitly NOT Doing

- No app or software build during the 21 days
- No website beyond a simple recruitment message
- No hired help to run the playbook
- No scale optimization (no trying to onboard 50 users because 10 feels too small)
- No goal-based planning features added mid-pilot because a user asks for it
- No automated parsing during Cohort 1 (everything logged manually in Excel)
- No cold outreach or LinkedIn post as primary recruitment channel

## The Sentence I Would Say at the End

"Your relationship with money."
