# Periodly

אפליקציית אנדרואיד (Google Play, חבילה `com.periodly.mahzor`) שמציגה את החודש בארבעה שלבים ברורים ומראה באיזה שלב נמצאים היום. מזינים תאריך מקווה אחד ואורך מחזור, והאפליקציה מחשבת את השאר ומציגה תחזית בלוח שנה.

- כל הנתונים שמוזנים נשמרים על המכשיר בלבד.
- כל הפרופילים חינמיים וללא הגבלה. אין מנויים ואין רכישות באפליקציה.
- עברית (RTL) ואנגלית. עובדת בלי אינטרנט.

## מבנה הפרויקט

| נתיב | תפקיד |
|---|---|
| `index.html` | כל האפליקציה (HTML, CSS ו-JS) |
| `sw.js`, `manifest.webmanifest` | גרסת הווב (PWA) בלבד. בתוך אפליקציית אנדרואיד ה-Service Worker מבוטל |
| `privacy.html` | מדיניות הפרטיות שמקושרת מדף האפליקציה ב-Play |
| `native/` | פרויקט Capacitor ואנדרואיד (`native/android`) |
| `native/store-assets/` | טקסטים וגרפיקה לדף החנות, הצהרות Play Console והגדרת המנויים |

## בנייה לאנדרואיד

דרישות: Node.js, JDK 17 ומעלה, Android SDK.

```bash
cd native
npm install
mkdir -p www
npm run sync          # מעתיק את קבצי הווב ל-www ומריץ cap sync
cd android
./gradlew bundleRelease   # מפיק app-release.aab
```

חתימה: יוצרים את `native/android/keystore.properties` עם `storeFile`, `storePassword`, `keyAlias` ו-`keyPassword`. הקובץ וה-keystore לא נכנסים ל-git, ואסור להעלות אותם. שומרים גיבוי של ה-keystore. בלעדיו אי אפשר לעדכן את האפליקציה.

## עדכון גרסה (בכל העלאה ל-Play)

1. מעלים את `versionCode` ב-`native/android/app/build.gradle` (חייב להיות גבוה מהגרסה האחרונה שהועלתה) ומעדכנים את `versionName`.
2. מעלים את `CACHE` ב-`sw.js` (לדוגמה `mad-ruach-v10`) כדי שגם משתמשי הווב יקבלו את הגרסה החדשה.
3. `npm run sync`, ואז `./gradlew bundleRelease`, והעלאת ה-AAB ל-Play Console.

## מנויים

הוסרו מגרסת הווב. קוד הרכישות בתיקיית `native/` לא עודכן ואינו בשימוש כרגע.

## בדיקות לפני העלאה

הרשימה המלאה (Happy Path, קלט שגוי, רכישות, הרשאות, מכשירים): `native/store-assets/qa-checklist-he.md`.

## מסמכי החנות

| קובץ | תוכן |
|---|---|
| `native/store-assets/listing-he.md` | שם, תיאור קצר ותיאור מלא |
| `native/store-assets/data-safety-he.md` | תשובות לטופס Data safety |
| `native/store-assets/content-rating-he.md` | שאלון דירוג תוכן |
| `native/store-assets/iap-setup-he.md` | הגדרת מנויים ב-Play Console וב-RevenueCat |
| `native/store-assets/release-checklist-he.md` | דרישות Play לפני Production, כולל בדיקה סגורה והצהרת Health apps |

## הרצה מקומית (ווב)

```bash
python3 -m http.server 8765   # ואז לפתוח http://localhost:8765/index.html
```
