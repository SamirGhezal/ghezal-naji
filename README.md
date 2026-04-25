# Ghazal Portfolio | غزال - أنيس سمير ناجي

هذا هو الملف التعريفي لمشروع معرض أعمال "أنيس سمير ناجي" الملقب بـ **غزال**.

## 📁 هيكل المشروع النهائي
```text
ghazal-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   └── modules/
│       ├── particles.js
│       ├── sections.js
│       └── wasm-loader.js
├── cpp/
│   ├── main.cpp
│   └── Makefile
├── assets/
│   └── kill.png
└── README.md
```

## 🚀 تعليمات الرفع إلى GitHub Pages

لرفع موقعك بنجاح وجعله متاحاً للجميع، اتبع الخطوات التالية:

### 1. إنشاء مستودع جديد على GitHub
*   ادخل إلى حسابك في [GitHub](https://github.com).
*   اضغط على زر **New** لإنشاء مستودع جديد.
*   سمّ المستودع باسم `ghazal-portfolio`.
*   تأكد من اختيار **Public** ثم اضغط **Create repository**.

### 2. رفع الملفات باستخدام Git (أو الرفع اليدوي)
إذا كان لديك Git مثبت على جهازك:
```bash
git init
git add .
git commit -m "الإصدار النهائي لموقع غزال"
git branch -M main
git remote add origin https://github.com/USERNAME/ghazal-portfolio.git  # استبدل USERNAME باسم مستخدمك
git push -u origin main
```
*أو يمكنك ببساطة سحب وإفلات الملفات مباشرة في صفحة المستودع على متصفحك.*

### 3. تفعيل GitHub Pages
*   في صفحة المستودع على GitHub، اذهب إلى تبويب **Settings**.
*   من القائمة الجانبية، اختر **Pages**.
*   تحت قسم **Build and deployment**، تأكد من اختيار `Deploy from a branch`.
*   في قسم **Branch**، اختر `main` (أو المجلد الرئيسي `/root`) ثم اضغط **Save**.
*   انتظر دقيقتين، وستظهر لك رسالة "Your site is live at..." مع رابط الموقع.

---
**تم التطوير بواسطة: غزال (أنيس سمير ناجي)**
**2024**
