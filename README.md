# יצירת טיוטות Outlook מרובות

כלי קטן שיוצר הודעת Outlook נפרדת לכל נמען, עם אותו נושא, אותו תוכן ואותו קובץ מצורף.
מתאים למשל לשליחת קורות חיים לכמה מקומות, כשכל נמען צריך לקבל הודעה משלו ולא לראות את שאר הנמענים.

הפרויקט בנוי משני חלקים:

| חלק | תיקייה | תפקיד |
|---|---|---|
| ממשק משתמש | [web/](web/) | טופס HTML שבו ממלאים נמענים, נושא, תוכן וקובץ מצורף |
| שרת מקומי | [outlook/LocalOutlookHelper/](outlook/LocalOutlookHelper/) | שרת ASP.NET Core שמקבל את הטופס ופותח הודעות ב־Outlook דרך COM |

## איך זה עובד

1. המשתמש ממלא את הטופס בדפדפן ולוחץ "שלח".
2. הדפדפן שולח בקשת `POST` לכתובת `http://localhost:5001/create-drafts`.
3. השרת שומר את הקובץ המצורף (אם יש) בתיקייה הזמנית של Windows.
4. לכל נמען השרת יוצר הודעה חדשה ב־Outlook ופותח אותה בחלון.
5. הדפדפן מציג כמה הודעות נוצרו.

ההודעות **לא נשלחות אוטומטית**. כל הודעה נפתחת בחלון של Outlook, וצריך לבדוק אותה ולשלוח (או לשמור כטיוטה) ידנית.

## דרישות

- Windows
- Microsoft Outlook (גרסת שולחן עבודה) מותקן ומוגדר עם חשבון דואר
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- דפדפן

## התקנה והרצה

### 1. הפעלת השרת

```powershell
cd outlook/LocalOutlookHelper
dotnet run
```

השרת מאזין תמיד ב־`http://localhost:5001`. הכתובת קבועה בקוד ב־[Program.cs](outlook/LocalOutlookHelper/Program.cs), ולכן הפורטים שב־`launchSettings.json` לא משפיעים עליה.

אפשר גם לפתוח את [outlook/outlook.sln](outlook/outlook.sln) ב־Visual Studio ולהריץ משם.

### 2. פתיחת הממשק

פותחים את [web/index.html](web/index.html) בדפדפן (לחיצה כפולה על הקובץ מספיקה, או דרך Live Server).

### 3. שימוש

1. **נמענים**: כתובות מייל מופרדות בנקודה־פסיק, למשל `a@mail.com; b@mail.com`
2. **נושא**: נושא ההודעה
3. **גוף ההודעה**: התוכן (טקסט רגיל)
4. **קובץ מצורף**: קובץ אחד, לא חובה
5. לוחצים "שלח", ובכל הודעה שנפתחה ב־Outlook בודקים ושולחים.

## ה־API

### `POST /create-drafts`

מקבל `multipart/form-data` עם השדות הבאים:

| שדה | סוג | תיאור |
|---|---|---|
| `to` | טקסט | רשימת נמענים מופרדת ב־`;` |
| `subject` | טקסט | נושא |
| `body` | טקסט | תוכן ההודעה |
| `file` | קובץ | קובץ מצורף, לא חובה. נלקח רק הקובץ הראשון |

תשובה במקרה של הצלחה:

```json
{ "status": "drafts_created", "count": 3 }
```

תשובה במקרה של שגיאה:

```json
{ "status": "error", "count": 0, "message": "..." }
```

## מבנה הפרויקט

```
practicode 3/
├── web/
│   ├── index.html        טופס הקלט
│   ├── script.js         שליחת הטופס לשרת
│   └── style.css         עיצוב
└── outlook/
    ├── outlook.sln
    └── LocalOutlookHelper/
        ├── Program.cs        הגדרת השרת, CORS וה־endpoint
        ├── OutlookHelper.cs  יצירת הודעה ב־Outlook דרך COM
        └── LocalOutlookHelper.csproj
```

## מגבלות ידועות

- עובד רק ב־Windows עם Outlook שולחני. Outlook החדש ו־Outlook באינטרנט לא תומכים ב־COM.
- כל נמען פותח חלון נפרד, כך שעם הרבה נמענים ייפתחו הרבה חלונות.
- אפשר לצרף קובץ אחד בלבד.
- תוכן ההודעה נשלח כטקסט רגיל, בלי עיצוב HTML.
- הקובץ המצורף נשמר בתיקייה הזמנית ולא נמחק אחרי השימוש.
- מדיניות ה־CORS פתוחה לכל מקור. זה סביר לכלי שרץ רק על המחשב המקומי, אבל לא מתאים לשרת שחשוף לרשת.

## טכנולוגיות

- ASP.NET Core 8 (Minimal API)
- Outlook COM Automation
- HTML, CSS, JavaScript (ללא ספריות)
