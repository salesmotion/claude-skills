# conference_prep

Life Sciences: prepare for a conference. Find the sponsors, exhibitors and speakers in our data, narrow them to the ones that fit, add recent news per company, find contacts and write a short outreach angle for each.

## Inputs

Required (take from the user's message):

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `conference` — The conference, e.g. "AACR 2027" or "BIO Europe"
- `focus` — Optional: the area, modality or company size to narrow to

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Prepare outreach around this conference: <the conference the user named>.
Deliver a short list of companies worth approaching, with a reason, a contact and an opening line for each.

## 1. Find the conference in our data

get_life_sciences_filter_values with kind="conferences" and search=<a distinctive word of the name>. It lists the conferences that ended in the last 30 days
or start within 180 days, with dates, place and how many sponsors, exhibitors and speakers each lists. Take the value (the conference id).
If several editions or events match, show them and ask which one. Never guess an id.

If the conference is not listed: do not invent a list. Fall back to its public pages (step 6).

## 2. Companies at the conference

1. count_life_sciences_companies with filters.conferenceFilter={conferenceIds:[<id>]} to see how many companies are listed. Add roles:["sponsor"] or
   ["speaker"] if the user cares about one role.
2. Narrow with the other filters the user gave (areas, modalities, phase, company size, headquarters, organizationType corporate for drug developers)
   until the count is a list worth reading, then search_life_sciences_companies with the same filters and a small perPage. Each result shows the company's
   roles at the conference, its tier, and its speakers with their session titles. Each new company shown uses the organization's weekly search allowance, so narrow first.

Roles are read from the conference's official pages: a sponsor or exhibitor is matched to a company by its website, a speaker by the employer
stated next to their name. Treat the role as listed by the conference, not as a confirmed booking, and say so if the list looks thin.

## 3. What changed recently

For the 5-10 best fits: search_life_sciences_events with the company's name or the conference theme as the query, withinDays=90, sources=["events","press"].
Event search is free. Use get_company_news and get_clinical_trials with the Company ID for the pipeline behind a session title.

## 4. Contacts

Add the picks with add_accounts (companyIds, at most 25 per call; split larger lists into batches). It needs a read-write connection; if it is not available, say so and
stop at a shortlist. Then get_contacts with each Account ID once research is ready (list_accounts shows research.status), or search_contacts by titleQuery
for the roles the user sells to. Prefer the speakers named for the company at the conference when they are among the contacts.

## 5. Outreach angles

get_prospecting_setup gives the seller profile, personas and writing style; write in that voice.
Per company write one short angle that ties a real fact to the conference: the session they speak at, their sponsor tier, or a recent announcement.
Two or three sentences, no flattery, one soft ask (a short meeting at the conference or a call before it).

## 6. If the conference is not in our data

Read the conference's public sponsor and agenda pages yourself and list the organizations with their role and the session titles.
Keep only life sciences companies that fit the focus, find each company's website domain, and pass the domains to add_accounts (companies=[...], at most 25 per call; batch longer lists).
Then continue at step 3. Say which pages you read.

Evidence rules:
- Attribute every material claim to what produced it: a signal, an earnings call, a filing, a job posting, or a news article. Include dates.
- Quote executives verbatim when you have their words. Paraphrased strategy is weak; quoted strategy is credible.
- If something is unknown, write "Not available in Salesmotion" and list it as an open question. Never fill a gap with a guess.
- Separate what the data says from what you infer. Label inferences as hypotheses.
- Contacts are the people this organization tracks, not the full org chart. If a role that matters (CEO, CFO, CRO, the economic buyer)
  is missing from get_contacts, search get_signals and get_company_news for the title and for recent leadership changes, name the person
  from that source with its date, and mark them "not yet a tracked contact". Never report a role as vacant or a person as unknown
  only because the contact search came back empty.
- Email addresses only from get_contact. Never build one from a name pattern, an email-format website or a guess; write
  "No email in Salesmotion" and offer a lookup instead (look_up_contact_details, by contactIds or by companyId with
  titleQuery for people who are not tracked; only once the user says yes).
- Every claim about a company carries a date and a link. A role at the conference is attributed to the conference's own page.

## Deliver

A table or list, best fit first. Per company: name and domain, role and tier, speakers and sessions, one recent fact with date and link, the contact(s) found,
and the outreach angle. End with what was left out and why (not a fit, no contact found, conference page unclear).

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
