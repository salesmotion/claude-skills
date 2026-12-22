# theme_digest

Life Sciences: a digest of what is new for a theme (for example oncology ADC trial starts and big study announcements), by company, from events, press releases and trials.

## Inputs

Required (take from the user's message):

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `theme` — The theme, e.g. "oncology ADC trial starts and big study announcements"
- `sinceDays` — Optional: how many days back to look (default 7, or since the last run)

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Write a digest of what is new for this theme: <the theme the user named>.

## Search

Turn the theme into 3-5 wordings an announcement, a press release or a trial record would use (quote fixed terms, OR for synonyms; for "ADC", also "antibody-drug conjugate"). Run
search_life_sciences_events for each with sources=["events","press","trials"] and withinDays=7, perPage=50, adding therapeuticAreas when the theme names one.
Event search is free of the weekly search allowance. If the user ran this digest before, use the number of days since that run instead of the default.
Page on (page=2) only while new companies keep appearing. If a result says some sources did not answer, repeat the call once with only those.

## Read

Merge the hits by company. Keep what is new inside the window: trial starts and first postings, study results, regulatory steps, partnerships and financings, big study announcements.
Drop passing mentions. Trial hits show the NCT number, phase and status; the date of a trial hit is its last update, so say "updated" and not "started" unless the record gives a start date.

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
- Give every item a date, its source type (event, press release, trial) and a link.

## Deliver

Open with one line: the window and how many companies had news. Then one entry per company, most important first: the company, what is new in one or two sentences, and the link.
Group by type if there are many (trial starts, results, regulatory, deals). Close with the wordings you searched, and say plainly if nothing new turned up.

Finish by telling the user they can schedule this in Claude as a recurring task, for example weekly on Monday morning, so the digest arrives without asking.
Offer add_accounts for companies they want to follow (it needs a read-write connection).

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
