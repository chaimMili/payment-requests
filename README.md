# דרישות תשלום – אפליקציה (PWA)

כלי להפקת דרישות תשלום חודשיות לפי מעון. עובד כאתר סטטי ב־GitHub Pages ואפשר להתקין אותו על הטלפון.

## פריסה ל־GitHub Pages
1. צור ריפו חדש בשם `payment-requests` (אפשר ציבורי, אין בו מידע אישי, רק קוד).
2. מתוך התיקייה הזו:
   ```bash
   git init
   git add .
   git commit -m "first version"
   git branch -M main
   git remote add origin https://github.com/<USER>/payment-requests.git
   git push -u origin main
   ```
3. בריפו ב־GitHub: Settings ← Pages ← Source: **Deploy from a branch** ← Branch: `main` / `(root)` ← Save.
4. אחרי כדקה האתר יעלה בכתובת `https://<USER>.github.io/payment-requests/`.

## התקנה בטלפון
- אנדרואיד (Chrome): תפריט ← "התקן אפליקציה" / "הוסף למסך הבית".
- אייפון (Safari): שיתוף ← "הוסף למסך הבית".

## עדכון גרסה
מחליפים את `index.html`, עושים commit ו־push. כדי שהשינוי יגיע לטלפונים, אפשר להעלות את `V` בקובץ `sw.js` (למשל `dp-v3`).

## שמירת ההגדרות ב־GitHub
ראה `../payment-requests-data/README.md`.
