# White Gold Jewelry – نسخة ثابتة

## الملفات
- `index.html` : الموقع (التصميم والكود)
- `products.json` : المنتجات (الاسم n بالعربي والإنجليزي، الوزن w بالجرام، المصنعية m للجرام – اختياري)
- `prices.json` : أسعار جرام الذهب لكل عيار + تاريخ التحديث `updated`

## الرفع على GitHub Pages
1. ادخلي github.com وأنشئي حساب، ثم New repository (اسمه مثلاً white-gold) واجعليه Public.
2. اضغطي Add file ثم Upload files، وارفعي الملفات الثلاثة (index.html, products.json, prices.json) ثم Commit changes.
3. من Settings ثم Pages: اختاري Source = Deploy from a branch، والفرع main والمجلد /(root)، ثم Save.
4. بعد دقيقة أو اتنين يظهر الرابط: https://USERNAME.github.io/white-gold/
5. للدومين الخاص: في نفس صفحة Pages اكتبي الدومين في Custom domain، وأضيفي عند مزوّد الدومين سجل CNAME يشير إلى USERNAME.github.io

## التعديل اليومي
- **الأسعار:** افتحي prices.json على GitHub، اضغطي القلم (Edit)، غيّري الأرقام والتاريخ، ثم Commit changes. تظهر للزوار خلال دقائق.
- **المنتجات:** نفس الطريقة على products.json (إضافة أو حذف أو تعديل المصنعية).
- ملاحظة: النسخة الثابتة بدون سلة ولا دفع ولا سحب تلقائي للأسعار. دي المرحلة التانية.
