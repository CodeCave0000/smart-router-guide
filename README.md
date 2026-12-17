<div dir="rtl">

# Smart Router: מדריך התחלה

המדריך מהריל של Code Cave על Smart Router של Databricks.
Smart Router שולח כל משימה של סוכן משנה ב-Claude Code למודל שמתאים לה: משימה פשוטה הולכת למודל זול, ומשימה קשה הולכת למודל חזק.
השיחה הראשית נשארת על המודל שבחרתם.

> **לפני שמתחילים:** Smart Router עובד רק דרך Databricks. בלי סביבת עבודה של Databricks (workspace), הוא לא יעבוד לכם.
> Smart Routing עדיין בבטא. המספרים בריל הם מהבדיקה הפנימית של Databricks.

## הדרך הקלה: להדביק לסוכן

תעתיקו את כל הטקסט שבתיבה, ותדביקו אותו ל-Claude Code (או לכל סוכן קוד אחר במחשב שלכם). הסוכן בודק מה חסר, מתקין לבד את uv ואת ug, ומעדכן את Claude Code אם צריך. הוא עוצר רק פעם אחת: כשצריך להתחבר ל-Databricks. את זה אתם עושים בעצמכם, בדפדפן. בסוף הוא אומר לכם בדיוק מה הותקן.

</div>

```text
Set up Databricks Smart Router for Claude Code on this computer, doing as much of it yourself as you can. Follow the official Databricks docs: https://docs.databricks.com/aws/en/ai-gateway/coding-agent-quickstart and https://docs.databricks.com/aws/en/ai-gateway/smart-router

I am asking you to install what is missing, so you do not need to ask before each step. Stop only where I must act myself (signing in), and at the end tell me in a short list what you installed or changed.

1. Ask me one question first: do I have a Databricks workspace in a Unity Gateway supported region, and what is its URL? If I do not have one, stop and tell me that Smart Router works only through Databricks.
2. Run `claude --version`. It must be 2.1.290 or newer. If it is older, run `claude update`, then check again.
3. Run `uv --version`. If uv is missing, install it with the official command for my operating system:
   - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
   If `uv` is still not found in this session, call it by its full path: `~/.local/bin/uv` (Windows: `%USERPROFILE%\.local\bin\uv.exe`).
4. If `ug --version` already works, run `ug upgrade`. If not, run `uv tool install unity-gateway` (it gets a suitable Python by itself; if it fails on the Python version, run `uv python install 3.12` and try again). Then check with `ug --version` (full path if needed: `~/.local/bin/ug`, Windows: `%USERPROFILE%\.local\bin\ug.exe`).
5. Signing in is the one step I do. Tell me to open a terminal and run `ug configure --agents claude`, pick my workspace, and sign in in the browser. Never type my password or sign in for me. Wait until I say I am done.
6. Check that it worked with `ug usage`. If it reports an error, read it, check the docs above, and fix what you can.
7. Tell me to close this session, open a terminal in my project folder, and start Claude Code with `ug claude --enable-smart-routing`. The Smart Router indicator should show ON.
8. Show me the commands I can use inside that session: `/smart-router usage`, `/smart-router logs`, `/smart-router off`, `/smart-router on`.

If routing does not turn on, tell me that my Databricks admin must enable Smart Router and give me EXECUTE access to every candidate model, and that I can open `/smart-router logs` to see why. Note that Smart Routing is in Beta.
```

<div dir="rtl">

רוצים לעשות את זה ידנית? השלבים כאן למטה.

## מה צריך

1. סביבת עבודה (workspace) של Databricks, באזור ש-Unity Gateway תומך בו.
2. הרשאת כניסה לסביבת העבודה (Workspace access או Consumer access).
3. Claude Code בגרסה 2.1.290 ומעלה.
4. Python בגרסה 3.12 ומעלה, ו-`uv` (כלי ההתקנה של Python).
5. הרשאת `EXECUTE` על כל המודלים ש-Smart Router יכול לבחור. את זה נותן מנהל המערכת (ראו בסוף המדריך).

## שלב 1: לבדוק ש-uv מותקן

</div>

```bash
uv --version
```

<div dir="rtl">

אם קיבלתם `command not found`, תתקינו את uv:

</div>

macOS / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

<div dir="rtl">

אחרי ההתקנה, תסגרו את הטרמינל, תפתחו אותו מחדש, ותריצו שוב `uv --version`.

## שלב 2: להתקין את ug (הכלי של Unity Gateway)

</div>

```bash
uv tool install unity-gateway
ug --version
```

<div dir="rtl">

## שלב 3: להתחבר לסביבת העבודה

</div>

```bash
ug configure --agents claude
```

<div dir="rtl">

תבחרו את סביבת העבודה ותתחברו. בזכות `--agents claude`, הפקודה מגדירה ישר את Claude Code, בלי רשימת בחירה.
כבר התקנתם את ug בעבר? תריצו קודם `ug upgrade`.

## שלב 4: להפעיל את Claude Code עם Smart Router

תפתחו טרמינל בתיקייה של הפרויקט, ותריצו:

</div>

```bash
ug claude --enable-smart-routing
```

<div dir="rtl">

אם מנהל המערכת כבר הפעיל את Smart Router לכולם, מספיק `ug claude`.

## שלב 5: לעבוד כרגיל

כשהסימון של Smart Router מראה **ON**, תכתבו את המשימה כמו תמיד.
Smart Router בוחר לבד את המודל לכל סוכן משנה.

## פקודות בתוך Claude Code

| פקודה | מה היא עושה |
|---|---|
| `/smart-router usage` | מראה כמה חסכתם ובאילו מודלים השתמשתם |
| `/smart-router logs` | מראה את ההחלטות של ה-Router. לפרטים על החלטה אחת: `/smart-router logs --id <ID>` |
| `/smart-router off` | מכבה את Smart Router בשיחה הזו |
| `/smart-router on` | מדליק אותו שוב |
| `/model` | מחליף את המודל של השיחה הראשית. Smart Router נשאר דולק |

כדי לפתוח שיחה עם Smart Router כבוי: `ug claude --disable-smart-routing`.

> **שימו לב:** החיסכון ב-`usage` הוא הערכה. Databricks משווים את המחיר לפי מחירון מול אותן בקשות על Claude Opus 5.5. אם המודל הבסיסי זול יותר, החיסכון יכול לצאת שלילי.

## אם Smart Router לא נדלק

1. תפתחו שיחה חדשה עם `ug claude --enable-smart-routing`.
2. אם הסימון מראה OFF עם אזהרה, תבדקו את `/smart-router logs`, ואז תריצו `/smart-router on`.

## למנהלי מערכת

1. ב-Databricks: **Unity Gateway > Govern > Agent configuration**, ואז **Edit configuration**.
2. תשנו את `smart_routing.enabled` ל-`true` אצל Claude Code, ותלחצו **Save**.
3. את המודלים ש-Smart Router יכול לבחור מגדירים ב-`models.sources`.
4. תנו לכל המפתחים הרשאת `EXECUTE` על כל המודלים האלה.
5. המפתחים מריצים שוב `ug configure`, ואז `ug claude`.

## מקורות

- [Use Smart Router for coding agents](https://docs.databricks.com/aws/en/ai-gateway/smart-router)
- [Get started with coding agents](https://docs.databricks.com/aws/en/ai-gateway/coding-agent-quickstart)
- [Manage Smart Router](https://docs.databricks.com/aws/en/ai-gateway/coding-agent-configure-smart-routing)
- [How we cut our coding agent costs 50%](https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router) (הבלוג של Databricks, תשעה בדצמבר 2026)

נבדק מול התיעוד של Databricks ב-17 בדצמבר 2026.

</div>
