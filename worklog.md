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
