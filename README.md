<div dir="rtl">

# Smart Router: מדריך התחלה

המדריך מהריל של Code Cave על Smart Router של Databricks.
Smart Router שולח כל משימה של סוכן משנה ב-Claude Code למודל שמתאים לה: משימה פשוטה הולכת למודל זול, ומשימה קשה הולכת למודל חזק.
השיחה הראשית נשארת על המודל שבחרתם.

> **לפני שמתחילים:** Smart Router עובד רק דרך Databricks. בלי סביבת עבודה של Databricks (workspace), הוא לא יעבוד לכם.
> Smart Routing עדיין בבטא. המספרים בריל הם מהבדיקה הפנימית של Databricks.

## הדרך הקלה: להדביק לסוכן

תעתיקו את כל הטקסט שבתיבה, ותדביקו אותו ל-Claude Code (או לכל סוכן קוד אחר במחשב שלכם). הסוכן יבדוק מה חסר, יבקש אישור לפני כל התקנה, ויעבור איתכם על כל השלבים. את ההתחברות ל-Databricks אתם עושים בעצמכם.

</div>

```text
Help me set up Databricks Smart Router for Claude Code on this computer. Follow the official Databricks docs: https://docs.databricks.com/aws/en/ai-gateway/coding-agent-quickstart and https://docs.databricks.com/aws/en/ai-gateway/smart-router

Before you install anything, tell me what you will install and wait for my OK.

1. Ask me if I have a Databricks workspace in a Unity Gateway supported region. If I do not, stop and tell me that Smart Router works only through Databricks.
2. Check my Claude Code version with `claude --version`. It must be 2.1.290 or newer. If it is older, tell me how to update it.
3. Check if uv is installed with `uv --version`. If it is not, install it with the official command for my operating system:
   - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
   Then tell me to reopen the terminal if `uv` is still not found.
4. Install the Unity Gateway CLI with `uv tool install unity-gateway`, then check it with `ug --version`.
5. Tell me to run `ug configure` myself in my terminal. It asks me to pick my workspace, sign in, and choose Claude Code. Do not type my password or sign in for me.
6. When I am done, tell me to start Claude Code from my project folder with `ug claude --enable-smart-routing`, and that the Smart Router indicator should show ON.
7. Show me the commands I can use inside the session: `/smart-router usage`, `/smart-router logs`, `/smart-router off`, `/smart-router on`.

If something fails, read the error, check the docs above, and tell me the exact fix. If routing does not turn on, remind me that my Databricks admin must enable Smart Router and give me EXECUTE access to the candidate models. Note that Smart Routing is in Beta.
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
ug configure
```

<div dir="rtl">

הפקודה שואלת שלוש שאלות: תבחרו את סביבת העבודה, תתחברו, ותבחרו את Claude Code ברשימת הסוכנים.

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
