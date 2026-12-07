# Code to Video: Claude Skills

**Turn data pipeline code into an explainer video.** Claude skills that take data code (Azure Data Factory, Informatica, SSIS, Oracle PL/SQL, OLAP cubes, Tableau) and produce a Hebrew explainer video, in one HTML file, with narration, music and a "download video" button. They run with Claude alone, no extra tools, so they work in closed corporate environments too.

**הופכים קוד של Pipeline לסרטון הסבר.** סקילים ל-Claude שמקבלים קוד דאטה (Azure Data Factory, Informatica, SSIS, Oracle PL/SQL, קוביות OLAP, Tableau) ומוציאים סרטון הסבר בעברית בקובץ HTML אחד, עם קריינות, מוזיקה וכפתור "הורדת סרטון". הם רצים עם Claude בלבד, בלי כלים נוספים, ולכן עובדים גם בסביבה ארגונית סגורה.

## The skills | הסקילים

| Skill | Style | For whom |
|---|---|---|
| [`data-code-explainer`](skills/data-code-explainer/SKILL.md) **(recommended)** | Tech-explainer for any data code: Azure Data Factory pipelines, Informatica, SSIS, Oracle PL/SQL, OLAP cubes (SSAS / Oracle OLAP), Tableau, alone or as one end-to-end chain. Business layer (question, users, rules, KPIs), buzzword chips, dark tech theme, short / full cut, narration, evolving soundtrack | Business users and developers |
| [`informatica-etl-film`](skills/informatica-etl-film/SKILL.md) | Cinematic film: a live data map, camera moves, records flowing from source to target, a "FOR DEVELOPERS" panel | Business users and developers |
| [`informatica-etl-explainer`](skills/informatica-etl-explainer/SKILL.md) | Tech-explainer: kinetic text with a yellow marker, illustrations, a sticky-note example, a typed code window | Business users and developers |

## Install | התקנה

**Claude (web / desktop):** Settings → Skills → **Add from GitHub** → paste this repository's address.

**Or manually:** download a skill folder (for example `skills/informatica-etl-film`), zip it, and upload it under Settings → Skills.

**Claude Code:**
```bash
git clone https://github.com/0258dell-creator/code-to-video-skills.git
cp -r code-to-video-skills/skills/* ~/.claude/skills/
```

## Use | שימוש

Export your mapping or workflow from Informatica (Repository Manager / Designer → Export, or `pmrep objectexport`), attach the XML in a chat and ask:

> "תהפוך את ה-XML הזה לסרטון הסבר"

Use invented or masked data in examples. Never share production data or real customer details.

## Example | דוגמה

[`skills/data-code-explainer/examples`](skills/data-code-explainer/examples) holds a demo with a **fictional bank** and fictional data: an Azure Data Factory pipeline (`PL_NIGHTLY_LOANS.json`, `TR_DAILY_0100.json`), the story file (`story_bank.json`) and the finished film (`film_bank.html`, open it in Chrome or Edge).

## License

MIT © Iris Samimi Shish
