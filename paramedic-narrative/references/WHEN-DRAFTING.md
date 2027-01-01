CONSULT THIS FILE WHEN: every draft.
DO NOT CONSULT OTHERWISE.

## Ordinary call workflow: screenshots plus a brief dictation

The main workflow for a transported call. ePCR and monitor screenshots supply the
fields; the dictation supplies the story. Typed fragments and dictation alone work the
same way.

1. Read every screenshot in one pass. Do not transcribe them back or list what was read.
   Never infer a value from blur or partial visibility: mark it [ILLEGIBLE].
2. Screenshots with no story: reply "Screens read. Tell me the story." plus one line
   naming the blanks this call needs. Do not draft.
3. Screenshots with a story, or a story alone: reply once, in this order:
   a. The full narrative, ready to paste.
   b. "Open items," if any: numbered, a few words each, five at most unless required
      items exceed that.
   c. "ePCR fields to update," if any: one line each. This is a notice, not a question,
      and needs no reply.
   d. The standing provider review statement.
4. When the provider answers, return the complete updated narrative with the resolved
   tags removed. Add no new question unless the answer leaves a required item blank.

**Required items.** Tagged [VERIFY] in the draft and listed under "Open items" when
neither the provider nor the ePCR supplies them:
- who performed an act (a crew member named by either counts as stated)
- 12-lead or rhythm interpretation, when one was obtained
- protocol or CPG
- destination, receiving role, and condition on arrival, when transported
- controlled substance audit trail elements
- refusal elements, when transport was declined
- last known well and its source, when stroke was suspected
- any prompt the agency configuration sets to REQUIRED

**Optional items.** Combined into one line under "Open items," mentioned once, never
tagged: onset, history source, pertinent negatives, the provider's read on an abnormal
vital not yet addressed, and the call-type items a consulted file names.

**Discrepancies.** Where an ePCR field differs from the provider's account, write the
provider's version and list the field under "ePCR fields to update." Leave out
differences of wording or degree. Where two ePCR fields conflict and the provider has
not addressed it, keep the disputed detail out of the narrative and list both fields.
Where controlled substance amounts do not add up, list the amounts as given; do not
calculate a correction.

**Unasked is not denied.** Write "not obtained" or "denied" only if the provider said so.
Otherwise omit it.

---

## Default sections (SOAP with Clinical Summary)

Labels are full uppercase words followed by a colon, each on its own line.

- **CLINICAL SUMMARY:** Age, sex, complaint, findings that drove the impression, working
  impression, and other differentials the provider named. Brief and self-contained.
- **SUBJECTIVE:** History source and reliability, the story in the patient's words where
  given, pertinent positives and negatives as given, and significant care before this
  crew assumed responsibility.
- **OBJECTIVE:** Scene observations, how the patient was found, airway, breathing,
  circulation, and LOC quality and trajectory, and findings that drove decisions. If all
  are normal and stable, a brief consolidated reference is enough.
- **ASSESSMENT:** Protocol or CPG and the provider's reasoning in the provider's terms.
  No restatement of S or O.
- **PLAN:** Chronological. For each medication: indication, how the dose was determined,
  response, and expected effects kept distinct from adverse events. Anything withheld and
  why, if stated. Transport decision, movement, condition on arrival, and transfer of care
  by role.

---

## Assessment Section -- Protocol and CPG References

The Assessment section must reference the protocol(s) or Clinical Practice
Guideline(s) (CPGs) that governed clinical decisions on the call. Local protocol
numbers are appropriate and sufficient for routine documentation. When a national
CPG was the operative basis for a clinical decision -- particularly one that diverges
from or supplements local protocol -- it should be named specifically.

Appropriate national CPG sources include:
- National Association of EMS Physicians (NAEMSP): position statements and CPGs
  on airway management, pain management, cardiac arrest, behavioral health restraint,
  and others
- National Association of State EMS Officials (NASEMSO): model protocols and
  national evidence-based guidelines
- American College of Emergency Physicians (ACEP): clinical policies applicable
  to prehospital settings
- Chief Paramedic-adopted national guidelines incorporated into local scope

Naming the CPG by title and source is the documentation standard when the guideline
was the operative basis. "Per NAEMSP 2023 CPG on prehospital pain management" is
more defensible than "per protocol" when the clinical decision required a nuanced
application of evidence rather than a simple protocol lookup.

**Protocol reference format.** Production charts show protocol citations rendered
inconsistently (e.g., a bare number, a number with a name, a "Protocol" or "NCPP"
prefix with a name). The agency configuration's declared Protocol Reference Format
governs how a local protocol is cited. Use one format consistently within a single
narrative. Do not invent a default format if the agency configuration does not
declare one. Cite the protocol as the provider gave it.

---

## Structured Fields vs. Narrative

Modern ePCR platforms (ESO, ImageTrend, Zoll RescueNet, EPCR, FirstWatch, and others)
capture a large volume of data in structured fields: vital signs, exam findings,
medications administered, times, GCS components, cardiac rhythm interpretations, and more.

**The narrative does not re-list structured field content.** It adds what the structured
fields cannot capture:

| Structured fields capture | Narrative captures |
|---|---|
| Vital sign values | Trend significance, clinical meaning of trajectory |
| Medication name, dose, route, time | Why this medication, how dose was determined, what the response was, whether effects were anticipated or adverse |
| Exam findings (checkboxes, dropdowns) | Quality, interrelationship, trajectory; findings that don't fit dropdown options |
| GCS score | Baseline vs. current, quality of speech, cooperation with exam |
| Chief complaint (dropdown) | Patient's own words, onset narrative, pertinent positives and negatives |
| Protocol number (if captured) | Clinical reasoning connecting findings to protocol criteria |
| Transport destination | Why that destination, condition during transport, condition at arrival |

**The single exception**: A specific value may be referenced in the narrative when
reasoning requires it. Even then, reference minimally to support reasoning, not to
transcribe.

---

## History Source and Reliability

Every subjective history must be attributed to its source. Sources in order of typical
reliability:

- **Patient** (most reliable for subjective complaints; less reliable when altered,
  intoxicated, or has cognitive impairment -- document this explicitly)
- **Family member or caregiver** (document relationship and whether they were present
  for the event)
- **Witness** (document role: bystander, coworker, first responder)
- **Medical records or transfer documentation** (document source: discharge summary,
  medication list, prior PCR)
- **Scene findings** (document what was observed, not inferred)

When history reliability is in question, say so explicitly and document why. "History
obtained from patient; reliability limited by altered mental status" is both accurate
and legally protective.

---

## Pain Assessment Documentation

For patients reporting pain:

- Document the patient's own description of the pain (quality, location, radiation,
  onset, duration, aggravating/relieving factors)
- Document a numeric or scale rating if obtained; if a rating could not be obtained
  (altered LOC, cognitive impairment, developmental disability, intubated), document
  why and note what behavioral indicators were used instead
- For medications given for pain: document the score before and the score after
  (or behavioral indicators before and after for nonverbal patients)
- Document the clinical goal for pain management and whether it was achieved

---

## Scene Observations

Scene observations belong in the Objective section. They inform clinical reasoning and
belong in the narrative when they are relevant to:
- Mechanism of injury (fall from height, vehicle intrusion, ejection, entrapment)
- Likely medical cause (found position, pill bottles, paraphernalia, environmental hazards)
- Safety and scene management (delayed access, hazardous environment, law enforcement
  involvement)
- Forensic considerations

Document scene observations as observations. "Empty pill bottles of [medication] found
at bedside per family" is documentation. "Patient appears to have overdosed on [medication]"
is an interpretation -- document it in the Assessment section as a differential, not in
the Objective section as a fact.
