# Google Pay AutoPay: Fact Sheet and Problem Statement

*Prepared 21 November 2026. This work uses public sources only. I did not interview users and I had no access to Google's internal data.*

## Task A: Facts I'm using

1. **UPI is huge and still growing.** UPI processed a record 25.47 billion transactions worth ₹31.53 lakh crore in October 2026.
   *Source: Entrepreneur India, October 2026 UPI totals (NPCI data). Checked 21 Nov 2026.*

2. **Google Pay's overall strength does not carry over to AutoPay on RuPay credit cards.** PhonePe and Google Pay together handled 77.4% of all UPI transactions in September 2026. But in October, the two together held only 22.8% of RuPay credit card AutoPay transactions on UPI, while Paytm alone held 40%, even though Paytm's share of all UPI transactions was 8.1% in September.
   *Source: Business Standard, "Big on UPI, behind on RuPay: PhonePe, Google Pay trail smaller apps", 16 Nov 2026, citing NPCI data. Checked 21 Nov 2026.*
   *Caveat: the 22.8% is PhonePe and Google Pay combined. The article does not give Google Pay's share on its own, so Google Pay's own share is lower than 22.8%.*

3. **There are two ways to start AutoPay in Google Pay.**
   - *Merchant route:* the user picks UPI AutoPay on a merchant's app or website, and a request appears in Google Pay (profile picture, then Autopay, then the Pending tab) for the user to approve with their UPI PIN.
   - *In-app route:* the user opens a biller in the bills section and sets an amount, frequency and end date. Per Google's help page, this is currently available only for postpaid mobile, electricity and broadband bills.
   *Source: Google Pay Help, "Learn how to manage recurring payments on Google Pay" and "Pay bills using Google Pay". Checked 21 Nov 2026.*

4. **There is an extra step for some users.** AutoPay is supported through the @okaxis, @okhdfcbank and @okicici handles. Users whose UPI ID ends in @oksbi must create an additional UPI ID first.
   *Source: Google Pay Help, "Learn how to manage recurring payments on Google Pay". Checked 21 Nov 2026.*

5. **RuPay credit cards have a restriction on Google Pay.** The UPI ID linked to a RuPay credit card works only at merchant checkout, and fails if used for person-to-person payments.
   *Source: Google Pay Help, "Add or remove a RuPay credit card on Google Pay". Checked 21 Nov 2026.*

### What I could not confirm
Whether a RuPay credit card can be used as the funding source for AutoPay inside Google Pay. I found no page that says yes or no. This is the first thing I would check.

### Ideas I ruled out (they already exist)
- **Bill reminders.** Google's App Store listing says users get alerts before payments are due once a bill is linked. A reminder feature would not be new.
  *Source: Google Pay listing, Apple App Store India. Checked 21 Nov 2026.*
- **Moving AutoPay mandates from other apps.** Google Pay's help menu already has a page on transferring AutoPay from other apps.
  *Source: Google Pay Help, "About AutoPay in Google Pay". Checked 21 Nov 2026.*

## Task B: What I found when I looked at AutoPay

I looked for AutoPay as a first-time user and could not find where to start it. Google's help pages show why this could happen. The Autopay screen under the profile picture only lists mandate requests (Live, Pending, Completed) and has no "start" option. The in-app route sits inside individual bill pages and covers only three bill categories. The other route begins on a merchant's app or website.

Where a first-time user could get stuck:
- The Autopay screen shows requests but gives no way to begin, so nothing there points a new user to the in-app route.
- The in-app route is limited to postpaid mobile, electricity and broadband bills.
- Users with an @oksbi handle must first create another UPI ID.
- It is unclear whether a RuPay credit card can fund AutoPay in Google Pay, and I could not confirm it.
- Google's help page has a section for people who can't find the Autopay screen, which suggests the problem is common enough to need documenting.

*This is one person's experience plus help pages. It is an observation, not proof about most users.*

## Task C: The hypothesis I'll build on

**Hidden or limited: AutoPay with a RuPay credit card is hard to find, or not clearly supported, inside Google Pay.**

I find this the most believable because I could not find where to start AutoPay myself, the in-app route covers only three categories, and I found no confirmation that RuPay credit cards can fund it. It would be wrong if RuPay credit card AutoPay is easy to find and widely available in Google Pay, yet usage is still low.

| Hypothesis | If true, I'd expect to see... | It would be wrong if... |
|---|---|---|
| **Hidden or limited** (chosen): users can't find AutoPay, or it doesn't clearly support RuPay credit cards | Few visits to the Autopay screen; few RuPay credit card AutoPay mandates; many support or search queries on how to set it up | RuPay credit card AutoPay is easy to start and widely used, yet share is still low |
| **Hassle:** setup takes too many steps | Many users start approving a mandate but don't finish; failures concentrated among @oksbi users | Most users who start setup finish it, yet usage is still low |
| **Trust:** people worry about automatic debits | Many pending requests declined; mandates revoked soon after approval | Decline and revoke rates are low |

## Problem statement

Google Pay and PhonePe together process about three in four UPI payments (77.4% in September 2026), yet together they held only 22.8% of RuPay credit card AutoPay transactions on UPI in October, while Paytm alone held 40%. People who want recurring bills paid automatically from a RuPay credit card appear to be choosing other apps. I could not confirm whether Google Pay's in-app AutoPay supports RuPay credit cards at all. I assume recurring payments matter because they repeat without effort and help build a daily habit. This assumption is untested.

## Limits of this research
- Public sources only: no interviews and no internal Google data.
- The 22.8% figure combines two apps, and it comes from a news report of NPCI data.
- I could not verify whether RuPay credit cards can fund AutoPay inside Google Pay.
- My own first-time-user observation is a single data point.
- Help pages and app screens change, so this reflects what I checked on 21 November 2026.
- The reasons behind the gap are hypotheses. I would validate them with user interviews and funnel data before building anything.