החל מגרסאות VS Code 1.138+ (ועד לגרסאות סוף 2026), ארכיטקטורת GitHub Copilot עברה ל-Copilot Harness מבוסס Agent Host Protocol (AHP). במקביל, ה-Local Harness הישן הוגדר כ-deprecated ויוסר לחלוטין בפברואר 2027.
להלן הסטנדרט העדכני, ה-Best Practices לכל רכיב, ואיך בודקים שהריפו שלכם עומד בכולם.
1. מה חדש וחשוב בגרסה 1.138+
 * Agent Host Protocol (AHP): ה-agents רצים בתהליך ייעודי נפרד, כך שאפשר להתחבר לאותו session ממספר חלונות VS Code ולשמור על רציפות.
 * Agent Sessions ב-Dev Containers: ניתן להריץ sessions בתוך Dev Container מקומי (chat.agentHost.devContainer.enabled) כדי שה-agent ישתמש בדיוק בכלים ובתלויות של הפרויקט.
 * Automations כברירת מחדל: מופעלות כברירת מחדל (chat.automations.enabled) ותומכות ב-export/import לשיתוף בין חברי צוות.
 * Session Cleanup (Preview): סימון אוטומטי של sessions לא פעילים כ-Done לאחר מיזוג ה-PRs שלהם (chat.agentSessions.archiveNudge.enabled).
2. מבנה התיקיות והרכיבים התקני (Building Blocks)
העיקרון המנחה בסטנדרט החדש הוא הפרדת תפקידים ברורה כדי לחסוך טוקנים ולמנוע התנגשויות:
| רכיב | מיקום תקני בריפו | מתי להשתמש | אופן טעינה |
|---|---|---|---|
| Project Instructions | .github/copilot-instructions.md או AGENTS.md | חוקי פרויקט גלובליים, פקודות הרצה וארכיטקטורה | נטען אוטומטית בכל בקשה |
| Scoped Instructions | .github/instructions/*.instructions.md | כללים ייעודיים לתיקייה/שפה (למשל בדיקות Playwright) | נטען לפי glob / תבנית קבצים |
| Agent Skills | .github/skills/<name>/SKILL.md | תהליכים רב-שלביים חוזרים (כולל סקריפטים ודוגמאות) | לפי צורך או ידנית ב-/command |
| Custom Agents | .github/agents/*.agent.md | תפקיד קבוע עם סט כלים ופורמט פלט מוגדר (כמו Reviewer) | נבחר כ-agent פעיל או כ-subagent |
| Agent Hooks | .github/hooks/*.json | פעולות דטרמיניסטיות באירועי מחזור חיים (כמו Pre-Tool Use) | רץ אוטומטית באירוע המוגדר |
| MCP Servers | .vscode/mcp.json | חיבור לכלים ושירותים חיצוניים | חושף כלים ל-agent לפי צורך |
3. Best Practices קריטיים לכל רכיב
 * Instructions (רזות וממוקדות): כתבו רק כללים שה-agent באמת מפספס באופן חוזר — אל תשכפלו חוקים ש-linters/formatters כבר אוכפים. פצלו כללים ייעודיים (כמו קונבנציות לטסטים) לקבצים תחת .github/instructions/ במקום לנפח את copilot-instructions.md. הימנעו מקובץ AGENTS.md מתחרה אם כבר יש לכם קובץ הוראות ראשי.
 * Skills (שליטה מלאה בטוקנים): לכל skill שנועד להרצה ידנית בלבד (במקום *.prompt.md), ודאו שקיים disable-model-invocation: true ב-frontmatter. אל תסירו את ההגדרה הזו ב-skill צוותי משותף לפני בדיקת ה-description כדי שלא ייטען אוטומטית במשימות לא קשורות.
 * Custom Agents (מינימום הרשאות וכלים): אל תשכפלו את קונבנציות הקוד של הריפו בתוך כל agent — תשאירו אותן ב-instructions. תנו לכל agent רק את הכלים שהוא צריך (למשל, agent ל-Review מקבל רק כלי קריאה וחיפוש, בלי עריכה או טרמינל).
 * Hooks (אבטחה ופורמט Copilot Harness): ב-Copilot harness, הוקים מקבלים JSON ב-stdin ומחזירים אובייקט JSON יחיד ב-stdout (לוגים רגילים רק ל-stderr). אסור לשרשר ארגומנטים לא מאומתים לפקודת shell או לשמור secrets בקונפיגורציה ובלוגים.
 * MCP Servers: לעולם אל תשמרו credentials בטקסט גלוי בתוך .vscode/mcp.json — השתמשו ב-${input:...} או במשתני סביבה.
4. מה כבר Deprecated וחובה לנקות לפני פברואר 2027
 * *.prompt.md (.github/prompts/): נתמך רק ב-Local harness; חובה להמיר ל-Skills.
 * User-defined Tool Sets: לא נתמכים ב-Copilot harness; במקום זאת מגדירים את הכלים הנתמכים ישירות בתוך ה-Custom Agent או דרך Plugin.
 * Custom-Agent Handoffs: נתמכים רק ב-Local harness; להעברת משימות ב-Copilot harness משתמשים ב-Subagents.
 * Local-Format Hooks: הוקים בפורמט הישן לא רצים ב-Copilot harness ודורשים המרה דרך Migrate with Agent.
 * הגדרות מיקום ישנות ב-settings.json: ההגדרות chat.promptFilesLocations, chat.agentSkillsLocations, ו-chat.modeFilesLocations הן deprecated — יש להעביר את הקבצים לתיקיות הטבעיות תחת .github/.
 * Chat Participants: הוחלפו ב-Plugins המשלבים Skills ו-MCP tools.
5. איך לבדוק שהכל בריפו עומד בסטנדרטים (צ'קליסט בדיקה)
 * פתיחת Agent Customizations על ה-Copilot Harness: הריצו Chat: Open Customizations (Ctrl+Shift+P) וודאו שה-Session Target מכוון ל-Copilot (לא Local).
 * איפוס טאב Migrations: ודאו שלא נשארו פריטים ב-Migrations (לא prompts, לא custom locations, ולא Local-format hooks).
 * בדיקת שגיאות ו-Badges: עברו על הטאבים Instructions, Skills, Agents ו-Hooks וודאו שאין שגיאות פרסור ואין תגית Won't run על אף Hook.
 * בדיקת Runtime ב-Session חדש (לא להסתפק בזיהוי קבצים!): העובדה שקובץ מופיע בעורך לא מוכיחה שהמודל אכן מציית לו או שהכלי/hook רץ בפועל. פתחו צ'אט חדש, הריצו משימה מייצגת בלי לחזור על ההוראות בפרומפט, ובדקו:
   * את סעיף References בתשובת Copilot כדי לוודא שה-instructions/skill נטענו.
   * את Agent Debug Logs כדי לאמת בדיוק מה נשלח למודל ואילו כלים הופעלו.
   * את הפלט וה-exit code של ה-Hooks בהרצה ישירה עם event fixture.
רוצה שאכין לך פרומפט Audit מלא להעתקה ל-Copilot שיסרוק אוטומטית את כל .github/ ו-.vscode/ בריפו trade_e2e ויוציא לך דו"ח פערים מול כל הסטנדרטים האלה?
