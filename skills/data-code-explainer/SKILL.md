---
name: data-code-explainer
description: Turn BI / data code into a tech-explainer style Hebrew video in one HTML file that tells the business story (question, users, business rules, KPIs, why each step matters) on top of the technical flow. Supports Azure Data Factory pipelines (JSON), Informatica PowerCenter XML, SSIS packages (.dtsx), Oracle PL/SQL procedures (.sql), OLAP cubes (SSAS multidimensional XMLA / .cube / .dim, SSAS Tabular .bim / TMSL, Oracle OLAP AWM XML) and Tableau workbooks (.twb / .twbx), alone or as one end-to-end chain. Yellow marker on key words, popping illustrations, sticky-note example, typed code window, narration, music, in-browser video download. Works with Claude alone. Optionally opens with "what they asked for vs. what they got": a requirements document (Word, Excel, PDF, mail) and a screenshot of the delivered dashboard / report, shown as a before / after wipe.
---

# Data code → explainer video (Hebrew, tech-explainer style)

Input: one or more files of these kinds (or their text pasted into the chat):

| Technology | Files |
|---|---|
| Azure Data Factory | pipeline JSON (`"activities"`), plus trigger / dataset / linked service JSON if available (from the ADF Studio "Download" / ARM export or the git repo: `pipeline/`, `trigger/`, `dataset/`, `linkedService/`). Synapse pipelines are read the same way |
| Informatica PowerCenter | mapping / workflow XML export (`<POWERMART>`) |
| SSIS | package `.dtsx` (XML, `DTS:Executable`) |
| Oracle | procedure / package / function `.sql`, `.pks`, `.pkb`, `.prc` (PL/SQL text) |
| OLAP cube | SSAS multidimensional: XMLA script or project files `.cube` `.dim` `.dsv` `.ds`; SSAS Tabular: `.bim` / TMSL JSON; Oracle OLAP: AWM XML templates |
| Tableau | workbook `.twb` (XML). `.twbx` is a zip: the `.twb` inside it is what to read |

Output: one self-contained HTML file (or published artifact) that plays a 1920x1080 explainer:
light grid-paper background; headlines that appear word by word with a **yellow marker** sweeping behind key words; illustration stickers that pop in, joined by **+** and **←** to show what happens to the data; a yellow sticky note with an example that follows one invented record; a dark code window that types the real logic with syntax colours; a technology badge per scene (Azure Data Factory / SSIS / Oracle PL/SQL / Informatica / SSAS / Tableau); a final row and summary; narration (Claude voice when published as an artifact, browser Hebrew voice otherwise, best in Edge); music and pop sounds; a role switch (עסקי + טכני / עסקי בלבד / טכני) and a "הורד וידאו" button that records the film to MP4/WebM in Chrome or Edge.

The film is built in two layers: a **business layer** (the business question and who asks it, who uses the result, the business rules hidden in the code, the KPIs with their definitions, and "למה זה חשוב?" on every step) and a **technical layer** (the stations and steps, with the real code for developers).

Nothing to install: Claude reads the files, writes the story JSON and inserts it into the template at the end of this skill.

## Rules that always apply

- **No real data in the film.** The files hold code and metadata; examples, names and numbers in notes, stickers and the row scene are invented. Never copy values from production tables, query results, logs, Tableau extracts (`.hyper` / `.tde` inside a `.twbx`) or screenshots. Connection strings, server names, user names and passwords never appear on screen: write the database or system name only (e.g. "Oracle DWH").
- Business text (headline, body, labels, note) is plain Hebrew with no technical jargon (Joiner, MERGE, Lookup, measure group, LOD, NULL). Object names, conditions and expressions go only in `code` lines and sticker `tech`, exactly as in the source.
- Don't invent schedules, volumes or rules that are not in the files. If something matters and is missing (e.g. when a package runs), either leave it out or ask the user once.
- If a file holds several objects (mappings, packages, procedures, dashboards) and the user didn't say which, ask once. Default audience: `both`.

## Step 0. Collect the business context

The business layer is what makes the film useful to people who don't read code. Gather it from, in this order:
1. **What the user tells you or attaches**: requirements, a data catalog / business glossary, an Octopai or lineage export, KPI definitions, report specs, emails describing the process.
2. **The code itself**: object and column names, DESCRIPTION / BUSINESSNAME attributes, comments (`--`, `/* */`, `<!-- -->`), captions of Tableau fields and dashboards, measure names and format strings, error / log messages, Tableau dashboard text zones. These often state the business purpose outright.
3. **Ask the user** (one message, up to 3 short questions) only for what you could not find and the film needs: who uses the result and what decision it supports; which KPI matters most and its target; anything the code does for a business reason that isn't obvious. If the user is not there to answer, write what the code supports and keep claims modest ("the report shows...", not "the company decided...").

From this, write down before the story:
- **The business question** the process answers, and **who** asks it (role, not a real person's name).
- **The decisions** the answer enables (2-4 short phrases).
- **The users** (2-4 roles): what each one sees and what they do with it.
- **The business rules** the code enforces, in plain Hebrew, each mapped to where it lives in the code (filters, joins that keep or drop rows, CASE / IIF logic, thresholds, status codes, security filters). Translate codes: STATUS = 'A' → "פוליסה פעילה".
- **The KPIs / measures** (1-3): name, plain definition, formula in words, owner and target only if known (from files or the user).
- **Why each step matters** in one line: what would go wrong for the business without it.
- **Business impact of failure**: what happens downstream if this process fails or is late (from error handling, alerts, schedules).

Never invent owners, targets, volumes or money amounts as facts about the real business. Example values in notes and KPI cards are clearly illustrative and use invented numbers.

### Optional: "what they asked for → what they got" (before / after opening)
**Optional, off by default.** Add these scenes only when the user gave a request document and / or a screenshot of the result, or asked for them; otherwise the film starts with the title as usual, and never invent a request or a screenshot. Use it when the user gives you **the request** (a requirements document in any format: Word .docx, Excel .xlsx, PDF, an email, a Jira ticket, a text file, a pasted message) and/or **the result** (a screenshot of the delivered dashboard, report, screen or system). The film then opens with two scenes, before the technical story: `brief` (the request) and `beforeafter` (a wipe from the request to the screenshot, with each requirement ticked on the screenshot). Its purpose is also PR: showing the client and management what was asked and what was delivered.
- **Read the request:** open the document with code (python-docx for .docx, openpyxl for .xlsx, pdfplumber / pypdf for PDF, plain text for mail). Extract 3-6 requirements, each one short line in the requester's own terms, with a `==marker==` on the key words; the requester's **role** (never a real name unless the user says to use it), a month / quarter, and the document type (`word` / `excel` / `email` / `pdf` / `ppt` / `jira` / `other`). Do not copy confidential details from the document (customer names, amounts, system names): the doc card shows a short title and the requirement lines only.
- **Read the result:** look at the screenshot (open the image). Map each requirement to where it is answered on the screen and estimate that point as `x`,`y` = fractions of the image width / height (0-1, from the top-left). A requirement that cannot be seen on the screenshot (e.g. a click action) gets no `x`,`y`; say so to the user, or leave it out of `matches`.
- **Privacy, always:** a real screenshot may show real data. Before using it, check it: real customer / employee names, ID numbers, account numbers, real amounts, server or user names. If there are any, either cover those areas with `masks` (rectangles in fractions: `[{"x":0.1,"y":0.3,"w":0.4,"h":0.2}]`, blurred in the film), or set `"redact":"all"` (the whole screenshot blurred: layout visible, numbers unreadable), or ask the user for a screenshot with demo data. Tell the user what you blurred. Never publish a film with real data on screen.
- **Embed the screenshot** with code, never by hand: resize to at most 1600 px wide, save as JPEG quality ~80, base64-encode and put it in the scene as `"image":"data:image/jpeg;base64,..."`. Optional `"beforeImage"` (same format) replaces the request document on the "before" side, e.g. the old Excel report the new dashboard replaced.
- Scenes:
  - `{"type":"brief","chapter":"מה ביקשו","headline":"הכול התחיל ==במסמך דרישות==","body":"...","persona":{"img":"manager","label":"מנהלת אזור"},"doc":{"type":"word","title":"דרישה · לוח בקרה להחזרי הלוואות","from":"מנהלת אזור צפון","date":"מרץ 2026"},"requests":["לראות ==כל בוקר== את אחוז ההחזר לכל סניף", "..."],"say":"..."}`
  - `{"type":"beforeafter","chapter":"מה קיבלו","headline":"ביקשו ==את זה==. קיבלו ==את זה==.","doc":{...same...},"requests":[...same...],"image":"data:image/jpeg;base64,...","matches":[{"text":"אחוז החזר ==לכל סניף==","x":0.86,"y":0.31}, "..."],"stamp":"נמסר ✓","masks":[],"say":"..."}`
  - Optional: `"beforeLabel"` / `"afterLabel"` (default "לפני · מה ביקשו" / "אחרי · מה קיבלו"), `"r"` per match (circle radius as a fraction of the width, default 0.035), `"grade"` (the screenshot scene uses the `clean` look by default so the screenshot stays sharp).
  - **Split screen** (`"mode":"split"`): the two sides next to each other instead of a wipe: BEFORE on the right, AFTER on the left (Hebrew reading order), a "←" badge between them, and comparison rows under them that turn the change into words: `"compare":[{"label":"כל כמה זמן","before":"פעם בחודש","after":"כל בוקר"},{"label":"זמן הכנה","before":"כיומיים עבודה ידנית","after":"אוטומטי"}]` (1-3 rows; the old value is crossed out in red, the new one gets a yellow marker). Best with `"beforeImage"` = a screenshot of the old way (the manual Excel, the old report or screen) next to `"image"` = the new product; without `beforeImage` the right side shows the request document. `matches` with `x`,`y` still draw circles on the AFTER side. Optional `"beforeMasks"` / `"beforeRedact"` blur the old screenshot. Use the wipe to show "this is what was asked → this is what was delivered", and the split screen to show "the old way vs. the new way". Only put in `compare` facts the user gave or the documents state; if a number (hours, days) is not known, use words ("ידני" → "אוטומטי") or ask.
- Place them first (before the title), or put `beforeafter` again near the end as the payoff. Narration: the request in one sentence, then "and this is what they got", then hand over to the story of how the data gets there.
- Check the frame after building: circles on the right spots, no real data readable.

## Step 1. Read the code

Read every file the user gave. Identify the technology from the content (root element / syntax), then use the matching guide below. For large files, if you can run Python, list the relevant elements with `xml.etree.ElementTree` / `json`; otherwise read directly.

### Azure Data Factory (pipeline JSON)
- Pipeline: `name`, `properties.description`, `parameters` / `variables` (what changes per run, e.g. RunDate), `annotations`, `folder`.
- **When:** the trigger JSON (`ScheduleTrigger` recurrence + timeZone, `TumblingWindowTrigger`, `BlobEventsTrigger` = "when a file arrives") and its `pipelines` list. No trigger file → don't invent a time; say it is triggered "on schedule" or ask.
- **Order:** `activities` ordered by `dependsOn` (`dependencyConditions`: Succeeded = next step, Failed = error path, Completed / Skipped = always / alternative). Several dependencies on one activity mean ALL must be met (AND), not "any".
- Activity types and what each means for the story: `Copy` (source → sink datasets: from which system to where, e.g. SFTP / core system → data lake / staging DB; `translator` mappings, `validateDataConsistency`, fault tolerance / skipped rows), `ExecuteSSISPackage` (runs an SSIS package: name it, it is usually the next station), `SqlServerStoredProcedure` / `Script` (runs SQL or a procedure, e.g. an Oracle procedure), `ExecuteDataFlow` (mapping data flow: read its JSON `script` like an ETL mapping - sources, joins, derived columns, filters, aggregates, sinks), `ExecutePipeline` (child pipeline = a sub-chapter), `ForEach` / `Until` (loops: over which list), `IfCondition` / `Switch` (business branching: translate the expression), `Lookup` / `GetMetadata` / `Validation` (checks before loading, e.g. "the file exists"), `Wait`, `SetVariable`, `WebActivity` / `AzureFunctionActivity` (calls another system: Informatica, cube processing, alerts to Teams / mail), `Databricks*` / `Synapse*` notebooks.
- `policy`: `retry`, `retryIntervalInSeconds`, `timeout` = resilience; Failed paths to a Web / mail activity = who gets alerted.
- Datasets / linked services: take only the **kind and logical name** (ADLS, Blob, SFTP, Oracle, SQL Server...) and the folder / table. Never show URLs, account names, key vault secrets, webhooks, tenant / subscription ids, connection strings or `@pipeline().globalParameters` values: write the purpose ("התראה לצוות", "Informatica API").
- Story: ADF is usually the **orchestrator**: one "המסלול" station that wakes the night up (trigger + Copy to the lake) and one scene on how it runs every other station in order, with retries and alerts; the stations it calls (SSIS, Oracle, Informatica, cube, Tableau) follow as their own chapters if their files are available.
- Stickers: factory (ADF pipeline / orchestration), lake (data lake / ADLS / Blob), clock (trigger), database / csv (datasets), loop (ForEach / retry), branch (If / Switch), check (validation), email (alert), package (SSIS), procedure (stored procedure / script).

### Informatica PowerCenter (XML export)
- `MAPPING` (name, DESCRIPTION); the `SESSION` whose MAPPINGNAME matches; the `WORKFLOW` that runs it (SCHEDULER / STARTTIME / SCHEDULEOPTIONS = when).
- `SOURCE` / `TARGET`: NAME, DBDNAME / OWNERNAME, DATABASETYPE, BUSINESSNAME, DESCRIPTION, fields.
- `TRANSFORMATION` (TYPE, DESCRIPTION, TABLEATTRIBUTE) and `CONNECTOR` (FROMINSTANCE → TOINSTANCE) = order of the flow.
- Source Qualifier `Source Filter` / `Sql Query`; Joiner `Join Type` + `Join Condition` (outer joins keep unmatched rows: say which); Lookup `Lookup table name` + `Lookup condition`; Filter `Filter Condition`; Router `GROUP` expressions; Expression / Aggregator ports whose EXPRESSION differs from their name, GROUPBY ports; Update Strategy expression; session load mode / truncate / file names.
- Stickers: database, csv, link (join), magnifier (lookup), calculator (expression), funnel (filter), sigma (aggregator), warehouse (target).

### SSIS (.dtsx)
- Package: `DTS:ObjectName`, `DTS:Description`. `DTS:ConnectionManagers` = sources and targets (FLATFILE, OLEDB, ADO.NET, EXCEL...; take the name and kind, never the connection string). `DTS:Variables` / parameters (`.params`, `Project.params`) = what changes per run.
- Control flow: `DTS:Executables` (Execute SQL Task, Data Flow Task, Script Task, Foreach Loop, Send Mail, Execute Package...) ordered by `DTS:PrecedenceConstraints` (Value 0 = on success, 1 = on failure, 2 = on completion; `DTS:Expression` = conditional path).
- Each Data Flow (`pipeline`): `components` (componentClassID: FlatFileSource, OLEDBSource, DerivedColumn, ConditionalSplit, Lookup, MergeJoin, UnionAll, Aggregate, Sort, RowCount, OLEDBDestination...) ordered by `paths` (startId → endId). Logic lives in `FriendlyExpression` / `Expression` properties, `SqlCommand`, `OpenRowset` (destination table). Lookup "No Match Output" and error outputs = rejected rows: say where they go.
- Execute SQL Task: `SqlStatementSource` (TRUNCATE, MERGE, logging).
- Stickers: package, csv / excel / database, gear (transform), funnel (conditional split), magnifier (lookup), loop (foreach), trash (error rows), email (send mail), log, database (destination).

### Oracle PL/SQL (procedure / package / function)
- Header: name, parameters (IN / OUT, defaults) = what controls a run. Package spec vs body: one scene per public procedure that matters.
- Walk the body in order and turn each block into a step: cursors and `SELECT ... FROM ... WHERE` (what is read, which filter); `INSERT ... SELECT`, `MERGE` (match keys = ON; WHEN MATCHED = update, WHEN NOT MATCHED = insert); `UPDATE` / `DELETE` (what changes, soft delete vs real delete); loops and `FORALL` / `BULK COLLECT` (row by row vs bulk); `EXECUTE IMMEDIATE` (dynamic SQL: say what it builds); calls to other procedures; logging tables; `COMMIT` points; `EXCEPTION` handlers (ROLLBACK, logging, RAISE = the error goes back to the caller).
- Comments in the code are good business hints: use them.
- Stickers: procedure, database, merge (MERGE / upsert), funnel (WHERE), loop (cursor loop), calculator, trash (delete), log, warning (exception), check.

### OLAP cubes
- **SSAS multidimensional** (XMLA `Create`/`Alter` script, or `.cube` `.dim` `.dsv` `.ds` project files): `DataSource` (system name only) → `DataSourceView` (tables, named calculations / queries) → `Dimension`s (`Attribute`s with KeyColumns / NameColumn, `Hierarchy` + `Level`s = drill paths) → `Cube` → `MeasureGroup`s (`Measure` with `AggregateFunction` Sum / Count / DistinctCount / LastNonEmpty and its source column) → `Partition`s (query, StorageMode MOLAP / ROLAP / HOLAP, slices) → `MdxScript` (CALCULATE; `CREATE MEMBER` calculated measures; `SCOPE` assignments; named sets; KPIs) → roles and processing (job / comments).
- **SSAS Tabular** (`.bim` / TMSL JSON `model`): `tables` (source partitions / queries), `columns`, `relationships` (from/to column, cross-filter direction), `measures` (DAX `expression`, `formatString`), `hierarchies`, `roles` (row-level security filters), `perspectives`.
- **Oracle OLAP** (AWM XML): cubes, dimensions with levels and hierarchies, measures and calculated measures, mappings to source tables, aggregation and refresh method.
- Story: where the numbers come from → what you can slice by (dimensions, hierarchies) → what is counted / summed (measures and how they aggregate) → calculated measures (the business formula) → who sees what (roles / RLS) → when it is refreshed.
- Stickers: warehouse / database, cube, hierarchy, sigma (measures), calculator (calculated measure / DAX), shield (roles / security), clock (processing), chart, excel (users browse in Excel).

### Tableau (.twb)
- `datasources/datasource` (skip the one named `Parameters`): caption, `connection` class (oracle, sqlserver, msolap, excel-direct, hyper extract...; never server user names), the `relation` tree (tables, join type and clauses) or relationships, custom SQL (`relation type='text'`), extract vs live.
- `column` elements: caption, role (dimension / measure); those with a `calculation formula` = calculated fields (IF, ZN, LOD `{FIXED ...}`, table calcs). Parameters: the `Parameters` datasource (caption, value, range / list).
- `worksheets/worksheet`: what is on `rows` / `cols`, mark type, `filter` elements (what the user sees and what is hidden), colour encodings.
- `dashboards/dashboard`: `zone name` = which sheets appear, parameter / filter controls; `actions` = clicks that filter or highlight other sheets.
- Story: where the data comes from → joins / calculations → each important view (what question it answers) → filters, parameters and actions (how the manager uses it) → the dashboard as a whole.
- Stickers: database / cube / excel (source), link (join), calculator (calculated field), parameter, funnel (filter), chart, dashboard.

### End-to-end chain (several files)
When the files feed each other (e.g. an ADF pipeline copies the file to the lake and runs the chain, SSIS loads staging → Oracle procedure → Informatica builds the fact → cube → Tableau), tell ONE story in run order:
- Order the stations by what each one reads and writes (table names in targets of one file = sources of the next), and by schedules found in the files.
- Start with a "המסלול" scene: all stations as stickers with arrows, labels = technology names.
- Then 1-3 scenes per station with `chapter` "תחנה N" and `tool` badge, keeping the SAME invented example record across stations, so the manager's number at the end is explained all the way from the file.
- End with a summary of what the business gets.

## Step 2. Write the story JSON

```
{
  "audience": "both",
  "theme": "tech",
  "techLabel": "FOR DEVELOPERS",
  "exampleLabel": "לדוגמה",
  "credit": "",                 // small text top-left, e.g. "Data team · fictional examples"
  "fileName": "explainer_<name>",
  "art": [],                    // optional custom illustrations: {"id": "myIcon", "svg": "<svg viewBox='0 0 200 200'>...</svg>"}
  "scenes": [ ... ]
}
```

Text markup everywhere: `==words==` = yellow marker (1-2 per headline, the words that carry the meaning), `**words**` = bold, `\n` = new line (body, note).

Two versions from one JSON: the viewer picks "גרסה מלאה" / "גרסה קצרה" in the controls (or open the page with `?cut=short`; top-level `"cut": "short"` makes short the default). In the short version, scenes marked `"cut": "full"` are skipped, `durShort` replaces `duration` and `sayShort` replaces `say`. Always mark the scenes so the short version is a complete 60-90 s story for managers: keep title, question, "המסלול", ONE scene per station (or the 3-4 most important steps), kpi or row, summary; mark people, rules, error paths, secondary steps and extra station scenes as `"cut": "full"`; give `durShort` (6-9 s) to the scenes that stay.

**Look & feel (inspired by the most-watched data / tech explainers: Fireship's "X in 100 Seconds", ByteByteGo's animated architecture diagrams, IBM Technology's explainers):** fast pacing, one idea per scene, big bold terms, code on screen, diagrams whose arrows carry moving data, and short punchy interstitials.
- `"theme": "tech"` (default for this skill): dark navy background with a perspective grid, hex "data rain", circuit pulses, HUD corners, neon-glass stickers, glitch-in headlines and a faster electronic soundtrack. `"theme": "paper"` is the light explainer look. The viewer can switch in the controls (עיצוב טכנולוגי / בהיר).
- **Buzzwords as hashtag chips:** on any scene except the title, `"buzz": ["DataQuality", "Lineage"]` (1-2 per scene) shows neon `#DataQuality #Lineage` chips top-left. Use real data-industry terms that truly describe the step: Ingestion, Staging, ETL / ELT, IncrementalLoad, CDC, Upsert, DataQuality, Observability, DataLineage, Orchestration, AuditTrail, SoftDelete, SingleSourceOfTruth, SemanticLayer, OLAP, PreAggregation, KPI, SelfServiceBI, DrillDown, WhatIf, DataGovernance, RowLevelSecurity, DataDriven, Automation, Scalability, RealTime (only if it is real-time!). Never put a buzzword on a step it doesn't describe.
- **Buzz interstitials:** `{"type":"buzz","words":["DATA","PIPELINE","END-TO-END"],"sub":"חמש טכנולוגיות, תהליך אחד","ticker":"pipeline.run()","duration":3}`: 2-4 big English words flashed one after another with a glitch, a yellow underline and a Hebrew line under them. Use 1-3 per film, between chapters (after the question, before the KPIs). They have no narration and are kept in the short version (`durShort` 2.5-3).

**Soundtrack:** the film composes its own music from the scenes: quiet intro on the title, soft under the business scenes, building on "המסלול", a groove under the technical steps, the peak on KPIs / row, and a final chord that ends exactly on the last frame. Every chapter moves to a new key, every scene gets its own arrangement (chord progression, drum and bass pattern, lead and pad sound, swing), the melody is generated bar by bar as call and response, and a drum fill leads into each next scene, so nothing loops; the music ducks under the narration. Optional per scene: `"mood": "intro" | "calm" | "build" | "groove" | "peak" | "outro"` to override. Top level: `"bpm"` (default 96), `"musicVolume"` (default 1.3). If the user supplies a music file, embed it as `"music": "data:audio/mpeg;base64,..."` (it is synced to the film and faded out at the end); only use music the user has rights to.

**Recorded narration (optional):** if the user supplies narration audio per scene (e.g. made with a TTS tool outside work), embed it as `"audio": "data:audio/mpeg;base64,..."` on that scene. It replaces the live voice, the scene lengthens to fit it, and it IS recorded by the plain "הורד וידאו" button.

**Narration: write `say` for EVERY scene** (and `sayShort` for scenes in the short version). It is a spoken script, not the on-screen text: natural Hebrew sentences, 1-3 per scene, that tell the story to a listener (e.g. "תחנה רביעית, בשתיים בלילה. הלוואות, לקוחות והחזרים מתחברים לשורה אחת לכל לקוח."). Write numbers, times and symbols as words ("שלוש מאות ועשרים שקל", "בשתיים בלילה", "תשעים אחוז"), no code names, no `**` / `==` marks. The engine lengthens a scene automatically so its narration fits (about 2.2 words per second) and, during live playback, waits for the voice to finish before moving on, so keep each `say` short enough for the scene.

Every scene: `duration` (seconds), optional `chapter` (dark pill, e.g. "שלב 3 · חיבור" or "תחנה 2"), optional `tool` + `toolColor` (technology badge next to the chapter). Suggested colours: Azure Data Factory #0a84ff, SSIS #6b3fa0, Oracle PL/SQL #c74634, Informatica #1d2b53, SSAS / OLAP #0078d4, Tableau #e97627. In Hebrew `headline` / `body` / `why` / `question` text, never write an English name of two or more words ("Data Factory" renders as "Factory Data" in RTL): use one word or an acronym (ADF, SSIS) or Hebrew. Sticker labels, `tech` lines, badges and code are safe.

1. **title**: `{"type":"title","layout":"scatter","visAt":0.6,"kicker","headline","body","visual":[{"img","x","y","size","rot"}...],"code":[...]}`. 3-5 stickers on the left half (x 150-650, y 220-700). Headline = the business question this code answers; body = when / for whom.
2. **step** (default): `{"chapter","tool","headline","body","visual":[...],"note","code":[...]}`
   - `visual`: 2-5 stickers with operators, read right to left: `{"img":"loan","label":"הלוואה 1001","tech":"CORE.LOANS"}`, `{"op":"+"}`, `{"op":"→"}` (drawn as an arrow pointing left), `{"op":"="}`, `{"op":"x"}`. `"hl": true` on the result sticker (yellow label). `"size": 150` when there are 5 stickers. Max ~9 items.
   - `note`: the example for this step (1-3 short lines; numbers must add up across scenes).
   - `code`: max 3 lines, each under ~95 characters: object type + name, then the condition / expression / SQL. Shorten long SQL with `...`.
3. **row**: `{"type":"row","chapter","headline","cells":[{"label","value","col","warn"}],"code":[...]}` up to 9 cells: the final record / dashboard numbers of the example (business label, value, real column / measure name; `warn` = red with marker).
4. **summary**: `{"type":"summary","kicker","headline","bullets":[{"img","text"}]}` 2-4 bullets: what the business gets (decisions, time saved, risks caught).

Business scene types:

5. **question**: `{"type":"question","chapter":"השאלה העסקית","headline","persona":{"img":"manager","label":"מנהלת סניף"},"question":"אילו לקוחות ==בסיכון==...?","decisions":["למי מתקשרים היום","..."]}`. A persona sticker with a speech bubble and yellow decision chips. Usually the second scene.
6. **people**: `{"type":"people","chapter":"מי משתמש בזה","headline","people":[{"img","role","sees","does"}]}` 2-4 cards: role, what they see, what they do with it (`does` usually has a `==marker==`).
7. **rules**: `{"type":"rules","chapter":"כללים עסקיים","headline","body","rules":[{"img","text","tech"}]}` 2-5 business rules in plain Hebrew with a marker on the key words; `tech` = where it lives in the code (shown to developers as a code chip).
8. **kpi**: `{"type":"kpi","chapter":"המדדים","headline","kpis":[{"name","value","definition","formula","owner","target","color","tech"}]}` 1-3 cards. `value` = an illustrative number consistent with the example; `formula` in words; `owner` / `target` only if known; `tech` = measure / column / calculated field name.

Every step scene can also take `"why": "..."`: a green "למה זה חשוב?" callout under the body (one line, with a `==marker==`). Use it on every main step: it is the business reason the step exists. The labels can be changed with `"whyLabel"` and `"decisionsLabel"` at the top level of the JSON.

Story arc (one file or a chain):
0. (optional, only if the user gave a request document / screenshot or asked for it) brief → beforeafter → 1. title → 2. question (the business question and the decisions) → 3. people (optional) → 4. rules (the business rules the code enforces) → 5. "המסלול" for a chain → 6. the stations / steps, each with `why`, a sticker equation, a note following the example and the code → 7. row and/or kpi (the numbers and how they are defined) → 8. summary (what the business gets).
For a short single file, keep 2, 4, 6 and 7 at least.

Illustrations (`img`): manager, team, target, bulb, book, factory (cloud pipeline / ADF), lake (data lake), bank, loan, database, csv, excel, table, policy, customer, agent, money, calendar, clock, night, link, merge, magnifier, funnel, calculator, sigma, loop, procedure, package, cube, hierarchy, dashboard, chart, parameter, warehouse, server, log, email, warning, check, shield, trash, gear, sparkle, branch, code. Pick by business meaning; for anything else draw a simple flat SVG (viewBox 0 0 200 200, navy #1d2b53 outlines width 6, flat fills from #2ec4b6 #ffd23f #ff6b6b #8b5cf6 #4cc9f0 #7bd389 #fff, no text or only short Latin text) and add it to `art`.

How to tell the story:
- One scene per meaningful step; merge trivial ones (pass-through columns, sorts before aggregation, technical housekeeping) and keep every join, lookup, filter, aggregation, real calculation, error path and security rule.
- Headlines up to ~6 words; body one sentence that says WHY the step exists. Follow ONE invented record from step to step (or station to station).
- Durations: 8 s for a short step, 10-11 s with a note or many stickers; total 60-150 s for one file, up to ~3-4 minutes for a chain with the business scenes. Business scenes (question, people, rules, kpi) need 12-15 s.

## Step 3. Build the film (copy the template with code, never retype it)

The template at the end of this skill is about 69K characters. Retyping it by hand almost always breaks something and the film won't play. So:

**A. If you can run code (preferred): build with this script.** Save the story as `story.json`, find this skill's file (the installed `SKILL.md`, or the `.txt` the user attached), and run:

```python
import json, re, hashlib, pathlib, os
SKILL_PATH = None   # put the exact path here if you know it (installed SKILL.md or the attached .txt)
EXPECTED = '0b0fd1bfd332fbed2a13d0e44e2571f8712518971ac969c4b5cb12bbc2d3afe3'
def template_of(text):
    m = re.search(r'~~~~html\r?\n(.*?)\r?\n~~~~', text, re.S)
    return m.group(1).replace('\r\n', '\n').rstrip() if m else None
def candidates():
    if SKILL_PATH:
        yield SKILL_PATH; return
    roots = [os.getcwd(), os.path.expanduser('~'), '/mnt', '/tmp', '/home', '/workspace', '/data']
    seen = set()
    for root in roots:
        for d, dirs, files in os.walk(root):
            dirs[:] = [x for x in dirs if x not in ('node_modules', '.git', 'proc', 'sys', '__pycache__')]
            if d.count(os.sep) - root.count(os.sep) > 6: dirs[:] = []
            for f in files:
                p = os.path.join(d, f)
                if p not in seen and f.lower().endswith(('.md', '.txt')) and ('skill' in f.lower() or 'explainer' in f.lower()):
                    seen.add(p); yield p
tpl, found_old = None, False
for p in candidates():
    try: t = pathlib.Path(p).read_text(encoding='utf-8-sig')
    except Exception: continue
    if 'name: data-code-explainer' not in t: continue
    x = template_of(t)
    if x and hashlib.sha256(x.encode('utf-8')).hexdigest() == EXPECTED:
        tpl = x; break
    found_old = True
assert tpl, ('found only an older or damaged copy of the skill' if found_old else 'skill file not found') + ': ask the user to attach the current data-code-explainer-SKILL.txt and set SKILL_PATH'
story = json.load(open('story.json', encoding='utf-8'))
html = tpl.replace('/*STORY_JSON*/null', json.dumps(story, ensure_ascii=False).replace('</', '<\\/'))
pathlib.Path('explainer.html').write_text(html, encoding='utf-8')
print('OK', len(html))
```
If you know where the skill file is, set `SKILL_PATH` instead of searching. The script checks every copy it finds and uses only the one whose template matches this version (older copies of the skill may exist on the machine). If none matches, ask the user for a fresh copy of the file; do not "fix" the template by hand.

**B. Only if you cannot run code:** copy the template character for character, without shortening, reformatting or "improving" anything, and insert the JSON in place of `/*STORY_JSON*/null` (escape `</` as `<\/`). The template has 750 lines, starts with `<!DOCTYPE html>` and ends with `</html>`. Tell the user that building without code execution is riskier, and suggest turning on code execution if the film doesn't play.

**Then deliver:**
- If you can publish artifacts: publish `explainer.html` as an artifact and declare its capabilities `{"tts": {}, "downloads": true}` (Claude voice + saving the recorded video). Viewers press "▶ הפעלה".
- Otherwise give the user the HTML file (name it `explainer_<name>.html`). It plays in Chrome or Edge (F11 for full screen), but without narration - narration needs the film open inside Claude.

Check before delivering: every `img` exists in the list or in `art`; numbers in notes and rows agree; no real data, server or user names; no headline over ~8 words; the short version is 60-90 s and still tells the whole story.

## Getting a video file

Open the film, move the mouse to show the controls, choose the audience and the version (מלאה / קצרה), then:
- **"הורד וידאו"**: records picture, music, sound effects and embedded narration audio (`audio` per scene). The live Claude voice is not recorded, because a page cannot record that speech. Works everywhere, including inside Claude.
- **Music style (סגנון מוזיקה):** the soundtrack is composed in code in a current short-video style: `future` (Future House, 124 BPM: four-on-the-floor kick, claps, offbeat bass and the chords "pumping" with the kick; default for the tech theme), `trap` (140 BPM: 808 bass with glide, snare on beat 3, fast hi-hats with rolls), `lofi` (84 BPM: swung soft drums, 7th-chord keys, vinyl hiss; default for paper), `synthwave` (100 BPM: big gated snare, running 16th-note bass), `afro` (Afro House, 122 BPM: shakers, percussion, syncopated bass) or `classic` (the earlier generic sound). All styles use 7th chords. Set it with the story's top-level `"genre"`, the URL `?genre=trap`, or the "מוזיקה" menu in the controls (it reloads the film, because the tempo changes the beat grid). Pick the style by audience: `future` / `trap` for energetic tech, `lofi` for calm business explainers, `synthwave` for retro-tech, `afro` for warm and upbeat. The music is original and generated, never copied from real songs.
- **Motion graphics (showreel layer, on by default):** every cut is a shape transition that covers the frame and opens on the next scene, cycling `circle` (expanding circle with a ring reveal), `stripes` (diagonal panels), `blinds` (horizontal bars), `slide` (colour panels) and `diamond`; transitions sit on the beat (0.32 s each side of the cut). Headline words jump into place one by one with an overshoot (kinetic typography), and geometric shapes (rings, pluses, crosses, triangles, waves, dot grids) burst in from the edges at the start of each scene and keep floating in the margins. Set a scene's transition with `"trans":"circle"` (the one that leaves that scene); turn the whole layer off with the story's `"motion": false` or `?motion=0` (then the old fade-and-flash cut is used).
- **Beat-synced cuts:** the engine snaps every scene length to the music's beat (round up to whole beats, and to the next half bar when that is at most one beat more), so every cut lands on a beat and most on a bar's downbeat; every pop-in (stickers, rules, KPIs, notes, chips) and its sound effect is snapped to the eighth-note grid, and scenes with drums get a light zoom pulse on each beat. `duration` / `durShort` are therefore minimums: the real length can be up to about one bar longer. Change the tempo with the story's top-level `"bpm"` (default: the music style's tempo).
- **Color grade (מראה):** a final grading pass over every frame, also captured by "הורד וידאו": contrast / saturation, split toning (tinted highlights and lifted blacks), bloom / halation on bright parts, vignette and moving film grain. Looks: `clean` (נקי), `cinematic` (קולנועי, teal and orange), `neon` (ניאון), `film` (פילם חם), `cool` (קר ועסקי), `none`. Set it with the story's top-level `"grade"` (default `auto` = `neon` for the tech theme, `clean` for paper), the URL `?grade=film`, or the "מראה" menu in the controls. On a slow computer the grade lightens itself (drops bloom and grain, then turns off) so playback stays smooth; recording a video always uses the full grade. When the user asks for a look, offer 2-3 looks by name; if you can render frames, show the same frame in each look side by side and let the user pick.
- **Narrator voice:** Claude's "אוורירי" (airy) voice - the user's choice; there is no voice menu. It plays when the film is open inside Claude (published artifact); the film asks for it again when the viewer presses play. Only if Claude's voice is not available in that viewer does it fall back to the computer's Hebrew voice (hover the "קריינות" button to see which voice is used), so the narration button is never dead when any voice exists. Recorded `audio` per scene overrides both.

The button restarts the film and records in real time (keep the window in front), then shows a button that saves the MP4 (Chrome/Edge) or WebM. Tell the user these steps when you deliver the film.

## Template

~~~~html
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>הסיפור של הנתון</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;700;800;900&display=swap">
<style>
@font-face{font-family:HeeboLocal;font-weight:400;src:url(fonts/heebo-hebrew-400-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:700;src:url(fonts/heebo-hebrew-700-normal.woff2) format("woff2")}
@font-face{font-family:HeeboLocal;font-weight:800;src:url(fonts/heebo-hebrew-800-normal.woff2) format("woff2")}
html,body{margin:0;height:100%;background:#1b1b1b;overflow:hidden;font-family:Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif}
#wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
canvas{width:100vw;height:56.25vw;max-height:100vh;max-width:177.78vh;display:block}
#ui{position:fixed;left:50%;bottom:18px;transform:translateX(-50%);display:flex;gap:8px;align-items:center;
  background:rgba(20,20,20,.85);border-radius:14px;padding:8px 10px;transition:opacity .4s;z-index:5}
#ui.hide{opacity:0;pointer-events:none}
#ui button,#ui select{font:inherit;font-size:15px;color:#fff;background:#333;border:1px solid #555;border-radius:9px;padding:7px 12px;cursor:pointer}
#ui button.on{background:#ffd23f;color:#111;border-color:#ffd23f;font-weight:700}
#ui button:disabled{opacity:.4;cursor:default}
#rec{position:fixed;top:14px;left:14px;max-width:60vw;color:#fff;font-size:15px;font-weight:700;display:none;z-index:5;background:#e63946;padding:7px 13px;border-radius:9px}
#start{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;z-index:6;background:rgba(0,0,0,.35);cursor:pointer}
#start div{font-size:30px;background:#ffd23f;color:#111;font-weight:800;padding:18px 36px;border-radius:16px;box-shadow:0 10px 30px rgba(0,0,0,.3)}
</style>
</head>
<body>
<div id="wrap"><canvas id="c" width="1920" height="1080"></canvas></div>
<div id="start"><div>▶ הפעלה</div></div>
<div id="ui" class="hide">
  <button id="bPlay">השהיה</button>
  <button id="bRestart">מההתחלה</button>
  <select id="sAud" title="קהל">
    <option value="both">עסקי + טכני</option>
    <option value="business">עסקי בלבד</option>
    <option value="technical">טכני</option>
  </select>
  <select id="sCut" title="גרסה">
    <option value="full">גרסה מלאה</option>
    <option value="short">גרסה קצרה</option>
  </select>
  <select id="sTheme" title="עיצוב">
    <option value="tech">עיצוב טכנולוגי</option>
    <option value="paper">עיצוב בהיר</option>
  </select>
  <button id="bVoice" class="on">קריינות</button>
  <select id="sGenre" title="סגנון מוזיקה"></select>
  <select id="sGrade" title="מראה (color grade)"></select>
  <select id="sVoice" title="קול הקריין" style="display:none"><option value="auto">Claude · אוורירי</option></select>
  <button id="bMusic" class="on">מוזיקה</button>
  <button id="bRec" title="תמונה, מוזיקה וצלילים, בלי קריינות">הורד וידאו</button>
  <button id="bRecV" title="תמונה + קריינות + מוזיקה, דרך שיתוף מסך עם אודיו">הורד וידאו עם קריינות</button>
</div>
<div id="rec">● מקליט, לא לעבור לשונית אחרת</div>
<script>
"use strict";
const STORY = /*STORY_JSON*/null;

/* ================= basics ================= */
const W=1920,H=1080, cv=document.getElementById('c'), ctx=cv.getContext('2d');
const RENDER=location.search.includes('render');
const FONT='Heebo,HeeboLocal,"Segoe UI",Arial,sans-serif', MONO='Consolas,"Cascadia Code","DejaVu Sans Mono",monospace';
const P={paper:'#f6f4ee',grid:'#e7e3d7',ink:'#16181d',soft:'#4a4f5c',navy:'#1d2b53',teal:'#2ec4b6',yellow:'#ffd23f',marker:'rgba(255,214,10,.85)',coral:'#ff6b6b',purple:'#8b5cf6',sky:'#4cc9f0',green:'#7bd389'};
/* themes: "paper" (light explainer) or "tech" (dark, neon, HUD) */
let THEME=(location.search.match(/theme=(tech|paper)/)||[])[1]||STORY.theme||'paper';
const PAPER={card:'#fff',stickerCard:'#fff',line:'#16181d',pill:'#16181d',pillInk:'#fff',markInk:'#16181d',track:'rgba(22,24,29,.12)',prog:'#16181d',faint:'rgba(22,24,29,.45)',chip:'#eef1f6',warnInk:'#c1121f',ink:'#16181d',soft:'#4a4f5c',marker:'rgba(255,214,10,.85)',glow:'transparent',biz:'#0f9d58'};
const TECH={card:'rgba(12,22,46,.92)',stickerCard:'rgba(12,22,46,.94)',line:'#36e2ff',pill:'#36e2ff',pillInk:'#06101f',markInk:'#06101f',track:'rgba(234,242,255,.12)',prog:'#36e2ff',faint:'rgba(234,242,255,.45)',chip:'rgba(54,226,255,.14)',warnInk:'#ff5c7a',ink:'#eaf2ff',soft:'#a9bbdd',marker:'rgba(255,214,10,.95)',glow:'rgba(54,226,255,.55)',biz:'#22d39a'};
let BIZ='#0f9d58';
function applyTheme(th){THEME=th;Object.assign(P,th==='tech'?TECH:PAPER);BIZ=P.biz;}
applyTheme(THEME);
let audience=STORY.audience||'both';
const clamp=(x,a=0,b=1)=>Math.max(a,Math.min(b,x));
const easeOut=x=>1-Math.pow(1-clamp(x),3);
const easeInOut=x=>{x=clamp(x);return x<.5?4*x*x*x:1-Math.pow(-2*x+2,3)/2;};
const back=x=>{x=clamp(x);const c1=1.9,c3=c1+1;return 1+c3*Math.pow(x-1,3)+c1*Math.pow(x-1,2);};
const hash=n=>{n=Math.sin(n*127.1+311.7)*43758.5453;return n-Math.floor(n);};
const plain=s=>String(s||'').replace(/\*\*|==/g,'');
function font(sz,wt=400,mono=false){ctx.font=`${wt} ${sz}px ${mono?MONO:FONT}`;}
function rr(x,y,w,h,r){ctx.beginPath();ctx.roundRect(x,y,w,h,r);}

/* ================= illustration library (inline SVG) ================= */
const S=(inner)=>`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200"><g stroke="#1d2b53" stroke-width="6" stroke-linejoin="round" stroke-linecap="round">${inner}</g></svg>`;
const ART={
 database:S('<path d="M40 50v100c0 11 27 20 60 20s60-9 60-20V50" fill="#2a8fd0"/><path d="M40 84c0 11 27 20 60 20s60-9 60-20M40 117c0 11 27 20 60 20s60-9 60-20" fill="none"/><ellipse cx="100" cy="50" rx="60" ry="20" fill="#9be1f8"/><circle cx="136" cy="98" r="5" fill="#ffd23f" stroke="none"/><circle cx="136" cy="131" r="5" fill="#7bd389" stroke="none"/>'),
 csv:S('<path d="M55 22h66l34 34v122H55z" fill="#fff"/><path d="M121 22v34h34" fill="#dfe6f5"/><path d="M75 128h60M75 148h60M75 168h40" fill="none" stroke-width="5"/><rect x="36" y="70" width="92" height="42" rx="8" fill="#2ec4b6"/><text x="82" y="100" font-family="Arial" font-weight="900" font-size="26" fill="#fff" stroke="none" text-anchor="middle">CSV</text>'),
 policy:S('<path d="M45 20h80l30 30v130H45z" fill="#fff"/><path d="M125 20v30h30" fill="#dfe6f5"/><path d="M65 60h50M65 82h70M65 104h40" fill="none" stroke-width="5"/><path d="M125 112l32 12v24c0 20-14 32-32 38-18-6-32-18-32-38v-24z" fill="#2ec4b6"/><path d="M111 147l10 10 18-20" fill="none" stroke="#fff"/>'),
 customer:S('<path d="M38 182c0-38 28-62 62-62s62 24 62 62z" fill="#8b5cf6"/><circle cx="100" cy="72" r="38" fill="#ffd2b3"/><path d="M64 66c2-26 20-38 38-38 22 0 36 14 36 36-14-2-30-8-40-20-8 12-20 20-34 22z" fill="#5b3a29"/>'),
 agent:S('<path d="M38 182c0-38 28-62 62-62s62 24 62 62z" fill="#1d2b53"/><path d="M100 122l-12 14 12 46 12-46z" fill="#ff6b6b"/><circle cx="100" cy="72" r="36" fill="#ffd2b3"/><path d="M66 74c0-26 14-42 34-42s34 16 34 42" fill="none"/><rect x="56" y="66" width="16" height="26" rx="6" fill="#4cc9f0"/><rect x="128" y="66" width="16" height="26" rx="6" fill="#4cc9f0"/><path d="M136 92c0 14-10 20-24 20" fill="none" stroke-width="4"/>'),
 money:S('<rect x="22" y="48" width="130" height="78" rx="10" fill="#7bd389"/><circle cx="87" cy="87" r="22" fill="#fff"/><text x="87" y="97" font-family="Arial" font-weight="900" font-size="28" fill="#1d2b53" stroke="none" text-anchor="middle">₪</text><ellipse cx="140" cy="160" rx="38" ry="13" fill="#ffd23f"/><path d="M102 142v18c0 7 17 13 38 13s38-6 38-13v-18" fill="#f4b400"/><ellipse cx="140" cy="142" rx="38" ry="13" fill="#ffd23f"/>'),
 calendar:S('<rect x="30" y="40" width="140" height="132" rx="14" fill="#fff"/><path d="M30 54a14 14 0 0 1 14-14h112a14 14 0 0 1 14 14v26H30z" fill="#ff6b6b"/><path d="M68 26v28M132 26v28" fill="none"/><rect x="48" y="96" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="88" y="96" width="24" height="22" rx="4" fill="#ffd23f" stroke-width="4"/><rect x="128" y="96" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="48" y="132" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/><rect x="88" y="132" width="24" height="22" rx="4" fill="#dfe6f5" stroke-width="4"/>'),
 night:S('<circle cx="100" cy="100" r="78" fill="#1d2b53"/><path d="M118 52a46 46 0 1 0 30 76 40 40 0 1 1-30-76z" fill="#ffd23f"/><path d="M58 60l4 9 9 4-9 4-4 9-4-9-9-4 9-4z" fill="#fff" stroke="none"/><circle cx="70" cy="128" r="4" fill="#fff" stroke="none"/><circle cx="150" cy="70" r="3" fill="#fff" stroke="none"/>'),
 link:S('<rect x="22" y="70" width="96" height="60" rx="30" fill="none" stroke="#2ec4b6" stroke-width="20"/><rect x="82" y="70" width="96" height="60" rx="30" fill="none" stroke="#8b5cf6" stroke-width="20"/><rect x="22" y="70" width="96" height="60" rx="30" fill="none" stroke-width="4"/><rect x="82" y="70" width="96" height="60" rx="30" fill="none" stroke-width="4"/>'),
 magnifier:S('<path d="M128 128l46 46" stroke-width="20"/><path d="M128 128l46 46" stroke="#8b5cf6" stroke-width="10"/><circle cx="86" cy="86" r="58" fill="#bde9ff"/><path d="M58 70a34 34 0 0 1 30-22" fill="none" stroke="#fff" stroke-width="8"/>'),
 funnel:S('<path d="M24 30h152l-56 66v58l-40 22V96z" fill="#4cc9f0"/><path d="M24 30h152" fill="none"/><circle cx="60" cy="16" r="8" fill="#7bd389"/><circle cx="100" cy="12" r="8" fill="#7bd389"/><circle cx="140" cy="16" r="8" fill="#ff6b6b"/><circle cx="100" cy="190" r="7" fill="#7bd389" stroke-width="4"/>'),
 calculator:S('<rect x="44" y="20" width="112" height="160" rx="16" fill="#e8edf8"/><rect x="60" y="36" width="80" height="34" rx="6" fill="#2ec4b6"/><g stroke-width="4">'+[0,1,2].map(r=>[0,1,2].map(c=>`<rect x="${60+c*28}" y="${84+r*28}" width="22" height="20" rx="4" fill="${r===2&&c===2?'#ff6b6b':'#fff'}"/>`).join('')).join('')+'</g><rect x="60" y="150" width="78" height="18" rx="4" fill="#ffd23f" stroke-width="4"/>'),
 sigma:S('<rect x="58" y="34" width="108" height="130" rx="12" fill="#dfe6f5"/><rect x="46" y="46" width="108" height="130" rx="12" fill="#fff"/><rect x="34" y="58" width="108" height="130" rx="12" fill="#ffd23f"/><path d="M110 88H64l26 32-26 32h46" fill="none" stroke-width="9"/>'),
 warehouse:S('<rect x="36" y="22" width="128" height="160" rx="12" fill="#1d2b53"/><rect x="50" y="38" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><rect x="50" y="84" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><rect x="50" y="130" width="100" height="34" rx="6" fill="#2a3f7a" stroke-width="4"/><circle cx="132" cy="55" r="6" fill="#7bd389" stroke="none"/><circle cx="132" cy="101" r="6" fill="#ffd23f" stroke="none"/><circle cx="132" cy="147" r="6" fill="#2ec4b6" stroke="none"/><path d="M62 55h40M62 101h40M62 147h40" stroke="#9fb3e6" stroke-width="5"/>'),
 warning:S('<path d="M100 22l84 150H16z" fill="#ffd23f"/><path d="M100 76v46" fill="none" stroke-width="14"/><circle cx="100" cy="146" r="8" fill="#1d2b53"/>'),
 check:S('<circle cx="100" cy="100" r="74" fill="#2ec4b6"/><path d="M62 102l26 26 50-56" fill="none" stroke="#fff" stroke-width="16"/>'),
 chart:S('<path d="M30 170h146" fill="none"/><rect x="42" y="110" width="28" height="58" fill="#4cc9f0"/><rect x="84" y="80" width="28" height="88" fill="#8b5cf6"/><rect x="126" y="44" width="28" height="124" fill="#2ec4b6"/><path d="M40 92l44-30 40 16 44-46" fill="none" stroke="#ff6b6b" stroke-width="8"/>'),
 branch:S('<rect x="40" y="62" width="120" height="114" fill="#fff"/><path d="M30 66l70-40 70 40z" fill="#ff6b6b"/><rect x="84" y="128" width="32" height="48" fill="#4cc9f0"/><rect x="56" y="88" width="24" height="24" fill="#ffd23f" stroke-width="4"/><rect x="120" y="88" width="24" height="24" fill="#ffd23f" stroke-width="4"/>'),
 trash:S('<path d="M50 60h100l-10 116H60z" fill="#ff6b6b"/><rect x="38" y="42" width="124" height="20" rx="6" fill="#ff9a9a"/><path d="M82 32h36" fill="none"/><path d="M82 86v66M118 86v66" fill="none" stroke="#fff" stroke-width="7"/>'),
 gear:S('<path d="M100 26l12 2 4 18 14 6 15-10 9 9-10 15 6 14 18 4 2 12-2 12-18 4-6 14 10 15-9 9-15-10-14 6-4 18-12 2-12-2-4-18-14-6-15 10-9-9 10-15-6-14-18-4-2-12 2-12 18-4 6-14-10-15 9-9 15 10 14-6 4-18z" fill="#8b5cf6"/><circle cx="100" cy="100" r="26" fill="#fff"/>'),
 sparkle:S('<path d="M100 18l18 64 64 18-64 18-18 64-18-64-64-18 64-18z" fill="#ffd23f"/><circle cx="160" cy="40" r="10" fill="#2ec4b6"/><circle cx="40" cy="160" r="8" fill="#ff6b6b"/>'),
 table:S('<rect x="24" y="40" width="152" height="120" rx="10" fill="#fff"/><path d="M24 50a10 10 0 0 1 10-10h132a10 10 0 0 1 10 10v22H24z" fill="#2ec4b6"/><path d="M24 102h152M24 132h152M76 40v120M126 40v120" fill="none" stroke-width="4"/><rect x="80" y="106" width="42" height="22" fill="#ffd23f" stroke="none"/>'),
 clock:S('<circle cx="100" cy="100" r="76" fill="#fff"/><circle cx="100" cy="100" r="62" fill="#e8f7ff" stroke-width="4"/><path d="M100 58v42l28 16" fill="none" stroke-width="9"/><circle cx="100" cy="100" r="7" fill="#ff6b6b"/>'),
 shield:S('<path d="M100 20l66 24v50c0 44-30 70-66 86-36-16-66-42-66-86V44z" fill="#2ec4b6"/><path d="M70 102l22 22 40-44" fill="none" stroke="#fff" stroke-width="14"/>'),
 code:S('<rect x="20" y="36" width="160" height="128" rx="14" fill="#0f172a"/><path d="M20 62h160" fill="none" stroke="#33415c" stroke-width="4"/><circle cx="38" cy="49" r="5" fill="#ff6b6b" stroke="none"/><circle cx="54" cy="49" r="5" fill="#ffd23f" stroke="none"/><circle cx="70" cy="49" r="5" fill="#7bd389" stroke="none"/><path d="M60 92l-18 18 18 18M140 92l18 18-18 18M112 86l-24 52" fill="none" stroke="#4cc9f0" stroke-width="8"/>'),
 cube:S('<path d="M100 24l70 36v80l-70 36-70-36V60z" fill="#4cc9f0"/><path d="M100 24l70 36-70 36-70-36z" fill="#9be1f8"/><path d="M100 96v80l70-36V60z" fill="#2a8fd0"/><path d="M65 42l70 36M135 42L65 78M100 96v80M65 78v80M135 78v80" fill="none" stroke-width="3" opacity=".55"/>'),
 hierarchy:S('<rect x="72" y="18" width="56" height="40" rx="8" fill="#ffd23f"/><rect x="22" y="138" width="48" height="40" rx="8" fill="#4cc9f0"/><rect x="76" y="138" width="48" height="40" rx="8" fill="#4cc9f0"/><rect x="130" y="138" width="48" height="40" rx="8" fill="#4cc9f0"/><rect x="40" y="80" width="52" height="38" rx="8" fill="#2ec4b6"/><rect x="108" y="80" width="52" height="38" rx="8" fill="#2ec4b6"/><path d="M100 58v10M66 80V68h68v12M66 118v20M46 138v-10h40v10M134 118v20M154 128" fill="none" stroke-width="4"/>'),
 dashboard:S('<rect x="16" y="28" width="168" height="144" rx="14" fill="#fff"/><path d="M16 42a14 14 0 0 1 14-14h140a14 14 0 0 1 14 14v12H16z" fill="#1d2b53"/><rect x="30" y="68" width="66" height="44" rx="6" fill="#ffd23f" stroke-width="4"/><path d="M110 108l18-22 16 12 22-28" fill="none" stroke="#ff6b6b" stroke-width="6"/><rect x="30" y="124" width="14" height="36" fill="#4cc9f0" stroke-width="4"/><rect x="52" y="112" width="14" height="48" fill="#2ec4b6" stroke-width="4"/><rect x="74" y="134" width="14" height="26" fill="#8b5cf6" stroke-width="4"/><circle cx="140" cy="140" r="22" fill="#7bd389"/><path d="M140 140V118a22 22 0 0 1 22 22z" fill="#ffd23f"/>'),
 package:S('<path d="M100 22l72 32v92l-72 32-72-32V54z" fill="#f4a261"/><path d="M100 22l72 32-72 32-72-32z" fill="#f6c28b"/><path d="M100 86v92" fill="none"/><path d="M62 38l72 32v30" fill="none" stroke="#1d2b53" stroke-width="5"/><path d="M118 132l26-12M118 150l26-12" fill="none" stroke="#fff" stroke-width="6"/>'),
 procedure:S('<path d="M48 24h104a14 14 0 0 1 0 28h-8v112a14 14 0 0 1-14 14H48a14 14 0 0 1 0-28h8V38a14 14 0 0 1-8-14z" fill="#fff"/><path d="M144 52H62" fill="none"/><path d="M72 78h20M98 78h34M72 100h44M84 122h40M72 144h26" fill="none" stroke="#2a8fd0" stroke-width="7"/><path d="M48 150h20" fill="none"/>'),
 loop:S('<path d="M148 72a54 54 0 0 0-96 8" fill="none" stroke="#2ec4b6" stroke-width="16"/><path d="M52 128a54 54 0 0 0 96-8" fill="none" stroke="#8b5cf6" stroke-width="16"/><path d="M136 46l18 28-32 4z" fill="#2ec4b6"/><path d="M64 154l-18-28 32-4z" fill="#8b5cf6"/>'),
 merge:S('<path d="M26 50h44c26 0 34 50 60 50h44M26 150h44c26 0 34-50 60-50" fill="none" stroke-width="14"/><path d="M26 50h44c26 0 34 50 60 50h44M26 150h44c26 0 34-50 60-50" fill="none" stroke="#4cc9f0" stroke-width="7"/><path d="M160 80l24 20-24 20z" fill="#ffd23f"/>'),
 log:S('<rect x="40" y="20" width="120" height="160" rx="12" fill="#fff"/><path d="M40 52h120" fill="none"/><circle cx="62" cy="78" r="7" fill="#7bd389" stroke-width="3"/><circle cx="62" cy="108" r="7" fill="#7bd389" stroke-width="3"/><circle cx="62" cy="138" r="7" fill="#ff6b6b" stroke-width="3"/><path d="M80 78h58M80 108h44M80 138h52" fill="none" stroke-width="5"/>'),
 excel:S('<rect x="60" y="26" width="116" height="148" rx="10" fill="#fff"/><path d="M60 70h116M60 110h116M60 150h116M118 26v148" fill="none" stroke-width="4"/><rect x="22" y="56" width="84" height="88" rx="10" fill="#1d7a46"/><path d="M44 80l40 40M84 80l-40 40" fill="none" stroke="#fff" stroke-width="11"/>'),
 parameter:S('<rect x="24" y="44" width="152" height="112" rx="16" fill="#fff"/><path d="M48 78h104M48 122h104" fill="none" stroke="#dfe6f5" stroke-width="10"/><path d="M48 78h58M48 122h88" fill="none" stroke="#2ec4b6" stroke-width="10"/><circle cx="106" cy="78" r="13" fill="#ffd23f"/><circle cx="136" cy="122" r="13" fill="#ffd23f"/>'),
 server:S('<rect x="40" y="26" width="120" height="44" rx="10" fill="#e8edf8"/><rect x="40" y="78" width="120" height="44" rx="10" fill="#e8edf8"/><rect x="40" y="130" width="120" height="44" rx="10" fill="#e8edf8"/><circle cx="64" cy="48" r="6" fill="#7bd389" stroke="none"/><circle cx="64" cy="100" r="6" fill="#7bd389" stroke="none"/><circle cx="64" cy="152" r="6" fill="#ffd23f" stroke="none"/><path d="M88 48h50M88 100h50M88 152h50" fill="none" stroke-width="5"/>'),
 manager:S('<path d="M38 182c0-38 28-62 62-62s62 24 62 62z" fill="#2ec4b6"/><path d="M84 122l16 22 16-22" fill="#fff"/><circle cx="100" cy="72" r="36" fill="#ffd2b3"/><path d="M62 70c0-28 16-44 38-44s38 16 38 44c-10-12-26-18-38-18s-28 6-38 18z" fill="#2b2b2b"/><rect x="124" y="150" width="40" height="30" rx="5" fill="#8b5a2b"/><path d="M136 150v-8h16v8" fill="none" stroke-width="4"/>'),
 team:S('<path d="M8 182c0-28 20-46 44-46s44 18 44 46z" fill="#8b5cf6"/><circle cx="52" cy="104" r="26" fill="#ffd2b3"/><path d="M104 182c0-28 20-46 44-46s44 18 44 46z" fill="#4cc9f0"/><circle cx="148" cy="104" r="26" fill="#e8b48f"/><path d="M50 182c0-34 22-56 50-56s50 22 50 56z" fill="#2ec4b6"/><circle cx="100" cy="88" r="30" fill="#ffd2b3"/>'),
 target:S('<circle cx="96" cy="104" r="74" fill="#fff"/><circle cx="96" cy="104" r="52" fill="#ff6b6b"/><circle cx="96" cy="104" r="30" fill="#fff"/><circle cx="96" cy="104" r="12" fill="#ff6b6b"/><path d="M96 104l70-70" fill="none" stroke-width="8"/><path d="M150 26l18 2 2 18-14 4z" fill="#ffd23f"/>'),
 bulb:S('<path d="M100 22c-34 0-58 26-58 56 0 22 12 34 22 46 6 8 8 14 8 22h56c0-8 2-14 8-22 10-12 22-24 22-46 0-30-24-56-58-56z" fill="#ffd23f"/><rect x="72" y="146" width="56" height="16" rx="4" fill="#dfe6f5"/><rect x="78" y="162" width="44" height="16" rx="6" fill="#dfe6f5"/><path d="M84 110l16-22 16 22" fill="none" stroke-width="5"/>'),
 book:S('<path d="M100 44c-20-14-48-18-74-14v130c26-4 54 0 74 14z" fill="#fff"/><path d="M100 44c20-14 48-18 74-14v130c-26-4-54 0-74 14z" fill="#4cc9f0"/><path d="M100 44v130" fill="none"/><path d="M44 66c14-2 28 0 40 6M44 92c14-2 28 0 40 6M44 118c14-2 28 0 40 6" fill="none" stroke-width="4"/>'),
 email:S('<rect x="22" y="46" width="156" height="108" rx="12" fill="#fff"/><path d="M22 58l78 56 78-56" fill="none"/><circle cx="160" cy="54" r="20" fill="#ff6b6b"/><path d="M160 44v12M160 63v1" fill="none" stroke="#fff" stroke-width="6"/>'),
 bank:S('<path d="M30 72L100 30l70 42z" fill="#ffd23f"/><rect x="34" y="72" width="132" height="14" fill="#fff"/><path d="M52 86v62M84 86v62M116 86v62M148 86v62" fill="none" stroke-width="12" stroke="#4cc9f0"/><path d="M52 86v62M84 86v62M116 86v62M148 86v62" fill="none" stroke-width="2"/><rect x="26" y="148" width="148" height="22" fill="#2ec4b6"/><circle cx="100" cy="56" r="7" fill="#fff"/>'),
 loan:S('<path d="M42 22h78l32 32v126H42z" fill="#fff"/><path d="M120 22v32h32" fill="#dfe6f5"/><path d="M60 64h46M60 86h66M60 108h40" fill="none" stroke-width="5"/><circle cx="128" cy="138" r="34" fill="#ffd23f"/><text x="128" y="152" text-anchor="middle" font-family="Arial" font-weight="900" font-size="40" fill="#1d2b53" stroke="none">%</text>'),
 factory:S('<path d="M58 128c-22 0-36-14-36-32s14-32 34-32c6-20 24-34 46-34 26 0 46 18 48 42 18 2 30 14 30 30 0 16-13 26-30 26z" fill="#4cc9f0"/><path d="M60 100h24l12-16 16 32 12-16h24" fill="none" stroke="#fff" stroke-width="8"/><path d="M60 100h24l12-16 16 32 12-16h24" fill="none" stroke-width="2"/><path d="M100 128v26M64 154h72" fill="none"/><rect x="48" y="154" width="30" height="24" rx="5" fill="#ffd23f"/><rect x="85" y="154" width="30" height="24" rx="5" fill="#2ec4b6"/><rect x="122" y="154" width="30" height="24" rx="5" fill="#ff6b6b"/>'),
 lake:S('<path d="M40 66c0-12 27-22 60-22s60 10 60 22v72c0 12-27 22-60 22s-60-10-60-22z" fill="#2a8fd0"/><ellipse cx="100" cy="66" rx="60" ry="22" fill="#9be1f8"/><path d="M56 100c10-8 20-8 30 0s20 8 30 0 20-8 30 0M56 126c10-8 20-8 30 0s20 8 30 0 20-8 30 0" fill="none" stroke="#fff" stroke-width="7"/><path d="M56 100c10-8 20-8 30 0s20 8 30 0 20-8 30 0M56 126c10-8 20-8 30 0s20 8 30 0 20-8 30 0" fill="none" stroke-width="2"/>')
};
const IMG={};let imgsReady=0,imgsTotal=0;
function loadImg(key,src){imgsTotal++;const im=new Image();im.onload=()=>imgsReady++;im.onerror=()=>imgsReady++;im.src=src;IMG[key]=im;}
function loadArt(key,svg){imgsTotal++;const im=new Image();im.onload=()=>imgsReady++;im.onerror=()=>imgsReady++;im.src='data:image/svg+xml;charset=utf-8,'+encodeURIComponent(svg);IMG[key]=im;}
for(const k in ART) loadArt(k,ART[k]);
// custom inline SVGs written into the story
(STORY.art||[]).forEach(a=>loadArt(a.id,a.svg));

/* ================= timeline ================= */
/* beat sync: every cut and every pop-in lands on the music's grid (eighth notes; cuts on beats, downbeats preferred) */
const GENRES={future:{name:'Future House',bpm:124},trap:{name:'Trap',bpm:140},lofi:{name:'Lo-fi',bpm:84},synthwave:{name:'Synthwave',bpm:100},afro:{name:'Afro House',bpm:122},classic:{name:'קלאסי',bpm:112}};
let GENRE=(location.search.match(/genre=([a-z]+)/)||[])[1]||STORY.genre||(THEME==='tech'?'future':'lofi');if(!GENRES[GENRE])GENRE='future';
let GRID=0,SC0=0;
const MOTION=STORY.motion!==false&&!/motion=0/.test(location.search); // motion-graphics layer: transitions, kinetic type, moving shapes
const BA_AT=1.0,BA_WIPE=2.2; // before/after: the wipe starts at BA_AT and lasts BA_WIPE seconds; check marks follow // GRID = one eighth note in seconds; SC0 = start of the scene being drawn
const snapG=x=>GRID?Math.round(x/GRID)*GRID:x;
const appear=(lt,at,d=.5)=>easeOut((lt-(snapG(SC0+at)-SC0))/d);
const VIS_AT=1.4;
/* timeline: "full" = every scene; "short" = scenes without "cut":"full", using durShort / sayShort when given */
let CUT=(location.search.match(/cut=(short|full)/)||[])[1]||STORY.cut||'full';
let scenes=[],TOTAL=0;
function narration(s,cut){return (cut==='short'&&s.sayShort)||s.say||[s.headline,s.body,s.question,s.why,...(s.type==='summary'?(s.bullets||[]).map(b=>b.text||b):[]),...(s.rules||[]).map(r=>r.text),...(s.kpis||[]).map(k=>k.name+': '+(k.definition||'')),...(s.people||[]).map(p=>p.role+': '+(p.does||''))].filter(Boolean).map(plain).join('. ');}
function buildTimeline(cut){
  CUT=cut;let T0=0;if(!GRID)GRID=60/(STORY.bpm||GENRES[GENRE].bpm)/2;const beat=GRID*2,bar=GRID*8;
  scenes=STORY.scenes.map((s,k)=>({...s,src:k})).filter(s=>cut==='full'||s.cut!=='full').map((s,i)=>{
    const words=(plain(s.headline)+' '+plain(s.body)).split(/\s+/).filter(Boolean).length;
    const items=(s.visual||[]);
    const said=s.type==='buzz'?(s.say||''):narration(s,cut), sayWords=plain(said).split(/\s+/).filter(Boolean).length;
    // the scene is at least as long as its narration (about 2.2 Hebrew words per second)
    const aDur=STORY.scenes[s.src]._aDur;
    const dur=s.type==='buzz'?((cut==='short'&&s.durShort)||s.duration||Math.max(2.2,(s.words||[]).length*0.9)):Math.max((cut==='short'&&s.durShort)||s.duration||clamp(words/2.3+2+items.length*0.35,6,16), aDur?aDur+1.0:sayWords/2.2+1.4);
    // cut on a beat: round up to whole beats, and up to the next half bar if it is close
    let d2=Math.ceil(dur/beat-0.15)*beat;const hb=Math.ceil(d2/(bar/2))*(bar/2);if(hb-d2<=beat*1.01)d2=hb;
    const sc={...s,i,start:T0,dur:Math.max(beat*2,d2),items,said};T0+=sc.dur;return sc;
  });
  TOTAL=T0;window.TOTAL=TOTAL;
  // sound events (pops) per scene
  scenes.forEach(s=>{s.events=[];const at0={rules:1.3,kpis:1.2,people:1.2,decisions:3.1,requests:1.8,matches:BA_AT+0.6,compare:2.2},stp={rules:0.9,kpis:0.9,people:0.9,decisions:0.35,requests:0.75,matches:0.8,compare:0.9};['rules','kpis','people','decisions','requests','matches','compare'].forEach(k=>(s[k]||[]).forEach((it,j)=>s.events.push(snapG(s.start+at0[k]+j*stp[k]))));(s.items||[]).forEach((it,k)=>s.events.push(snapG(s.start+(s.visAt??VIS_AT)+k*0.42)));if(s.note)s.events.push(snapG(s.start+(s.noteAt??noteAtDefault(s))));});;try{musicPlan();}catch(e){}
}
const sceneAt=t=>scenes.find(s=>t>=s.start&&t<s.start+s.dur)||scenes[scenes.length-1];
function noteAtDefault(s){return (s.visAt??VIS_AT)+(s.items||[]).length*0.42+0.6;}
buildTimeline(CUT);

/* ================= rich text with yellow marker ================= */
// syntax: **bold**  ==marker highlight==
function layout(str,size,maxW,weight){
  const toks=[];let bold=false,mark=false;
  String(str||'').split('\n').forEach((par,pi)=>{
    if(pi)toks.push({br:true});
    let prevEnd=' ';
    par.split(/(\*\*|==)/).forEach(seg=>{
      if(seg==='**'){bold=!bold;return;} if(seg==='=='){mark=!mark;return;}
      if(!seg)return;
      const glue=!/^\s/.test(seg)&&!/\s$/.test(prevEnd)&&toks.length&&!toks[toks.length-1].br;
      seg.split(/\s+/).filter(Boolean).forEach((w,wi)=>toks.push({w,bold,mark,ns:wi===0&&glue}));
      prevEnd=seg;
    });
  });
  const lines=[];let line=[],lw=0;const sp=size*0.27;
  toks.forEach(tk=>{
    if(tk.br){lines.push(line);line=[];lw=0;return;}
    font(size,tk.bold||tk.mark?900:weight);tk.ww=ctx.measureText(tk.w).width;
    if(line.length&&!tk.ns&&lw+sp+tk.ww>maxW){lines.push(line);line=[];lw=0;}
    tk.x=lw+(line.length&&!tk.ns?sp:0);lw=tk.x+tk.ww;line.push(tk);
  });
  if(line.length)lines.push(line);
  lines.forEach(l=>l.width=l.length?l[l.length-1].x+l[l.length-1].ww:0);
  return lines;
}
/* draw RTL. opts: color, boldColor, weight, lh, at (start time), stagger (per word), markAt, lt, align('right'|'center') */
function drawText(str,xR,y,size,maxW,o){
  const lines=layout(str,size,maxW,o.weight||400);const lh=size*(o.lh||1.3);const sp=size*0.27;
  let k=0;
  lines.forEach((ln,li)=>{
    const yy=y+li*lh; const off=o.align==='center'?(maxW-ln.width)/2:0; const R=xR-off;
    // marker runs
    let i=0;
    while(i<ln.length){
      if(!ln[i].mark){i++;continue;}
      let j=i;while(j+1<ln.length&&ln[j+1].mark)j++;
      const x1=R-ln[i].x+size*0.12, x0=R-(ln[j].x+ln[j].ww)-size*0.12;
      const p=easeInOut((o.lt-(o.markAt??o.at+0.6)-li*0.15)/0.55);
      if(p>0){ctx.save();ctx.fillStyle=P.marker;ctx.beginPath();
        const w=(x1-x0)*p, top=yy-size*0.78, hh=size*0.98;
        ctx.moveTo(x1,top+4);ctx.lineTo(x1-w,top);ctx.lineTo(x1-w+4,top+hh);ctx.lineTo(x1-2,top+hh+3);ctx.closePath();ctx.fill();ctx.restore();}
      i=j+1;
    }
    ln.forEach(tk=>{
      const a=o.stagger?easeOut((o.lt-o.at-k*o.stagger)/0.35):easeOut((o.lt-o.at)/0.5);k++;
      if(a<=0)return;
      ctx.save();ctx.globalAlpha=a;font(size,tk.bold||tk.mark?900:(o.weight||400));
      ctx.fillStyle=tk.mark?(o.markInk||P.markInk):(tk.bold?(o.boldColor||o.color):o.color);ctx.textAlign='right';
      if(THEME==='tech'&&a<1&&!tk.mark){const g=(1-a)*size*0.12;ctx.globalAlpha=a*0.6;const c0=ctx.fillStyle;ctx.fillStyle='#ff2bd6';ctx.fillText(tk.w,R-tk.x-g,yy+(1-a)*size*0.35);ctx.fillStyle='#36e2ff';ctx.fillText(tk.w,R-tk.x+g,yy+(1-a)*size*0.35);ctx.fillStyle=c0;ctx.globalAlpha=a;}
      if(MOTION&&o.stagger&&a<1){const a2=clamp((o.lt-o.at-(k-1)*o.stagger)/0.45),sc=0.35+0.65*back(a2),cx=R-tk.x-(tk.ww||size)/2;
        ctx.translate(cx,yy);ctx.rotate((1-a2)*-0.12);ctx.scale(sc,sc);ctx.translate(-cx,-yy);ctx.fillText(tk.w,R-tk.x,yy+(1-a2)*size*0.5);}
      else ctx.fillText(tk.w,R-tk.x,yy+(1-a)*size*0.35);ctx.restore();
    });
  });
  return lines.length*lh;
}

/* ================= scene pieces ================= */
function drawTechBg(t){
  const g=ctx.createLinearGradient(0,0,0,H);g.addColorStop(0,'#040a1c');g.addColorStop(1,'#071433');ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  [[.82,.18,'#1b4dff',.22],[.12,.8,'#7a2bff',.18],[.5,1.05,'#00e5ff',.12]].forEach(([x,y,c,a],i)=>{const cx=W*x+Math.sin(t*.15+i)*80,cy=H*y+Math.cos(t*.12+i)*50;
    const r=ctx.createRadialGradient(cx,cy,10,cx,cy,700);r.addColorStop(0,hexA(c,a));r.addColorStop(1,hexA(c,0));ctx.fillStyle=r;ctx.fillRect(0,0,W,H);});
  // perspective floor grid
  ctx.save();ctx.strokeStyle='rgba(54,226,255,.10)';ctx.lineWidth=1;const hz=H*0.58,off=(t*40)%80;
  for(let i=-20;i<=20;i++){ctx.beginPath();ctx.moveTo(W/2+i*60,hz);ctx.lineTo(W/2+i*420,H);ctx.stroke();}
  for(let k=0;k<10;k++){const f=((k*80+off)/800);const y=hz+Math.pow(f,1.9)*(H-hz)*1.02;ctx.globalAlpha=Math.min(1,f*1.5);ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
  ctx.restore();
  // data rain (hex) in the margins
  ctx.save();font(16,400,true);ctx.direction='ltr';ctx.textAlign='left';
  for(let c=0;c<26;c++){const x=(c<13?20+c*34:W-20-(c-13)*34),sp=40+hash(c)*90,len=8+Math.floor(hash(c+3)*10);
    for(let j=0;j<len;j++){const y=((t*sp+hash(c+7)*H+j*20)%(H+200))-100;const ch='0123456789ABCDEF'[Math.floor(hash(c*13+j+Math.floor(t*3))*16)];
      ctx.fillStyle=`rgba(54,226,255,${0.05+0.13*(j/len)})`;ctx.fillText(ch,x,y);}}
  ctx.restore();ctx.direction='rtl';
  // circuit traces with travelling pulses
  ctx.save();ctx.lineWidth=1.5;
  for(let i=0;i<6;i++){const y=140+i*150+hash(i)*40,x0=hash(i+2)*W*0.3,x1=x0+300+hash(i+4)*500;
    ctx.strokeStyle='rgba(54,226,255,.07)';ctx.beginPath();ctx.moveTo(x0,y);ctx.lineTo(x1,y);ctx.lineTo(x1+40,y+40);ctx.stroke();
    const p=((t*0.25+hash(i+9))%1);ctx.fillStyle='rgba(54,226,255,.6)';ctx.beginPath();ctx.arc(x0+(x1-x0)*p,y,2.5,0,7);ctx.fill();}
  ctx.restore();
  // HUD corners + scanlines
  ctx.save();ctx.strokeStyle='rgba(54,226,255,.35)';ctx.lineWidth=2;
  [[30,30,1,1],[W-30,30,-1,1],[30,H-30,1,-1],[W-30,H-30,-1,-1]].forEach(([x,y,a,b])=>{ctx.beginPath();ctx.moveTo(x,y+b*40);ctx.lineTo(x,y);ctx.lineTo(x+a*40,y);ctx.stroke();});
  ctx.fillStyle='rgba(255,255,255,.018)';for(let y=(t*30)%4;y<H;y+=4)ctx.fillRect(0,y,W,1);
  ctx.restore();
}
function drawPaper(t){
  if(THEME==='tech')return drawTechBg(t);
  ctx.fillStyle=P.paper;ctx.fillRect(0,0,W,H);
  // soft color blobs
  [[.15,.25,P.teal,.10],[.85,.75,P.yellow,.16],[.75,.15,P.purple,.07]].forEach(([x,y,c,a],i)=>{
    const cx=W*x+Math.sin(t*.2+i)*60,cy=H*y+Math.cos(t*.17+i)*40;const g=ctx.createRadialGradient(cx,cy,10,cx,cy,520);
    g.addColorStop(0,hexA(c,a));g.addColorStop(1,hexA(c,0));ctx.fillStyle=g;ctx.fillRect(0,0,W,H);});
  ctx.strokeStyle=P.grid;ctx.lineWidth=1.2;const off=(t*6)%48;
  for(let x=-off;x<W;x+=48){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke();}
  for(let y=-off;y<H;y+=48){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
}
function hexA(hex,a){const n=parseInt(hex.slice(1),16);return `rgba(${n>>16&255},${n>>8&255},${n&255},${a})`;}
function drawSticker(it,cx,cy,k,t,idx,size=196){
  if(k<=0)return;
  const s=back(k)*(it.scale||1), rot=((it.rot??((hash(idx+3)-.5)*10))*Math.PI/180)*(0.3+0.7*k)+(1-k)*-0.4;
  const fy=Math.sin(t*1.6+idx)*5;
  ctx.save();ctx.translate(cx,cy+fy);ctx.rotate(rot);ctx.scale(s,s);
  ctx.shadowColor='rgba(20,24,40,.22)';ctx.shadowBlur=26;ctx.shadowOffsetY=12;
  if(THEME==='tech'){ctx.shadowColor=P.glow;ctx.shadowBlur=30;ctx.shadowOffsetY=0;}
  rr(-size/2,-size/2,size,size,30);ctx.fillStyle=P.stickerCard;ctx.fill();ctx.shadowColor='transparent';
  ctx.lineWidth=THEME==='tech'?3:4;ctx.strokeStyle=P.line;ctx.stroke();
  if(THEME==='tech'){ctx.beginPath();ctx.arc(0,0,size*0.42,0,7);ctx.fillStyle='rgba(234,242,255,.95)';ctx.fill();
    ctx.strokeStyle='rgba(54,226,255,.5)';ctx.lineWidth=2;[[-1,-1],[1,-1],[1,1],[-1,1]].forEach(([sx,sy])=>{ctx.beginPath();ctx.moveTo(sx*size*0.5,sy*size*0.3);ctx.lineTo(sx*size*0.5,sy*size*0.5);ctx.lineTo(sx*size*0.3,sy*size*0.5);ctx.stroke();});}
  const im=IMG[it.img]; if(im&&im.complete) ctx.drawImage(im,-size*0.39,-size*0.39,size*0.78,size*0.78);
  ctx.restore();
  if(it.label){ // tape label
    const a=appear(k*1.0,0.55,0.4);if(a<=0)return;
    font(26,800);const tw=ctx.measureText(it.label).width+34;
    ctx.save();ctx.globalAlpha=a;ctx.translate(cx,cy+size/2+30+fy);ctx.rotate(rot*0.5);
    rr(-tw/2,-22,tw,44,10);ctx.fillStyle=it.hl?P.yellow:P.pill;ctx.fill();
    ctx.fillStyle=it.hl?'#16181d':P.pillInk;ctx.textAlign='center';ctx.fillText(it.label,0,10);ctx.restore();
  }
  if(it.tech&&audience!=='business'){
    const a=appear(k,0.7,0.4);ctx.save();ctx.globalAlpha=a*0.85;ctx.direction='ltr';font(17,700,true);ctx.fillStyle=P.soft;ctx.textAlign='center';
    ctx.fillText(it.tech,cx,cy+size/2+(it.label?78:34)+fy);ctx.restore();ctx.direction='rtl';
  }
}
function drawOp(op,cx,cy,k){
  if(k<=0)return;const s=back(k);ctx.save();ctx.translate(cx,cy);ctx.scale(s,s);ctx.strokeStyle=P.ink;ctx.lineWidth=12;ctx.lineCap='round';ctx.lineJoin='round';
  ctx.beginPath();
  if(op==='+'){ctx.moveTo(-24,0);ctx.lineTo(24,0);ctx.moveTo(0,-24);ctx.lineTo(0,24);}
  else if(op==='='){ctx.moveTo(-24,-10);ctx.lineTo(24,-10);ctx.moveTo(-24,12);ctx.lineTo(24,12);}
  else if(op==='x'){ctx.strokeStyle=P.coral;ctx.moveTo(-20,-20);ctx.lineTo(20,20);ctx.moveTo(20,-20);ctx.lineTo(-20,20);}
  else {const L=60*k;ctx.moveTo(30,0);ctx.lineTo(30-L,0);ctx.moveTo(-14,-18);ctx.lineTo(-32,0);ctx.lineTo(-14,18);} // arrow pointing left (RTL flow)
  ctx.stroke();ctx.restore();
}
function drawVisual(s,lt,t,cy){
  const items=s.items;if(!items.length)return;
  const at=s.visAt??VIS_AT;
  if(s.layout==='scatter'){
    items.forEach((it,k)=>{const kk=appear(lt,at+k*0.42,0.55);const x=it.x??(W*(0.12+0.76*hash(k+1))),y=it.y??(H*(0.3+0.4*hash(k+7)));drawSticker(it,x,y,kk,t,k,it.size||170);});return;
  }
  const SW=it=>it.op?100:(it.size||196)+70;
  const total=items.reduce((a,it)=>a+SW(it),0);
  let x=W/2+total/2;
  items.forEach((it,k)=>{const w=SW(it);const cx=x-w/2;x-=w;const kk=appear(lt,at+k*0.42,0.55);
    if(it.op){drawOp(it.op,cx,cy,kk);
      if(it.op==='→'&&kk>=1){ // data packets flowing along the arrow, from the previous sticker to the next
        const span=w+((items[k-1]&&!items[k-1].op)?(items[k-1].size||196)*0.5:0);
        for(let j=0;j<3;j++){const u=((t*0.9+j/3)%1);const px=cx+span/2-u*span*1.0;ctx.save();ctx.globalAlpha=Math.sin(u*Math.PI);
          ctx.fillStyle=THEME==='tech'?'#36e2ff':P.teal;ctx.shadowColor=THEME==='tech'?'#36e2ff':'transparent';ctx.shadowBlur=12;rr(px-7,cy-46,14,9,3);ctx.fill();ctx.restore();}}}
    else drawSticker(it,cx,cy,kk,t,k,it.size||196);});
}
function drawNote(s,lt,x,y,w){
  if(!s.note)return;const k=appear(lt,s.noteAt??noteAtDefault(s),0.5);if(k<=0)return;
  const lines=layout(s.note,29,w-64,400);const h=96+lines.length*40;
  ctx.save();ctx.translate(x+w/2,y+h/2);ctx.rotate((1.8-(1-k)*8)*Math.PI/180);ctx.scale(back(k),back(k));
  ctx.shadowColor='rgba(20,24,40,.22)';ctx.shadowBlur=22;ctx.shadowOffsetY=10;
  ctx.fillStyle='#ffe66d';ctx.fillRect(-w/2,-h/2,w,h);ctx.shadowColor='transparent';
  ctx.fillStyle='rgba(255,255,255,.55)';ctx.fillRect(-60,-h/2-14,120,30); // tape
  ctx.textAlign='right';font(22,800);ctx.fillStyle='#8a6d00';ctx.fillText(STORY.exampleLabel||'לדוגמה',w/2-32,-h/2+46);
  drawText(s.note,w/2-32,-h/2+92,29,w-64,{color:'#16181d',markInk:'#16181d',lt:99,at:0,markAt:0,lh:1.38});
  ctx.restore();
}
const FUNCS=/^(IIF|IF|ISNULL|SUM|COUNT|COUNTD|ROUND|TRUNC|DATE_DIFF|DATEDIFF|DATEADD|SYSDATE|GETDATE|SESSSTARTTIME|DECODE|NVL|NVL2|COALESCE|MAX|MIN|AVG|TO_DATE|TO_CHAR|TO_NUMBER|SUBSTR|LTRIM|RTRIM|TRIM|UPPER|LOWER|ZN|ATTR|FIXED|INCLUDE|EXCLUDE|CALCULATE|DIVIDE|SUMX|FILTER|RELATED|DISTINCTCOUNT|AGGREGATE|DESCENDANTS|PARALLELPERIOD|YTD|FORMAT_STRING|CAST|CONVERT|LEN|REPLACE|FINDSTRING)$/;
const SQLKW=/^(SELECT|FROM|WHERE|JOIN|LEFT|RIGHT|INNER|OUTER|ON|AND|OR|NOT|IN|IS|NULL|AS|CASE|WHEN|THEN|ELSE|ELSIF|END|IF|MERGE|INTO|USING|MATCHED|INSERT|UPDATE|DELETE|SET|VALUES|BEGIN|LOOP|FOR|CURSOR|OPEN|FETCH|CLOSE|EXIT|PROCEDURE|FUNCTION|CREATE|REPLACE|RETURN|EXCEPTION|OTHERS|RAISE|COMMIT|ROLLBACK|TRUNCATE|TABLE|GROUP|BY|ORDER|HAVING|UNION|ALL|DISTINCT|WITH|MEMBER|CURRENTCUBE|SCOPE|CALCULATE|NEW|EXECUTE|IMMEDIATE|BULK|COLLECT|FORALL)$/;
const KW=/^(Joiner|Lookup|Derived|Column|Conditional|Split|Data|Flow|Task|Package|Execute|SQL|OLE|DB|Destination|Flat|File|Measure|Measures|Dimension|Hierarchy|Cube|Partition|Molap|Rolap|Datasource|Worksheet|Dashboard|Calculated|Field|Parameter|Extract|Live|Filter|Lookup|Aggregator|Expression|Router|Sorter|Target|Source|Qualifier|GROUP|BY|ON|Normal|Master|Outer|Detail|Full|Join|Insert|Update|Truncate|SQ_\w+|JNR_\w+|LKP_\w+|EXP_\w+|FIL_\w+|AGG_\w+|RTR_\w+|UPD_\w+)$/;
function drawCode(s,lt,x,y,w){
  if(audience==='business'||!s.code||!s.code.length)return;
  const at=s.codeAt??((s.visAt??VIS_AT)+0.8);const k=appear(lt,at,0.45);if(k<=0)return;
  const fs=audience==='technical'?24:21, lh=fs*1.55;
  font(fs,400,true);
  const lines=[];s.code.forEach(l=>{let cur='';l.split(' ').forEach(wd=>{const nx=cur?cur+' '+wd:wd;if(ctx.measureText(nx).width>w-56&&cur){lines.push(cur);cur='    '+wd;}else cur=nx;});lines.push(cur);});
  const h=64+lines.length*lh+18;
  ctx.save();ctx.translate(0,(1-k)*40);ctx.globalAlpha=k;
  ctx.shadowColor='rgba(10,15,30,.35)';ctx.shadowBlur=30;ctx.shadowOffsetY=14;
  rr(x,y,w,h,16);ctx.fillStyle='#0f172a';ctx.fill();ctx.shadowColor='transparent';if(THEME==='tech'){ctx.strokeStyle='rgba(54,226,255,.55)';ctx.lineWidth=2;ctx.stroke();}
  ['#ff5f57','#febc2e','#28c840'].forEach((c,i)=>{ctx.beginPath();ctx.arc(x+26+i*22,y+24,7,0,7);ctx.fillStyle=c;ctx.fill();});
  ctx.direction='ltr';ctx.textAlign='left';font(16,700);ctx.fillStyle='#7d8bab';ctx.fillText(STORY.techLabel||'FOR DEVELOPERS',x+100,y+30);
  // typed reveal
  let budget=Math.max(0,(lt-at-0.2)*95);
  lines.forEach((ln,i)=>{
    if(budget<=0)return;const show=ln.slice(0,Math.floor(budget));budget-=ln.length;
    let cx=x+26;const cy=y+64+i*lh+fs*0.4;
    (show.match(/--.*|\/\/.*|'[^']*'?|"[^"]*"?|\[[^\]]*\]?|[A-Za-z_$@][A-Za-z0-9_$.#]*|\d+(?:\.\d+)?|\s+|./g)||[]).forEach(tk=>{
      let c='#e6edf3';
      if(tk.startsWith('--')||tk.startsWith('//'))c='#6b7a99';
      else if(tk[0]==='[')c='#8be9fd';
      else if(tk[0]==="'"||tk[0]==='"')c='#ffb86b';
      else if(SQLKW.test(tk.toUpperCase())&&tk===tk.toUpperCase())c='#ff79c6';else if(/^\d/.test(tk))c='#bd93f9';else if(FUNCS.test(tk))c='#ffd23f';else if(KW.test(tk))c='#ff79c6';else if(/^[A-Z][A-Z0-9_$.]+$/.test(tk))c='#8be9fd';else if(/^[=<>!+*\/-]+$/.test(tk))c='#ff79c6';
      font(fs,tk.match(/^[A-Z_]{3,}$/)?700:400,true);ctx.fillStyle=c;ctx.fillText(tk,cx,cy);cx+=ctx.measureText(tk).width;});
    if(budget<=0&&Math.floor(lt*2.5)%2===0){ctx.fillStyle='#ffd23f';ctx.fillRect(cx+2,cy-fs*0.8,fs*0.55,fs);}
  });
  ctx.restore();ctx.direction='rtl';
}
function drawBuzz(s,lt,t){
  if(!s.buzz||!s.buzz.length||s.type==='buzz'||s.type==='title')return;
  let x=120;const y=148;ctx.save();ctx.direction='ltr';ctx.textAlign='left';
  s.buzz.forEach((b,i)=>{const k=appear(lt,(s.buzzAt??1.1)+i*0.3,0.35);if(k<=0)return;font(20,800,true);const label='#'+String(b).replace(/\s+/g,'');const w=ctx.measureText(label).width+30;
    ctx.save();ctx.globalAlpha=k;ctx.translate(x+w/2,y);ctx.scale(back(k),back(k));
    if(THEME==='tech'){ctx.shadowColor='#36e2ff';ctx.shadowBlur=14;}
    rr(-w/2,-19,w,38,8);ctx.fillStyle=THEME==='tech'?'rgba(54,226,255,.12)':'#16181d';ctx.fill();ctx.shadowBlur=0;
    ctx.strokeStyle=THEME==='tech'?'#36e2ff':'#16181d';ctx.lineWidth=1.5;ctx.stroke();
    ctx.fillStyle=THEME==='tech'?'#36e2ff':'#ffd23f';ctx.fillText(label,-w/2+15,7);ctx.restore();x+=w+12;});
  ctx.restore();ctx.direction='rtl';
}
/* buzz interstitial: big kinetic English buzzwords with a Hebrew line, 2-4 s */
function drawBuzzScene(s,lt,t){
  const words=s.words||[];const per=Math.max(0.6,(s.dur-0.6)/Math.max(1,words.length));
  const i=Math.min(words.length-1,Math.floor(lt/per));const ll=lt-i*per;
  const k=easeOut(ll/0.25),w=words[i]||'';
  ctx.save();ctx.direction='ltr';ctx.textAlign='center';
  const sz=Math.min(170,1500/Math.max(4,w.length)*1.6);font(sz,900);
  const jit=(1-k)*30;
  if(THEME==='tech'){ctx.globalAlpha=0.55*(1-k*0.5);ctx.fillStyle='#ff2bd6';ctx.fillText(w,W/2-6-jit,H/2+sz*0.35);ctx.fillStyle='#36e2ff';ctx.fillText(w,W/2+6+jit,H/2+sz*0.35);}
  ctx.globalAlpha=k;ctx.fillStyle=THEME==='tech'?'#ffffff':'#16181d';ctx.translate(W/2,H/2);ctx.scale(0.9+0.1*k+ll*0.02,0.9+0.1*k+ll*0.02);ctx.fillText(w,0,sz*0.35);
  ctx.restore();ctx.direction='rtl';
  // marker underline sweep
  ctx.save();font(sz,900);const tw=Math.min(W-200,ctx.measureText(w).width);const p=easeInOut((ll-0.15)/0.35);
  ctx.fillStyle=P.yellow;ctx.globalAlpha=0.9;ctx.fillRect(W/2-tw/2,H/2+sz*0.5,tw*p,12);ctx.restore();
  if(s.sub)drawText(s.sub,W/2+700,H/2+sz*0.5+90,40,1400,{color:P.soft,lt,at:0.3,align:'center'});
  // counter / code-ish ticker for tech feel
  if(THEME==='tech'){ctx.save();ctx.direction='ltr';ctx.textAlign='left';font(18,700,true);ctx.fillStyle='rgba(54,226,255,.6)';
    ctx.fillText('> '+(s.ticker||'pipeline.run()')+'  ['+String(Math.floor(lt*1000)).padStart(5,'0')+'ms]',140,H-120);ctx.restore();ctx.direction='rtl';}
}
function drawHeader(s,lt,t){
  // chapter pill + progress
  const n=scenes.length;const gw=(W-240)/n;
  scenes.forEach((sc,i)=>{const x=W-120-(i+1)*gw;ctx.fillStyle=i<s.i?P.prog:(i===s.i?P.yellow:P.track);rr(x+3,34,gw-6,8,4);ctx.fill();
    if(i===s.i){ctx.fillStyle=P.prog;rr(x+3,34,(gw-6)*clamp((t-sc.start)/sc.dur),8,4);ctx.fill();}});
  if(s.chapter){const k=appear(lt,0.15,0.4);font(24,800);const tw=ctx.measureText(s.chapter).width+36;
    ctx.save();ctx.globalAlpha=k;ctx.translate((1-k)*-30,0);rr(W-120-tw,70,tw,46,23);ctx.fillStyle=P.pill;ctx.fill();ctx.fillStyle=P.pillInk;ctx.textAlign='right';ctx.fillText(s.chapter,W-120-18,101);ctx.restore();}
  if(s.tool){const k=appear(lt,0.3,0.4);font(22,800);const tw=ctx.measureText(s.tool).width+34;let xr=W-120;
    if(s.chapter){font(24,800);xr-=ctx.measureText(s.chapter).width+36+14;font(22,800);}
    ctx.save();ctx.globalAlpha=k;rr(xr-tw,73,tw,40,20);ctx.fillStyle=s.toolColor||P.teal;ctx.fill();ctx.fillStyle='#fff';ctx.textAlign='right';ctx.direction='ltr';ctx.textAlign='center';ctx.fillText(s.tool,xr-tw/2,101);ctx.restore();ctx.direction='rtl';}
  if(STORY.credit){ctx.save();ctx.direction='ltr';ctx.textAlign='left';font(19,700);ctx.fillStyle=P.faint;ctx.fillText(STORY.credit,120,100);ctx.restore();}
}
function drawStep(s,lt,t){
  const R=W-120;
  drawText(s.headline,R,210,74,W-240,{color:P.ink,weight:900,lt,at:0.25,stagger:0.07,lh:1.12});
  const hl=layout(s.headline,74,W-240,900).length;
  const by=210+hl*74*1.12+8;
  if(s.body) drawText(s.body,R,by,36,W-380,{color:P.soft,boldColor:P.ink,lt,at:0.9,lh:1.35});
  const bl=s.body?layout(s.body,36,W-380,400).length:0;
  let wy=by+bl*48;
  if(s.why){drawWhy(s.why,R,wy+8,lt,s.whyAt??1.6);wy+=78;}
  const vy=Math.max(s.why?600:560,wy+150);
  drawVisual(s,lt,t,Math.min(vy,s.why?630:600));
  const hasTech=audience!=='business'&&s.items.some(it=>it.tech);
  const bottomY=Math.min(vy,s.why?630:600)+(hasTech?205:175);
  const showCode=audience!=='business'&&s.code&&s.code.length;
  if(s.note) drawNote(s,lt,showCode?W-120-600:(W-680)/2,bottomY,showCode?600:680);
  if(showCode) drawCode(s,lt,120,bottomY+6,s.note?980:W-240);
}
function drawTitle(s,lt,t){
  drawVisual(s,lt,t,0);
  const R=W-150;
  if(s.kicker){font(30,800);ctx.save();ctx.globalAlpha=appear(lt,0.2);ctx.fillStyle=P.teal;ctx.textAlign='right';ctx.fillText(s.kicker,R,400);ctx.restore();}
  const TW=(s.items&&s.items.length)?W-860:W-520;
  drawText(s.headline,R,520,112,TW,{color:P.ink,weight:900,lt,at:0.45,stagger:0.09,lh:1.05,markAt:1.5});
  const hl=layout(s.headline,112,TW,900).length;
  drawText(s.body,R,520+hl*118+30,42,W-560,{color:P.soft,boldColor:P.ink,lt,at:1.4,lh:1.3});
  if(s.code&&audience!=='business') drawCode(s,lt,120,H-250,860);
}
function drawRow(s,lt,t){
  const R=W-120;
  drawText(s.headline,R,210,70,W-240,{color:P.ink,weight:900,lt,at:0.25,stagger:0.07});
  const cells=s.cells||[],cols=3,cw=520,ch=150,gap=24,gw=cols*cw+(cols-1)*gap,x0=(W-gw)/2,y0=300;
  cells.forEach((c,i)=>{
    const k=appear(lt,0.9+i*0.16,0.45);if(k<=0)return;
    const col=i%cols,row=Math.floor(i/cols),x=x0+gw-(col+1)*cw-col*gap,y=y0+row*(ch+gap);
    ctx.save();ctx.translate(x+cw/2,y+ch/2);ctx.scale(back(k),back(k));ctx.translate(-(x+cw/2),-(y+ch/2));
    ctx.shadowColor='rgba(20,24,40,.15)';ctx.shadowBlur=18;ctx.shadowOffsetY=8;rr(x,y,cw,ch,22);ctx.fillStyle=P.card;ctx.fill();ctx.shadowColor='transparent';
    ctx.lineWidth=3;ctx.strokeStyle=P.line;ctx.stroke();
    font(24,700);ctx.fillStyle=P.soft;ctx.textAlign='right';ctx.fillText(c.label,x+cw-26,y+44);
    drawText(c.warn?`==${c.value}==`:`**${c.value}**`,x+cw-26,y+102,44,cw-52,{color:c.warn?P.warnInk:P.ink,lt,at:0,markAt:1.4+i*0.16});
    if(c.col&&audience!=='business'){ctx.direction='ltr';ctx.textAlign='left';font(16,400,true);ctx.fillStyle='#8a90a0';ctx.fillText(c.col,x+22,y+ch-18);ctx.direction='rtl';}
    ctx.restore();
  });
  if(s.code&&audience!=='business') drawCode({...s,codeAt:s.codeAt??3.4},lt,120,y0+3*(ch+gap)+10,W-240);
}
function drawSummary(s,lt,t){
  const R=W-150;
  if(s.kicker){font(30,800);ctx.save();ctx.globalAlpha=appear(lt,0.2);ctx.fillStyle=P.teal;ctx.textAlign='right';ctx.fillText(s.kicker,R,200);ctx.restore();}
  drawText(s.headline,R,300,92,W-300,{color:P.ink,weight:900,lt,at:0.4,stagger:0.08});
  (s.bullets||[]).forEach((b,i)=>{
    const at=1.6+i*1.1,k=appear(lt,at,0.5);if(k<=0)return;const y=470+i*150;
    drawSticker({img:b.img||'check'},R-50,y-14,k,t,i+20,96);
    drawText(b.text||b,R-130,y,46,W-460,{color:P.ink,lt,at:at+0.2,markAt:at+0.6});
  });
  drawVisual({...s,items:s.items||[]},lt,t,0);
}


/* ================= business scenes ================= */
BIZ=P.biz;
function drawWhy(txt,R,y,lt,at){
  const k=appear(lt,at,0.45);if(k<=0)return;
  const label=STORY.whyLabel||'למה זה חשוב?';font(24,800);const lw=ctx.measureText(label).width+30;
  const lines=layout(txt,30,1250,400);const tw=lines[0]?lines[0].width:0;const w=lw+tw+48;
  ctx.save();ctx.globalAlpha=k;ctx.translate((1-k)*-24,0);
  rr(R-w,y,w,58,29);ctx.fillStyle='rgba(15,157,88,.10)';ctx.fill();ctx.strokeStyle=BIZ;ctx.lineWidth=2.5;ctx.stroke();
  rr(R-lw-6,y+7,lw,44,22);ctx.fillStyle=BIZ;ctx.fill();ctx.fillStyle='#fff';ctx.textAlign='right';font(24,800);ctx.fillText(label,R-21,y+38);
  ctx.restore();
  drawText(txt,R-lw-26,y+40,30,1250,{color:P.ink,lt,at:at+0.15,markAt:at+0.6});
}
function drawHeadlineBlock(s,lt){const R=W-120;drawText(s.headline,R,210,74,W-240,{color:P.ink,weight:900,lt,at:0.25,stagger:0.07,lh:1.12});
  const hl=layout(s.headline,74,W-240,900).length;let y=210+hl*74*1.12+8;
  if(s.body){drawText(s.body,R,y,36,W-380,{color:P.soft,boldColor:P.ink,lt,at:0.9,lh:1.35});y+=layout(s.body,36,W-380,400).length*48;}
  return y;}

/* ================= request → delivered (before / after) ================= */
const DOC_TYPES={word:{c:'#2b579a',l:'W'},excel:{c:'#217346',l:'X'},email:{c:'#0078d4',l:'@'},pdf:{c:'#d93025',l:'PDF'},ppt:{c:'#c43e1c',l:'P'},jira:{c:'#2684ff',l:'J'},other:{c:'#5b6478',l:'≡'}};
STORY.scenes.forEach((sc,k)=>{if(sc.image)loadImg('shot'+k,sc.image);if(sc.beforeImage)loadImg('before'+k,sc.beforeImage);});
function drawDocCard(x,y,w,h,doc,reqs,lt,at,k,full){
  // a document page: coloured title bar like Word / Excel / mail, requirement lines with check boxes
  const D=DOC_TYPES[(doc&&doc.type)||'word']||DOC_TYPES.other;doc=doc||{};
  ctx.save();ctx.globalAlpha*=k;
  ctx.shadowColor='rgba(0,0,0,.28)';ctx.shadowBlur=30;ctx.shadowOffsetY=12;rr(x,y,w,h,18);ctx.fillStyle='#ffffff';ctx.fill();ctx.shadowColor='transparent';
  ctx.save();rr(x,y,w,h,18);ctx.clip();ctx.fillStyle=D.c;ctx.fillRect(x,y,w,64);
  if((doc.type||'word')==='excel'){ctx.strokeStyle='#d8dee6';ctx.lineWidth=1.5;for(let yy=y+120;yy<y+h;yy+=62){ctx.beginPath();ctx.moveTo(x,yy);ctx.lineTo(x+w,yy);ctx.stroke();}
    for(const xx of [x+w-70,x+110]){ctx.beginPath();ctx.moveTo(xx,y+64);ctx.lineTo(xx,y+h);ctx.stroke();}}
  ctx.restore();
  // badge + file name (LTR file names are drawn LTR)
  rr(x+w-58,y+12,40,40,8);ctx.fillStyle='#ffffff';ctx.fill();ctx.fillStyle=D.c;font(D.l.length>1?16:24,900);ctx.textAlign='center';ctx.fillText(D.l,x+w-38,y+41);
  ctx.fillStyle='#ffffff';font(24,800);ctx.textAlign='right';ctx.fillText(doc.title||'מסמך דרישות',x+w-74,y+42);
  if(doc.from||doc.date){font(22,600);ctx.fillStyle='#5b6478';ctx.textAlign='right';ctx.fillText([doc.from&&('מאת: '+doc.from),doc.date].filter(Boolean).join('  ·  '),x+w-30,y+102);}
  ctx.restore();
  const n=reqs.length,gap=Math.min(86,(h-150)/Math.max(1,n));
  reqs.forEach((r,i)=>{const kk=full?1:appear(lt,at+i*0.75,0.45);if(kk<=0)return;const yy=y+150+i*gap;
    ctx.save();ctx.globalAlpha*=kk*k;rr(x+w-64,yy-30,34,34,7);ctx.lineWidth=3;ctx.strokeStyle='#5b6478';ctx.stroke();ctx.restore();
    ctx.save();ctx.globalAlpha*=k;drawText(r,x+w-84,yy,30,w-130,full?{color:'#16181d',weight:600,lt:99,at:0,lh:1.25}:{color:'#16181d',weight:600,lt,at:at+i*0.75,stagger:0.03,markAt:at+i*0.75+0.5,lh:1.25});ctx.restore();});
}
function drawBrief(s,lt,t){
  const y0=drawHeadlineBlock(s,lt);
  const p=s.persona||{img:'manager',label:'הלקוח'};
  drawSticker({...p},330,Math.max(y0+250,560),appear(lt,0.7,0.55),t,1,260);
  const w=1120,x=W-120-w,y=Math.max(y0+30,330),h=H-y-90;
  const k=appear(lt,0.9,0.55);if(k<=0)return;
  ctx.save();ctx.translate(x+w/2,y+h/2);ctx.rotate((1-k)*0.05);ctx.scale(0.92+0.08*back(k),0.92+0.08*back(k));ctx.translate(-(x+w/2),-(y+h/2));
  drawDocCard(x,y,w,h,s.doc,s.requests||[],lt,1.8,1,false);ctx.restore();
}
function drawShot(im,x,y,w,h,s){
  // the screenshot, fitted inside the frame; masks and "redact" blur what must not be readable
  if(!im||!im.naturalWidth){ctx.fillStyle='#1b2333';ctx.fillRect(x,y,w,h);return {x,y,w,h};}
  const r=Math.min(w/im.naturalWidth,h/im.naturalHeight),dw=im.naturalWidth*r,dh=im.naturalHeight*r,dx=x+(w-dw)/2,dy=y+(h-dh)/2;
  ctx.fillStyle=THEME==='tech'?'#0a1222':'#e9e6dc';ctx.fillRect(x,y,w,h);
  ctx.save();if(s.redact==='all')ctx.filter='blur(5px)';ctx.drawImage(im,dx,dy,dw,dh);ctx.restore();
  (s.masks||[]).forEach(m=>{ctx.save();ctx.beginPath();ctx.rect(dx+m.x*dw,dy+m.y*dh,m.w*dw,m.h*dh);ctx.clip();ctx.filter='blur(14px)';ctx.drawImage(im,dx,dy,dw,dh);ctx.restore();});
  return {x:dx,y:dy,w:dw,h:dh};
}
function drawSplit(s,lt,t){
  // split screen: BEFORE on the right, AFTER on the left (Hebrew reading order), comparison rows under them
  drawText(s.headline||'==לפני== מול ==אחרי==',W-120,170,64,W-240,{color:P.ink,weight:900,lt,at:0.15,stagger:0.06,lh:1.1});
  const cmp=s.compare||[],gap=70,pw=(W-240-gap)/2,ph=cmp.length?Math.min(440,H-250-90-cmp.length*78):H-250-110,py=250;
  const xr=W-120-pw,xl=120;
  const panel=(x,which,kIn,dir)=>{if(kIn<=0)return null;ctx.save();ctx.globalAlpha=kIn;ctx.translate(dir*(1-easeOut(kIn))*160,0);
    ctx.shadowColor='rgba(0,0,0,.3)';ctx.shadowBlur=30;ctx.shadowOffsetY=12;rr(x,py,pw,ph,22);ctx.fillStyle=P.card;ctx.fill();ctx.shadowColor='transparent';
    ctx.save();rr(x,py,pw,ph,22);ctx.clip();let box=null;
    if(which==='before'){if(IMG['before'+s.src])box=drawShot(IMG['before'+s.src],x,py,pw,ph,{masks:s.beforeMasks,redact:s.beforeRedact});
      else{ctx.fillStyle=THEME==='tech'?'#0b1428':'#efece3';ctx.fillRect(x,py,pw,ph);drawDocCard(x+30,py+30,pw-60,ph-60,s.doc,s.requests||[],lt,0,1,true);}
      // the old way looks tired: slightly faded
      ctx.fillStyle='rgba(20,24,40,.18)';ctx.fillRect(x,py,pw,ph);}
    else box=drawShot(IMG['shot'+s.src],x,py,pw,ph,s);
    ctx.restore();
    rr(x,py,pw,ph,22);ctx.lineWidth=5;ctx.strokeStyle=which==='after'?P.yellow:'rgba(255,255,255,.55)';ctx.stroke();
    font(28,900);const lab=which==='after'?(s.afterLabel||'אחרי'):(s.beforeLabel||'לפני'),tw=ctx.measureText(lab).width+44;
    rr(x+pw-tw-18,py-24,tw,50,25);ctx.fillStyle=which==='after'?P.yellow:'#ffffff';ctx.fill();ctx.fillStyle='#16181d';ctx.textAlign='right';ctx.fillText(lab,x+pw-40,py+11);
    ctx.restore();return box;};
  panel(xr,'before',appear(lt,0.4,0.6),1);
  const box=panel(xl,'after',appear(lt,1.1,0.6),-1);
  // VS badge in the middle
  const kv=appear(lt,1.6,0.4);if(kv>0){ctx.save();ctx.translate(W/2,py+ph/2);ctx.scale(back(kv),back(kv));ctx.beginPath();ctx.arc(0,0,50,0,7);ctx.fillStyle=P.yellow;ctx.fill();ctx.lineWidth=5;ctx.strokeStyle='#16181d';ctx.stroke();
    ctx.fillStyle='#16181d';font(40,900);ctx.textAlign='center';ctx.fillText('←',0,13);ctx.restore();}
  // numbered circles on the AFTER screenshot (optional)
  (s.matches||[]).forEach((m,i)=>{if(!box||m.x==null)return;const kk=appear(lt,2.0+i*0.5,0.4);if(kk<=0)return;const px=box.x+m.x*box.w,py2=box.y+m.y*box.h,pr=(m.r||0.04)*box.w*back(kk);
    ctx.save();ctx.globalAlpha=kk;ctx.beginPath();ctx.arc(px,py2,pr,0,7);ctx.lineWidth=5;ctx.strokeStyle=P.yellow;ctx.stroke();ctx.restore();});
  // comparison rows: old value (crossed out) → new value (marker)
  cmp.forEach((c,i)=>{const at=2.2+(s.matches||[]).length*0.5+i*0.9,kk=appear(lt,at,0.45);if(kk<=0)return;const y=py+ph+40+i*78;
    ctx.save();ctx.globalAlpha=kk;ctx.translate(0,(1-easeOut(kk))*30);
    rr(120,y,W-240,64,32);ctx.fillStyle=P.card;ctx.fill();ctx.lineWidth=2;ctx.strokeStyle=THEME==='tech'?'rgba(54,226,255,.35)':P.line;ctx.stroke();
    // label in the middle
    font(24,800);const lw=ctx.measureText(c.label||'').width+40;rr(W/2-lw/2,y+10,lw,44,22);ctx.fillStyle=THEME==='tech'?'rgba(54,226,255,.18)':'#e8f7f5';ctx.fill();ctx.fillStyle=P.ink;ctx.textAlign='center';ctx.fillText(c.label||'',W/2,y+41);
    // before (right half), crossed out
    font(30,700);ctx.textAlign='center';ctx.fillStyle=THEME==='tech'?'rgba(234,242,255,.6)':'#6b7280';const bx=xr+pw/2,bw=ctx.measureText(c.before||'').width;ctx.fillText(c.before||'',bx,y+43);
    const sk=clamp((lt-at-0.3)/0.3);if(sk>0){ctx.strokeStyle='#ff5c7a';ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(bx+bw/2+6,y+33);ctx.lineTo(bx+bw/2+6-(bw+12)*sk,y+33);ctx.stroke();}
    ctx.restore();
    // after (left half), with a marker
    drawText('==' +plain(c.after)+'==',xl+pw/2+ctx.measureText(plain(c.after)).width/2+10,y+43,32,pw,{color:'#16181d',weight:900,lt,at:at+0.45,markAt:at+0.5,lh:1});
  });
  if(s.stamp){const at=2.6+(s.matches||[]).length*0.5+cmp.length*0.9,kk=appear(lt,at,0.4);if(kk>0){ctx.save();ctx.globalAlpha=kk;ctx.translate(xl+170,py+ph-70);ctx.rotate(-0.14);ctx.scale(1.6-0.6*back(kk),1.6-0.6*back(kk));
    font(40,900);const tw=ctx.measureText(s.stamp).width+56;rr(-tw/2,-36,tw,72,12);ctx.fillStyle='rgba(255,255,255,.9)';ctx.fill();ctx.lineWidth=6;ctx.strokeStyle='#2ec4b6';ctx.stroke();ctx.fillStyle='#2ec4b6';ctx.textAlign='center';ctx.fillText(s.stamp,0,14);ctx.restore();}}
}
function drawBeforeAfter(s,lt,t){
  if(s.mode==='split')return drawSplit(s,lt,t);
  drawText(s.headline||'ביקשו ==את זה==. קיבלו ==את זה==.',W-120,170,64,W-240,{color:P.ink,weight:900,lt,at:0.15,stagger:0.06,lh:1.1});
  const ms=s.matches||[],listW=ms.length?470:0;
  const x=120+(listW?listW+40:0),y=250,w=W-120-x,h=Math.min(H-y-90,w*0.62);
  const k=appear(lt,0.3,0.5);if(k<=0)return;
  ctx.save();ctx.globalAlpha=k;
  ctx.shadowColor='rgba(0,0,0,.3)';ctx.shadowBlur=36;ctx.shadowOffsetY=14;rr(x,y,w,h,24);ctx.fillStyle=P.card;ctx.fill();ctx.shadowColor='transparent';
  ctx.save();rr(x,y,w,h,24);ctx.clip();
  // the wipe: "before" on the right, the divider travels right → left and reveals "after"
  const wp=easeOut(clamp((lt-BA_AT)/BA_WIPE)),dx=x+w-(w*wp);
  // AFTER (screenshot) under everything
  const box=drawShot(IMG['shot'+s.src],x,y,w,h,s);
  // BEFORE on top, clipped to the part left of the divider... (right side = before)
  ctx.save();ctx.beginPath();ctx.rect(x,y,dx-x,h);ctx.clip();
  if(IMG['before'+s.src])drawShot(IMG['before'+s.src],x,y,w,h,{});
  else{ctx.fillStyle=THEME==='tech'?'#0b1428':'#efece3';ctx.fillRect(x,y,w,h);drawDocCard(x+w*0.18,y+40,w*0.64,h-80,s.doc,s.requests||[],lt,0,1,true);}
  ctx.restore();
  ctx.restore();
  // divider with a handle
  if(wp>0&&wp<1){ctx.fillStyle='#ffffff';ctx.fillRect(dx-3,y,6,h);ctx.beginPath();ctx.arc(dx,y+h/2,34,0,7);ctx.fillStyle=P.yellow;ctx.fill();ctx.lineWidth=4;ctx.strokeStyle='#16181d';ctx.stroke();
    ctx.fillStyle='#16181d';font(30,900);ctx.textAlign='center';ctx.fillText('⇆',dx,y+h/2+11);}
  // labels
  const tag=(txt,xx,col,a)=>{if(a<=0)return;ctx.save();ctx.globalAlpha=a;font(26,900);const tw=ctx.measureText(txt).width+40;rr(xx-tw,y+20,tw,48,24);ctx.fillStyle=col;ctx.fill();ctx.fillStyle='#16181d';ctx.textAlign='right';ctx.fillText(txt,xx-20,y+53);ctx.restore();};
  font(26,900);const tA=ctx.measureText(s.afterLabel||'אחרי · מה קיבלו').width+40;
  tag(s.beforeLabel||'לפני · מה ביקשו',x+w-24,'#ffffff',1-clamp((wp-0.2)*3));
  tag(s.afterLabel||'אחרי · מה קיבלו',x+24+tA,P.yellow,clamp((wp-0.6)*3));
  ctx.restore();
  // what was asked → where it is in the product: numbered circles on the screenshot, numbered list beside it
  ms.forEach((m,i)=>{const at=BA_AT+BA_WIPE+0.6+i*0.8,kk=appear(lt,at,0.45);if(kk<=0)return;
    if(m.x!=null&&m.y!=null){const px=box.x+m.x*box.w,py=box.y+m.y*box.h,pr=(m.r||0.035)*box.w*(1+0.05*Math.sin((lt-at)*6))*back(kk);
      ctx.save();ctx.globalAlpha=kk;ctx.beginPath();ctx.arc(px,py,pr,0,7);ctx.lineWidth=6;ctx.strokeStyle=P.yellow;ctx.stroke();
      ctx.beginPath();ctx.arc(px+pr*0.72,py-pr*0.72,20,0,7);ctx.fillStyle=P.yellow;ctx.fill();ctx.lineWidth=2;ctx.strokeStyle='#16181d';ctx.stroke();
      ctx.fillStyle='#16181d';font(22,900);ctx.textAlign='center';ctx.fillText(String(i+1),px+pr*0.72,py-pr*0.72+8);ctx.restore();}
    const lx=120,ly=y+20+i*Math.min(110,(h-20)/Math.max(1,ms.length)),lw=listW;
    ctx.save();ctx.globalAlpha=kk;ctx.translate(lx+lw/2,ly+40);ctx.scale(back(kk),back(kk));ctx.translate(-(lx+lw/2),-(ly+40));
    rr(lx,ly,lw,80,20);ctx.fillStyle=P.card;ctx.fill();ctx.lineWidth=3;ctx.strokeStyle=P.yellow;ctx.stroke();
    ctx.beginPath();ctx.arc(lx+lw-40,ly+40,22,0,7);ctx.fillStyle=P.yellow;ctx.fill();ctx.fillStyle='#16181d';font(24,900);ctx.textAlign='center';ctx.fillText(String(i+1),lx+lw-40,ly+48);
    ctx.restore();
    drawText('✓ '+m.text,lx+lw-76,ly+50,28,lw-100,{color:P.ink,weight:800,lt,at,lh:1.2});});
  if(s.stamp){const at=BA_AT+BA_WIPE+0.8+ms.length*0.8,kk=appear(lt,at,0.4);if(kk>0){ctx.save();ctx.globalAlpha=kk;ctx.translate(x+w-210,y+h-90);ctx.rotate(-0.14);ctx.scale(1.6-0.6*back(kk),1.6-0.6*back(kk));
    font(44,900);const tw=ctx.measureText(s.stamp).width+60;rr(-tw/2,-40,tw,80,14);ctx.lineWidth=7;ctx.strokeStyle='#2ec4b6';ctx.stroke();ctx.fillStyle='#2ec4b6';ctx.textAlign='center';ctx.fillText(s.stamp,0,15);ctx.restore();}}
}
function drawQuestion(s,lt,t){
  const y0=drawHeadlineBlock(s,lt);
  const p=s.persona||{img:'manager'};
  const k=appear(lt,1.4,0.5);
  {const lines0=layout(s.question,48,W-120-640-90,700);const bh0=70+lines0.length*66;drawSticker({...p,label:p.label},360,Math.max(y0+50,470-bh0/2)+bh0/2+10,appear(lt,0.8,0.55),t,1,280);}
  if(k>0){
    const bx=640,bw=W-120-bx,lines=layout(s.question,48,bw-90,700);const bh=70+lines.length*66,by=Math.max(y0+50,470-bh/2);
    ctx.save();ctx.globalAlpha=k;ctx.translate(bx,by+bh/2);ctx.scale(back(k),back(k));ctx.translate(-bx,-(by+bh/2));
    ctx.shadowColor='rgba(20,24,40,.18)';ctx.shadowBlur=24;ctx.shadowOffsetY=10;
    rr(bx,by,bw,bh,34);ctx.fillStyle=P.card;ctx.fill();ctx.shadowColor='transparent';ctx.lineWidth=4;ctx.strokeStyle=P.line;ctx.stroke();
    ctx.beginPath();ctx.moveTo(bx+2,by+bh*0.45);ctx.lineTo(bx-52,by+bh*0.62);ctx.lineTo(bx+2,by+bh*0.68);ctx.fillStyle=P.card;ctx.fill();
    ctx.beginPath();ctx.moveTo(bx,by+bh*0.45);ctx.lineTo(bx-52,by+bh*0.62);ctx.lineTo(bx,by+bh*0.68);ctx.strokeStyle=P.line;ctx.stroke();
    ctx.restore();
    drawText(s.question,W-120-45,by+86,48,bw-90,{color:P.ink,weight:700,lt,at:1.7,stagger:0.05,markAt:2.6,lh:1.37});
    // decisions
    const d=s.decisions||[];if(d.length){let x=W-120;const yy=by+bh+50;
      font(24,800);ctx.save();ctx.textAlign='right';ctx.fillStyle=BIZ;ctx.globalAlpha=appear(lt,2.8);ctx.fillText(STORY.decisionsLabel||'ההחלטות שזה מאפשר:',x,yy);ctx.restore();
      x=W-120;d.forEach((txt,i)=>{const kk=appear(lt,3.1+i*0.35,0.4);font(28,700);const w=ctx.measureText(txt).width+44;
        if(kk>0){ctx.save();ctx.globalAlpha=kk;ctx.translate(x-w/2,yy+52);ctx.scale(back(kk),back(kk));rr(-w/2,-26,w,52,26);ctx.fillStyle=P.yellow;ctx.fill();ctx.lineWidth=3;ctx.strokeStyle=THEME==='tech'?P.yellow:P.ink;ctx.stroke();ctx.fillStyle='#16181d';ctx.textAlign='center';ctx.fillText(txt,0,10);ctx.restore();}
        x-=w+16;});}
  }
  if(s.code&&audience!=='business') drawCode({...s,codeAt:s.codeAt??4},lt,120,H-230,760);
}
function drawRules(s,lt,t){
  const y0=drawHeadlineBlock(s,lt);const R=W-120;const rules=s.rules||[];
  const gap=Math.min(150,(H-80-(y0+40))/Math.max(1,rules.length));
  rules.forEach((r,i)=>{const at=1.3+i*0.9,k=appear(lt,at,0.5);if(k<=0)return;const y=y0+70+i*gap;
    drawSticker({img:r.img||'check'},R-46,y,k,t,i+40,92);
    drawText(r.text,R-130,y+12,40,W-700,{color:P.ink,lt,at:at+0.15,markAt:at+0.6});
    if(r.tech&&audience!=='business'){ctx.save();ctx.globalAlpha=appear(lt,at+0.5)*0.9;ctx.direction='ltr';ctx.textAlign='left';font(19,700,true);
      const tw=ctx.measureText(r.tech).width+28;rr(120,y-20,tw,40,10);ctx.fillStyle='#0f172a';ctx.fill();ctx.fillStyle='#8be9fd';ctx.fillText(r.tech,134,y+7);ctx.restore();ctx.direction='rtl';}
  });
}
function drawKpis(s,lt,t){
  const y0=drawHeadlineBlock(s,lt);const ks=s.kpis||[],n=ks.length||1,gap=34,cw=(W-240-gap*(n-1))/n,ch=Math.min(560,H-60-(y0+30)),y=y0+30;
  ks.forEach((kp,i)=>{const at=1.2+i*0.9,k=appear(lt,at,0.5);if(k<=0)return;const x=W-120-(i+1)*cw-i*gap;
    ctx.save();ctx.translate(x+cw/2,y+ch/2);ctx.scale(back(k),back(k));ctx.translate(-(x+cw/2),-(y+ch/2));
    ctx.shadowColor='rgba(20,24,40,.15)';ctx.shadowBlur=22;ctx.shadowOffsetY=10;rr(x,y,cw,ch,28);ctx.fillStyle=P.card;ctx.fill();ctx.shadowColor='transparent';ctx.lineWidth=3.5;ctx.strokeStyle=P.line;ctx.stroke();
    rr(x,y,cw,14,[28,28,0,0]);ctx.fillStyle=kp.color||P.teal;ctx.fill();
    const R2=x+cw-34;ctx.textAlign='right';font(34,900);ctx.fillStyle=P.ink;ctx.fillText(kp.name,R2,y+70);
    drawText(`==${kp.value}==`,R2,y+170,88,cw-68,{color:P.ink,lt,at:0,markAt:at+0.7});
    let yy=y+230;
    if(kp.definition){yy+=drawText(kp.definition,R2,yy+20,27,cw-68,{color:P.soft,boldColor:P.ink,lt,at:at+0.4,lh:1.35});}
    if(kp.formula){font(22,800);ctx.fillStyle=BIZ;ctx.fillText('איך מחשבים',R2,yy+44);yy+=drawText(kp.formula,R2,yy+82,27,cw-68,{color:P.ink,lt,at:at+0.6,lh:1.35})+48;}
    const chips=[kp.owner&&('אחראי: '+kp.owner),kp.target&&('יעד: '+kp.target)].filter(Boolean);
    let cx=R2;chips.forEach(c=>{font(22,700);const w=ctx.measureText(c).width+30;rr(cx-w,y+ch-(kp.tech&&audience!=='business'?100:62),w,40,20);ctx.fillStyle=P.chip;ctx.fill();ctx.fillStyle=P.ink;ctx.fillText(c,cx-15,y+ch-(kp.tech&&audience!=='business'?100:62)+28);cx-=w+10;});
    if(kp.tech&&audience!=='business'){ctx.direction='ltr';ctx.textAlign='left';font(17,400,true);ctx.fillStyle='#6b7a99';const tl=kp.tech.length>Math.floor((cw-60)/10)?kp.tech.slice(0,Math.floor((cw-60)/10)-1)+'…':kp.tech;ctx.fillText(tl,x+28,y+ch-26);ctx.direction='rtl';}
    ctx.restore();});
}
function drawPeople(s,lt,t){
  const y0=drawHeadlineBlock(s,lt);const ps=s.people||[],n=ps.length||1,gap=30,cw=(W-240-gap*(n-1))/n,y=y0+40,ch=Math.min(560,H-60-y);
  ps.forEach((pp,i)=>{const at=1.2+i*0.9,k=appear(lt,at,0.5);if(k<=0)return;const x=W-120-(i+1)*cw-i*gap;
    ctx.save();ctx.globalAlpha=k;ctx.translate(0,(1-k)*30);
    rr(x,y,cw,ch,28);ctx.fillStyle=P.card;ctx.fill();ctx.lineWidth=3;ctx.strokeStyle=P.line;ctx.stroke();ctx.restore();
    drawSticker({img:pp.img||'manager'},x+cw/2,y+110,k,t,i+60,150);
    ctx.save();ctx.globalAlpha=k;ctx.textAlign='center';font(34,900);ctx.fillStyle=P.ink;ctx.fillText(pp.role,x+cw/2,y+240);ctx.restore();
    let yy=y+300;[['רואה',pp.sees],['עושה עם זה',pp.does]].forEach(([lab,txt])=>{if(!txt)return;ctx.save();ctx.globalAlpha=k;ctx.textAlign='right';font(22,800);ctx.fillStyle=BIZ;ctx.fillText(lab,x+cw-30,yy);ctx.restore();
      yy+=drawText(txt,x+cw-30,yy+40,27,cw-60,{color:P.ink,lt,at:at+0.4,markAt:at+0.9,lh:1.3})+58;});
  });
}

/* ================= frame ================= */
let T=0;

/* ================= color grade: a final pass over every frame (also recorded) ================= */
const LOOKS={
 clean:    {name:'נקי',       c:1.04,sat:1.04,br:1.0, sep:0,   warm:['#ffffff',0],    lift:['#000000',0],    bloom:0.08,bloomTint:null,     vig:0.18,grain:0.02},
 cinematic:{name:'קולנועי',   c:1.15,sat:1.08,br:0.98,sep:0,   warm:['#ff9a3c',0.28], lift:['#0b4f5c',0.16], bloom:0.16,bloomTint:null,     vig:0.38,grain:0.05},
 neon:     {name:'ניאון',     c:1.14,sat:1.35,br:1.02,sep:0,   warm:['#ff2fd0',0.16], lift:['#003a55',0.16], bloom:0.55,bloomTint:null,     vig:0.42,grain:0.04},
 film:     {name:'פילם חם',   c:1.06,sat:0.88,br:1.0, sep:0.14,warm:['#ffcf8a',0.16], lift:['#1a1208',0.10], bloom:0.20,bloomTint:'#ff5a3c',vig:0.32,grain:0.09},
 cool:     {name:'קר ועסקי',  c:1.06,sat:0.95,br:1.01,sep:0,   warm:['#7fb4ff',0.14], lift:['#06142a',0.10], bloom:0.12,bloomTint:null,     vig:0.26,grain:0.03},
 none:     null};
let GRADE=null;
function pickGrade(){const q=(location.search.match(/grade=([a-z]+)/)||[])[1];let g=q||STORY.grade||'auto';
  if(g==='auto')g=THEME==='tech'?'neon':'clean';GRADE=g in LOOKS?g:'clean';}
let gBuf=null,gSmall=null,gGrain=null;
function gradeInit(){
  gBuf=document.createElement('canvas');gBuf.width=W;gBuf.height=H;
  gSmall=document.createElement('canvas');gSmall.width=W/4;gSmall.height=H/4;
  gGrain=document.createElement('canvas');gGrain.width=gGrain.height=256;
  const g=gGrain.getContext('2d'),im=g.createImageData(256,256);
  for(let i=0;i<256*256;i++){const v=Math.floor(hash(i*7+3)*255);im.data[i*4]=im.data[i*4+1]=im.data[i*4+2]=v;im.data[i*4+3]=255;}
  g.putImageData(im,0,0);
}
let gradeRecording=()=>false,gradePlaying=()=>false,gradeLevel=2,gradeMs=0,gradeN=0; // 2 = full, 1 = light (tint + vignette), 0 = off; drops on a slow computer, never while rendering a video
function applyGrade(t){
  const sg=sceneAt(t),L=LOOKS[sg.grade||(sg.type==='beforeafter'&&LOOKS[GRADE]?'clean':GRADE)];if(!L||gradeLevel===0)return;if(!gBuf)gradeInit();
  const rec=gradeRecording(),full=gradeLevel===2||RENDER||rec,t0=performance.now();
  ctx.save();ctx.setTransform(1,0,0,1,0,0);ctx.globalAlpha=1;ctx.direction='ltr';
  // 1. contrast / saturation / brightness / sepia
  if(full){const b=gBuf.getContext('2d');b.setTransform(1,0,0,1,0,0);b.filter='none';b.globalCompositeOperation='copy';b.drawImage(cv,0,0);
    ctx.globalCompositeOperation='copy';
    ctx.filter=`contrast(${L.c}) saturate(${L.sat}) brightness(${L.br})`+(L.sep?` sepia(${L.sep})`:'');
    ctx.drawImage(gBuf,0,0);ctx.filter='none';}
  // 2. split tone: warm highlights (soft light) and tinted lifted blacks (screen)
  ctx.globalCompositeOperation='soft-light';ctx.globalAlpha=L.warm[1];ctx.fillStyle=L.warm[0];ctx.fillRect(0,0,W,H);
  ctx.globalCompositeOperation='screen';ctx.globalAlpha=L.lift[1];ctx.fillStyle=L.lift[0];ctx.fillRect(0,0,W,H);
  // 3. bloom / halation from the bright parts
  if(full&&L.bloom>0){const sm=gSmall.getContext('2d');sm.globalCompositeOperation='copy';sm.filter='brightness(0.9) contrast(2.2) blur(6px)';sm.drawImage(cv,0,0,W/4,H/4);sm.filter='none';
    if(L.bloomTint){sm.globalCompositeOperation='multiply';sm.fillStyle=L.bloomTint;sm.fillRect(0,0,W/4,H/4);}
    ctx.globalCompositeOperation='screen';ctx.globalAlpha=L.bloom;ctx.imageSmoothingEnabled=true;ctx.drawImage(gSmall,0,0,W,H);}
  // 4. vignette
  if(L.vig>0){const vg=ctx.createRadialGradient(W/2,H/2,H*0.42,W/2,H/2,H*1.05);vg.addColorStop(0,'rgba(0,0,0,0)');vg.addColorStop(1,'rgba(0,0,0,1)');
    ctx.globalCompositeOperation='multiply';ctx.globalAlpha=L.vig;ctx.fillStyle=vg;ctx.fillRect(0,0,W,H);}
  // 5. film grain (moves 24 times a second, same frame always gets the same grain)
  if(full&&L.grain>0){const f=Math.floor(t*24),ox=Math.floor(hash(f*3+1)*256),oy=Math.floor(hash(f*5+2)*256);
    ctx.globalCompositeOperation='overlay';ctx.globalAlpha=L.grain;ctx.fillStyle=ctx.createPattern(gGrain,'repeat');
    ctx.translate(-ox,-oy);ctx.fillRect(0,0,W+256,H+256);}
  ctx.restore();
  if(!RENDER&&!rec&&gradePlaying()){gradeMs=gradeMs*0.9+(performance.now()-t0)*0.1;if(++gradeN>45&&gradeMs>14){gradeLevel--;gradeN=0;gradeMs=0;}}
}
pickGrade();

/* ================= motion graphics: shape transitions on the cuts, moving shapes ================= */
const TRANS=['circle','stripes','blinds','slide','diamond'];
function transShape(kind,g,seed){ // g: 0→1 covers the frame, 1→2 uncovers it
  const cA=P.yellow,cB=THEME==='tech'?'#36e2ff':P.teal,cC=THEME==='tech'?'#0a1430':P.navy||'#1d2b53';
  ctx.save();ctx.setTransform(1,0,0,1,0,0);ctx.globalAlpha=1;
  if(kind==='circle'){const D=Math.hypot(W,H)*0.6,cx=W*(0.3+0.4*hash(seed)),cy=H*(0.3+0.4*hash(seed+1));
    [[cA,0],[cC,0.18]].forEach(([c,d])=>{const gg=g-d;if(gg<=0)return;ctx.beginPath();
      const rr0=D*easeInOut(gg<1?gg:Math.min(1,gg-1));if(gg<1){ctx.arc(cx,cy,rr0,0,7);}else{ctx.rect(0,0,W,H);ctx.moveTo(cx+rr0,cy);ctx.arc(cx,cy,rr0,0,Math.PI*2,true);} ctx.fillStyle=c;ctx.fill('evenodd');});}
  else if(kind==='stripes'){const n=6,bw=W/n*1.5;[[cA,0],[cB,0.12],[cC,0.24]].forEach(([c,d])=>{for(let i=0;i<n+2;i++){const gg=clamp(g-d-i*0.03,0,2);if(gg<=0||gg>=2)continue;
      const x0=gg<1?W+bw-(W+2*bw)*easeInOut(gg):W+bw-(W+2*bw),x1=gg<1?W+bw:W+bw-(W+2*bw)*easeInOut(gg-1);
      const bx=(i-1)*bw*0.66;ctx.beginPath();ctx.moveTo(Math.max(x0,-bw)+0,0);ctx.lineTo(x1,0);ctx.lineTo(x1-bw*0.5,H);ctx.lineTo(Math.max(x0,-bw)-bw*0.5,H);ctx.closePath();ctx.fillStyle=c;ctx.globalAlpha=i%2?1:0.95;ctx.fill();break;}});}
  else if(kind==='blinds'){const n=8,bh=H/n;for(let i=0;i<n;i++){const gg=clamp(g-i*0.04,0,2);let a=gg<1?easeInOut(gg):1-easeInOut(gg-1);if(a<=0)continue;
      ctx.fillStyle=i%2?cA:cC;const y=i*bh;gg<1?ctx.fillRect(W-W*a,y,W*a+1,bh+1):ctx.fillRect(0,y,W*a+1,bh+1);}}
  else if(kind==='slide'){[[cB,0],[cC,0.16]].forEach(([c,d])=>{const gg=clamp(g-d,0,2);if(gg<=0||gg>=2)return;const x=gg<1?W-W*easeInOut(gg):-W*easeInOut(gg-1);ctx.fillStyle=c;ctx.fillRect(x,0,W+1,H);});}
  else{const D=Math.hypot(W,H)*0.75;[[cA,0],[cC,0.18]].forEach(([c,d])=>{const gg=g-d;if(gg<=0)return;const r=D*easeInOut(Math.min(1,gg<1?gg:gg-1));
      const dia=(rad)=>{ctx.moveTo(W/2,H/2-rad);ctx.lineTo(W/2+rad,H/2);ctx.lineTo(W/2,H/2+rad);ctx.lineTo(W/2-rad,H/2);ctx.closePath();};
      ctx.beginPath();if(gg<1)dia(r);else{ctx.rect(0,0,W,H);dia(r);}ctx.fillStyle=c;ctx.fill('evenodd');});}
  ctx.restore();
}
const TR_LEN=0.32; // seconds on each side of the cut
function drawTransition(s,lt){
  if(!MOTION)return;
  const last=s.i===scenes.length-1;
  if(!last&&lt>s.dur-TR_LEN){transShape(s.trans||TRANS[s.i%TRANS.length],(lt-(s.dur-TR_LEN))/TR_LEN*0.999,s.i);}
  else if(s.i>0&&lt<TR_LEN){const pv=scenes[s.i-1];transShape(pv.trans||TRANS[pv.i%TRANS.length],1+lt/TR_LEN,pv.i);}
}
const SHAPES=['ring','plus','tri','squiggle','dots','cross'];
function drawShapes(s,lt,t){
  if(!MOTION||s.type==='buzz')return;
  const cols=[P.yellow,THEME==='tech'?'#36e2ff':P.teal,P.coral,P.purple];
  for(let i=0;i<6;i++){const h=n=>hash(s.i*41+i*7+n);
    const side=i%2?1:0,tx=side?W-80-h(1)*260:80+h(1)*260,ty=200+h(2)*(H-300);
    const k=back(clamp((lt-0.1-i*0.06)/0.7)),fx=tx+Math.sin(t*0.6+i)*14,fy=ty+Math.cos(t*0.5+i*2)*12;
    const x=(side?W+120:-120)+(fx-(side?W+120:-120))*k,y=H/2+(fy-H/2)*k,rot=t*(0.3+h(3)*0.5)*(i%3?1:-1),sz=26+h(4)*46,c=cols[Math.floor(h(5)*cols.length)];
    ctx.save();ctx.globalAlpha=0.55*clamp(k)*Math.min(1,(s.dur-lt)/0.4);ctx.translate(x,y);ctx.rotate(rot);ctx.strokeStyle=c;ctx.fillStyle=c;ctx.lineWidth=6;ctx.lineCap='round';
    const kind=SHAPES[Math.floor(h(6)*SHAPES.length)];ctx.beginPath();
    if(kind==='ring'){ctx.arc(0,0,sz*0.6,0,7);ctx.stroke();}
    else if(kind==='plus'){ctx.moveTo(-sz/2,0);ctx.lineTo(sz/2,0);ctx.moveTo(0,-sz/2);ctx.lineTo(0,sz/2);ctx.stroke();}
    else if(kind==='cross'){ctx.moveTo(-sz/2.5,-sz/2.5);ctx.lineTo(sz/2.5,sz/2.5);ctx.moveTo(sz/2.5,-sz/2.5);ctx.lineTo(-sz/2.5,sz/2.5);ctx.stroke();}
    else if(kind==='tri'){ctx.moveTo(0,-sz/2);ctx.lineTo(sz/2,sz/2.4);ctx.lineTo(-sz/2,sz/2.4);ctx.closePath();ctx.stroke();}
    else if(kind==='squiggle'){for(let j=0;j<=24;j++){const xx=-sz+j*sz/12,yy=Math.sin(j*0.9+t*3)*sz*0.18;j?ctx.lineTo(xx,yy):ctx.moveTo(xx,yy);}ctx.stroke();}
    else{for(let a=0;a<3;a++)for(let b=0;b<3;b++){ctx.beginPath();ctx.arc((a-1)*sz*0.4,(b-1)*sz*0.4,4,0,7);ctx.fill();}}
    ctx.restore();}
}
function draw(t){
  t=clamp(t,0,TOTAL-0.001);const s=sceneAt(t),lt=t-s.start;SC0=s.start;
  ctx.setTransform(1,0,0,1,0,0);ctx.direction='rtl';
  drawPaper(t);
  const last=s.i===scenes.length-1;
  drawShapes(s,lt,t);
  const inK=MOTION?1:easeOut(lt/0.45), outK=(last||MOTION)?0:easeInOut((lt-(s.dur-0.35))/0.35);
  // a light zoom pulse on every beat in scenes with drums (stations, buzz, peaks)
  const ph=((t%(GRID*2))+GRID*2)%(GRID*2),drums=s.type==='buzz'||!!s.tool||s.type==='kpi'||s.mood==='groove'||s.mood==='peak';
  const z=(1+0.025*(lt/s.dur))*(1+(drums&&!last?0.007*Math.exp(-ph*9):0));
  ctx.save();
  ctx.translate(W/2,H/2);ctx.scale(z,z);ctx.translate(-W/2+(1-inK)*-90+outK*140,-H/2);
  ctx.globalAlpha=Math.min(inK,1-outK);
  if(s.type==='buzz')drawBuzzScene(s,lt,t);else if(s.type==='brief')drawBrief(s,lt,t);else if(s.type==='beforeafter')drawBeforeAfter(s,lt,t);else if(s.type==='title')drawTitle(s,lt,t);else if(s.type==='question')drawQuestion(s,lt,t);else if(s.type==='rules')drawRules(s,lt,t);else if(s.type==='kpi')drawKpis(s,lt,t);else if(s.type==='people')drawPeople(s,lt,t);else if(s.type==='row')drawRow(s,lt,t);else if(s.type==='summary')drawSummary(s,lt,t);else drawStep(s,lt,t);
  ctx.restore();
  drawHeader(s,lt,t);drawBuzz(s,lt,t);
  // whip flash between scenes
  if(!MOTION&&!last&&lt>s.dur-0.12){ctx.fillStyle=`rgba(255,255,255,${(lt-(s.dur-0.12))/0.12*0.6})`;ctx.fillRect(0,0,W,H);}
  drawTransition(s,lt);
  applyGrade(t);
  if(t<0.5){ctx.fillStyle=`rgba(0,0,0,${1-t/0.5})`;ctx.fillRect(0,0,W,H);}
}
window.seek=t=>{T=t;draw(T);};
window.isReady=()=>imgsReady>=imgsTotal;

/* ================= audio ================= */
let padBus=null,vDest=null,voiceOn=true,musicOn=true,heVoice=null,ac=null,musicBus=null,sfx=null,narrBus=null,recDest=null,ttsCap=null,dlCap=null;
/* Claude's capabilities (voice, downloads) appear a moment after the page starts: wait for them, up to 10 s */
if(!RENDER){let tries=0;const hook=()=>{
  if(window.claude&&window.claude.use){
    window.claude.use('tts').then(t=>{if(t){ttsCap=t;voiceOn=true;fillVoiceSelect();const b=document.getElementById('bVoice');if(b)b.classList.add('on');}refreshVoiceBtn();}).catch(()=>{});
    window.claude.use('downloads').then(d=>{dlCap=d;}).catch(()=>{});return;}
  if(++tries<120)setTimeout(hook,250);};hook();}
const hasSceneAudio=()=>STORY.scenes.some(s=>s._buf);
function refreshVoiceBtn(){const b=document.getElementById('bVoice');if(!b)return;const ok=!!(ttsCap||heVoice||hasSceneAudio());
  b.disabled=!ok;b.title=ok?(ttsCap?'קריין: Claude · אוורירי':'קריין: קול עברי של המחשב (קול Claude לא זמין כאן)'):'אין כאן קול לקריינות. פתחי את הסרט בתוך Claude.';if(!ok){voiceOn=false;b.classList.remove('on');}else if(voiceOn)b.classList.add('on');}
const esc=x=>String(x).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let heVoices=[],voiceChoice='auto';
try{voiceChoice=localStorage.getItem('etlVoice')||'auto';}catch(e){}
const NARRATOR_VOICE='airy'; // the only narrator voice: Claude "אוורירי"
function fillVoiceSelect(){const sel=document.getElementById('sVoice');if(sel)sel.style.display='none';}
function resolveVoice(){if(ttsCap)return{claude:NARRATOR_VOICE};const v=heVoices.find(x=>/natural|online|neural/i.test(x.name))||heVoices[0];return v?{sys:v}:null;}
function pickVoice(){const vs=('speechSynthesis' in window)?speechSynthesis.getVoices().filter(v=>/^(he|iw)/i.test(v.lang)):[];heVoices=vs;heVoice=vs[0]||null;fillVoiceSelect();refreshVoiceBtn();}
function askClaudeVoice(){try{if(!ttsCap&&window.claude&&window.claude.use)window.claude.use('tts').then(t=>{if(t){ttsCap=t;voiceOn=true;refreshVoiceBtn();}}).catch(()=>{});}catch(e){}}
if('speechSynthesis' in window){speechSynthesis.onvoiceschanged=pickVoice;setTimeout(pickVoice,1500);setTimeout(pickVoice,4000);}
let speaking=false,narrMuted=false,narrSrc=null;
function stopSpeech(){speaking=false;if(narrSrc){try{narrSrc.stop();}catch(e){}narrSrc=null;}if(ttsCap){try{ttsCap.stop();}catch(e){}}if('speechSynthesis' in window)speechSynthesis.cancel();}
function say(s){
  if(!voiceOn||RENDER)return;
  const buf=STORY.scenes[s.src]&&STORY.scenes[s.src]._buf;
  if(buf&&ac){ // recorded narration (plays inside the page, so it is also recorded into the video)
    if(narrSrc){try{narrSrc.stop();}catch(e){}}
    narrSrc=ac.createBufferSource();narrSrc.buffer=buf;narrSrc.connect(narrBus);speaking=true;const me=narrSrc;
    narrSrc.onended=()=>{if(narrSrc===me){speaking=false;narrSrc=null;}};narrSrc.start(ac.currentTime+0.25);return;}
  if(narrMuted)return;
  const txt=plain(s.said);if(!txt)return;
  const rv=resolveVoice();if(!rv)return;
  if(rv.claude){speaking=true;ttsCap.speak(txt,{language:'he',voice:rv.claude,rate:1.05}).then(()=>speaking=false,()=>speaking=false);return;}
  speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(txt);u.voice=rv.sys;u.lang=rv.sys.lang;u.rate=1.03;
  speaking=true;u.onend=u.onerror=()=>{speaking=false;};speechSynthesis.speak(u);
}
function b64buf(data){const b=atob(String(data).split(',').pop());const u=new Uint8Array(b.length);for(let i=0;i<b.length;i++)u[i]=b.charCodeAt(i);return u.buffer;}
function audioInit(){
  if(ac)return;ac=new (window.AudioContext||window.webkitAudioContext)();
  recDest=ac.createMediaStreamDestination();
  const out=ac.createGain();out.connect(ac.destination);out.connect(recDest);
  musicBus=ac.createGain();musicBus.gain.value=0;padBus=ac.createGain();padBus.connect(musicBus);
  // light room reverb + echo for the soundtrack
  const conv=ac.createConvolver();const len=ac.sampleRate*2.2,ir=ac.createBuffer(2,len,ac.sampleRate);
  for(let c=0;c<2;c++){const d=ir.getChannelData(c);for(let i=0;i<len;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/len,3);}conv.buffer=ir;
  const wet=ac.createGain();wet.gain.value=0.22;musicBus.connect(out);musicBus.connect(conv);conv.connect(wet);wet.connect(out);
  sfx=ac.createGain();sfx.gain.value=0.9;sfx.connect(out);
  narrBus=ac.createGain();narrBus.gain.value=1;narrBus.connect(out);
  // decode embedded audio: soundtrack file and per-scene narration
  const jobs=[];
  if(STORY.music){jobs.push(ac.decodeAudioData(b64buf(STORY.music.data||STORY.music)).then(b=>{STORY._musicBuf=b;}).catch(()=>{}));}
  STORY.scenes.forEach(sc=>{if(sc.audio)jobs.push(ac.decodeAudioData(b64buf(sc.audio)).then(b=>{sc._buf=b;sc._aDur=b.duration;}).catch(()=>{}));});
  window.audioReady=false;Promise.all(jobs).then(()=>{window.audioReady=true;if(jobs.length){buildTimeline(CUT);refreshVoiceBtn();draw(T);}});
}

/* ===== soundtrack: composed for this film, follows its scenes and ends on the last frame ===== */
const BPM=60/(GRID*2), STEP=GRID, BAR=STEP*8;
const midi=n=>440*Math.pow(2,(n-69)/12);
const CH={Am:[57,60,64],F:[53,57,60],C:[48,52,55],G:[55,59,62],Dm:[50,53,57],Em:[52,55,59]};
const PENTA=[57,60,62,64,67,69,72,74,76,79];
function moodOf(s){
  if(s.mood)return {calm:1,build:2,groove:3,peak:4,intro:0,outro:2}[s.mood]??2;
  if(s.type==='buzz')return 4;
  if(s.type==='title')return 0;
  if(s.type==='question'||s.type==='people'||s.type==='rules'||s.type==='brief')return 1;
  if(s.type==='beforeafter')return 3;
  if(s.type==='kpi'||s.type==='row')return 4;
  if(s.type==='summary')return 2;
  if(s.chapter==='המסלול')return 2;
  return 3;
}
let nextStep=0,lastMusicT=-1,extSrc=null,extOffsetAt=0;
function musicReset(){nextStep=Math.ceil(T/STEP);if(extSrc){try{extSrc.stop();}catch(e){}extSrc=null;}}
function env(node,t0,a,peak,dur,rel){node.gain.setValueAtTime(0.0001,t0);node.gain.exponentialRampToValueAtTime(peak,t0+a);node.gain.setValueAtTime(peak,t0+Math.max(a,dur-rel));node.gain.exponentialRampToValueAtTime(0.0001,t0+dur);}
function voice(f,t0,dur,type,peak,a=0.01,rel=0.2,cut=0,detune=0){const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.value=f;o.detune.value=detune;
  let n=o;if(cut){const lp=ac.createBiquadFilter();lp.type='lowpass';lp.frequency.value=cut;o.connect(lp);n=lp;}n.connect(g);g.connect(vDest||musicBus);env(g,t0,a,peak,dur,rel);o.start(t0);o.stop(t0+dur+0.05);}
function noise(t0,dur,peak,hp=7000,lp=0){const b=ac.createBuffer(1,Math.ceil(ac.sampleRate*dur),ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
  const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();f.type='highpass';f.frequency.value=hp;s.buffer=b;s.connect(f);if(lp){const l2=ac.createBiquadFilter();l2.type='lowpass';l2.frequency.value=lp;f.disconnect();f.connect(l2);l2.connect(g);}else f.connect(g);g.connect(musicBus);env(g,t0,0.003,peak,dur,dur*0.8);s.start(t0);}
function kick(t0,v=0.5){if(GEN.pump&&padBus){padBus.gain.cancelScheduledValues(t0);padBus.gain.setValueAtTime(0.25,t0);padBus.gain.linearRampToValueAtTime(1,t0+STEP*1.7);}const o=ac.createOscillator(),g=ac.createGain();o.frequency.setValueAtTime(GEN.kickF||140,t0);o.frequency.exponentialRampToValueAtTime(45,t0+0.18);g.gain.setValueAtTime(v,t0);g.gain.exponentialRampToValueAtTime(0.0001,t0+0.3);o.connect(g);g.connect(musicBus);o.start(t0);o.stop(t0+0.32);}
/* ===== music styles (trending short-video sounds) ===== */
const KITS={
 future:{pump:1,sev:1,kickF:150,lead:['pluck','saw','glass'],pad:['saw','air'],
  drums(st,w,b,lvl,sb){kick(w);if(st===2||st===6){noise(w,0.12,0.08,1400);noise(w+0.01,0.1,0.06,1800);}if(st%2===1)noise(w,0.16,lvl>=4?0.05:0.04,6500);noise(w,0.03,0.022,9000);noise(w+STEP/2,0.03,0.018,9000);},
  bass(st,ch,w,lvl){if(st%2===1){voice(midi(ch[0]-12),w,STEP*0.8,'sawtooth',0.1,0.005,0.08,900);voice(midi(ch[0]-24),w,STEP*0.8,'sine',0.14,0.005,0.08);}},
  stab(st,ch,w,lvl){if(lvl>=3&&(st===1||st===4||st===7))ch.forEach(n=>{voice(midi(n+12),w,STEP*0.7,'sawtooth',0.022,0.003,0.1,3200,-8);voice(midi(n+12),w,STEP*0.7,'sawtooth',0.022,0.003,0.1,3200,8);});}},
 trap:{pump:0,sev:1,kickF:120,lead:['bell','glass','square'],pad:['air','warm'],
  drums(st,w,b,lvl,sb){const roll=sb%4===3&&st>=6;if(st===0||(st===3&&sb%2)||(st===5&&!(sb%2)))kick(w,0.45);if(st===4){noise(w,0.18,0.1,1200);noise(w+0.015,0.15,0.07,1600);}
    const n=roll?3:2;for(let i=0;i<n;i++)noise(w+i*STEP/n,0.025,0.03,8500);if(st===7&&sb%2)noise(w,0.25,0.03,6000);},
  bass(st,ch,w,lvl){if(st===0||(st===3&&lvl>=3)){const f=midi(ch[0]-24),o=ac.createOscillator(),g=ac.createGain();o.type='sine';o.frequency.setValueAtTime(f*(st===3?1.5:1),w);o.frequency.exponentialRampToValueAtTime(f,w+0.08);o.connect(g);g.connect(musicBus);env(g,w,0.005,0.26,STEP*(st===0?2.6:1.4),0.25);o.start(w);o.stop(w+STEP*3+0.3);}},
  stab(){}},
 lofi:{pump:0,sev:1,swing:0.22,kickF:110,lead:['bell','glass'],pad:['warm'],cut:0.6,
  drums(st,w,b,lvl,sb){if(st===0||st===5)kick(w,0.38);if(st===2||st===6)noise(w,0.1,0.05,900,4000);noise(w,0.03,st%2?0.014:0.02,7000);},
  bass(st,ch,w,lvl){if(st===0||st===3)voice(midi(ch[0]-24),w,STEP*2.6,'sine',0.15,0.02,0.3);},
  stab(st,ch,w,lvl){if(st===0||st===5)ch.forEach((n,j)=>{voice(midi(n),w+j*0.012,STEP*3,'triangle',0.03,0.004,0.5,1800);voice(midi(n)*2,w+j*0.012,STEP*1.5,'sine',0.008,0.004,0.3);});}},
 synthwave:{pump:0,sev:1,kickF:130,lead:['saw','square'],pad:['saw'],
  drums(st,w,b,lvl,sb){if(st===0||st===4)kick(w,0.5);if(st===2||st===6){noise(w,0.35,0.11,900,6000);}noise(w,0.03,0.025,9000);},
  bass(st,ch,w,lvl){[0,0.5].forEach(o=>voice(midi(ch[0]-24+((st*2+o*2)%4===2?12:0)),w+o*STEP,STEP*0.45,'sawtooth',0.07,0.003,0.05,700));},
  stab(){}},
 afro:{pump:1,sev:1,kickF:120,lead:['bell','pluck'],pad:['warm','air'],
  drums(st,w,b,lvl,sb){if(st%2===0)kick(w,0.42);[0,0.5].forEach(o=>noise(w+o*STEP,0.025,o?0.016:0.024,9500));
    if(st===3||st===7){const o=ac.createOscillator(),g=ac.createGain();o.frequency.setValueAtTime(st===3?320:240,w);o.frequency.exponentialRampToValueAtTime(st===3?180:140,w+0.12);o.connect(g);g.connect(musicBus);env(g,w,0.002,0.12,0.12,0.1);o.start(w);o.stop(w+0.3);}
    if(st===5)noise(w,0.04,0.05,3000);},
  bass(st,ch,w,lvl){if(st===0||st===3||st===6)voice(midi(ch[0]-24+(st===6?7:0)),w,STEP*1.2,'triangle',0.16,0.006,0.12,800);},
  stab(st,ch,w,lvl){if(lvl>=3&&(st===2||st===5))ch.slice(0,2).forEach(n=>lead(midi(n+12),w,STEP,'bell',0.03));}},
 classic:{pump:0,sev:0}};
let GEN=KITS[GENRE];
/* every scene gets its own arrangement: key, chord progression, drum and bass pattern, lead and pad sound; the melody is generated per bar, so nothing repeats */
const SCALE=[0,2,3,5,7,8,10];
const DPROGS=[[0,5,2,6],[0,3,4,0],[5,6,0,0],[0,6,5,6],[3,4,0,5],[0,2,5,4],[5,3,0,4],[0,4,5,3,0,6,5,4],[3,0,4,5],[0,5,3,6,0,5,4,4]];
const KEYS=[0,0,-4,3,-2,5,1,-5,2,-3]; // transposition per chapter (semitones from A minor)
const DRUMS=[ // 8 steps per bar: k=kick s=snare h=hat o=open hat c=clap
 {k:[0,4],s:[],h:[2,6]},{k:[0,3,4],s:[2,6],h:[0,1,2,3,4,5,6,7]},{k:[0,2,4,6],s:[2,6],h:[1,3,5,7]},{k:[0,5],s:[4],h:[0,2,4,6],o:[7]},
 {k:[0,3,6],s:[2,6],h:[1,2,3,5,6,7]},{k:[0,4],s:[2],c:[6],h:[0,2,3,4,6,7]},{k:[0,1,4],s:[2,6],h:[0,2,4,6],o:[3,7]}];
const BASS=[[0,4],[0,3,4,7],[0,2,4,6],[0,1,3,4,6],[0,4,5],[0,6]];
const LEADS=['pluck','bell','saw','square','glass'],PADS=['saw','warm','air'];
let MPLAN=[];
function musicPlan(){
  let chap=-1,lastKey=null;MPLAN=scenes.map((s,i)=>{
    const k=(s.chapter||s.type)+'|'+(s.tool||'');if(k!==lastKey){chap++;lastKey=k;}
    const h=n=>Math.floor(hash(i*97+n*13+7)*1000);
    return {key:KEYS[chap%KEYS.length],prog:DPROGS[(s.prog??(h(1)))%DPROGS.length],drum:DRUMS[h(2)%DRUMS.length],bass:BASS[h(3)%BASS.length],
      lead:(GEN.lead||LEADS)[(chap+h(4))%(GEN.lead||LEADS).length],pad:(GEN.pad||PADS)[h(5)%(GEN.pad||PADS).length],octLead:h(6)%2,swing:h(7)%3===0};});
}
try{musicPlan();}catch(e){}
function triad(deg,key){const n=(GEN.sev?[0,2,4,6]:[0,2,4]).map(j=>{const d=deg+j;return 57+key+SCALE[d%7]+12*Math.floor(d/7);});return n;}
function scaleNote(idx,key){const d=((idx%7)+7)%7,o=Math.floor(idx/7);return 57+key+SCALE[d]+12*o;}
function lead(f,t0,dur,kind,peak){
  if(kind==='pluck'){voice(f,t0,dur*0.9,'triangle',peak*1.2,0.004,dur*0.8,3000);voice(f*2,t0,dur*0.5,'sine',peak*0.3,0.003,dur*0.4);}
  else if(kind==='bell'){voice(f,t0,dur*1.6,'sine',peak,0.003,dur*1.4);voice(f*2.76,t0,dur*0.7,'sine',peak*0.25,0.002,dur*0.6);}
  else if(kind==='saw'){voice(f,t0,dur,'sawtooth',peak*0.5,0.01,dur*0.5,2200,-5);voice(f,t0,dur,'sawtooth',peak*0.5,0.01,dur*0.5,2200,5);}
  else if(kind==='square'){voice(f,t0,dur,'square',peak*0.45,0.006,dur*0.6,1800);}
  else {voice(f,t0,dur*1.3,'sine',peak*0.8,0.02,dur);voice(f*1.5,t0,dur*1.1,'triangle',peak*0.2,0.03,dur*0.9,4000);}
}
function pad(notes,t0,dur,kind,peak,cut){
  notes.forEach(n=>{const f=midi(n);
    if(kind==='warm'){voice(f,t0,dur,'triangle',peak*1.6,0.4,0.6,cut*0.8);voice(f/2,t0,dur,'sine',peak,0.4,0.6);}
    else if(kind==='air'){voice(f*2,t0,dur,'sine',peak*0.9,0.6,0.8);voice(f,t0,dur,'sawtooth',peak*0.5,0.6,0.8,cut*0.6,9);}
    else {voice(f,t0,dur,'sawtooth',peak,0.35,0.5,cut,-7);voice(f,t0,dur,'sawtooth',peak,0.35,0.5,cut,7);}});
}
function playStep(k,when){
  const ft=k*STEP;if(ft>=TOTAL-0.05)return;
  const s=sceneAt(ft),lvl=moodOf(s),P=MPLAN[s.i]||MPLAN[0];if(!P)return;
  const st=k%8,sb=Math.max(0,Math.floor((ft-s.start+STEP*0.01)/BAR)); // bar inside the scene
  const endAt=Math.max(0,Math.floor((TOTAL-3.6)/BAR)*BAR);
  if(ft>=endAt){if(Math.abs(ft-endAt)<STEP/2){const fin=CH.Am,len=Math.max(2.5,TOTAL-ft+0.4);
      fin.forEach(n=>{voice(midi(n),when,len,'sawtooth',0.035,0.4,len*0.7,1400,-6);voice(midi(n),when,len,'sawtooth',0.035,0.4,len*0.7,1400,6);});
      voice(midi(45),when,len,'sine',0.18,0.02,len*0.8);voice(midi(76),when,2.2,'sine',0.06,0.005,2);noise(when,1.6,0.05,5000);}
    return;}
  if(st%2===1&&(GEN.swing||P.swing&&GENRE==='classic'))when+=STEP*(GEN.swing||0.12);
  const deg=P.prog[sb%P.prog.length],ch=triad(deg,P.key);
  const prog01=Math.min(1,(ft-s.start)/Math.max(1,s.dur)); // filter opens through the scene
  const cut=((lvl>=4?2400:lvl>=3?1700:1100)+prog01*900)*(GEN.cut||1);
  vDest=padBus;if(st===0)pad(ch,when,BAR*1.05,P.pad,(lvl===0?0.028:0.02)*(GEN.sev?0.8:1),cut);if(GEN.stab)GEN.stab(st,ch,when,lvl);vDest=null;
  if(GENRE==='lofi'&&st===0)noise(when,BAR,0.012,1500,5000); // vinyl hiss
  // bass
  if(GEN.bass){if(lvl>=2)GEN.bass(st,ch,when,lvl);}
  else if(lvl>=2&&P.bass.includes(st)){const root=ch[0]-24+(st===P.bass[P.bass.length-1]&&lvl>=3&&sb%2?7:0);voice(midi(root),when,STEP*(lvl>=3?0.9:2.5),'triangle',0.17,0.008,0.12,700);}
  if(lvl===1&&st===0)voice(midi(ch[0]-24),when,BAR,'sine',0.1,0.05,0.6);
  // drums (fill on the last bar before the next scene)
  const nx=scenes[s.i+1],toNext=nx?nx.start-ft:99,fill=lvl>=3&&toNext<=BAR+0.001;
  if(lvl>=3){const D=P.drum;
    if(fill&&st>=4){noise(when,0.09,0.06+0.015*(st-4),1500);if(st===7)noise(when+STEP/2,0.08,0.11,1500);}
    else if(GEN.drums)GEN.drums(st,when,STEP,lvl,sb);
    else{if(D.k.includes(st))kick(when);if(D.s.includes(st))noise(when,0.13,0.075,1700);if(D.c&&D.c.includes(st)){noise(when,0.05,0.06,1200);noise(when+0.012,0.05,0.05,1200);}
      if(D.h.includes(st))noise(when,0.035,lvl>=4?0.05:0.035,8500);if(D.o&&D.o.includes(st))noise(when,0.22,0.035,7000);}}
  else if(lvl===2&&(st===2||st===6))noise(when,0.03,0.025,9000);
  // arpeggio: pattern changes with the bar
  const arpOn=lvl===1?[0,3,6].includes(st):lvl===2||(lvl>=3&&sb%4<2);
  if(arpOn){const order=[[0,1,2,1],[0,2,1,2],[2,1,0,1],[0,1,2,0+3]][(sb+s.i)%4];const o=order[st%4];const n=(o>2?ch[0]+12:ch[o])+(lvl>=3?12:(st>=4?12:0));
    voice(midi(n),when,STEP*1.5,'triangle',lvl===1?0.045:0.038,0.005,STEP*1.1,3200);}
  // melody: generated per bar (call and response), chord tones on strong beats
  const melOn=(lvl>=3&&sb%4>=2)||(lvl>=4)||(lvl===2&&sb%2===1)||(lvl===0&&sb>=1&&sb%2===1);
  if(melOn){const r=hash(s.i*131+sb*17+3),rhythm=[[0,3,4,6],[0,2,3,5,6],[0,4,5,7],[1,3,4,6,7],[0,2,4,6]][Math.floor(r*5)];
    if(rhythm.includes(st)){const idxBase=7*(1+P.octLead)+deg;const strong=st%4===0;
      const step=Math.floor(hash(s.i*53+sb*11+st*7)*5)-2;const idx=strong?idxBase+[0,2,4][Math.floor(hash(sb*29+st+s.i)*3)]:idxBase+step+2;
      const nxt=rhythm.find(x=>x>st),len=STEP*((nxt??8)-st)*0.95;lead(midi(scaleNote(idx,P.key)),when,len,P.lead,lvl>=4?0.07:0.055);}}
  if(lvl>=4&&st===0&&sb%2===0)noise(when,BAR*0.9,0.025,4000);
  if(nx&&toNext>0&&toNext<=STEP*4+0.001&&toNext>STEP*3)noise(when,STEP*4,0.04,3000);
}
function musicTick(holding){
  if(!ac||ac.state!=='running')return;
  const fade=Math.min(1,T/1.2)*Math.min(1,Math.max(0,(TOTAL-T)/0.6+0.15));
  const target=musicOn?fade*(speaking?0.42:1)*(STORY.musicVolume??1.3):0;
  musicBus.gain.setTargetAtTime(target,ac.currentTime,0.12);
  if(Math.abs(T-lastMusicT)>0.6)musicReset();lastMusicT=T;
  if(STORY._musicBuf){ // embedded soundtrack file: keep it in sync with the film
    const want=T+0.05;
    if(!extSrc&&!holding&&T<STORY._musicBuf.duration){extSrc=ac.createBufferSource();extSrc.buffer=STORY._musicBuf;extSrc.connect(musicBus);extSrc.start(ac.currentTime+0.05,want);extOffsetAt=ac.currentTime+0.05-want;}
    else if(extSrc&&Math.abs((ac.currentTime-extOffsetAt)-T)>0.35){try{extSrc.stop();}catch(e){}extSrc=null;}
    return;}
  if(holding)return;
  while(nextStep*STEP<T+0.25){const when=ac.currentTime+Math.max(0,nextStep*STEP-T);playStep(nextStep,when);nextStep++;}
}
function pop(){if(!ac||!musicOn)return;const t0=ac.currentTime,o=ac.createOscillator(),g=ac.createGain();o.type='sine';o.frequency.setValueAtTime(380,t0);o.frequency.exponentialRampToValueAtTime(900,t0+0.08);g.gain.setValueAtTime(0.0001,t0);g.gain.exponentialRampToValueAtTime(0.25,t0+0.01);g.gain.exponentialRampToValueAtTime(0.0001,t0+0.16);o.connect(g);g.connect(sfx);o.start(t0);o.stop(t0+0.2);}
function whoosh(){if(!ac||!musicOn)return;const t0=ac.currentTime,len=0.45,b=ac.createBuffer(1,ac.sampleRate*len,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1);const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();f.type='bandpass';f.Q.value=1.2;f.frequency.setValueAtTime(400,t0);f.frequency.exponentialRampToValueAtTime(3500,t0+len);g.gain.setValueAtTime(0.0001,t0);g.gain.exponentialRampToValueAtTime(0.18,t0+0.12);g.gain.exponentialRampToValueAtTime(0.0001,t0+len);s.buffer=b;s.connect(f);f.connect(g);g.connect(sfx);s.start(t0);}

/* ================= player ================= */
let playing=false,last=0,curScene=-1,recorder=null,prevT=0,holdScene=-1,held=0;
gradeRecording=()=>!!(recorder&&recorder.state==='recording');gradePlaying=()=>playing;
const ui=document.getElementById('ui');
function setPlay(p){playing=p;document.getElementById('bPlay').textContent=p?'השהיה':'המשך';
  if(ttsCap){try{p?ttsCap.resume():ttsCap.pause();}catch(e){}}
  if('speechSynthesis' in window){p?speechSynthesis.resume():speechSynthesis.pause();}
  if(ac)p?ac.resume():ac.suspend();}
function tickFrame(now){
  const dt=Math.min(0.1,(now-last)/1000);last=now;prevT=T;
  const cs=sceneAt(T);
  if(cs.i!==holdScene){holdScene=cs.i;held=0;}
  const hold=playing&&voiceOn&&!narrMuted&&speaking&&T>=cs.start+cs.dur-0.5&&held<8;
  musicTick(hold);
  if(hold){held+=dt;} else if(playing){T+=dt;if(T>=TOTAL){T=TOTAL-0.001;setPlay(false);if(recorder&&recorder.state==='recording')setTimeout(()=>recorder&&recorder.state==='recording'&&recorder.stop(),600);}}
  const s=sceneAt(T);
  if(s.i!==curScene){curScene=s.i;if(playing){say(s);whoosh();}}
  if(!playing&&extSrc){try{extSrc.stop();}catch(e){}extSrc=null;}
  if(playing)s.events.forEach(e=>{if(prevT<e&&T>=e)pop();});
  draw(T);requestAnimationFrame(tickFrame);
}
if(RENDER){document.getElementById('start').remove();ui.remove();draw(0);}
else{
  const boot=()=>{if(!window.isReady()){setTimeout(boot,50);return;}draw(0);};boot();
  try{audioInit();}catch(e){}
  document.getElementById('start').onclick=e=>{e.currentTarget.remove();askClaudeVoice();audioInit();ac.resume();musicReset();curScene=-1;T=0;setPlay(true);last=performance.now();ui.classList.remove('hide');setTimeout(()=>ui.classList.add('hide'),2500);requestAnimationFrame(tickFrame);};
  let hideT;document.addEventListener('mousemove',()=>{if(recorder)return;ui.classList.remove('hide');clearTimeout(hideT);hideT=setTimeout(()=>ui.classList.add('hide'),2500);});
  document.getElementById('bPlay').onclick=()=>setPlay(!playing);
  document.getElementById('bRestart').onclick=()=>{stopSpeech();T=0;curScene=-1;musicReset();setPlay(true);};
  const sel=document.getElementById('sAud');sel.value=audience;sel.onchange=()=>{audience=sel.value;};
  const selV=document.getElementById('sVoice');selV.onchange=()=>{voiceChoice=selV.value;try{localStorage.setItem('etlVoice',voiceChoice);}catch(e){}stopSpeech();const s=sceneAt(T);if(playing)say(s);};
  const selT=document.getElementById('sTheme');selT.value=THEME;selT.onchange=()=>{applyTheme(selT.value);};
  const selM=document.getElementById('sGenre');Object.keys(GENRES).forEach(k=>{const o=document.createElement('option');o.value=k;o.textContent='מוזיקה: '+GENRES[k].name;selM.appendChild(o);});selM.value=GENRE;
  selM.onchange=()=>{const u=new URL(location.href);u.searchParams.set('genre',selM.value);u.searchParams.set('grade',GRADE);u.searchParams.set('cut',CUT);location.href=u.toString();};
  const selG=document.getElementById('sGrade');Object.keys(LOOKS).forEach(k=>{const o=document.createElement('option');o.value=k;o.textContent='מראה: '+(LOOKS[k]?LOOKS[k].name:'בלי');selG.appendChild(o);});selG.value=GRADE;selG.onchange=()=>{GRADE=selG.value;draw(T);};
  const selC=document.getElementById('sCut');selC.value=CUT;selC.onchange=()=>{stopSpeech();buildTimeline(selC.value);T=0;curScene=-1;musicReset();setPlay(true);};
  document.getElementById('bVoice').onclick=e=>{askClaudeVoice();voiceOn=!voiceOn;e.currentTarget.classList.toggle('on',voiceOn);if(!voiceOn)stopSpeech();};
  document.getElementById('bMusic').onclick=e=>{musicOn=!musicOn;e.currentTarget.classList.toggle('on',musicOn);};
  document.addEventListener('keydown',e=>{if(e.code==='Space'){e.preventDefault();setPlay(!playing);}});
  const recEl=document.getElementById('rec');
  const flash=(m,ms=6000)=>{recEl.textContent=m;recEl.style.display='block';recEl.style.cursor='';recEl.onclick=null;setTimeout(()=>{if(!recorder){recEl.style.display='none';}},ms);};
  function startRecording(audioTracks,withNarration,onEnd){
    audioInit();
    const stream=cv.captureStream(30);audioTracks.forEach(tr=>stream.addTrack(tr));
    const types=['video/mp4;codecs=avc1.640028,mp4a.40.2','video/mp4','video/webm;codecs=vp9,opus','video/webm'];
    const mime=types.find(m=>window.MediaRecorder&&MediaRecorder.isTypeSupported(m));
    if(!mime){flash('הדפדפן לא תומך בהקלטה. נסו Chrome או Edge עדכניים.');onEnd&&onEnd();return;}
    const chunks=[];recorder=new MediaRecorder(stream,{mimeType:mime,videoBitsPerSecond:8e6});
    recorder.ondataavailable=e=>e.data.size&&chunks.push(e.data);
    recorder.onstop=()=>{onEnd&&onEnd();narrMuted=false;const blob=new Blob(chunks,{type:mime});recorder=null;
      const fname=(STORY.fileName||'etl_story')+(CUT==='short'?'_short':'')+(withNarration?'_voice':'')+(mime.includes('mp4')?'.mp4':'.webm');
      recEl.textContent='הווידאו מוכן. לחצו כאן לשמירה';recEl.style.cursor='pointer';recEl.style.display='block';
      recEl.onclick=async()=>{recEl.onclick=null;
        try{if(dlCap){await dlCap.save({filename:fname,data:blob});}else{const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=fname;a.click();}recEl.textContent='נשמר: '+fname;}
        catch(e){recEl.textContent='השמירה לא אושרה. אפשר לנסות שוב.';}
        setTimeout(()=>{recEl.style.display='none';recEl.style.cursor='';recEl.textContent='● מקליט, לא לעבור לשונית אחרת';},6000);};};
    narrMuted=!withNarration;stopSpeech();T=0;curScene=-1;holdScene=-1;musicReset();
    recEl.textContent='● מקליט, לא לעבור לשונית אחרת';recEl.style.display='block';ui.classList.add('hide');
    recorder.start(500);setPlay(true);
  }
  // picture + music + sound effects (narration is muted: the browser cannot record its own speech)
  document.getElementById('bRec').onclick=()=>{audioInit();startRecording(recDest?recDest.stream.getAudioTracks():[],false);};
  // picture + narration: capture the computer's sound through screen sharing (local HTML file in Chrome / Edge)
  const bRecV=document.getElementById('bRecV');
  bRecV.style.display='none'; // narration is Claude's voice only; it is recorded into the video only when embedded as scene audio
  bRecV.onclick=async()=>{
    if(!voiceOn){flash('קודם להפעיל קריינות.');return;}
    flash('בחלון שייפתח: לבחור "כל המסך" או את הלשונית הזו, ולסמן "שתף גם אודיו". ההקלטה תתחיל מיד אחרי.',9000);
    let ds;
    try{ds=await navigator.mediaDevices.getDisplayMedia({video:true,audio:{suppressLocalAudioPlayback:false,echoCancellation:false,noiseSuppression:false,autoGainControl:false},systemAudio:'include',selfBrowserSurface:'include'});}
    catch(e){flash('שיתוף המסך לא אושר או לא זמין כאן. בתוך Claude זה חסום: פותחים את קובץ ה-HTML ישירות ב-Chrome או Edge.',9000);return;}
    const at=ds.getAudioTracks();
    if(!at.length){ds.getTracks().forEach(t=>t.stop());flash('לא סומן "שתף גם אודיו", ולכן אין קול. נסו שוב וסמנו אותו.',9000);return;}
    ds.getVideoTracks().forEach(t=>t.stop());
    audioInit();
    // the shared sound already contains the music and effects, so only it is recorded
    startRecording(at,true,()=>at.forEach(t=>t.stop()));
  };
}
</script>
</body>
</html>
~~~~
