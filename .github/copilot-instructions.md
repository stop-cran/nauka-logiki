# Copilot instructions — *nauka-logiki*

This is the Russian translation of `science-of-logic`. Each `конспект/NN-*.md` mirrors the
settled English installment line by line in structure and argument. Keep the elevated, slightly
archaic academic register of Ilyenkov and Lenin's notebooks without importing English syntax.

## Working together

This is an AI-first writing project under the human author's direction. Prefer GitHub Copilot
Desktop and inspectable child sessions. The [shared coordinator policy](https://github.com/stop-cran/science-of-logic/blob/main/REVIEW.md#coordinating-a-round)
is in `..\science-of-logic\REVIEW.md`. One translator owns the Russian prose and repairs;
reviewers report independently on the frozen pair. Stay within the authorized piece.

Follow [the Russian review guide](../REVIEW.md) for the panel, self-checks, review and
handoff. Preserve the [owner, scope and strength of each claim](../REVIEW.md#attribution-and-critique).
Send problems inherited from the English back for English review rather than silently improving
the argument in translation. Apply agreed English changes to all affected Russian passages.

## Проверка цитаты

Use the shared [source-consultation skill](https://github.com/stop-cran/ai-knowledge/blob/main/.github/skills/source-consultation/SKILL.md)
for edition-specific retrieval and preservation. Start with the ignored `.source-workbench.local.json`:
`book_skills_root` identifies the skills checkout, `workbench_root` the workbench and `config`
the CLI's TOML file. The routing JSON is not itself the configuration. If missing, use the
skill's explicit environment bindings or ask; do not scan the home directory, copy the runtime
or revive historical audit scripts. A link does not install the skill.

Check access and transmission permission before obtaining or passing evidence. A public URL or
permission to review a manuscript does not authorize uploading source editions. Do not bypass
local-only restrictions via another URL. Keep evidence and the separate consultation judgment
in ignored `.source-consultations/`. A confined reviewer reports access limits rather than
widening them.

**Английский текст указывает место, но не удостоверяет русских слов.** Цитаты и заголовки
сверяй с самим русским изданием (для Гегеля — Столпнер, для Спинозы — Иванцов). Так,
«Случайность, или формальная действительность, формальная возможность и формальная необходимость»
повторяет «формальная» трижды; перед пояснительным «или» стоит запятая. Верность изданию
выше буквального совпадения с английским; существенное расхождение назови.

**Бери доступный устоявшийся русский перевод.** Указывай издание и, если известна, страницу;
по возможности давай ссылку на русский текст. Написанное по-русски цитируй в подлиннике.
Если подходящий перевод практически недоступен, переведи сам, отметь это и укажи
источник. При расхождении изданий отделяй переведённые тобою места от цитат по русскому
изданию (как у Гильберта в §34). Если цитируешь не Гегеля, назови автора в самой строке;
повторяя слова конспекта, укажи `§NN`.

**Различай цитату, пересказ и свидетельство о тексте.** В цитате держись слов названного
издания; в своей речи — терминов `ГЛОССАРИЙ.md`, а где он не устанавливает иного — терминов
русского перевода. Установить по переводу термин для пересказа ещё не значит найти дословную
цитату. Сверь контекст по обе стороны пропуска, вводящую фразу и соседние предложения:
при верной цитате определение «предполагаемое» может перейти с различия на единство.
Одно и то же место по одному изданию цитируй одинаково; если в прежней передаче ошибка,
исправь её во всех выпусках.

В записи о сверке назови прочитанное издание и место. Примечание со ссылкой на Клуге не
заменяет статьи Клуге; чтение распознанного текста не есть сверка с печатной страницей.
Если поиск не дал совпадения, проверь полноту текста, кодировку, нормализацию и разночтения.
Ни отсутствие совпадения, ни непривычное слово сами по себе не доказывают порчи. Не выдавай
догадку за проверенное чтение.

## Terminology (single source: ГЛОССАРИЙ.md)

Сначала смотри [ГЛОССАРИЙ.md](../ГЛОССАРИЙ.md). Английский столбец служит для сверки,
не для образования русского термина. Держись устоявшегося слова издания и уже принятых
в конспекте различий. Новый термин занеси в глоссарий тем же коммитом. Отступление от
издания или принятой передачи обоснуй там же, назвав оба слова: например, для *Trieb*
взято «влечение», поскольку «побуждение» уже передаёт *Sollizitation*. Устрани расхождения
между текстом и глоссарием; не меняй термин внутри цитаты ради единообразия.

### Контекст и ложные соответствия

Смысл решает, какое из близких слов уместно. Сверяй повторяющиеся обороты с тем выпуском,
который пересказывается.

- *Vermittlung* — «опосредование»; «опосредствование» лишь при нарочитом указании на
  средство. Для среднего члена — «средний термин», «опосредующий момент»; для состояния —
  «опосредованность». Не смешивай его с процессом.
- *Die Sache selbst* в §22 — «сама суть дела» («она вступает в существование»), не «вещь»
  (*Ding*). *Existenz* — «существование», *Dasein* — «наличное бытие». Непосредственность
  результата в §22 опосредована, в отличие от непосредственности начала §10.
- Методологическое *recollection* — «имманентное возвращение», «узнанное вновь»,
  «возвращающееся из самого движения», а не воспоминание субъекта или внешняя аналогия.
  «Вобранное в себя» в §19 передаёт иной смысл.
- Не вводи *Явление* там, где речь о *Schein*: сущность «показывает себя», не «кажет себя».
  Рядом с числовыми определениями передавай *das Ganze* как «единое целое», если иное
  определение не исключает чтения «целое число».
- *Underlies* — «лежит в основе», «лежит под», не «подлежит» (отношение переворачивается).
  *Contained* в смысле ограничения — «сдерживается», «удерживается», не «содержится».
  *Determinant of the ratio* — «определяющий принцип отношения», не «определитель».
- Сохраняй принятые передачи: *Verschiedenheit* — «разность», *Grad* — «градус»,
  *Schluss* — «умозаключение» («силлогизм» — для аристотелевской фигуры), *Unruhe* —
  «беспокойство», *grundlos* — «безосновный» (отсюда «безосновность»),
  *Reich der Schatten* — «царство теней».
- В собственной речи *the claim is categorial* — «утверждение … категориальное», не
  «притязание»; *seat/home* категории — «средоточие», *bedrock* в переносном смысле —
  «коренное основание», *welded to a quality* — «спаянный с качеством».

## Двусмысленности, какие ловятся разбором, а не слухом

- **Кто действует?** Если именительный и винительный совпадают, фразу «тождество, какое
  производит само беспокойство случайности» можно прочесть в обратную сторону. Здесь ясно:
  «тождество, какое производится самим беспокойством случайности». Проверь и то, к какому
  слову относится местоимение или оборот вроде «взятые порознь».
- **Чей критерий?** В «мы оспариваем … по собственному критерию» критерий кажется нашим.
  Если он гегелевский, назови это прямо. Из принадлежности критерия ещё не следует,
  что наш вывод принадлежит Гегелю.
- **Какого дополнения требует слово?** «Обращение» может быть переворотом или обращением
  к кому-либо. Назови отношение прямо («обращает против»). Сохраняй управление и залог:
  «кончается» не равнозначно «кончает».
- **Не изменился ли вопрос?** *That-it-is* (*Dass-sein*) передавай как «она есть» или
  «оно есть» по роду предмета. В слепке «что-оно-есть» слышится вопрос о том, **что**
  оно есть (*Was-sein*), а не утверждение, что оно **есть**.

## House style / commits

Match the register of the installment. Its preference for «какой» or «который» is not a
ban on the other. Preserve deliberate turns such as «указует», «счисляется», «зараз»
(atemporal “at once”) and «надолго отложенное».

Mirror the italic abstract (roman titles and terms allowed), contiguous Roman-numbered sections
and `## Кода` in Section III, italic plain mathematics, `§NN` references, emphasis and README
entries. Run the [Russian and mirror checks](../REVIEW.md#1--mechanical-gates-must-be-green).
Keep working files CRLF, UTF-8 without BOM; preserve unrelated bytes.

Both books use `main` tracking `origin/main`; do not recreate or push `master`. The coordinator
publishes within the author's authorization. Stage only intended files, never private records,
source material or build output. GPG-sign (`-S`) as the configured owner,
`Roman Konstantinovskiy <stop-cran@list.ru>`. Use literal `§` for installment references and
end the message with `Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>`.
Verify `git log -1 --pretty="%h %G? %s"` shows `G`.
