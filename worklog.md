## שמות הרשת מעמדת התקיפה
- פקודה (attacker): getent hosts portal files legacy dc judge; echo "exit=$?"
- פלט:
    172.30.77.30    portal
    ...
    172.30.77.10    dc
    exit=2
- מסקנה: ארבעה שמות מתורגמים לכתובות ב-172.30.77.0/24, ל-judge אין כתובת ברשת.
- הצעד הבא: לבדוק אילו דפים הפורטל מגיש, ולהתחיל ב-A1.1.

## הפורטל: דף קיים מול דף שלא קיים
- פקודה (attacker): curl -sS -o /dev/null -w "%{http_code} %{content_type}\n" http://portal/
  ו-curl -s -o /dev/null -w "%{http_code} %{content_type}\n" http://portal/no-such-page
- פלט:
    200 text/html; charset=UTF-8
    404 text/html; charset=iso-8859-1
- מסקנה: לפי הקידוד, הדף הראשי מחזיר 200, וכתובת שאינה קיימת מחזירה 404 עם קידוד אחר, זה רומז שדף השגיאה בא מ-Apache ולא מקוד האתר.
- הצעד הבא: לבדוק בכותרות התשובה מי מייצר כל אחת מהתשובות.

## הפורטל: מי מייצר את התשובה
- פקודה (attacker): curl -sI http://portal/ ו-curl -sI http://portal/no-such-page
- פלט:
    /:              200 OK, Server: Apache/2.4.71, X-Powered-By: PHP/8.3.37, Set-Cookie: PHPSESSID=...
    /no-such-page:  404 Not Found, Server: Apache/2.4.71, ...
- מסקנה: את שתי התשובות שולח Apache, אבל רק הדף הראשי עבר דרך PHP. ב-404 אין X-Powered-By ואין עוגייה, כלומר Apache ייצר את דף השגיאה בעצמו.
- הצעד הבא: למצוא את דף הסטטוס של A1.1. לפי הכיוון במשימה, אין אליו קישור מהדף הראשי, ולכן מתחילים מהקובץ שבו האתר מבקש ממנועי חיפוש לא לסרוק דפים (/robots.txt).
