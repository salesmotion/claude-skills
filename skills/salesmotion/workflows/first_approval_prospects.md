# first_approval_prospects

Life Sciences: biotechs heading to their first FDA approval (none found, Phase 3 completing, FDA decision date set, hiring for publications or medical affairs), ranked, with the source of every signal.

## Inputs

Required (take from the user's message):

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `therapeuticArea` — Optional: one therapeutic area value to narrow to, e.g. oncology
- `decisionWithinMonths` — Optional: FDA decision due within this many months, 1-36 (default 12)

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Find the life sciences companies closest to a first FDA approval that are also building the medical team to launch it,
and rank them for outreach by medical communications, publication planning and CRO teams.

## Find

1. count_life_sciences_companies with these filters (free):
   {"fdaApproval":"noneFound","fdaDecisionWithinMonths":12,"trialFilters":[{"companyRoles":["leadSponsor"],"registeredPhases":["phase3"],"completionWindow":"next12Months"}],"jobTitleKeywords":["publications","medical communications","medical affairs","scientific communications","medical writing"],"companyTagFilters":[{"definitionKey":"organizationType","values":["corporate"]}]}
   If it says it needs the Life Sciences pack, say so and stop. Check values with get_life_sciences_filter_values; never guess them.
2. Aim for 5-40 companies. If fewer, relax in this order and say which you relaxed: drop jobTitleKeywords (check hiring per company in step 4);
   widen the completion window to next24Months; widen fdaDecisionWithinMonths up to 36; drop the Phase 3 trial filter. Never drop fdaApproval or the decision window:
   those are the point. If more than 40, narrow with therapeuticArea.
3. search_life_sciences_companies with the final filters, sort="nextFdaDecisionOn" (soonest first), perPage=10, page on only while the count justifies it.
   If the sort is refused, repeat with sort="relevance" and order by the decision date yourself. Each new company uses the weekly search allowance.

## Verify (the 5-10 best)

4. get_company_jobs with the Company ID and perPage=50: keep titles for publications, medical communications, medical affairs, medical writing,
   scientific communications. Quote the title, the posting date and the link.
5. get_clinical_trials with the Company ID: the Phase 3 trial's registry ID, status and estimated completion date.
6. The FDA decision's source link is in the search result ("source:"). If it is missing, search_life_sciences_events with the product or company name and PDUFA,
   sources=["press"], withinDays=365, and cite the press release. No source found: say "source not available" and do not present the date as confirmed.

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
- FDA approval is "none found", never "none": the records name the applicant only. Say the basis when it is not "own" (parent, acquirer, device, affiliate).
- Give an FDA decision date exactly as precise as the source: a quarter stays a quarter. Registry completion dates are estimates unless the record says actual.
- A hiring signal is an open job posting, not a budget. Label the link to what we sell as a hypothesis.

## Deliver

Open with one line: the filters used, the count, and anything you relaxed. Then a ranked table, best first: company (with Company ID), FDA approval status, next FDA decision
(date, product, source link), Phase 3 trial (registry ID, completion date), open roles (title, date, link), why now, next action. Rank by how many of the four signals are present and how
near the decision is; a company with all four and a decision inside six months comes first. Say plainly if fewer than five qualify.
Offer add_accounts for the ones to follow (it needs a read-write connection) and get_contacts for the medical affairs and publications leads once they are accounts.

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
