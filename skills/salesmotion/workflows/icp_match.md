# icp_match

Life Sciences: score companies against a multi-criteria ideal customer profile. Maps each criterion to a filter or a text search and returns a scorecard with evidence and links, or unknown.

## Inputs

Required (take from the user's message):

Optional modifiers (apply only if the user mentions them, otherwise use the defaults built into the workflow):
- `icp` — The ideal customer profile with its criteria, pasted as the user wrote it
- `maxCompanies` — Optional: how many companies to score (default 15)

## Workflow

Follow this exactly, using the Salesmotion connector's tools by the names given.

Score life sciences companies against this ideal customer profile and return a per-company scorecard.

Profile: <the profile the user pasted>

## 1. Turn the profile into criteria

List each criterion on its own line and decide how to test it. Structured criteria narrow the list with filters; the rest are checked per company with text search.

- Phase of an asset: filters.highestPhases or a trial filter with registeredPhases.
- Therapeutic area and modality: companyTagFilters (values from get_life_sciences_filter_values, kinds therapeuticAreas and modalities), or a trial filter.
- Indication or population: filters.indications (values from the indications list) or a trial filter with keywords.
- Where the buying centre is: filters.headquartersLocations (geo:US, geo:DE, see the headquartersLocations values).
- A function exists (HEOR, RWE, medical affairs): filters.jobTitleKeywords with those titles tests open roles; a missing posting is not proof the function is missing.
- Size and stage: employeeCountMin/Max, stages, organizationType corporate.
- A dated trigger in the next 12-24 months (PDUFA date, readout, launch): search_life_sciences_events with withinDays up to 730 and wordings an announcement or
  a filing would use: "PDUFA", "target action date", "topline", "data readout", "expected launch", "NDA submission". The trials source shows primary completion dates.
- Dependence on lab values or a measurement (an endpoint such as LDL-C or HbA1c): search the trials and press sources for the biomarker or endpoint name.

Worked example, a profile with six criteria: (1) blind-spot populations such as GLP-1, obesity, MASH, Lp(a), ApoB, longevity; (2) a US buying centre; (3) an asset in
phase 1-4; (4) lab-value dependency; (5) a dated trigger in 12-24 months; (6) an RWE/HEOR function. Map it like this: (2) headquartersLocations geo:US; (3) highestPhases
phase1 to phase4; (1) indications and trial keywords per population; (6) jobTitleKeywords ["HEOR","real-world","medical affairs"]; (4) and (5) per company with text search.

## 2. Narrow, then count

Use only the structured criteria in filters. Run count_life_sciences_companies and narrow until it is a list worth reading. If one criterion is a hard requirement, put it in the
filters; if it is a preference, keep it for the scorecard. Then search_life_sciences_companies with a small perPage up to 15 companies in total (each new company uses the weekly search allowance).

## 3. Search the text for the rest

search_life_sciences_events is free. Run it per criterion, in the sources events, press and trials, withinDays=730 for triggers, and add therapeuticAreas when it helps.
It matches words, not meaning, and stems them. Two traps:
- Short names with symbols collapse: Lp(a) is read as the bare word "lp", which matches far too much. Search "lipoprotein(a)" or "Lp(a)" as a quoted phrase together with the trials source,
  and add a second wording such as "lipoprotein a" OR "Lp(a)". The same holds for other symbol names: quote them, and check the hits really mention the term.
- A bare list of words means all of them; use OR for synonyms.

Check the leading companies one by one: get_company_news, get_clinical_trials and get_company_jobs with the Company ID.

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
- A criterion is met only with evidence: a date and a link. If you did not find evidence, write "unknown", never "no". Say which search you ran.

## 4. Deliver the scorecard

One row per company, one column per criterion. Each cell is met, partly met or unknown, with the evidence in a few words and its link. Add a total of met criteria and rank by it,
with the hard requirements first. Below the table: the searches you ran, the criteria you could not test and why, and the two or three companies you would pursue first.
Offer add_accounts for the picks (it needs a read-write connection).

Presentation rules (for any output longer than a short message; skip them for an email or DM draft):
- Open with a three-line bottom line: the situation, the opportunity, the next move. No preamble before it.
- Use a table wherever items share attributes: stakeholders (name, title, role in the deal, evidence), SWOT (a 2x2),
  objectives (metric, target, date), actions (owner, action, date), signals (date, type, what it means).
- Keep prose to short paragraphs of at most three sentences. One idea per bullet, no nested bullets.
- Put the source and date in the same row or line as the claim, not in a block at the end.
- Bold only the few phrases a reader skimming for 20 seconds must see. No emoji, no decorative dividers.
- If you can produce a formatted document or artifact, deliver the full output there and keep the chat reply to the bottom line.
