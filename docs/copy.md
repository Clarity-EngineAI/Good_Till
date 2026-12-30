# Copy

Every user-facing word. Code copies from here verbatim. Change words here first, then in code.
Rules: NZ English, no em dashes, no emojis, "we" for the product, "I" for Brad.

## Landing page

**Headline**
Your WOF ran out three weeks ago.

**Subhead**
Good Till keeps every date your business can't afford to miss in one list. WOFs, rego, insurance, licences, first aid tickets. We email you before they lapse, and we keep emailing until it's sorted.

**Button**
Track five dates free

**Under the button**
No card. Takes about two minutes.

**Waiting list version of the button (Phase 1)**
Tell me when it's ready

### The problem
**You already had a reminder. You snoozed it.**
A calendar alert goes off once, usually while you're on a ladder. Then it's gone. Nobody else in the business knows it existed, and the first you hear of it again is from an insurer, an inspector or a client asking for a certificate you can't produce.

### How it works
1. **Tell us your trade.** We'll start your list with the usual suspects, so you're not staring at a blank page.
2. **Add the dates.** Just the expiry and how often it renews. Do three now and the rest when the paperwork turns up.
3. **Get on with your day.** We email at 60, 30, 14, 7 and 1 day out. Miss it and we'll be back every week until you hit Renewed.

### For staff
**Dave's first aid ticket is Dave's problem. Until it isn't.**
Put Dave's email against his ticket and he gets the reminders. He doesn't need a login or an app. If it goes overdue, you hear about it too.

### What people track
WOF and CoF. Rego. Public liability and vehicle insurance. Practising licences. First aid certificates. Site passes. Test and tag. Fire extinguisher checks. The lease. The domain name everyone forgot was on the old manager's credit card.

### Pricing
**Free** for your first five dates. **$15 a month** when you need more. **$39 a month** when you have a crew. Our first 50 paying customers get $12 and $29 for their first year. Cancel whenever you like, from your own account, without emailing anyone.

### Questions
**Can't my calendar do this?** Once, yes. It won't chase you, it won't chase Dave, and it won't show you the whole business on one screen.
**Do my staff need accounts?** No. They get an email with a button.
**What happens when I renew something?** Click Renewed and we move the date forward a year, or whatever cycle you set. Change it if the new date is different.
**Is it only for tradies?** No. Anyone with things that expire. Tradies just have more of them.

### Closing
Five dates, free, in the next two minutes.

### Footer
I'm Brad. I build Good Till in Auckland at Clarity Engine. [One true sentence about why. Brad to write.] Email me and I'll answer.

## Prompt page

**Headline**
Find out what your business is still paying for.

**Subhead**
If your AI assistant is connected to your work email, paste this in. A few minutes later you'll have a list of the subscriptions, policies and renewals it can find, what each one costs, and when it's next due.

**Button**
Copy the prompt

**Straight after the prompt**
It won't find everything. It can only see what was emailed, and assistants skim. Treat it as a good first pass, and check each row against the email it quotes.

**Next step**
**Now stop them sneaking up on you.**
Paste the results into Good Till and we'll email you before each one renews. Free for your first five.

**The prompt**
```
You have access to my business email. Find the recurring things my
business pays for or must renew. Read only, take no actions: do not
unsubscribe, reply, archive or delete anything.

1. Search the last 13 months for receipts, invoices, renewal notices,
   payment confirmations, price change notices and policy or licence
   renewals. Run several searches with different terms, and say which
   you ran.
2. Group results by supplier. Ignore one-off purchases.
3. Return one table with these columns:
   name, category (Subscription / Insurance / Compliance / Other),
   cost, currency, billing cycle (monthly / annual / other),
   last charged (date), next renewal (date, or "unknown"),
   billed to (the email address), confidence (high / medium / low),
   evidence (subject line and date of one email).
4. Then list separately:
   - anything renewing in the next 60 days
   - price rises in the period
   - possible duplicates (two tools doing the same job)
   - anything billed to an address that looks like a former staff member
5. Give totals per month and per year, counting only high and medium
   confidence rows.
6. Finish with what you could not check and why. Do not guess a date
   or an amount. Write "unknown" instead.
7. Last, output the table again as CSV in a code block, with this
   header row exactly:
   name,category,cost,currency,billing_cycle,last_charged,next_renewal,billed_to,confidence,evidence
```

## To write before Phase 3
- Reminder email: subject and body for 60, 30, 14, 7, 1 day and overdue.
- Weekly digest email.
- Renewed confirmation screen.
- Error and empty states.
- Import review screen: headings, row warnings, the Free plan choose-five message.
