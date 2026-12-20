# Devis Euroluxe

Calculateur de devis PVC (fenêtres, portes-balcon, coulissantes, impostes, portes) qui envoie le devis directement sur WhatsApp.

**Lien de l'application : https://farfour-bnfq.github.io/devis-euroluxe-pvc/**

---

## الاستعمال

- افتح الرابط في **Chrome** (أندرويد) أو **Safari** (آيفون)، أو أرسله في واتساب واضغط عليه.
- لتثبيته مثل التطبيق: في Chrome اضغط ⋮ ثم **Ajouter à l'écran d'accueil** (وفي Safari: زر المشاركة ثم **Sur l'écran d'accueil**).
- بعد أول فتح يعمل التطبيق **حتى بدون إنترنت**.
- **لا ترسل الملف `index.html` في واتساب**، أرسل **الرابط**. معاينة واتساب لا تشغّل التطبيق.
- الدوفي والإكسسوارات محفوظة في كل هاتف على حدة. لنقل الإكسسوارات إلى هاتف آخر استعمل *Exporter la liste* ثم *Importer*.

## تغيير الأسعار (من الهاتف أو الحاسوب)

1. في هذا المستودع افتح `index.html` ثم اضغط على القلم ✏️ (*Edit*).
2. ابحث عن `TARIFS (modifiables ici)`. كل سطر مقاس واحد:
   ```
   {c:2,m:"120/200",w:120,h:200,p:[null,29000,27000,null,null]},
   ```
   ترتيب الأسعار في `p`: `[بدون زجاج, STOPSOL, TRANSPARENT, DOUBLE VITRAGE STOP SOL, DOUBLE VITRAGE TRANSPARENT]`.
   `null` تعني أن هذا النوع غير متوفر.
3. قيمة **Sans rideau** في السطر: `const SANS_RIDEAU=3000;`
4. اضغط **Commit changes**. يظهر السعر الجديد على الرابط بعد دقيقة إلى دقيقتين تقريبًا.

⚠️ احذر من حذف فاصلة `,` أو قوس عند التعديل. إذا ظهر شريط أحمر «Erreur» في التطبيق، ارجع إلى النسخة السابقة من *History*.

## الملفات

| الملف | الدور |
|---|---|
| `index.html` | التطبيق كاملًا (الأسعار في الأعلى) |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | أيقونة التطبيق في الشاشة الرئيسية |
| `sw.js` | العمل بدون إنترنت (يأخذ دائمًا آخر نسخة عند وجود الشبكة) |
