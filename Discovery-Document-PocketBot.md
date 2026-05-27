# Discovery Document: PocketBot

## 1. Observation

A young working professional in a tier-1 Indian city earns a decent salary with regular annual hikes, but runs their account to near-zero within two weeks of every salary credit. They do not track expenses because logging feels effortful and the pain of being broke is short-lived: the next salary resets everything. When the account empties, they cut back and wait, without reflecting on the pattern. The specific gap is not ignorance of spending categories, but the absence of a frictionless, automatic feedback loop that surfaces where money went before the cycle resets. No such loop exists in their current behavior.

## 2. Subject

**Demographic markers:** 18-28 years old, fresh graduates to 5 years of work experience, employed in the tech sector, living alone in a tier-1 Indian city. Salary range ₹5 LPA to ₹18 LPA.

**Behavioral markers:** Spends primarily via UPI and bank transfers across 30-40 small transactions per month (Swiggy, Uber, Amazon, group plans). Checks bank balance reactively, not proactively. Has tried expense tracking apps (Walnut, CRED) and abandoned them within days.

**Financial markers:** Fixed costs (rent, appliances, SIP) consume roughly 50-65% of salary before discretionary spending begins. No major financial pressure beyond own rent, food, and travel. SIP exists but is not understood.

**Psychological markers:** Emotionally indifferent to money. Treats it as a tool for experiences, not a source of anxiety. Guilt about spending is mild and passes quickly once salary arrives. Not motivated by fear.

**Structural markers:** Salaried employee, paid once a month. Spends via UPI/bank transfers with no employer-side financial coaching or nudges. Peer group is in the identical financial setup, normalizing the cycle.

**Stage markers:** Year 3-4 of the same cycle repeating. Has tried and abandoned at least one tracking tool. Has not yet reached a life event (loan, marriage, family pressure) that would force behavior change.

**Smallest honest win in 60-90 days:** Consistent awareness of where money went by month end. Not behavior change, not savings growth. The product can promise a clear picture. It cannot promise what the user does with it.

**Out of scope (v1):**
- People who want financial education or literacy content
- People who want goal-based planning (saving for a house, retirement, investments)
- People who already track expenses and want optimization, not awareness

## 3. Evidence Audit

| Bucket | Evidence | Confidence |
|--------|----------|------------|
| Direct | Self (primary data point, several years of personal experience with this cycle), siblings (2-3 observations), colleagues and close friends (5-8 observations). Roughly 8-12 firsthand or near-firsthand data points. | Medium |
| Adjacent | Pattern observed across India and Singapore. Not isolated to one city or income level. | Low-Medium |
| Passive signal | Large YouTube personal finance audience in India, but content is generic and too broad for this subject's actual need. Gap between content supply (education, investment advice) and actual need (effortless awareness) is itself a signal. | Medium |
| Inference | People want to track their expenses and will do so if friction is low enough. [LOAD-BEARING: if this is wrong, the entire product thesis changes.] | Low |

## 4. Causal Chain

1. Because social media algorithms optimize for engagement, they surface aspirational consumption content constantly.
2. Because this content is constant and frictionless to consume, impulse spending decisions are made with high frequency and low deliberation.
3. Because the person lives alone in a tier-1 city, all domestic and social costs fall entirely on them with no sharing.
4. Because fixed obligations (rent, appliances, SIP) consume 50-65% of salary before discretionary spending begins, only a thin buffer remains for food, travel, and social life.
5. Because weekends are the only relief from a tiring work week, social spending feels justified and necessary, not optional.
6. Because peers are in the identical financial setup, group plans happen frequently and feel normal to participate in.
7. Because spending is spread across UPI, cash, and auto-debits across the month, no single transaction feels large enough to trigger concern, and no feedback loop exists between individual transactions and the total picture. The account hits near-zero before the pattern is visible.

**Intervention point:** Link 7. PocketBot creates the feedback loop that does not currently exist.

**Links explicitly not addressed:** Algorithm-driven impulse triggers (Link 1-2), peer social pressure (Link 6), living cost structure (Links 3-4), cash transaction invisibility, financial illiteracy around SIP.

## 5. Hypothesis

If young working professionals aged 18-28 in tier-1 Indian cities earning ₹5-18 LPA are given a WhatsApp-based expense logging system (PocketBot), they will log their daily expenses consistently enough (at least 5 times per week) that by month end they have a clear picture of where their money went, and will describe this awareness as genuinely useful, because WhatsApp has near-zero switching cost for this audience and manual message-sending is lighter friction than opening a dedicated app.

### Falsification Conditions

1. Users log at least 5 times per week on average across 21 days.
2. At least 7 of 10 users are still logging in week 3.
3. At least 6 of 10 users rate the month-end summary as genuinely useful.
4. At least 6 of 10 users say WhatsApp logging felt lighter than their previous method.
5. At least 5 of 10 users log at least once without any reminder from the founder.

Below any one of these thresholds, the hypothesis is wrong. Not weak, not partially right. Wrong.

### Non-claims

- This hypothesis is NOT claiming that users will change their spending behavior as a result of awareness.
- This hypothesis is NOT claiming that PocketBot will help users achieve financial goals or grow savings.
- This hypothesis is NOT claiming that awareness alone is sufficient to break the salary cycle.

## 6. Stress Test Scorecard

| Assumption | Status | Evidence |
|------------|--------|----------|
| People will log via WhatsApp consistently enough for data to be useful | WEAKENED | Mom Test: Arjun said "I'd probably forget after a few days." Persona B (60% of audience) skeptical. Persona A willing but flagged week-1 drop-off as the key risk. |
| Seeing the picture creates mindfulness even without limits or goals | WEAKENED | Not directly tested in Mom Test. Persona A believes it, Persona B unconvinced. No real-world evidence yet. |
| WhatsApp has near-zero switching cost for this audience | VALIDATED | Mom Test: Arjun said "I'm already on WhatsApp all day." Persona A's first reaction was positive on channel choice. |

## 7. Top 3 Risks Going Into MVP

1. **Consistency collapse after week 1.** The load-bearing assumption is that users will log repeatedly over 21 days. Every signal from the Mom Test and synthetic personas suggests week 1 is the honeymoon and week 2 is where the real behavior emerges. If fewer than 7 of 10 users are still logging in week 3, the product thesis is broken, not the execution.

2. **The skeptical mainstream will not self-recruit.** Persona B (roughly 60% of the eventual market) has normalized the broke-by-20th cycle and will not respond to cold outreach or a LinkedIn post. Cohort 1 must be sourced entirely from warm networks. Cold recruitment will produce false signal.

3. **Awareness without behavior change may feel useless.** The product promises a picture, not a solution. Some users may receive the month-end summary, feel briefly interested, and still not change anything. If that response dominates, the awareness-only thesis needs revision before v1 is built.
