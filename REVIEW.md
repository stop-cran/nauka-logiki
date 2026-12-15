# Review checklist & critique loop — *nauka-logiki*

Operational companion to `.github/copilot-instructions.md`. **Single source of truth** for two
roles: the **translator** self-checking *before submitting*, and the **`translation-reviewer-gpt`**,
**`translation-reviewer-claude`**, and **`translation-reviewer-gemini`** agents (a three-vendor panel).
Mirrors the English repo's `REVIEW.md`, plus a translation-specific section. Run every
round.

## Attribution and critique

The shared philosophical contract is canonical in
[English REVIEW.md — Attribution and critique](https://github.com/stop-cran/science-of-logic/blob/master/REVIEW.md#attribution-and-critique)
(local sibling: `..\science-of-logic\REVIEW.md`). This section governs its **preservation in
translation**, checked by the translator and reviewer, rather than duplicating its definition.

- Preserve the English claim's **owner, scope, and warrant**: do not turn our methodological
  inference into Hegel's reported statement, or a criticism of a particular verdict into a denial
  of his method. Preserve concessions and the distinction between a result and its further limits.
- Preserve the English scope markers. Where the English widens or narrows its subject (the
  opening of the whole Logic versus beginnings in general), the Russian must neither drop the
  marker nor let a pronoun or qualifier carry the narrow claim into the wide one. The shared
  rationale and the 2026-12-15 case are in the English contract linked above.
- Check the grammatical owner of a criterion as well as the owner of a quotation. Apply the
  ambiguity checks in `.github/copilot-instructions.md`; a fluent possessive can change the argument.
- Preserve distinctions between entry, justification, and historical conditions where the English
  makes them, without severing their connection. The §02 review (2026-09-30) supplies the case:
  logical presuppositionlessness does not deny historical conditions. Apply the shared contract
  above rather than inventing a separate Russian account of these relations.
- Preserve the distinction between logical derivation, concrete realization, and the warrant
  connecting them. The §09/§27 follow-up (2026-10-01) exposed the risk of making a corrected
  attribution certify Hegel's organic boundary, or making a general derivation certify an
  inorganic extension. Preserve his positive case and the scientific achievement without
  deciding the open question in translation. The English working essay is an advisory case
  study, not a Russian essay or a verdict added to the shared contract.
- Preserve the shared distinction between a categorial limit and scientific immunity. The old
  §19 mirror insulated Hegel's physical claims from mechanics; retaining that blanket guardrail
  would reverse the corrected English. Preserve the scientific check and the separate reservation
  about quantitative equilibrium without making either a verdict on the other.
- Identify a categorial use by its role in the sentence, not by a shared word or stem. Ordinary
  «основание» need not assert Hegel's Ground. Show the distinction lost or the unsupported inference
  invited before reporting a category error; retain the glossary for genuinely technical uses.
- Preserve an example's stated assumptions and hypothetical status. Distinguish an error within
  those assumptions from a further real-world requirement worth investigating. A proposed
  counterexample is not an observed incident, and a mismatch establishes neither the correct
  business rule nor a unique repair. The 2026-12-06 extraction review (EN `80927dd`, RU `e1da3e6`)
  grounds these two checks; their shared rationale is in the English contract linked above.
- Where a reader's question still motivates the essay, preserve its attribution and interrogative
  status. Withdrawing an answer need not remove the question or a qualification that answers it.
  Do not turn the question into an endorsed claim. The 2026-12-06 Layer-and-Clock review supplies
  this case; its shared rationale is in the English guide.
- A faithful translation of a questionable English argument is not a mistranslation. Report the
  issue for **English review**, with its warrant or unresolved question; do not silently repair
  the philosophy in Russian or reject a faithful critical passage merely for disagreeing with Hegel.
- A confined reviewer may have the supplied English installment but not the shared contract or
  primary editions. Name that limit: compare the texts available, and hand off claims requiring
  unavailable evidence rather than certify them or expand tool access.

**Grounding, 2026-09-17:** the §27 calculus correction (`b89ce77`) exposed a criterion-ownership
ambiguity as well as the need to preserve the distinction between textual report and criticism.
Report new rule gaps to the author in Questions; amendments need an observed escape or source.

## The critique loop

1. **Translator** translates/edits an installment (only after its English is settled), runs the
   mechanical checker, submits.
2. **Independent panel** — GPT 6.3 Astra, Claude Opus 5.5, and Gemini 4 Carbon — critiques
   the same frozen EN/RU pair against this file before seeing competing verdicts.
3. **Translator** applies genuine fixes *with judgment*, **holds** the rest *with explicit
   rationale*, propagates any canon change to all installments and both READMEs, re-runs the
   checker, and **verifies**.
4. Repeat until a round is **clean**: no Blocker / High / Medium findings and all mechanical
   gates green. **Stop condition:** once a round yields only **Low / Optional single-word polish**,
   the translation is *settled* — don't spin further rounds chasing taste (diminishing returns).

Never batch ahead of the author's authorization.

**Вставки в готовый текст возвращают раунд к началу.** Позднее добавление в уже вычитанный выпуск —
глосса, цитата, абзац в ответ на вопрос автора — **считается сломанным, пока рецензенты не проверили
его в контексте**. Это самый надёжный источник дефектов в проекте: из четырёх добавлений к §25 одно было
вырезано целиком, три переписаны за два раунда. Типичная беда не ложь, а **столкновение**: вставка
повторяет то, что готовый текст говорит ниже и лучше, и они начинают расходиться — о характере, о
причине или об **уровне** одного и того же хода (черновик §25 вёл абсолютизированный случай *вниз*,
в формальную необходимость, тогда как готовый текст и Кода ведут его *вверх*, в абсолютную).
**Режь, а не латай.**

**Верное возражение ещё не требует новой прозы.** Сильнейший вид этой беды — вставка философски
*правая* и всё же непечатная, ибо возражение, на какое она отвечает, уже отведено в другом месте
выпуска. Прежде чем писать, ищи ответ в самом файле; если он там, всё средство есть одно
предложение, указывающее на него.

**Независимое схождение рецензентов задаёт приоритет проверки, а не заменяет обоснование.**
Проверь общее замечание по источнику или корпусу; исправляй установленный дефект, а неподтверждённое
замечание отклоняй с причиной, даже если несколько рецензентов согласны. **Расхождение — знак идти к
источнику или считать по корпусу**, а не выбирать рецензента; верное средство может не совпасть
ни с одним из предложенных.

**Default to three independent reviewers.** Run `translation-reviewer-gpt` (**GPT 6.3 Astra**),
`translation-reviewer-claude` (**Claude Opus 5.5**), and `translation-reviewer-gemini` (**Gemini 4 Carbon**)
on identical whole-file briefs and the same frozen EN/RU pair. Gemini is a standing member, not
only a tie-breaker. Each reviewer records its own findings before seeing competing reports or
the coordinator's adjudication. Name changes of revision by commit or file hash.
An author-authorized departure from whole-file coverage must follow
[Bounded facet reviews](#bounded-facet-reviews), not silently change a generalist's brief.

The CLI routing is in `.github/copilot/settings.json` under `subagents.agents.<name>`, at `xhigh`
and `long_context` (Gemini 4 Carbon: `high`, its maximum effort). For nested Copilot app sessions, explicitly select the corresponding model,
reasoning effort and context tier at creation; the CLI routing file does not configure those
sessions. Report unavailable models or settings rather than silently substituting. Prefer nested
app sessions to hidden CLI processes for long-running review.

**Run each reviewer as its own child session.** In the Copilot app, create every generalist and
facet with `create_session` as a child of the coordinating session, one reviewer per session and
named for the piece and the reviewer (for example `§NN review — GPT`), rather than as a hidden
CLI subagent. The author can then open each session, watch its progress, and read what it did;
the coordinator can read a quiet reviewer's live `activity` before concluding it has stalled.
A child starts without this conversation, so its kickoff must stand alone: the frozen EN/RU
paths and hashes, the prompt it follows, the permitted evidence, and the report path, with peer
reports and adjudication left out of an independent brief. Record each session id, the requested
model and the observed one (unknown if unavailable) in the local record, and keep the sessions as
evidence until the round is closed. Resume an interrupted reviewer by messaging the same session
so it continues from the last checkpoint its saved report verifies; if none is verified, record
the missing coverage and restart from the frozen brief or follow the recovery rule under
[Bounded facet reviews](#bounded-facet-reviews). A recheck or continuation by the same session is
not a fresh review; start the sequential integration pass in a fresh session.

**Хотя бы один рецензент ≠ модель автора.** Сохраняй кросс-модельную проверку и регрессионный
проход, но не приписывай модели постоянной специальности на основании нескольких раундов.
После правок проверь затронутые замечания и прочти исправленный текст последовательно.
Ограниченный повторный разбор называй ограниченным; не начинай три новые полные вычитки ради
Low / Optional стилистической полировки.

## Bounded facet reviews

**Optional, model-neutral, and explicitly scoped.** The default remains three independent
whole-file reviewers. With the author's authorization, use a facet as a supplement or split an
unfinished broad assignment into separate facet sessions. Do not automatically launch all four
facets, assign a vendor a permanent specialty, or infer a provider failure from an unfinished run.
For a recovery replacement, retain at least two independent whole-file reviews on the same
revision, including cross-model scrutiny of the author. Record the changed coverage plan and any
missing generalist; several facet reports are neither a completed generalist review nor extra
independent vendors. If this overlap is unavailable, surface the coverage gap instead of claiming
the normal panel is complete.

Use the smallest relevant set of prompts:

| Facet prompt | Owned question |
|---|---|
| [translation-reviewer-argument](.github/agents/translation-reviewer-argument.agent.md) | Does the Russian preserve the English inference, owner, scope, concessions, and warrant? |
| [translation-reviewer-language](.github/agents/translation-reviewer-language.agent.md) | Is the Russian idiomatic in the chosen register without changing the English thought? |
| [translation-reviewer-sources](.github/agents/translation-reviewer-sources.agent.md) | Are Russian quotations, paraphrases, editions, and consultation claims accurately distinguished? |
| [translation-reviewer-science](.github/agents/translation-reviewer-science.agent.md) | Does the Russian preserve the scientific distinctions and strength of the English claims? |

These prompts have no model pin. When covering a named panel member's assignment, explicitly
select that member's model, effort, and context settings using the routing above; settings keyed
to a generalist's name do not automatically apply to a new facet agent. Record actual routing
when known and disclose unavailable settings. A standalone supplemental facet does not silently
inherit a panel identity.

**Coordinator supplies a bounded packet.** Name the immutable manuscript path and hash (both
EN and RU for translation), the single facet, assigned sections or line ranges, permitted context
and source access, and a private report path. Supply mechanical results for those same hashes;
an installment-only gate does not cover an essay or prove mirror parity. Distinguish inherited
out-of-scope failures from failures in the assigned text. Keep peer reports, prior adjudication,
and private reasoning out of an independent breadth brief. Rechecks instead receive the accepted
finding IDs, exact repairs, new frozen hashes, and the context needed to test them.

**Reviewer execution contract.**

- Remain review-only: do not edit or stage repository files. Save a report in session artifacts.
  Verify input identity; do not substitute a changing working file for the named snapshot.
- Read the assigned span sequentially with enough surrounding argument to resolve antecedents
  and qualifications. A line boundary is not permission to clip the evidence. Route a material
  out-of-facet concern as a Question rather than silently taking on another full review.
- Save coverage, provisional findings, and unresolved Questions early and after each assigned
  section. Record factual progress, not private reasoning. Revisit a candidate only for new
  evidence or a specific unresolved check; do not repeatedly restart the same enumeration.
  If interrupted, the saved report must say what remains unread.
- Check source and transmission permissions before acquiring or passing source evidence. A public
  URL, an available local file, or permission to review a manuscript does not authorize uploading
  its source editions. Do not fetch an alternate copy to bypass a local-only restriction.
  This evidence rule also governs generalists. Use the source-consultation entry point and report
  inaccessible loci; a corpus parallel or string match is not independent contextual verification.
- An unverified source-conditioned suspicion belongs in Questions, with the exact missing
  evidence, not in Findings as an established defect. A separately demonstrable disclosure or
  attribution inconsistency can still be a finding. Do not call OCR consultation print collation,
  edition differences mistranslations, or quotation accuracy proof of philosophical warrant.
  Before saving, sort each finding by its premise: if it depends on what a source says at a locus
  you did not read in the witness named, move it to Questions.
- Use the existing severity rubric and output format. Qualify the verdict by facet and actual
  coverage; distinguish complete, partial, blocked, and bounded-recheck reports. Include stable
  finding IDs, file/line evidence, and a proposed fix or reasoned hold. Do not issue a whole-piece
  publication verdict from one facet or treat missing checks as passes.

**Coordinator closes the seams.** Wait for the independent reports before sharing findings;
preserve their originals, deduplicate against the recorded baseline, and adjudicate rather than
vote-count. Preserve source limits and reasoned holds. Freeze each repair candidate at a new path;
never overwrite a snapshot still cited by a report. Have accepted fixes independently rechecked
at their affected loci, and retain an independent sequential whole-file integration pass across the amended
argument. The integration pass owns every summary of an amended claim — the abstract, the README
entry, recaps later in the installment and in the Кода, and the inbound reports that
`list-inbound.js` lists (§27 round, 2026-12-15: all three of the English integration pass's unique
findings were such summaries). Record who performed each pass and rerun the applicable mechanical gates. A new
substantive insertion still follows the settled-prose rule. Stop when no confirmed
Blocker/High/Medium remains and accepted repairs are rechecked; do not restart taste rounds.
An unresolved required source check remains an explicit limit, not a clean certification.
Adjudicate a source-conditioned finding on its premise, not on its proposed wording: check the
premise against the permitted witness, and record when an accepted repair rests on grounds other
than the reviewer's.

**Grounding, 2026-12-14 — add/qualify:** in the Concept in Nature translation review, an unfinished
broad Gemini assignment repeatedly revisited candidates across several domains. Four separately
scoped assignments saved argument, language, attribution, and science reports; accepted repairs
then received bounded rechecks, alongside the retained GPT/Claude whole-file reports. This supports
an authorized recovery option and durable reporting, not a diagnosis of the interruption or a
general claim that facets outperform overlapping generalists. Report and source-access limits
remain in the private bilingual record, not in published prompts.

## Local review-value record

After adjudication, keep a small record in ignored `.review-observations/`, or point to the
authoritative bilingual record in the English checkout. Do not duplicate that record in the
published translation. A read-only reviewer may save its own report in session artifacts;
the coordinator owns the local record and does not disclose it during independent review.

Record the EN/RU hashes, scope, reviewer/session and actual model when known, original finding IDs
and severities, evidence, final disposition and rationale, and the specific edit or decision
produced. Distinguish new accepted findings, independent confirmation of known issues, already-fixed
findings, optional/declined proposals, and incorrect or unsupported findings. Include report
corrections and repair-induced regressions. Preserve original reports and dated corrections.

Use the pre-review baseline to assess novelty; count deduplicated outcomes rather than objections
or agreement. Record time/cost only when observed, with unknown left unknown. Separate accepted
fixes from applied and rechecked fixes. One round is not a model ranking.

**Grounding, §33 (2026-12-08).** The extra review added an English antecedent correction and Russian
reading improvements but independently repeated already-known Marx terminology findings. Its own
report needed corrections. Count source quotations separately from book titles, mention-quotes
and translator glosses; disclose digital/OCR normalization and do not claim print collation from
transcription matching. The shared policy is in
[English REVIEW.md](https://github.com/stop-cran/science-of-logic/blob/master/REVIEW.md#local-review-value-record).

## How to review (discipline)

- Review the **current** file, not a remembered one. Prefer a **word-diff against the
  last-reviewed commit**: `git --no-pager diff --word-diff=plain <prev>..HEAD -- <file>`.
- After fixes are applied, **re-read** the changed spans and **verify** — don't assume.
- When introducing a **new rendering of a recurring phrase**, check how the **settled siblings**
  already render it (the mirror of retrofit-ripple): e.g. "the claim is categorial" was settled as
  «утверждение … категориальное» in §18, so §19 had to match it, not invent «притязание».
- An optional **cold / no-context reviewer pass** (a reviewer given only the file, no project
  framing) is worth running once per piece: it reliably catches false friends, register slips, and
  over-reach that the project-anchored reviewers read past (it caught «подлежит»/«притязание» here).
- **Grep before acting on a finding — the diagnosis and the remedy are separate judgments.** A
  reviewer may be right that a word is a calque and wrong about its replacement, because the
  replacement it proposes is already the corpus's settled rendering of something else: «снаряд»
  for *apparatus* (26:117, 26:141) survived exactly such a proposal. Take the diagnosis; verify
  the remedy against the siblings on its own.
- **When an installment recaps an earlier one, grep that installment for the recapped phrase.**
  Two defects of this class have been found — the same Hegel quotation rendered two ways
  (06:11 vs 27:107) and a two-part procedure whose second term drifted (25:119 vs 27:39).
  Neither is visible from the English side or from any gate.
- **When a synced change alters what an installment asserts, list its inbound citations.**
  `npx -y -p markdown-it@14 node tools/list-inbound.js NN` prints the sentences in the other
  installments, the essays and the README that cite §NN or link its file, read with the gate's
  parser (a candidate list: a § number right after a known source title such as *НЛ* or *Энц.*
  is skipped; see the English REVIEW.md). Each must mirror the English counterpart's repair,
  or have been checked and found to need none; a stale inbound report is the English §04:120
  Blocker of the §27 round over again.
- **A reviewer can be right that the Russian reads badly and wrong to change it**, when the
  English reads the same way by design — a doubled *precise/exactly*, a deliberately repeated
  verb. Check the English before repairing the Russian; the mirror, not Russian euphony, governs.
- **Verify that a proposed fix is not already in the file.** One vendor has twice prescribed text
  the line already contained, and once asked for Russian content absent from the English.
- Tier every finding by severity; mark each a **fix** or a **hold (rationale)**.
- You are **review-only**: report; the translator edits.

## What the panel is for — and what it is not for

**The scripts prove the mechanics; a reviewer is not the scripts.** `check-synopsis.js` here and
`check-mirror.js` in the sibling repo already decide line counts, blank-line and emphasis parity,
README linkage, denylisted terms, and EOL bytes. A round spent re-deriving them is wasted, and
the reports that do it crowd out the findings only a reader can produce.

Two things earn a reviewer's budget, in this order:

1. **Fidelity of the thought, and the method it carries.** Does the Russian line assert what the
   English line asserts — above all, does it assert something the English was *rewritten to deny*?
   That is the defect this corpus has actually suffered, and no script can see it. Then: is the
   attribution intact (Hegel's own claim vs. the translator's vs. ours), and does the Russian
   preserve a distinction the argument needs rather than flattening it?
2. **Readability in Russian.** Can a serious Russian reader follow the argument at full speed —
   is the syntax Russian rather than calqued from English, does each paragraph land its verdict,
   is a hard sentence hard because the thought is hard?

Terminology and notation matter where they carry argument: a rendering that loses a категориальный
distinction, a settled corpus term silently replaced, a false friend whose ordinary use pulls
against the technical sense. They do not matter as housekeeping. **A finding whose entire content
is a preferred synonym is not a finding** — say what the reader gains, and if the answer is only
«так лучше звучит», hold it as Optional.

Four rounds over §27 established the shape of the diminishing return: the *count* of fixes does
not fall, but by the fourth round the reviewer begins re-litigating points already ruled on with
a written warrant. That, not a falling count, is when to stop.

## 1 — Mechanical gates (must be green)

Run from the repo root:

```
npx -y -p markdown-it@14 node tools/check-synopsis.js
```

The checker tries the package npx installed first, then a local or `NODE_PATH` install, then the
sibling `science-of-logic` repo, and prints the one selected as `markdown-it: <version> from
<path>`, with an advisory if it is not the pinned major 14; a plain `node tools/check-synopsis.js`
works when one of the last two is present.

For every Section III installment (NN ≥ 10) it checks: **abstract = a single outer `<em>` span**
(a trailing `**bold**` term or stray `*` dropping outside the span is the usual cause; a title
nested in the italic abstract renders roman between spans, which is allowed, and a roman run of
more than six words is printed as an advisory); section skeleton `## I.` … `## Кода`. For every
numbered installment: **no LaTeX math**; a **README entry** is a rendered Markdown link, inline or
reference-style, to the file (a bare file name, or a link in a comment or code, does not count;
without the parser a textual inline-link match is used). Across **all** numbered installments it also checks **cross-reference loci**: an explicit `§NN, IV`, `§NN, II.4`,
`§NN, II и VIII` or `§NN, III–IV` must name rendered headings that exist in installment NN, with
Roman labels matched literally and fenced code, HTML comments and inline code ignored on both
sides. This needs the same parser as the abstract check. Without it both checks print `SKIPPED`
(the skip alone does not fail the run), so read the receipt: it must show `abstract check: markdown-it
(precise)` and `cross-reference check: markdown-it …`. A receipt still showing `SKIPPED` means those
gates did not run — fix the environment and rerun rather than reporting PASS. The check proves only that the heading
exists. It does not check other locators (`§NN`, `§§33, 34`, `§NN Кода`, the letter in
`§04, II.B`) or what the target says: verify those and every claim about a sibling against the
passage. The checker also enforces
the **canon denylist** (`tools/canon-denylist.json`) across installments **and** the README — locked
terms like «степенное отношение», «дом/седалище» (→ «средоточие»), «впечатлительный», stray `ℏ` fail
mechanically. Lines marked `?` are **advisories** and do not fail the run: a rule marked
`"advisory": true` flags wording that is usually a defect but can be legitimate, such as narrating
the corpus's own repair («в прежней редакции», «свод прежде называл»). The rule mostly wants the
corpus or «мы» as subject, but a free-standing «в прежней/предыдущей редакции» also fires on
source history, and it misses other phrasings. Read each and decide. Wire it to run on every commit: `git config core.hooksPath .githooks` (runs the
committed `.githooks/pre-commit`).

**Плюс разбор зеркальности — чекер его не делает.** Строки соответствуют английскому 1:1, поэтому
расхождение считается механически. Прогоняй перед каждым коммитом (PowerShell):

```powershell
$en='..\science-of-logic\synopsis\NN-....md'; $ru='.\конспект\NN-....md'
$e=[System.IO.File]::ReadAllText($en) -replace "`r`n","`n" -split "`n"
$b=[System.IO.File]::ReadAllBytes($ru)
$r=[System.Text.Encoding]::UTF8.GetString($b) -replace "`r`n","`n" -split "`n"
for($i=0;$i -lt $e.Count;$i++){
  $eb=([regex]::Matches($e[$i],'\*\*')).Count; $rb=([regex]::Matches($r[$i],'\*\*')).Count
  $es=(([regex]::Matches($e[$i],'§\d+'))|%{$_.Value}|Sort-Object -Unique) -join ','
  $rs=(([regex]::Matches($r[$i],'§\d+'))|%{$_.Value}|Sort-Object -Unique) -join ','
  if($eb -ne $rb -or $es -ne $rs){ "L$($i+1): bold EN=$eb RU=$rb | EN=[$es] RU=[$rs]" }
}
```

Должно быть: равное число строк, ноль расхождений, и целость файла — **только CRLF, ни одного
одиночного LF, без BOM**. Этот разбор ловит то, чего не ловит чтение: им был пойман лишний жирный
«**Кант**» в §25, какого нет в подлиннике (эмфаза протекла в файл из рабочей переписки). Правь
только побайтово — в `README.md` есть застарелый одиночный CR.

## 2 — Translation review (RU-specific)

- **Mirror the settled English exactly**: same structure (`## I.`–`## N` contiguous Roman run + `## Кода`), the same
  single-`<em>` abstract, the same `§NN` cross-references, the same italic-plain math.
- **Locked-terminology canon** (see `.github/copilot-instructions.md`). A change to any canon term
  must propagate to **all** installments **and both READMEs** — the retrofit ripple (e.g.
  «отношение степеней» not «степенное»; home/seat → «средоточие» not «дом»/«седалище»).
- **False-friend watchlist** (recurring traps):
  - «явление» collides with the Hegelian category *Явление / Appearance* → use «проявление» for
    "exhibition / manifestation".
  - «целое» = *integer* near math → «единое целое» for *das Ganze*.
  - «впечатлительный» = *impressionable*, **not** "impressionistic" → «по впечатлению».
  - «определитель» = *matrix determinant* → «определяющий принцип отношения» for *Exponent*.
  - «содержится» = *has content*, **not** *is restrained* → «сдерживается / удерживается».
  - «сваренный» → «спаянный» for "welded to a quality".
  - «подлежит» = *is subject to*, **not** "underlies" → «лежит под / лежит в основе».
  - «кажущая / кажущийся» = *seeming*, **not** "shows itself" → «показывает себя» (for *Scheinen*).
- **Двусмысленности, каких английский не допускает:** проверяй каждую новую вставку по
  [единому перечню с примерами](.github/copilot-instructions.md#двусмысленности-какие-ловятся-разбором-а-не-слухом).
- **Терминология — по `ГЛОССАРИЙ.md`** (немецко-англо-русская таблица в корне репозитория,
  подаётся в этот разбор целиком). Русский термин берётся из канона, **не** переводится с
  английского столбца: тот дан для сверки с зеркалом. Расхождение корпуса с таблицей есть
  дефект — но который из двух неправ, решает канон, а не таблица.
- **Цитаты — по каноническому русскому изданию, а не по зеркалу английского** (Столпнер для
  Гегеля, Иванцов для Спинозы); расхождение с подлинником отмечается явно. Прежде чем спорить о
  формулировке — **проверь издание**: в §25 один рецензент дал верный заголовок и неверного
  Спинозу, другой наоборот, а сверка с изданием дала третье, снявшее самый спор.
- **Русские источники делают перевод самодостаточным.** Текст на другом языке цитируй по
  устоявшемуся русскому переводу нужного места, если он практически доступен. Укажи издание и,
  если известна, страницу; по возможности дай ссылку на русский текст. Если подходящий русский
  перевод не найден или практически недоступен, допустим собственный: назови его своим и укажи
  источник. Собственный перевод вместо доступного широко употребительного, особенно с самодельными
  терминами, — дефект. В пересказе держи терминологию русского перевода, если `ГЛОССАРИЙ.md` не
  закрепляет иного термина для собственной речи: у Вавилова — «метод соединения», не «метод
  композиции». Если издания расходятся, сочетай русский перевод совпадающих мест с оговорённым
  собственным переводом остальных, называя издания (Гильберт в §34). Тексты, написанные по-русски,
  цитируй в подлиннике и по возможности давай ссылку на русский текст (Ленин в §34 — по ПСС).
- **Расхождение в словах цитаты само по себе не есть находка; расхождение в смысле — есть.**
  Издания делят поле по-разному (*der Begriff* у Миллера — «Notion», у ди Джованни — «concept»),
  и свод держит собственные слова по `ГЛОССАРИЙ.md`, оговаривая рознь там, где она работает
  (§27:17). Поэтому **не** подавай находкой то, что цитата звучит не как в известном тебе
  издании: покажи, что при этой формулировке **сказано иное**, — иначе придержи. Тем более не
  подавай находкой сам факт, что провенанс цитаты не назван в самом выпуске: он назван здесь.
- **Регистр относительных местоимений**: сосчитай «какой» против «который» в самом файле перед
  вставкой (§25 — 78 против 3).
- **Register markers** to preserve: указует, счисляется, зараз, надолго отложенное.
- **EN ↔ RU parallelism**: README entries and abstracts stay parallel.
- **Improvements over the English** (a clearer phrasing, a corrected fact) must be **fed back to
  the English**, never left as a silent divergence.

## 3 — Consistency & fidelity

- Cross-references (§NN threads, ordinal counts) accurate against the cited installments. The
  gate proves that a listed locus exists; the reviewer proves that it says what is claimed: for a claim
  *about* a sibling, open the cited locus, record the passage, the step it establishes, and what
  it leaves open, and compare that with the citing sentence.
- Scientific-claim scope preserved per Attribution and critique above; no restored scientific
  immunity or silently strengthened English criticism.

## Severity rubric

Severity tracks **what the reader loses**, not how formal the defect is.

- **Blocker** — a Russian line asserting what its English counterpart denies (stale-draft drift);
  a factual error; a canon violation. Also a red mechanical gate.
- **High** — a mistranslation that changes the claim; a lost distinction the argument needs; a
  misattribution; a passage a competent Russian reader cannot follow. A cross-reference is High
  only when following it lands the reader on the wrong argument.
- **Medium** — terminology drift from the settled siblings; a register slip; a calqued
  construction that costs the sentence its force; a paragraph that loses its verdict.
- **Low** — idiom, grammar, spelling, and polish with an argumentative payoff.
- **Optional** — taste; offer, don't press. Synonym preferences live here or nowhere.

## Review output format

1. **Verdict** — publishable? any blockers?
2. **Verified ✓** — the reviewed English and Russian revisions (commits or file hashes for
   uncommitted work), full-file or changed-span scope, and checks actually run (incl. EN↔RU mirror).
   Label a bounded recheck as such, not as a fresh full-file pass; identify who rechecked any
   late edits.
3. **Findings** — grouped by severity, each marked *fix* or *hold (rationale)*. A finding that
   rests on what a source says names the witness and locus actually read; otherwise it is a
   Question.
   Preserve the original finding and the reason for a retraction or severity change. Distinguish
   raw reviewer counts from deduplicated, adjudicated findings.
4. **Questions** — judgment calls for the author.
5. **Handoff** — the author applies the agreed fixes; offer to re-review the next iteration.
