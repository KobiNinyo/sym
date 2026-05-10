# CLAUDE.md

מדריך לעבודה על אפליקציית SYM (ניהול הוצאות משותפות).

## סקירה

אפליקציה בעברית (RTL) למשק בית משותף — בני זוג / שותפי דירה. מאפשרת לעקוב אחרי חיובי אשראי + הוראות קבע, ולחלק את הסכום הכולל בין השותפים בשלוש שיטות (שווה / אחוזים / סכום מוגדר). שליחת חיוב לכל שותף בוואטסאפ.

## ארכיטקטורה

קובץ HTML יחיד עם React 18 דרך CDN. אין build step.

- **[index.html](index.html)** — כל האפליקציה: ספלאש, מסך הבית, modals, drawer.
- **[assets/seed.json](assets/seed.json)** — נתוני ברירת מחדל בטעינה ראשונה (אין localStorage עדיין).

### CDN dependencies
- React 18 + ReactDOM (`unpkg.com/react@18`)
- Babel standalone (`unpkg.com/@babel/standalone`)
- Tailwind (`cdn.tailwindcss.com`)
- SheetJS (`cdn.sheetjs.com/xlsx-0.20.3`)
- Google Fonts: Space Grotesk + JetBrains Mono

### Persistence
`localStorage` keys (`sym:*`):
- `sym:creditCharges` — חיובי אשראי
- `sym:fixedCharges` — הוראות קבע
- `sym:partners` — שותפים (שם, טלפון, אחוז/סכום)
- `sym:splitMode` — `'equal' | 'percent' | 'fixed'`

נשמר אוטומטית בכל שינוי. בטעינה ראשונה (אין כלום ב-localStorage) — נטען seed.json.

### Design tokens
מוגדרים כ-CSS variables ב-`<style>` של `index.html`:
- `--lime: #C7FF3D` (primary accent)
- `--ink: #0A0A0A` (primary dark)
- `--paper: #F5F4EF` (page bg)
- `--negative: #FF6B5A` (חיובים — צבע אדום-וורדי)
- ועוד — לפלטה המלאה ראה את ה-`<style>` ב-index.html.

טיפוגרפיה: כותרות ו-body ב-Space Grotesk, מספרים/קוד ב-JetBrains Mono (`.mono`).

## פיתוח

לפתוח את `index.html` בדפדפן. אין build, אין npm. כל שינוי דורש `Cmd+Shift+R` לרענון hard.

## שפה ולוקאל

- `<html lang="he" dir="rtl">`
- מטבע: ש״ח (`₪`), פורמט עברי `toLocaleString('he-IL')`
- מספרי טלפון לוואטסאפ ב-E.164 (`+972...`); הסטריפ הופך אותם ל-digits-only עבור `wa.me`.

## לא בתוך Phase 1

- מסך שני (היסטוריה / דשבורד) — Phase 2.
- Auth, multi-user cloud sync — בעתיד.
- WhatsApp Business API — נשאר manual `wa.me`.
- בדיקות אוטומטיות — אין runner; בדיקה ידנית בדפדפן.
