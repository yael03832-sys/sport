<div dir="rtl">

# אפקס ג'ים – אתר לחדר כושר

אתר תדמית רב-עמודי לחדר כושר בוטיק, שנבנה ב-HTML ו-CSS בלבד, בלי ספריות ובלי JavaScript.
האתר מציג את השיעורים, המאמנים, המנויים והגלריה של המקום, ומאפשר להשאיר פרטים ליצירת קשר.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?logo=fontawesome&logoColor=white)

---

## עמודי האתר

| עמוד | קובץ | מה יש בו |
|---|---|---|
| ראשי | `index.html` | סרטון רקע שמתנגן אוטומטית, כותרת פתיחה וכפתורי ניווט |
| שיעורים | `pages/lesson.html` | לוח שיעורים בכרטיסים |
| מאמנים | `pages/teacher.html` | כרטיסי היכרות עם המאמנים |
| מנויים | `pages/menuim.html` | שלוש תוכניות מנוי עם מחירים |
| גלריה | `pages/galeri.html` | גלריית תמונות בפריסת Grid |
| צור קשר | `pages/conect.html` | טופס יצירת קשר (שם, משפחה, דוא״ל, הודעה) |
| אישור שליחה | `pages/conectNow.html` | עמוד שמוצג אחרי שליחת הטופס |

---

## מה מיושם באתר

- **תפריט ניווט עליון** בכל העמודים, עם אייקונים של Font Awesome
- **תפריט נפתח (Dropdown) של שעות פתיחה**, שנבנה ב-CSS בלבד (`:hover`)
- **סרטון רקע** בעמוד הראשי (`autoplay muted loop`)
- **פריסה עם Flexbox ו-Grid**: כרטיסי מנויים, כרטיסי מאמנים וגלריה
- **עיצוב רספונסיבי**: התאמה למסכים קטנים עם `@media (max-width: 768px)`
- **אנימציות מעבר** (`transition`) בריחוף על כפתורים וכרטיסים
- **תמיכה מלאה בעברית**: `lang="he"` ו-`dir="rtl"`
- **ערכת צבעים אחידה**: שחור, ורוד פוקסיה וכסוף, בהתאם ללוגו

---

## מבנה התיקיות

```
sport/
├── index.html          עמוד הבית
├── pages/              שאר עמודי האתר
├── style/sport.css     קובץ העיצוב (אחד לכל האתר)
├── assets/fontawesome/ ספריית האייקונים (מקומית)
├── photo/              תמונות הגלריה והמאמנים
├── logo/               לוגו האתר
└── vidio/              סרטוני הרקע
```

---

## איך מריצים

אין צורך בהתקנה. מורידים את הפרויקט (**Code ← Download ZIP**), פותחים את התיקייה ולוחצים פעמיים על `index.html`.

---

## טכנולוגיות

- HTML5
- CSS3 (Flexbox, Grid, Media Queries, Transitions)
- Font Awesome לאייקונים

</div>
