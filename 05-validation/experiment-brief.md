# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** A/B fits because I'm testing one variable, guided import versus the current flow, and need a clean causal read. Randomizing at the trial level removes the self-selection bias in comparing users who chose to import against those who didn't, which is the weakness in the monthly data.

_____

## Hypothesis + primary metric

If we A guided import flow for New trials randomly split into guided-import vs. current flow. Randomize, don't compare self-selected importers, because motivated users import more and also retain more, we expect to see Retention of those who pay, such as active at day 90.

**Primary metric:** Data import rate - increase by 10%

**Success threshold:** Use import completion and day-30 activity as the primary metrics, not conversion. Going from 2% to 3% conversion needs about 3,800 trials per arm, roughly 15 months at your ~500 trials a month. Treat conversion as a secondary metric that you read directionally. Set the threshold after you measure the baseline. A first-import completion lift is also the check that the feature worked at all.

_____

## Guardrail + read date

- **Guardrail:** The conversion guardrail matters because a longer setup flow can hurt activation. With so few payers, you can only catch a large drop.
- **Read date:** If trials run 14 days, enroll for 4 weeks, then read at day 74 after launch. That gives every cohort a full trial plus the 30-day activity window. If you must stop earlier, read only the import-completion metric, which resolves in days.

_____

## Next moves

- **If it clears your threshold:** Roll out guided import to 100% of trials, then run a second test on retention for paid accounts, such as import-linked onboarding emails or a template library.
- **If it doesn't:** First check whether import completion rose. If it didn't, the flow failed, so redesign the flow. If completion rose but activity and retention didn't, drop import as the lever and test a different early step, such as connecting a bank feed or building a first model.

_____
