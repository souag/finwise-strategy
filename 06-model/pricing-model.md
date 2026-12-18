# The Model · FinWise

> Module 6 · Validate a Pricing Model Before Committing. The pricing recommendation memo for FinWise.

## Stage + model

- **Stage:** Stage 2: Revenue Expansion
- **Why this stage:** Value is still not proven, conversion rate is low, users churn rate is high.
- **Model:** Freemium
- **Pricing bet:** Is packaging matched to value?

_____

## Recommendation

New signups are split into two arms. Control keeps the current reverse trial. Treatment gets a free tier with usage caps, unlocked when the user completes onboarding (data imported and a first useful report). Higher limits and advanced capabilities stay on the paid plan. The primary metric is onboarding completion rate, with trial-to-paid conversion and 90-day retention as the outcome reads. Roll out to all new signups only if treatment beats control on conversion and 90-day retention, and cost to serve per free user stays inside a ceiling leadership sets up front. If completers don't convert or retain better than non-completers, stop. Onboarding is then not the value moment, and we reopen the value-metric question before touching price.

_____

## Model signal

- **Leading indicator it should move:** Onboarding completion rate: Numbers of users signing up and getting fully onboarded. As the user finds product value they fully sign-up and become a paid user.

_____

## Memo

To: FinWise leadership team
From: Senior PM
Re: Pricing recommendation: match packaging to the moment users find value

Problem
FinWise has $10M ARR and product-market fit, but only 2% of trial users convert and 40% of paid users remain after one year. Growth depends on paid acquisition, so each low-converting trial costs real money. This is a Stage 2 (Revenue Expansion) problem: users aren't consistently reaching the value that justifies paying.

Recommendation
Move to a freemium model with packaging built around the value moment. A user who completes onboarding, meaning data imported and a first useful report, keeps a free tier with usage caps. Higher-value capabilities and higher limits sit behind the paid plan. Run it as a randomized test on new signups against the current reverse trial, and read results on conversion and 90-day retention.

Why this is the right move now

Packaging may be misaligned. A reverse trial gives users everything for a short time, then removes it. If users haven't reached value by then, they leave instead of paying. A free tier keeps them in the product long enough to get there.
Value is unproven. In the 13-month funnel data, monthly import usage did not track conversion (r ≈ -0.05). We can't assume we know which feature users pay for, so we need to test that before locking in a price.
It targets retention too. Users who reach value before paying are better candidates to stay past year one than users who convert under time pressure.

Supporting signal
Onboarding completion rate is the signal: the share of signups who fully onboard, and whether completers pay and retain at a higher rate. If completers do, packaging around onboarding is right. If they don't, onboarding isn't the value moment and we should look elsewhere before we change pricing.

Risk
Freemium raises free-user volume and cost to serve. Heavy paid acquisition into a free tier makes that worse, so we shift acquisition toward organic and referral channels, and cap the free tier on the value metric.

Flags before you send it:

No baseline: I have no onboarding completion number, so the memo doesn't include one. Add your baseline, since leadership will ask.
Reverse trial vs. freemium: most reverse trials already end in a downgrade to a free tier. If FinWise has one, say what changes: the caps, what's gated, and when the downgrade happens.
Value metric: the memo doesn't name which feature is gated, because the data doesn't show which one drives payment. If your course materials name one, add it.

_____
