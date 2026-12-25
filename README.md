# Teacher’s Comments — Interview

**Live:** https://khunalek.github.io/teacher-comments/

## English

An offline, single-file web app that helps a teacher interview themselves about each student and prepare one prompt for an AI assistant, which then writes the end-of-semester **Teacher’s Comments** for the whole class.

### What it does
1. **Choose a class and semester** on the start screen. Two classes are pre-seeded: **P.5/6** and **P.4/5**. You can add, rename and delete your own classes (the two built-in classes can be renamed but not deleted). Each card shows the number of students and progress badges for Semester 1 and Semester 2. The button reads **Start**, **Continue** or **Review**.
2. **Manage the roster** of each class (from the class card, or from **Files → Roster** during an interview): upload a `.txt`, `.csv`, `.tsv`, `.md` or `.docx` file, or paste a list. A preview with warnings is shown before the list is applied. Lists may be numbered (`1. Lila — girl`), CSV/TSV, or tables with `|`; if numbers are missing, students are numbered in list order; `boy/girl/b/g/m/f/male/female` are accepted, as are the Russian `мальчик/девочка/м/ж`. The inline editor lets you change nicknames, switch boy/girl, add, delete and move students up or down (numbers follow the row order). Duplicate nicknames are highlighted.
3. **Interview** each student with a short questionnaire:
   - 3 required ratings from 1 to 5: **Attitude & effort**, **Participation & cooperation**, **Independence & responsibility** (1 Strong, 2 Good, 3 Average, 4 Needs support, 5 Not sure / N/A).
   - **All Good (2)** sets all three ratings to Good in one click.
   - Optional chips: **Strongest qualities** (Kind, Helpful, Confident, Cheerful, Responsible, Curious, Creative, Other) and **Areas for improvement** (Focus, Confidence, Participation, Independence, Organization, Listening, Discipline, Other). They may be left empty; text is required only if **Other** is selected.
   - Optional short note.
   - Keyboard shortcuts (not while typing in a field): `1`–`5` rate the highlighted row, `G` All Good, `Enter` (or `Ctrl/Cmd+Enter` anywhere) Save and next student, `S` Skip student, `←`/`→` or `[`/`]` previous/next student.
4. **Semester 2:** optionally paste or upload the Semester 1 comments. They are matched by number and nickname for progress comparisons. **Skip** continues without them in one click.
5. **Result:** the app does not write the comments itself. When every student is complete or skipped, it prepares **one prompt for an AI assistant** (ChatGPT, Grok, Claude, etc.) containing the writing rules and a JSON file of all profiles (`teacher-comments-profiles/v2`). Copy the prompt into the AI assistant, or download the JSON and attach it. The AI returns one plain-text block headed `Teacher’s Comments — <class> — Semester <n>`.

### Language: EN / RU
The **EN | RU** switch in the top-right corner of the header (and in the interview toolbar, next to **Files** and the student list) switches the whole interface between English and Russian. The choice is remembered in this browser (`teacher-comments-lang-v1`) and does not affect saved classes, rosters or answers. Switching language keeps the current screen, the current student, unsaved edits and typed drafts.

The Russian interface only changes what the teacher sees. The prompt for the AI assistant and the JSON profiles are always in English, with the same English labels (`Strong`, `Good`, `Kind`, `Discipline`, `boy`, `girl`, …), so the AI still writes the comments in English. Roster import also understands Russian gender words (`мальчик`, `девочка`, `м`, `ж`); they are stored as `boy` / `girl`.

### Privacy
Only the application files (`index.html`, `README.md`) are stored on GitHub. **Student rosters and interview answers stay strictly in each browser’s `localStorage`** on the device where they were entered. Nothing is uploaded to GitHub or any server. Data entered on one device or browser does not appear on another until you transfer it.

### Sharing rosters and backups
- **Export roster .txt / .csv** in *Manage roster* saves one class list, which can be sent to the other teacher and imported with the upload button.
- **Backup & transfer between devices → Export backup (all classes)** on the start screen saves one JSON file with all classes, rosters and answers. On the other device (or browser), use **Import backup** and choose **Merge** (adds/updates classes from the backup) or **Replace all**.
- **Files → Save checkpoint** saves the current class and semester only; **Restore checkpoint** loads it back.

### Resetting
- **Clear Semester 1/2 answers** deletes the answers for that class and semester but keeps the roster, so the same list can be reused next semester.
- **Delete entire roster** removes the class list and its answers for both semesters.
- Editing or replacing a roster keeps the saved answers of students who remain in the list.

### Hosting on GitHub Pages
Put `index.html` (and optionally `README.md`) in the repository root, then enable **Settings → Pages → Deploy from a branch → main / root**. The page also works offline: download `index.html` and open it in a browser.

---

## Русский

Офлайн-приложение в одном HTML-файле: учитель проходит короткий опрос по каждому ученику, а приложение готовит один промпт для ИИ-ассистента, который пишет **Teacher’s Comments** за семестр для всего класса.

### Что умеет
1. **Выбор класса и семестра** на стартовом экране. Заранее созданы классы **P.5/6** и **P.4/5**; можно добавить, переименовать и удалить свои классы (встроенные можно переименовать, но не удалить). На карточке класса видно число учеников и прогресс за 1-й и 2-й семестр. Кнопка называется **Start**, **Continue** или **Review**.
2. **Список учеников** каждого класса (кнопка на карточке или **Files → Roster** во время опроса): загрузка файла `.txt`, `.csv`, `.tsv`, `.md`, `.docx` или вставка текста. Перед применением показывается предпросмотр и предупреждения. Поддерживаются нумерованные списки (`1. Lila — girl`), CSV/TSV и таблицы с `|`; если номеров нет, ученики нумеруются по порядку; пол можно писать как `boy/girl/b/g/m/f/male/female` или по-русски: `мальчик/девочка/м/ж`. В редакторе можно менять ник, переключать boy/girl, добавлять, удалять и перемещать учеников вверх/вниз. Повторяющиеся ники подсвечиваются.
3. **Опрос** по каждому ученику:
   - 3 обязательные оценки от 1 до 5: **Attitude & effort**, **Participation & cooperation**, **Independence & responsibility** (1 Strong, 2 Good, 3 Average, 4 Needs support, 5 Not sure / N/A).
   - **All Good (2)** одним кликом ставит всем трём оценку Good.
   - Необязательные кнопки: **Strongest qualities** и **Areas for improvement** — их можно не заполнять; текст нужен только при выборе **Other**.
   - Необязательная короткая заметка.
   - Горячие клавиши (не во время ввода текста): `1`–`5` — оценка выделенной строки, `G` — All Good, `Enter` (или `Ctrl/Cmd+Enter` в любом месте) — сохранить и перейти к следующему, `S` — пропустить, `←`/`→` или `[`/`]` — предыдущий/следующий ученик.
4. **2-й семестр:** можно вставить или загрузить комментарии 1-го семестра — они сопоставляются по номеру и нику. Кнопка **Skip** пропускает этот шаг одним кликом.
5. **Результат:** само приложение комментарии не пишет. Когда все ученики заполнены или пропущены, оно готовит **один промпт для ИИ-ассистента** (ChatGPT, Grok, Claude и т. п.) с правилами написания и JSON всех анкет (`teacher-comments-profiles/v2`). Промпт можно скопировать или скачать JSON и прикрепить его. ИИ возвращает один текстовый блок с заголовком `Teacher’s Comments — <класс> — Semester <n>`.

### Язык интерфейса: EN / RU
Переключатель **EN | RU** в правом верхнем углу шапки (а во время опроса — ещё и на панели рядом с кнопкой **Файлы** и списком учеников) переключает весь интерфейс между английским и русским. Выбранный язык запоминается в этом браузере и не влияет на сохранённые классы, списки и ответы. При переключении остаются текущий экран, текущий ученик, несохранённые правки и набранный текст.

Русский интерфейс меняет только то, что видит учитель. Промпт для ИИ-ассистента и JSON с анкетами всегда остаются на английском, с теми же английскими обозначениями (`Strong`, `Good`, `Kind`, `Discipline`, `boy`, `girl`, …), поэтому комментарии ИИ пишет на английском. При загрузке списка пол можно указывать и по-русски (`мальчик`, `девочка`, `м`, `ж`); в данных он сохраняется как `boy` / `girl`.

### Конфиденциальность
На GitHub хранятся только файлы приложения (`index.html`, `README.md`). **Списки учеников и ответы хранятся только в `localStorage` браузера** на том устройстве, где их ввели, и никуда не отправляются. Чтобы перенести данные на другое устройство или передать второму учителю, используйте экспорт.

### Передача списков и резервные копии
- **Export roster .txt / .csv** в *Manage roster* сохраняет список одного класса; его можно отправить другому учителю и загрузить кнопкой выбора файла.
- **Backup & transfer between devices → Export backup (all classes)** на стартовом экране сохраняет один JSON со всеми классами, списками и ответами. На другом устройстве — **Import backup**, затем **Merge** (добавить/обновить классы из копии) или **Replace all** (заменить всё).
- **Files → Save checkpoint** сохраняет только текущий класс и семестр; **Restore checkpoint** загружает его обратно.

### Сброс
- **Clear Semester 1/2 answers** удаляет ответы класса за выбранный семестр, но сохраняет список учеников — его можно использовать в следующем семестре.
- **Delete entire roster** удаляет список класса и его ответы за оба семестра.
- При редактировании или замене списка ответы оставшихся учеников сохраняются.

### Размещение на GitHub Pages
Положите `index.html` (и при желании `README.md`) в корень репозитория и включите **Settings → Pages → Deploy from a branch → main / root**. Страница работает и офлайн: скачайте `index.html` и откройте его в браузере.
