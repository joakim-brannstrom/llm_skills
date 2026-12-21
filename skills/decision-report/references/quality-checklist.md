# Decision Report — Quality Checklist

Defects observed in real decision reports (structure rot, conversion damage,
evaluation drift). Check every item before delivering.

## Structure defects (never ship)

- [ ] Every heading at one level (e.g. all `##`): use real hierarchy — `#`
      title, `##` part, `###` section, `####` subsection. Numbering supports
      hierarchy but never replaces heading levels.
- [ ] List items promoted to headings (e.g. a step rendered as `## 2. Local
      testing`). Steps belong in numbered lists or `Step | Description` tables.
- [ ] Mangled table of contents: page numbers that rot, doubled rows, entries
      not matching body headings. Prefer a plain nested list without page numbers.
- [ ] One logical table split into several tables with repeated header rows.
- [ ] Conversion artifacts in text: stray page numbers, `■` bullets, garbled
      words mid-sentence, a heading that is a mangled word (e.g. `++` from a
      broken "C++" bullet).

## Content defects

- [ ] Criteria invented or redefined during evaluation of a later option.
- [ ] An alternative evaluated against a subset of criteria without a stated
      reason.
- [ ] "Do nothing" alternative missing.
- [ ] Verdict scales mixed within one section (OK/NOK beside Strong/Weak).
- [ ] Unquantified claims where a number exists (sizes, wait times, counts).
- [ ] Open questions silently resolved instead of marked in the text.
- [ ] Background section contains facts no criterion or option depends on.
- [ ] Pro/Con lists padded to equal length, or bullets restating one another in
      other words.
- [ ] A "con" that is normal practice, an evaluation-setup artefact, or an
      unfair comparison (a statistic against a much larger project).
- [ ] A "pro" that is basic usability hygiene any candidate passes (e.g. "an
      edit is reversible").

## Wording (neutral, factual — an internal report, not a sales pitch)

- [ ] No idiom or metaphor standing in for a fact: "a filter away" →
      "trivial to implement: a `needtable` with filter …"; "no container in
      the loop" → "with no container involved"; "something you switch on" →
      "a built-in feature".
- [ ] No advocacy adjectives or adverbs: "clearly ahead" → "ahead", "the
      decisive difference" → "the main difference", "genuinely strong" →
      "strong".
- [ ] No intensifiers with no fact behind them: "outright", "at all",
      "sharpest".
- [ ] Claims at the strength of the evidence: a bound is stated as a bound
      ("days of work"), a preference lives in a scored criterion, not in the
      prose.

## Consistency

- [ ] TOC entries == actual headings (names and order).
- [ ] Criterion names identical everywhere (copy the §3 list verbatim).
- [ ] One language throughout; established domain terms may stay in their
      original language but consistently so.
- [ ] Every dated note carries a real date.
- [ ] The summary comparison table covers every alternative described in §4.

## Delivery checks

1. Re-read §3 criteria as a skeptic: are they fair, measurable, and free of
   wording that pre-decides the winner?
2. Re-read the leading alternative: could a team start tomorrow with only what
   is written down?
3. Skim headings + tables only: does the argument survive without the prose?
4. Re-read the prose for tone: any sentence that reads like a sales pitch —
   rewrite it as a statement of fact ("is a filter away" → "is trivial to
   implement with …").
5. Read every Pro/Con bullet and ask: does this change the choice? Cut
   hygiene, normal practice, setup facts and restatements.
