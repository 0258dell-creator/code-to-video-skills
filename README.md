# Code to Video: Claude Skills

**Turn data pipeline code into an explainer video.** Two Claude skills that take an Informatica PowerCenter XML export and produce a Hebrew explainer video, in one HTML file, with narration, music and a "download video" button. They run with Claude alone, no extra tools, so they work in closed corporate environments too.

**הופכים קוד של Pipeline לסרטון הסבר.** שני סקילים ל-Claude שמקבלים XML export של Informatica PowerCenter ומוציאים סרטון הסבר בעברית בקובץ HTML אחד, עם קריינות, מוזיקה וכפתור "הורדת סרטון". הם רצים עם Claude בלבד, בלי כלים נוספים, ולכן עובדים גם בסביבה ארגונית סגורה.

## The skills | הסקילים

| Skill | Style | For whom |
|---|---|---|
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

## License

MIT © Iris Samimi Shish
