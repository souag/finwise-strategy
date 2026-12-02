# The Bet · FinWise

> Module 1 · Design the Loop That Grows the Product. The growth hypothesis and where you're betting, plus the growth loop you'd test first.

## Growth hypothesis

- Only 2% over 13 months of customers who begin a trial convert to paying customers

- **IF:** we replace the reverse trial with a 14-day opt-in trial that has no free tier afterward
- **THEN:** paid conversion will increase from 2.0% to 3.0% (+50% relative)
- **BECAUSE:** removing the free fallback adds urgency to convert before the trial ends
- **MEASURED WITH:** A/B test (50/50 split of new trial starts) on trial → paid conversion within 30 days of trial start, with 90-day paid retention as a secondary metric, run until ~7,600 trial starts.

_Working notes: Evidence: - One-year retention for paid customers is 40%, meaning 60% churn within a year
- Most of the marketing budget goes to paid acquisition to drive trial sign-ups Pattern that surprised me: 1. Trial → paid barely moves.	It stays between 1.87% and 2.08% in all 13 months, a range of 0.21 points. As a result, paid customers track trials almost one-for-one (correlation 0.99).

2. Visit volume and trial volume move independently. Visit → trial ranges from 3.41% to 11.21%, and visits and trials are essentially uncorrelated (0.09). June 2024 had the most visits (9,426) and the fewest trials (321), at 3.41%. July 2024 had the fewest visits (5,466) and the second-most trials (613), at 11.21%. These are also the worst and best months for visit → paid (0.064% and 0.220%). Biggest drop-off: Activation. Against the data: Confirmed. What the data told me: _(not filled in)__

_____

## The bet

trial → paid conversion, at the moment the reverse trial ends

The bet	Raise trial → paid conversion from ~2% to 3% by changing what happens when the reverse trial ends: the downgrade moment, the paywall and the upgrade prompt. Don't try to get users to explore more.

Why this stage	It's the biggest relative leak: 98.0% of trials never pay.

Why it pays off	Paid tracks trials almost 1:1, and revenue is exactly paid × $78,125. Going from 2% to 3% is +50% paid customers and +50% revenue with the same traffic.

Why the trial-end moment, not engagement	Conversion stayed at 1.87–2.08% for 13 months while everything else moved: visits ranged 5,130–9,426, Modeling adoption rose from 10.8% to 58.3%, and Import Data ranged 30.5–45.4%. Conversion doesn't respond to any of those, which suggests the limit is in how the trial turns into a paid plan. This is an inference from 13 data points, not proof.

How to measure it	The primary metric is trial → paid conversion. Because the volume problem from the hypothesis still applies, also track a leading indicator that responds faster, such as upgrade-prompt clicks or how many users reach the paywall during the trial, so you get a signal within weeks instead of years.

**Not doing:** Growing traffic or the top of the funnel	Visits and trials are uncorrelated (0.09). The month with the most visits (Jun 2024) had the fewest trials, so more traffic doesn't reliably produce more trials.

Pushing feature adoption (Modeling, Import Data)	Modeling adoption grew about 5× with no change in conversion. More exploration isn't the blocker.

Retention or churn work	The Churned (1yr) column is higher than Paid in every month, so the data can't be trusted yet. The only exception is a small task to fix the churn instrumentation so retention can be measured later.

A full pricing overhaul	Too many variables at once. Test the trial-end mechanism first, then change pricing if needed.

_____

## Growth loop

**Loop type:** Collaboration

I’m experimenting with a Collaboration loop because it's the only one of the three loops that works on the stage you just bet on, trial → paid. Content and referral loops mainly bring in new visitors and trials, which you chose not to focus on.

_____
