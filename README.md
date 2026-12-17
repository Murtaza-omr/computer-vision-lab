# مختبر الرؤية الحاسوبية | Computer Vision Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة ذكاء اصطناعي | AI Engineering

![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20now-brightgreen) ![Stars](https://img.shields.io/github/stars/Murtaza-omr/computer-vision-lab?style=social)

▶️ **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/computer-vision-lab/

مختبر رؤية حاسوبية حقيقي يعمل بالكامل في المتصفح: ارفع صورتك الحقيقية (أو التقط بالكاميرا أو الصقها) وشغّل عليها خوارزميات الرؤية الكلاسيكية الحقيقية — حواف Sobel/Prewitt/Laplacian بالالتفاف، عتبة Otsu التلقائية، تجزئة K-Means الحقيقية (Lloyd + K-Means++)، تمويه غاوسي قابل للفصل، معادلة هيستوغرام، مورفولوجيا (تآكل/تمدد)، عزل قنوات الألوان — مع لوحة تحكم حية (سطوع، تباين σ، إنتروبيا، كثافة حواف، لون غالب، زمن معالجة)، هيستوغرام متحرك RGB، لوحة ألوان بنسب بكسلات فعلية، مقارنة قبل/بعد، تسلسل عمليات، وتنزيل PNG وتقرير JSON. صورتك لا تغادر جهازك أبداً.

A fully real in-browser computer vision lab: upload your real image (or capture from camera / paste) and run classic vision algorithms on it — Sobel/Prewitt/Laplacian convolution edges, automatic Otsu threshold, real K-Means segmentation (Lloyd + K-Means++), separable Gaussian blur, histogram equalization, morphology (erode/dilate), color-channel isolation — with a live dashboard (brightness, contrast σ, entropy, edge density, dominant color, processing time), animated RGB histogram, true-share color palette, before/after compare, operation chaining, PNG download and JSON report. Your image never leaves your device.

## طريقة الاستخدام | How to use

1. ارفع صورة أو اسحبها وأفلتها، أو التقط بالكاميرا، أو الصقها (Ctrl+V)، أو ولّد نمط الاختبار المحلي (مرسوم بالكود ومُعلن كنمط اختبار).
2. اختر عملية من الشبكة وحرّك معاملاتها إن وُجدت — اللوحة والهيستوغرام يتحدثان فوراً من بكسلاتك الفعلية.
3. قارن قبل/بعد بالمنزلق، و«اعتماد النتيجة» يسلّسل العمليات (تمويه ثم حواف مثلاً).
4. راجع تبويب الهيستوغرام والألوان، ثم نزّل النتيجة PNG أو تقرير JSON.
5. اسأل مساعد «صابونة AI» 🔴 عن الخوارزميات أو إحصائيات صورتك الحالية.

1. Upload or drag & drop an image, capture from camera, paste it (Ctrl+V), or generate the local test pattern (drawn by code, labeled as a test pattern).
2. Pick an operation and move its parameters if it has any — dashboard and histogram update instantly from your actual pixels.
3. Compare before/after with the slider; “Use result as new source” chains operations (e.g. blur then edges).
4. Check the Histogram & Colors tab, then download the PNG result or JSON report.
5. Ask the Sabouna AI 🔴 assistant about the algorithms or your current image stats.

## ملاحظات صادقة | Honest notes

- للسرعة تُعالج الصورة بحد أقصى 900 بكسل للضلع الأطول؛ الأبعاد الأصلية تظهر في اللوحة. / For speed, processing is capped at 900px on the longest side; original dimensions are shown on the dashboard.
- كل الحسابات محلية؛ لا تُرفع صورتك لأي خادم. الأسئلة العامة لصابونة فقط تذهب لخادم صابونة. / All computation is local; your image is never uploaded. Only general Sabouna questions go to the Sabouna server.

**الاعتماد / Credit:** المبرمج مرتضى / Programmer Mortada

Keywords: computer vision, image processing, Sobel, Otsu, K-Means segmentation, histogram equalization, morphology, رؤية حاسوبية, معالجة صور, كشف حواف, تجزئة صور
