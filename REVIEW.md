# Reviewing the Russian translation

The test is whether a Russian reader can follow **the same argument**, in idiomatic Russian,
with the same distinctions, qualifications and open questions. An elegant sentence can grant
precisely what the English disputes.

Translators and reviewers use [the translation conventions](.github/copilot-instructions.md),
[Attribution and critique](#attribution-and-critique) and the [checks below](#1--mechanical-gates-must-be-green).
Reviewers also follow [Reviewer duties](#reviewer-duties) and the [report format](#review-output-format).
The coordinator uses [the shared policy](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#coordinating-a-round)
in `..\science-of-logic\REVIEW.md` and [the Russian panel settings](#the-critique-loop).

## Attribution and critique

Preserve the [English distinctions](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#attribution-and-critique)
between what the source says, what the local argument establishes, what we reconstruct from
the method and what we judge. Translation neither proves nor refutes the English argument.

- **Owner and strength.** Follow the subject of each inference, including through objections
  and replies. Whose criterion is it, and whose conclusion? *Argues* need not mean
  «доказывает». A verb of success can settle a disputed step before the reader reaches it.
- **Scope.** Keep restrictions attached to the same subject. "Does not use it as the name of
  his method" is not «никогда не пользовался». Preserve concessions, changes of scope, questions
  and hypothetical examples as such. Do not make the historical conditions of a beginning
  its logical justification or confuse either with entry into a standpoint.
- **Categorial role.** Identify a term by what it does. Ordinary «основание» need not assert
  Ground; an innocuous English *something* may suggest the technical «нечто» before its
  introduction. Show the reading invited by the Russian and the distinction at stake.
- **Scientific claims.** Keep logical derivation, concrete realization and the argument
  connecting them distinct. A categorial claim does not deduce a physical law or make a
  concrete claim immune to science. Neither strengthen the objection nor lose a concession.

A faithful rendering of a questionable English claim is **not** a mistranslation. Route the
problem, or an improvement discovered in translation, for English review with the paired
passages. Do not silently correct the argument in Russian.

Russian-only notes may document edition-specific wording or provenance when they explain a
translation choice. Route new evidence or an interpretive gloss for English review when it
changes the reader's grounds, scope or inferential steps; if accepted, reflect the change in
English and keep the Russian aligned.

## The critique loop

Translate only settled, authorized English. Review the frozen EN/RU pair with the full
`ГЛОССАРИЙ.md` on identical independent whole-file briefs. The three generalists are
`translation-reviewer-{gpt,claude,gemini}`; use the model, effort and context tier in
[this book's settings](.github/copilot/settings.json) explicitly for Desktop children.
The [shared critique loop](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#the-critique-loop)
governs coverage, late additions and the stop condition. Check every imported repair against
both its English context and the surrounding Russian, including established recaps.

## Bounded facet reviews

For an authorized supplement or recovery, use the [shared facet policy](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#bounded-facet-reviews)
and the relevant model-neutral Russian profile:
[argument](.github/agents/translation-reviewer-argument.agent.md),
[language](.github/agents/translation-reviewer-language.agent.md),
[sources](.github/agents/translation-reviewer-sources.agent.md) or
[science](.github/agents/translation-reviewer-science.agent.md).
Use both frozen texts. A facet does not represent a whole-file review.

## Reviewer duties

Review only; do not edit or stage repository files. Verify the named EN and RU revisions,
including uncommitted candidates, rather than assuming `HEAD` is the text under review.
Report missing inputs. Generalists run the gate first and read the full pair line by line.
Facets use the supplied results and read their assigned span with enough context to settle
antecedents and qualifications. Route concerns outside the facet as Questions.

Before seeing peer findings or adjudication, save an independent report in session artifacts
or return it to the coordinator for preservation if you lack file access.
On long assignments preserve enough coverage and open questions to resume; identify unread
material. Report only checks you could and did perform. A reviewer confined to the supplied
texts can assess correspondence without certifying the editions or widening access.

Observe [source permissions and quotation rules](.github/copilot-instructions.md#проверка-цитаты).
Check all quotations, including fragments and ellipses, and attributed paraphrases within
scope. Distinguish titles and mentions. A suspicion that depends on an unread witness is a
Question naming the missing evidence. A disclosure error or a contradiction demonstrable
from the manuscripts can be a finding without that witness.

## Local review-value record

For bilingual work, point the Russian handoff to the [one private English round record](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#local-review-value-record).
Identify **both** revisions and the disposition of any English follow-up, including changes
mirrored back into Russian. Preserve the original pair, reports and cited diffs; write a
new comparison under a new name.

## 1 — Mechanical gates (must be green)

From the Russian root (use `npx.cmd` in Windows PowerShell):

```text
npx -y -p markdown-it@14 node tools/check-synopsis.js
```

Read the `markdown-it` version and path, results and each `?` advisory. **`SKIPPED` is not
a pass** even with exit code zero. Restore the parser and rerun. The optional pre-commit
hook runs this checker only.

For §10 onward it checks the abstract's emphasis boundaries and balanced `<em>` counts
(roman titles and terms are allowed; long gaps are advisory), consecutive numbered sections
and `## Кода`. For numbered installments it checks LaTeX math forms, rendered README links
and selected heading references such as `§NN, IV` and `§NN, II.4`. The canon denylist scans
installments and README, masking matched `«…»` spans within a line. This does not verify
quotations, essays, the Russian glossary, file bytes or anything against English.

**Check the mirror separately.** From the English root, for example:

```text
node tools\check-mirror.js ..\nauka-logiki --file 10
```

Confirm the intended files exist and match the selector. Use the leading date for an essay;
omit `--file` for the corpus. In paired directories the tool looks for a translation of each
selected English file, compares line counts and the multiset of matched `§NN` strings per line,
and suggests length outliers for reading. It cannot decide meaning or detect every reference.
Name inherited failures separately, not as a clean corpus result.

**Check blank-line positions, bold delimiters and working-file bytes too.** For example,
from the Russian root, substituting the actual pair for other texts:

```powershell
$nn = '10'
$en = Get-Item "..\science-of-logic\synopsis\$nn-*.md" -ErrorAction Stop
$ru = Get-Item ".\конспект\$nn-*.md" -ErrorAction Stop
if (@($en).Count -ne 1 -or @($ru).Count -ne 1) { throw 'Expected one EN/RU pair' }
$e = [IO.File]::ReadAllText($en.FullName) -split '\r?\n'
$text = [Text.Encoding]::UTF8.GetString([IO.File]::ReadAllBytes($ru.FullName))
if ($text -match '^\uFEFF|(?<!\r)\n|\r(?!\n)') { throw 'Check RU BOM or line endings' }
$r = $text -split '\r?\n'
if ($e.Count -ne $r.Count) { throw 'Unequal line counts' }
for ($i = 0; $i -lt $e.Count; $i++) {
  $bold = [regex]::Matches($e[$i], '\*\*').Count -ne [regex]::Matches($r[$i], '\*\*').Count
  if ($bold -or (($e[$i] -eq '') -ne ($r[$i] -eq ''))) { "Check line $($i + 1)" }
}
```

Inspect each reported line. Equal counts cannot show whether the **same idea** is emphasized.

## 2 — Translation review (RU-specific)

- Compare each line with the settled English, including abstract, headings, references,
  emphases and notation. Check the README entry separately. Look for additions as well as
  omissions; an entire qualification can disappear without changing the line count.
- Read the Russian as Russian. Check [ambiguities](.github/copilot-instructions.md#двусмысленности-какие-ловятся-разбором-а-не-слухом),
  false friends, technical distinctions, register and each paragraph's closing judgment.
  Check a proposed replacement against [ГЛОССАРИЙ.md](ГЛОССАРИЙ.md) and settled siblings:
  the diagnosis may be right while the remedy borrows a term used for something else.
  Do not polish away a deliberate repetition. State qualifications in the argument itself;
  do not narrate the draft's repair.
- Judge a quotation against the **named Russian edition**, not another translator's words.
  An edition difference is not in itself a defect; an alteration of the cited text or a
  change in sense matters. Check the lead-in and surrounding terminology independently.
  Use established provenance where applicable; disclose a change of source basis.

## 3 — Consistency & fidelity

Read the cited installments to verify references, ordinal claims, what was established and
what remains open. A heading match cannot do this. When a claim changes, run
`npx -y -p markdown-it@14 node tools/list-inbound.js NN` in the Russian checkout. The fresh
integration reader checks every candidate, the abstract, later recaps, Кода, forward pointers
and README against the amended argument and English counterpart. The list can include an
external author's section number and miss an uncited paraphrase. Search distinctive old wording
too. Propagate canon changes across affected uses, glossaries and both indexes.

## Severity rubric

Rate the reader's loss, not the length of the repair.

- **Blocker** — Russian asserts what English denies, factual error, canon violation or failed gate.
- **High** — changed claim, lost distinction, misattribution, unreadable passage or reference
  sending the reader to the wrong argument.
- **Medium** — terminology or register drift, a calque that costs the sentence its force,
  or a paragraph that loses its verdict.
- **Low** — grammar, idiom, spelling or local polish with a concrete payoff.
- **Optional** — taste. Do not press a preferred synonym.

## Review output format

1. **Verdict** — publishability and blockers within actual coverage; complete, partial, blocked
   or bounded recheck.
2. **Verified checks** — both revisions, scope, parser receipt, advisories, mirror comparisons,
   sources and limits. Distinguish supplied results from your own.
3. **Findings** — by severity, stable ID, paired file and line evidence, *fix* or *hold* with
   reason. Show what the reader loses. Name the actual witness and locus for source claims.
4. **Questions** — missing evidence, judgments for the author or a proposed rule change and its basis.
5. **Handoff** — identify the report, remaining work and any issue for English review.
