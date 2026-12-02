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

## גישה לפורטל מהמחשב בטעות
- פקודה (מחשב, בטעות במקום מ-attacker): curl -s -o /dev/null -w "%{http_code} %{content_type}\n" 172.30.77.30
- פלט:
    200 text/html; charset=UTF-8
  השורה שהבקשה השאירה ב-access.log של הפורטל:
    172.30.77.1 ... "GET / HTTP/1.1" 200 1097 "-" "curl/8.5.0"
- מסקנה: הרצתי בטעות curl מהמחשב ולא מעמדת התקיפה. פנייה בשם (http://portal/) נכשלה מהמחשב, אבל פנייה לפי IP הגיעה לפורטל והחזירה 200, ולכן היא נרשמה בלוג מכתובת 172.30.77.1, שהיא המחשב שלי ולא תוקף. בחרתי לא למחוק את השורה מהלוג, כדי לא לפגוע בחקירה של שלב 11 ולא לגעת בראיות, אלא לתייג את הכתובת כדי לסנן אותה אז.
- הצעד הבא: לעבוד רק מ-attacker (172.30.77.5) מכאן והלאה, ובשלב 11 להתעלם מ-172.30.77.1.

## שירות HTTP בפורט 80 בשרתי הטווח
- פקודה (attacker): curl -sS -o /dev/null -w "%{http_code} %{content_type}\n" http://<host>/
  עבור portal, files, legacy, dc
- פלט:
    portal: 200 text/html; charset=UTF-8
    legacy: 200 text/html
    files: curl: (7) Failed to connect to files:80 after 5 ms: Could not connect to server
    dc: curl: (7) Failed to connect to dc:80 after 3 ms: Could not connect to server
- מסקנה: ל-portal ול-legacy יש שרת web בפורט 80. ב-files וב-dc השם מתורגם והחיבור נדחה מיד, כלומר השרתים עונים אבל אין להם HTTP בפורט 80. זה לא אומר אילו שירותים כן רצים עליהם.
- הצעד הבא: לבדוק פורטים אחרים ב-files וב-dc.

## הפורטל: robots.txt
- פקודה (attacker): curl -s http://portal/robots.txt
- פלט:
    User-agent: *
    Disallow: /admin.php
    Disallow: /status.php
- מסקנה: האתר מבקש ממנועי חיפוש לא לסרוק שני דפים, admin.php ו-status.php, ושניהם לא מקושרים מהדף הראשי. זה לא מוכיח שהם קיימים או נגישים.
- הצעד הבא: לבקש את status.php, דף הסטטוס של A1.1. את admin.php לבדוק בהמשך.

## A1.1: דף הסטטוס של הפורטל
- פקודה (attacker): curl -s http://portal/status.php
- פלט:
    {"status":"ok","service":"portal","reference":"EP{...}"}
- פקודה (מחשב): docker compose exec judge rampart submit 'EP{...}'
- פלט:
    Correct: A1.1 - Range is up: portal status page
- מסקנה: status.php נגיש בלי הזדהות ומחזיר JSON עם הדגל בשדה reference, והשופט קיבל אותו.
- הצעד הבא: לבדוק את admin.php, הדף השני שמופיע ב-robots.txt.

## הפורטל: admin.php
- פקודה (attacker): curl -s http://portal/admin.php
- פלט: (ריק)
- מסקנה: admin.php החזיר גוף ריק ולא את דף ה-404 של Apache, כלומר הדף כנראה קיים. עדיין לא ידוע מה קוד התשובה.
- הצעד הבא: לבדוק את הכותרות של admin.php עם curl -sI, כדי לראות את קוד התשובה ואם יש הפניה לדף אחר.