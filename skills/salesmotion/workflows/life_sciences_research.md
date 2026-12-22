# life_sciences_research

Life Sciences: turn a theme (oncology breakthroughs, a modality, a readout season) into a ranked shortlist of companies with source links, searched across announcements, press releases and trials.

## Inputs

Required (take from the user's message):

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `theme` — The theme to research, e.g. "oncology breakthroughs" or "gene therapy manufacturing"
- `therapeuticArea` — Optional: one therapeutic area to narrow to, e.g. oncology
- `withinDays` — Optional: how many days back to look, at most 730 (default 90)

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Research this theme across life sciences companies: <the theme the user named>.
Deliver a ranked shortlist of companies with the evidence and a source link for each.

## Plan the wordings

search_life_sciences_events matches words, not meaning. Turn the theme into 3-6 wordings that an announcement,
a press release or a trial record would actually use, and search each one. Use "quoted phrases", OR for synonyms and -word to cut noise.

Worked example, "oncology breakthroughs": "Breakthrough Therapy Designation", "accelerated approval",
"topline results" OR "met primary endpoint", "objective response rate", and the congress names ASCO, ESMO, AACR
combined with data or presentation. Add therapeuticAreas=["oncology"] to keep to oncology companies (it filters the company,
so the disease still belongs in the query).

## Gather

1. search_life_sciences_events with withinDays=90, sources=["events","press"], perPage=10, one call per wording.
   Events carry regulatory, trial-result, partnering and financing announcements; press releases carry the company's own words.
2. For pipeline depth, run the strongest one or two wordings with sources=["trials"]. Trial hits show the NCT number, phase and status.
3. If a result says some sources did not answer, repeat that call once with only those sources, and say so if it is still missing.
4. Event search is free of the weekly search allowance, so page on (page=2, up to perPage=50) while new companies keep appearing.
   Opening the companies in search_life_sciences_companies and add_accounts still count against the organization's allowance.

Merge the results by company, not by hit: one company with several hits across sources is one entry, with the hits as its evidence.

## Check the best candidates

For the 5-8 strongest companies:
- get_company_news with the Company ID, for what else is happening there.
- get_clinical_trials with the Company ID, for the pipeline behind the announcement.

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
- Give every claim a date and a link to its source. Say which source type it came from (event, press release, trial).
- A match on the words is not proof of the theme. If a hit only mentions it in passing, drop the company or label it weak.

## Deliver

A ranked shortlist, strongest first. Per company: name and domain, why it fits the theme in one sentence, the best two or three pieces of
evidence (date, source type, link), the stage of the lead program if known, and a next step. Rank by the strength and recency of the
evidence, not by the number of hits. Say plainly if fewer companies qualify than expected, and list the wordings you searched.

Then offer to track the picks: add_accounts adds them to the workspace (it needs a read-write connection; say so if it is not available).

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
