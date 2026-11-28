# Making AutoPay easier to start in Google Pay: a short product proposal

*21 November 2026. Based on public sources only. I haven't interviewed users and I don't have Google's internal data, so anything I can't verify is marked as an assumption or an open question.*

## The short version

Google Pay is one of the two biggest UPI apps, but it holds a small share of one specific, growing behaviour: AutoPay on RuPay credit cards. I think part of the reason is that AutoPay is hard to find and start. I'm proposing one small change: offer AutoPay at the moment someone has just paid a bill, and make sure the card they prefer can be used. I'd test it before shipping it.

## 1. The problem

In September 2026, PhonePe and Google Pay together handled 77.4% of all UPI transactions. But in October they held only 22.8% of RuPay credit card AutoPay transactions on UPI, while Paytm alone held 40% (Business Standard, citing NPCI data). That 22.8% is the two apps combined, so Google Pay's own share is lower.

When I tried to find where to start AutoPay in Google Pay, I couldn't. Google's help pages explain why it's easy to miss: the Autopay screen under the profile picture only lists requests that arrive from merchants. The in-app route is tucked inside individual bill pages, and it currently covers only postpaid mobile, electricity and broadband bills.

I'm treating "it's hard to find or limited" as a hypothesis, not a fact. It's based on public data, a help page and one person's experience.

## 2. Who this is for

People who pay the same bills every month, such as electricity, broadband and mobile, and would rather not remember each due date. I'm most interested in those who pay with a RuPay credit card.

## 3. What I'd change

**Right after someone pays an eligible bill, show a clear, simple offer: "Pay this automatically next month?"**

It would explain in plain words how AutoPay works: the maximum amount, the date, and how to cancel. If the user agrees, it would use the same in-app AutoPay setup Google Pay already has, so very little new needs to be built. If the user's chosen payment method is a RuPay credit card, the offer would use it, provided that's supported.

The idea is to show the option when the person is already thinking about the bill, instead of expecting them to go looking for it.

## 4. What's in and out

**In:**
- The AutoPay offer on the confirmation screen, for the bill types where in-app AutoPay already works
- A short explanation of limits, timing and cancellation
- RuPay credit card as a payment choice, if supported

**Out (for now):**
- New bill categories
- Moving AutoPay from other apps, which already exists
- Bill reminders, which already exist
- Cashback or rewards for turning on AutoPay. In a separate simulated A/B test I built, a cashback banner gave a lift that faded and more refund requests. That was synthetic data, so I treat it as a reminder to be careful with incentives, not as evidence.

## 5. User stories

- As someone who pays an electricity bill every month, I want to be offered AutoPay right after I pay, so I don't have to remember next month.
- As someone nervous about automatic debits, I want to see the maximum amount, the date and how to cancel before I agree, so I feel in control.
- As someone who prefers paying with my RuPay credit card, I want AutoPay to use that card, so I can pay bills the way I choose.

## 6. How I'd measure success

**Main metric:** the share of users who set up AutoPay within 7 days of paying an eligible bill.
- *Numerator:* users who completed AutoPay setup in that window.
- *Denominator:* users who paid an eligible bill in the test period.

I chose it because it is the exact behaviour I want to increase and it can be measured inside the test.

**Second metric:** the share of AutoPay setups funded by a RuPay credit card, since that's where the market gap is.

**Guardrails (these must not get worse):**
- Failed AutoPay debits
- AutoPay cancelled within 30 days, which would suggest people didn't understand what they agreed to
- Support tickets about unexpected charges
- The normal bill payment completion rate, because the offer must not get in the way of paying

I don't have a baseline for any of these. I would take it from internal data before the test.

## 7. How I'd test it

- **Who:** users completing an eligible bill payment, split randomly 50/50 by user.
- **Control:** today's confirmation screen. **Variant:** the same screen with the AutoPay offer.
- **First check:** confirm the split really is 50/50 before reading any result. A broken split can make a result look better or worse than it is.
- **How long:** at least four weeks, because bills repeat monthly and early excitement can fade. I'd judge the result mainly on the later weeks.
- **Sample size and minimum effect:** I'd set the smallest improvement worth shipping with the team, then calculate the sample size from the real baseline.
- **Look at segments:** new vs repeat AutoPay users, and users with an @oksbi handle, who have an extra setup step.
- **Decision rule:** ship if the main metric improves by at least the agreed amount and no guardrail gets worse. If the main metric improves but a guardrail worsens, rerun with a fix. If there is no clear improvement, don't ship.

## 8. Risks and open questions

- **I could not confirm that a RuPay credit card can fund AutoPay inside Google Pay.** This is the first thing I'd check. If it isn't supported, the first piece of work would be making it possible.
- **A post-payment AutoPay offer may already exist.** I would check the app and Google's product team before building anything.
- **Trust.** Some people are wary of automatic debits. The explanation on the offer matters as much as the button.
- **Rules and limits.** AutoPay has amount limits and approval rules set by banks and the payment network. I'd confirm the current ones.
- **Bank and handle support.** Some users need an extra UPI ID before AutoPay works.
- **No user research yet.** Before building, I'd talk to five to eight people who pay recurring bills, and look at where users drop off in the AutoPay setup.

## Sources
- Business Standard, "Big on UPI, behind on RuPay: PhonePe, Google Pay trail smaller apps", 16 Nov 2026 (NPCI data)
- Entrepreneur India, UPI October 2026 totals
- Google Pay Help: "Learn how to manage recurring payments on Google Pay", "Pay bills using Google Pay", "Add or remove a RuPay credit card on Google Pay", "About AutoPay in Google Pay"
- Google Pay listing, Apple App Store India

All sources checked 21 November 2026.