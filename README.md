# Making AutoPay Easier to Start in Google Pay

A short product proposal I wrote to practise thinking like a product manager: find a gap in public data, work out why it might exist, propose one small change, and say how I would test it.

**About this project:** it is a self-initiated exercise and is not affiliated with Google. It uses public sources only. I did not interview users and I had no access to Google's internal data, so the reasons behind the gap are hypotheses, and I mark what I could not verify. The wireframes are illustrative and are not Google's design.

## The question

Google Pay is one of the two biggest UPI apps. Why does it hold such a small share of AutoPay on RuPay credit cards, and what could it change?

## What the data shows

- PhonePe and Google Pay together handled 77.4% of all UPI transactions in September 2026.
- In October 2026, the same two apps together held only 22.8% of RuPay credit card AutoPay transactions on UPI, while Paytm alone held 40%, even though Paytm's share of all UPI transactions was about 8% in September.
- The 22.8% is two apps combined. The source does not give Google Pay's own share, so Google Pay alone is lower.

*Source: Business Standard, "Big on UPI, behind on RuPay: PhonePe, Google Pay trail smaller apps", 16 Nov 2026, citing NPCI data.*

## What I found in the product

From Google's own help pages:

- AutoPay can start in two ways. On the **merchant route**, you choose UPI AutoPay on a merchant's app or website and approve the request in Google Pay. On the **in-app route**, you set it up from a bill page, which currently works only for postpaid mobile, electricity and broadband bills.
- Users whose UPI ID ends in @oksbi must create an additional UPI ID before AutoPay works.
- As a first-time user, I could not find where to start AutoPay. That is one person's experience, not proof about most users.

**What I could not confirm:** whether a RuPay credit card can fund AutoPay inside Google Pay.

**Ideas I ruled out because they already exist:** bill reminders, and moving AutoPay mandates from other apps.

## My hypothesis

AutoPay with a RuPay credit card is hard to find, or not clearly supported, inside Google Pay. I also considered two others: setup takes too many steps, and people worry about automatic debits. The full table of what I would expect to see for each is in the fact sheet.

## The proposal

**Right after someone pays an eligible bill, offer to pay next month's bill automatically.** The offer would show the maximum amount, the timing and how to cancel, and it would use the same in-app AutoPay Google Pay already has. If a RuPay credit card is supported, it would be a payment choice.

I kept cashback and rewards out of scope on purpose. In a separate project, a simulated A/B test, a cashback banner gave a lift that faded and more refund requests. That was synthetic data, so I treat it as a reminder to be careful with incentives and not as evidence about Google Pay.

## How I would test it

- **Main metric:** the share of users who set up AutoPay within 7 days of paying an eligible bill.
- **Guardrails:** failed debits, cancellations within 30 days, support tickets about unexpected charges, and normal bill payment completion.
- **Plan:** a random 50/50 split by user, check the split before reading any result, run for four weeks, and judge mainly on the later weeks.
- **Decision rule:** ship if the main metric improves by the agreed amount and no guardrail gets worse.

## Risks and open questions

- RuPay credit card support inside Google Pay is unconfirmed.
- A post-payment AutoPay offer may already exist.
- Limits and approval rules set by banks and the payment network need checking.
- Some people distrust automatic debits, so the explanation matters as much as the button.
- Before building anything, I would talk to five to eight people who pay recurring bills and look at where users drop off during setup.

## Files

| File | What it is |
|---|---|
| `01_fact_sheet.md` | Sources, the facts I used, what I observed, my hypotheses and the problem statement |
| `02_requirements.md` | A short requirements document, success metric and experiment plan |
| `wireframes.pdf` | Three illustrative screens: today, the offer, and AutoPay on |
| `slides.pdf` | A five-slide summary |

## Limitations

- Public sources only. The share figure comes from a news report of NPCI data.
- No user research and no internal data.
- The reasons behind the gap are hypotheses.
- Help pages and app screens change, so this reflects what I checked on 21 November 2026.

*Asmi Banthia*