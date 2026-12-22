# prospect

Write a personalised outreach sequence for the right people at an account, using your company's Prospector setup (personas, products, angles, case studies, writing style) and Salesmotion's account research. Drafts only; nothing is sent.

## Inputs

Required (take from the user's message):
- `company` — Company name or domain

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `person` — Optional: who to write to. If omitted, the best contacts for your personas are chosen.
- `persona` — Optional: persona name from your setup, or a role to target (e.g. 'L&D leaders')
- `product` — Optional: product or offering to pitch
- `steps` — Optional: number of touches, 1-6 (default 3)
- `channel` — Optional: 'email' (default), 'linkedin' or 'mixed'

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Write a 3-touch outreach sequence to the best contacts for our personas at <the company the user named>, the way our Salesmotion Prospector would:
our positioning and writing style, their account's real situation.

## 1. Our setup

get_prospecting_setup — read the seller profile, personas, products, persona → product pairings, messaging angles,
case studies, writing rules, language and signature. Use the rep's style where it conflicts with company guidelines.
If it is not available, or a part is not set up, say so in one line in the output and ask the rep only for what is
missing and needed (who to target, what to pitch). Never invent positioning, products or customers.

## 2. The account

1. account_insights with query="<the company the user named>" — key insights, value hypotheses and three whys.
account_insights prints the account's Account ID on its first line; pass it as accountId to get_signals and get_contacts.
If account_insights returns not_found or multiple_matches:
- multiple_matches: re-call account_insights with the accountId of the best match.
- not_found: the company may not be in the account list, or this may be an API-only organization.
  Fall back to get_company with input=<domain> and build from the company sub-resource tools
  (get_company_news, get_company_jobs, get_company_earnings_calls, get_company_filings).
  Say clearly which path you used, because the depth of the answer depends on it.
2. get_signals with accountId — recent events. get_signal on the one or two that best fit the persona, for specifics.

## 3. Who to write to

get_contacts with accountId. Match each contact's title to the personas' titles.
Pick up to three people who own the problem the account's situation points to; get_contact on each for
talking points, email and phone. Skip people who have left. If no one matches, say so and name the roles to find.

## 4. What to pitch

Use the persona → product pairing from the setup when there is one. Otherwise pick the product whose use cases best answer the persona's pain points and this account's situation. With no products set up, use the seller profile.
State in one line which product and which angle you chose, and why.

## 5. Write

3 touches per person. Every touch is email.
- Touch 1 opens with something only true of this account (an insight or a signal, with its date), tied to the
  persona's pain point; then one line on how we help; then one small, specific ask.
- Later touches each add something new (a different signal, a case study from the setup, a useful question).
  Never 'just following up' or 'bumping this'.
- Emails 50-120 words, subject under 6 words. Follow the language, company guidelines, the rep's style and
  signature from the setup.
- Proof points only from the setup's case studies and seller profile. Never invent a customer, metric or result.
- Give the wait in days between touches.

## 6. Email addresses

Use only the email address get_contact returns, with its status. If there is none, write "No email in Salesmotion"
for that person. Never guess or construct an address. Do not start a lookup unless the rep asks for one: lookups
use the workspace's contact credits. When the rep does ask, and look_up_contact_details is available, look up only
the contacts they named, then read the result with get_contact once get_contact_lookup says it has finished.
For people who are not tracked contacts (also at a company that is not an account), look_up_contact_details takes
companyId with titleQuery or linkedInUrls and returns verified emails directly; offer it, and run it only on a yes.

## Deliver

1. One line: setup used, and anything missing from it.
2. Per person: name, title, persona, email (or the line above), why them, the angle, then the sequence:
   touch number, channel, wait in days, subject, body.
3. Ask the rep to review and edit.

## After the rep approves

Only on the rep's go, and only with tools that are attached in this conversation:
- An email tool (e.g. Gmail or Outlook) — save each first touch as a draft to the person's address. Never send.
- A sales engagement tool (e.g. Outreach or Salesloft) — offer to add the person as a prospect and enrol them in a
  sequence the rep names, with the written copy in that tool's personalisation fields or as manual steps.
  Confirm the person, the sequence and the copy before you enrol anyone.
- Otherwise, the drafts are ready to copy.

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
