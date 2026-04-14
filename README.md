# Claude Code Routines — תחקיר ותיעוד

> תחקיר מעמיק על תכונת **Routines** (שגרות) ב-Claude Code של Anthropic, שהושקה ב-14 באפריל 2026 ב-research preview.

תיעוד זה מבוסס על התיעוד הרשמי ב-[code.claude.com/docs/en/routines](https://code.claude.com/docs/en/routines) ועל סיקור תקשורתי של ההשקה.

---

## 1. מה זה Routine?

**Routine** היא קונפיגורציה שמורה של Claude Code — חבילה של:

- **Prompt** — הוראה שרצה בכל הפעלה.
- **Repositories** — ריפו/ריפואים ב-GitHub שעליהם השגרה עובדת.
- **Connectors (MCP)** — אינטגרציות חיצוניות (Slack, Linear, Google Drive וכו').
- **Environment** — סביבת ענן שמגדירה גישת רשת, משתני סביבה ו-setup script.
- **Triggers** — מה מפעיל את השגרה (אחד או יותר).

השגרות רצות על **תשתית הענן של Anthropic**, כך שהן ממשיכות לעבוד גם כשהלפטופ סגור.

## 2. סוגי Triggers

שגרה יכולה לכלול כמה טריגרים במקביל (למשל: ריצה לילית + תגובה לכל PR + קריאת API מ-CI).

### 2.1 Scheduled (מתוזמן)

- תדירויות preset: **hourly, daily, weekdays, weekly**.
- שעות מוזנות ב-timezone המקומי ומומרות אוטומטית.
- **stagger**: הריצות מתחילות לפעמים כמה דקות אחרי השעה היעודה (offset קבוע לכל שגרה).
- **Cron מותאם אישית**: דרך `/schedule update` ב-CLI. **מינימום: שעה אחת** — ביטויים צפופים יותר נדחים.

### 2.2 API

- כל שגרה מקבלת endpoint ייעודי ב-`/fire` + bearer token.
- **POST** להפעלה מיידית. גוף הבקשה מקבל שדה אופציונלי `text` שמתווסף ל-prompt כ-user turn חד-פעמי.
- הטוקן מוצג **פעם אחת בלבד** וחייב להישמר באופן מאובטח (Regenerate/Revoke זמינים).
- ה-endpoint נמצא תחת beta header: `experimental-cc-routine-2026-04-01`.

**דוגמת קריאה:**

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_01ABCDEF.../fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sentry alert SEN-4521 fired in prod. Stack trace attached."}'
```

**תגובה:**

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

### 2.3 GitHub Events

שגרה רצה אוטומטית בתגובה לאירועים ב-GitHub. **דורש התקנה של Claude GitHub App** על הריפו (לא מספיק `/web-setup`).

**אירועים נתמכים** (כל אחד עם actions ספציפיים או "all"):

| Category | Triggers when |
|----------|---------------|
| Pull request | PR opened/closed/assigned/labeled/synchronized |
| Pull request review | review submitted/edited/dismissed |
| Pull request review comment | diff comment created/edited/deleted |
| Push | commits pushed to branch |
| Release | release created/published/edited/deleted |
| Issues | issue opened/edited/closed/labeled |
| Issue comment | comment on issue/PR created/edited/deleted |
| Sub issues | sub-issue added/removed |
| Commit comment | commit/diff commented |
| Discussion | discussion created/edited/answered |
| Discussion comment | discussion comment created/edited/deleted |
| Check run / Check suite | check created/requested/completed |
| Merge queue entry | PR enters/leaves merge queue |
| Workflow run / job / dispatch | GitHub Actions events |
| Repository dispatch | custom `repository_dispatch` event |

**Filters זמינים ל-Pull Requests:**

Author, Title, Body, Base branch, Head branch, Labels, Is draft, Is merged, From fork.

**חשוב:** כל אירוע תואם מתחיל **session חדש ונפרד** — אין session reuse בטריגרי GitHub.

## 3. יצירה וניהול

שלושה ערוצי יצירה (כולם כותבים לאותו account בענן):

| ערוץ | יכולות |
|------|--------|
| **Web** — [claude.ai/code/routines](https://claude.ai/code/routines) | מלא — כל הטריגרים |
| **CLI** — `/schedule` | יוצר **schedule triggers בלבד**. תומך ב-`/schedule list`, `update`, `run` |
| **Desktop app** | **New task → New remote task** (שים לב: "New local task" זה משהו אחר — Desktop scheduled task מקומי) |

### הרשאות Branch

- ברירת מחדל: Claude יכול לדחוף **רק לענפים עם prefix `claude/`** — הגנה על `main` ו-branches מוגנים.
- להסרת ההגבלה: **Allow unrestricted branch pushes** לכל ריפו בנפרד.
- כל ריצה משכפלת את הריפו מחדש, מתחיל מה-default branch.

### Autonomy

- ריצות הן **מלאות ואוטונומיות** — אין permission-mode picker ואין approval prompts.
- שגרה מריצה shell commands, משתמשת ב-skills שקומיטו לריפו, וקוראת ל-connectors.
- **כל פעולה מופיעה כ"אתה"** — commits, PRs, Slack messages, Linear tickets משתמשים בזהויות המחוברות שלך.
- **שגרה שייכת לחשבון האישי שלך** — לא משותפת עם teammates.

## 4. זמינות ומגבלות

### תוכניות

| Plan | תמיכה ב-Routines | Daily run cap |
|------|------------------|----------------|
| Free | ❌ | — |
| Pro | ✅ | 5 |
| Max | ✅ | 15 |
| Team / Enterprise | ✅ | 25 |

### מגבלות נוספות

- דורש הפעלה של **Claude Code on the web**.
- **Research preview** — API, limits, והתנהגות יכולים להשתנות.
- **Breaking changes** ב-API יצאו תחת beta headers חדשים בתאריכים; שתי הגרסאות הקודמות ישמרו על backward compatibility.
- **GitHub webhook events** כפופים ל-caps שעתיים לשגרה ולחשבון — אירועים מעבר לקאפ נופלים עד ה-reset.
- בעת מיצוי ה-daily cap, ארגונים עם **extra usage** יכולים להמשיך במטר overage. אחרת — נדחה.

## 5. Use Cases מהתיעוד הרשמי

| Use case | Trigger | מה השגרה עושה |
|----------|---------|-----------------|
| **Backlog maintenance** | Schedule nightly | קוראת issues חדשים, מסמנת labels, מקצה owners, שולחת סיכום ל-Slack |
| **Alert triage** | API (ממערכת monitoring) | שולפת stack trace, מקשרת ל-commits אחרונים, פותחת draft PR עם fix |
| **Bespoke code review** | GitHub `pull_request.opened` | מיישמת checklist של הצוות, משאירה inline comments (security/performance/style) |
| **Deploy verification** | API (מ-CD pipeline) | מריצה smoke checks, סורקת error logs לregressions, פוסטת go/no-go ל-release channel |
| **Docs drift** | Schedule weekly | סורקת PRs שמוזגו, מסמנת docs שמתייחסים ל-APIs ששונו, פותחת update PRs |
| **Library port** | GitHub `pull_request.closed` (merged) | מעבירה את השינוי ל-SDK מקביל בשפה אחרת, פותחת matching PR |

## 6. ההבדל מכלים קרובים

| כלי | היכן רץ | מיועד ל |
|-----|----------|----------|
| **Routines** | ענן Anthropic | משימות אוטונומיות ארוכות-טווח, event-driven, API-driven |
| **`/loop`** | בתוך session CLI פתוח | תזמון מקומי בתוך שיחה חיה |
| **Desktop scheduled tasks** | מכונה מקומית | גישה לקבצים מקומיים |
| **GitHub Actions** | CI של GitHub | Claude כשלב ב-pipeline |

## 7. למה זה משמעותי?

זה צעד גדול לכיוון **"AI כעובד אוטונומי"** — לא chatbot ראקטיבי אלא agent שמריץ עבודה רציפה, עצמאית, ברקע.

- הופך Claude מ**כלי** ל**חבר צוות אסינכרוני**.
- **ללא תשתית מקומית**: אין צורך ב-cron servers, Kubernetes, או process managers.
- מחבר הכל: GitHub + MCP connectors + alerting + CI — תחת prompt אחד.
- **כל פעולה חתומה כ"אתה"** — טוב ל-attribution, אבל דורש זהירות (השגרה יכולה לעשות דברים בשמך).

## 8. אזהרות ו-best practices

- **ה-prompt הוא הכל.** ריצות אוטונומיות — אין הזדמנות לתקן באמצע. ה-prompt חייב להיות מפורט, עם הגדרת "success" ברורה.
- **גישת connectors**: ב-default כל ה-connectors המחוברים נכללים. **הסר connectors שהשגרה לא צריכה** — עיקרון ה-least privilege.
- **Branch pushes**: השאר את `claude/` prefix enforcement פעיל אלא אם יש סיבה מפורשת אחרת.
- **Tokens של API**: שמור ב-secret store של הכלי הקורא (Sentry, PagerDuty וכו'), לא ב-repo.
- **רשת**: ה-environment שולט ברמת גישה לאינטרנט — הצר אותה לצורכי השגרה.
- **Rate limits**: תכנן סביב daily caps, במיוחד ב-GitHub webhooks בריפואים עמוסים.

## 9. קישורים

- 📖 [תיעוד רשמי — Routines](https://code.claude.com/docs/en/routines)
- 🌐 [Claude Code on the web](https://claude.ai/code)
- ⚙️ [נהל שגרות](https://claude.ai/code/routines)
- 🔌 [MCP Connectors](https://code.claude.com/docs/en/mcp)
- 🖥️ [Cloud environment setup](https://code.claude.com/docs/en/claude-code-on-the-web)
- 📰 [9to5Mac — הסיקור](https://9to5mac.com/2026/04/14/anthropic-adds-repeatable-routines-feature-to-claude-code-heres-how-it-works/)
- 📰 [The Decoder — הסיקור](https://the-decoder.com/claude-code-routines-let-ai-fix-bugs-and-review-code-on-autopilot/)

---

*תיעוד שנוצר ב-branch `claude/document-routines-feature-PH2bt` — 14 באפריל 2026.*
