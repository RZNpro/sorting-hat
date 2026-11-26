<div align="center">

<img src="Screenshots/header.jpg" alt="The Sorting Hat — an interactive sorting experience for the Apple Developer Academy" width="100%">

# قبعة الاختيار · The Sorting Hat

**اكتشف منزلك، وابدأ رحلتك السحرية.** · **Discover your house, and begin your magical journey.**

[**جرّب التجربة · Try the experience**](https://appllee-witches-academy3.netlify.app) &nbsp;·&nbsp; [**ملف رزان · Razan’s portfolio**](https://rznpro.github.io/razan-portfolio/project.html?p=sorting-hat)

</div>

---

<div dir="rtl">

## عن التجربة

«قبعة الاختيار» تجربة تفاعلية صُمّمت لفعالية في أكاديمية Apple للمطوّرين. تقف الزائرة أمام الآيباد، فتتعرّف الكاميرا على رأسها وتضع عليه قبعة سحرية، ثم تفرزها إلى واحد من خمسة منازل يمثّل كلٌّ منها مجالًا من مجالات التعلّم في الأكاديمية، وتكشف لقبها في فيديو وصحيفة قابلين للمشاركة.

صُمّمت التجربة وطُوّرت كاملةً، من الفكرة والهوية البصرية إلى البرمجة، وتعمل على الآيباد والحاسوب دون أي اتصال بالإنترنت.

## المميزات

- **تتبّع الوجه بالكاميرا:** تستقر القبعة على رأس الزائرة وتتحرك معها لحظيًا.
- **طريقتان للفرز:** خمسة أسئلة سريعة، أو «اتبعي القدر» لتختار القبعة المنزل فورًا.
- **خمسة منازل** لكلٍّ منها شعار وشعار نصّي ولقب خاص.
- **لحظة الكشف:** فيديو قصير بالصوت (نحو عشر ثوانٍ)، وصحيفة بلقب الزائرة وصورتها قابلة للحفظ والمشاركة.
- **عربي وإنجليزي** بخطوط مناسبة لكل لغة، وتعمل عموديًا وأفقيًا.
- **دون إنترنت:** كل المكتبات والخطوط ونموذج تتبّع الوجه محفوظة داخل المشروع.
- **الخصوصية أولًا:** لا تُرسَل أي صورة أو فيديو خارج الجهاز، وتُحذف تلقائيًا عند انتهاء الجلسة.
- **إعدادات للمشرفة:** محمية برمز تُخلط أرقام لوحته في كل مرة، مع خيار رسوم دخول اختيارية ورابط دفع يتحوّل إلى رمز QR.
- **وضع الكشك:** يمكن تثبيتها على الشاشة الرئيسية للآيباد وتشغيلها مع «الوصول الموجَّه».

## المنازل الخمسة

| المنزل | المجال | الشعار |
|---|---|---|
| جناح السرعة | البرمجة وتطوير التطبيقات | من الفكرة إلى الانطلاق |
| ريشة الإبداع | تصميم تجربة المستخدم والواجهات | الجمال له غاية |
| عرين القيادة | الأعمال وريادة الأعمال | الرؤية تصنع المستقبل |
| ناسجو الشبكة | الذكاء الاصطناعي | كل شيء مترابط |
| صنّاع الصدى | التسويق والتواصل | لكل فكرة صوت |

## لقطات الشاشة

<img src="Screenshots/screens.jpg" alt="الشاشة الرئيسية، شاشة الموافقة على الكاميرا، المنازل الخمسة، والواجهة الإنجليزية" width="100%">

## التقنيات

- **HTML وCSS وJavaScript** في صفحة واحدة، دون أي خطوة بناء.
- **MediaPipe Face Landmarker** لتتبّع الوجه على الجهاز نفسه (WebAssembly).
- **Canvas وMediaRecorder** لتركيب القبعة وتسجيل فيديو الكشف.
- **خطوط محلية:** Aref Ruqaa وAmiri للعربية، وCinzel للإنجليزية.

## التشغيل

تحتاج الكاميرا إلى اتصال آمن (https)؛ لذا انشر المجلد كاملًا على أي استضافة ثابتة، أو شغّله محليًا:

```bash
python3 -m http.server 8000
```

ثم افتح `http://localhost:8000`.

</div>

---

## About (English)

**The Sorting Hat** is an interactive experience designed for an event at the Apple Developer Academy. A visitor stands in front of an iPad; the camera finds their head and places a magical hat on it, then sorts them into one of five houses — each representing a learning track at the Academy — and reveals their title in a shareable video and scroll.

It was designed and built end to end, from the concept and visual identity to the code, and runs on iPad and computer with no internet connection.

## Features

- **Camera face tracking** — the hat sits on the visitor’s head and follows it in real time.
- **Two ways to be sorted** — five quick questions, or “follow fate” and let the hat choose at once.
- **Five houses**, each with its own crest, motto and title.
- **The reveal** — a short video with sound (about ten seconds) and a scroll with the visitor’s title, ready to save and share.
- **Arabic & English**, with a typeface suited to each, in portrait and landscape.
- **Fully offline** — every library, font and the face-tracking model are bundled in the project.
- **Privacy first** — no photo or video ever leaves the device; everything is deleted when the session ends.
- **Supervisor settings** — protected by a PIN pad that shuffles its digits every time, with an optional entry fee and a payment link shown as a QR code.
- **Kiosk mode** — add it to the iPad’s home screen and run it with Guided Access.

## The Five Houses

| House | Track | Motto |
|---|---|---|
| Swiftwing | Swift programming & app development | From Thought to Flight |
| Peacock | UX/UI design | Beauty with Purpose |
| Lioncrest | Business & entrepreneurship | Vision Shapes the Future |
| Webweaver | Artificial intelligence | Everything Is Connected |
| Echo Makers | Marketing & communication | Every Idea Has a Voice |

## Screenshots

<img src="Screenshots/screens.jpg" alt="Home screen, camera consent, the five houses, and the English interface" width="100%">

## Technologies

- **HTML, CSS and JavaScript** in a single page — no build step.
- **MediaPipe Face Landmarker** for on-device face tracking (WebAssembly).
- **Canvas & MediaRecorder** to compose the hat and record the reveal video.
- **Local fonts** — Aref Ruqaa and Amiri for Arabic, Cinzel for English.

## Running it

The camera needs a secure connection (https), so deploy the whole folder to any static host, or run it locally:

```bash
python3 -m http.server 8000
```

then open `http://localhost:8000`.

## Credits

MediaPipe © Google, Apache License 2.0. Fonts under the SIL Open Font License (licences included in `fonts/`).

<sub>© Razan Al-Awadh</sub>
