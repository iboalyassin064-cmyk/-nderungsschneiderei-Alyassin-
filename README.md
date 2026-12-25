
<!DOCTYPE html>
<html lang="de" dir="ltr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Änderungsschneiderei Alyassin in Saarlouis-Roden – professionelle Änderungen, Reparaturen und Anpassungen.">
  <meta name="theme-color" content="#0f172a">

  <title>Änderungsschneiderei Alyassin | Saarlouis-Roden</title>

  <script src="https://cdn.tailwindcss.com"></script>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">

  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

  <style>
    :root {
      --gold: #d69a32;
      --navy: #101b2d;
    }

    body {
      font-family: "DM Sans", sans-serif;
    }

    html[dir="rtl"] body {
      font-family: "Tajawal", sans-serif;
    }

    .gold {
      color: var(--gold);
    }

    .gold-bg {
      background: var(--gold);
    }

    .hero-pattern {
      background:
        radial-gradient(circle at 15% 20%, rgba(214,154,50,.18), transparent 28%),
        radial-gradient(circle at 85% 75%, rgba(214,154,50,.12), transparent 30%),
        var(--navy);
    }

    .social-link {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: #243247;
      color: white;
      transition: .2s;
    }

    .social-link:hover {
      background: var(--gold);
      transform: translateY(-2px);
    }

    [dir="rtl"] .nav-links {
      direction: rtl;
    }
  </style>
</head>

<body class="bg-slate-50 text-slate-800">

<!-- HEADER -->

<header class="sticky top-0 z-50 bg-white/95 backdrop-blur shadow-sm">

  <div class="mx-auto flex max-w-7xl flex-wrap items-center justify-between gap-4 px-4 py-4">

    <a href="#home" class="flex items-center gap-3">

      <span class="flex h-12 w-12 items-center justify-center rounded-xl bg-amber-100 text-2xl text-amber-700">
        <i class="fa-solid fa-scissors"></i>
      </span>

      <span>
        <span class="block text-xl font-extrabold text-slate-900">
          Alyassin
        </span>

        <span class="block text-xs font-bold tracking-widest text-amber-700">
          ÄNDERUNGSSCHNEIDEREI
        </span>
      </span>

    </a>

    <nav class="nav-links flex flex-wrap items-center gap-x-5 gap-y-2 text-sm font-semibold text-slate-700">

      <a href="#about" data-i18n="navAbout">Über uns</a>

      <a href="#services" data-i18n="navServices">Leistungen</a>

      <a href="#hours" data-i18n="navHours">Öffnungszeiten</a>

      <a href="#contact" data-i18n="navContact">Kontakt</a>

    </nav>

    <div class="flex items-center gap-2">

      <select id="language" class="rounded-lg border border-slate-200 bg-white px-3 py-2 text-sm font-semibold">

        <option value="de">Deutsch</option>

        <option value="ar">العربية</option>

        <option value="en">English</option>

      </select>

      <a href="tel:+491791172056"
         class="rounded-lg bg-amber-600 px-4 py-2 text-sm font-bold text-white">

        <i class="fa-solid fa-phone"></i>

        <span data-i18n="call">Anrufen</span>

      </a>

    </div>

  </div>

</header>


<!-- HERO -->

<main>

<section id="home" class="hero-pattern px-4 py-24 text-center text-white md:py-32">

  <div class="mx-auto max-w-4xl">

    <div class="mb-6 inline-flex items-center gap-2 rounded-full border border-amber-400/40 bg-amber-400/10 px-4 py-2 text-sm font-semibold text-amber-300">

      <i class="fa-solid fa-star"></i>

      <span data-i18n="ratingBadge">
        5,0 / 5 – Top-Bewertung in Saarlouis
      </span>

    </div>

    <p class="mb-3 text-sm font-bold uppercase tracking-widest text-amber-300"
       data-i18n="heroEyebrow">

      Änderungsschneiderei Alyassin

    </p>

    <h1 class="mb-6 text-4xl font-extrabold md:text-6xl"
        data-i18n="heroTitle">

      Perfekte Passform. Sorgfältige Handarbeit.

    </h1>

    <p class="mx-auto mb-9 max-w-3xl text-lg leading-8 text-slate-200"
       data-i18n="heroText">

      Ihre Änderungsschneiderei in Saarlouis-Roden.
      Wir passen Ihre Kleidung sorgfältig an und kümmern uns
      um Reparaturen und individuelle Änderungswünsche.

    </p>

    <div class="flex flex-wrap justify-center gap-3">

      <a href="https://www.google.com/maps/search/?api=1&query=Lindenstraße+85%2C+66740+Saarlouis-Roden"
         target="_blank"
         rel="noopener noreferrer"
         class="rounded-xl bg-amber-600 px-6 py-3 font-bold text-white">

        <i class="fa-solid fa-map-location-dot"></i>

        <span data-i18n="directions">
          Route auf Google Maps
        </span>

      </a>

      <a href="tel:+491791172056"
         class="rounded-xl border border-white/30 bg-white/10 px-6 py-3 font-bold text-white">

        <i class="fa-solid fa-phone"></i>

        <span data-i18n="callNow">
          Jetzt anrufen
        </span>

      </a>

      <a href="https://wa.me/491791172056"
         target="_blank"
         rel="noopener noreferrer"
         class="rounded-xl bg-green-600 px-6 py-3 font-bold text-white hover:bg-green-700">

        <i class="fa-brands fa-whatsapp"></i>

        <span data-i18n="whatsapp">
          WhatsApp
        </span>

      </a>

    </div>

  </div>

</section>


<!-- INFO CARDS -->

<section class="relative z-10 mx-auto -mt-10 grid max-w-7xl grid-cols-1 gap-5 px-4 md:grid-cols-3">

  <article class="rounded-2xl border-t-4 border-amber-500 bg-white p-6 shadow-lg">

    <i class="fa-solid fa-location-dot mb-3 text-2xl text-amber-600"></i>

    <h2 class="mb-2 text-lg font-bold" data-i18n="addressTitle">
      Adresse
    </h2>

    <p class="leading-7 text-slate-600">
      Lindenstraße 85<br>
      66740 Saarlouis-Roden
    </p>

  </article>


  <article id="hours" class="rounded-2xl border-t-4 border-amber-500 bg-white p-6 shadow-lg">

    <i class="fa-regular fa-clock mb-3 text-2xl text-amber-600"></i>

    <h2 class="mb-2 text-lg font-bold" data-i18n="hoursTitle">
      Öffnungszeiten
    </h2>

    <p class="leading-7 text-slate-600" data-i18n="hoursText">
      Mo.–Fr.: 08:30–18:30 Uhr<br>
      Sa.: 08:30–15:00 Uhr<br>
      So.: Geschlossen
    </p>

  </article>


  <article class="rounded-2xl border-t-4 border-amber-500 bg-white p-6 shadow-lg">

    <i class="fa-solid fa-award mb-3 text-2xl text-amber-600"></i>

    <h2 class="mb-2 text-lg font-bold" data-i18n="qualityTitle">
      Qualität & Service
    </h2>

    <p class="leading-7 text-slate-600" data-i18n="qualityText">
      Sorgfältige Verarbeitung, freundlicher Service und zuverlässige Ausführung.
    </p>

  </article>

</section>


<!-- ABOUT -->

<section id="about" class="mx-auto max-w-5xl px-4 py-20">

  <div class="rounded-3xl border border-slate-100 bg-white p-8 text-center shadow-sm md:p-12">

    <p class="mb-3 text-sm font-bold uppercase tracking-widest text-amber-700"
       data-i18n="aboutEyebrow">

      Über unseren Betrieb

    </p>

    <h2 class="mb-5 text-3xl font-extrabold text-slate-900"
        data-i18n="aboutTitle">

      Änderungsschneiderei Alyassin in Saarlouis

    </h2>

    <div class="mx-auto mb-6 h-1 w-16 rounded bg-amber-500"></div>

    <p class="text-lg leading-8 text-slate-600"
       data-i18n="aboutText">

      Willkommen bei der Änderungsschneiderei Alyassin in Saarlouis-Roden!
      Wir kümmern uns um Änderungen, Reparaturen und individuelle
      Anpassungen Ihrer Kleidungsstücke. Unser Anspruch sind sorgfältige
      Handarbeit, eine saubere Verarbeitung und ein freundlicher Service.

    </p>

  </div>

</section>


<!-- SERVICES -->

<section id="services" class="bg-slate-100 px-4 py-20">

  <div class="mx-auto max-w-7xl">

    <div class="mb-12 text-center">

      <p class="mb-2 text-sm font-bold uppercase tracking-widest text-amber-700"
         data-i18n="servicesEyebrow">

        Was wir anbieten

      </p>

      <h2 class="text-3xl font-extrabold text-slate-900"
          data-i18n="servicesTitle">

        Unsere Leistungen

      </h2>

      <div class="mx-auto mt-4 h-1 w-16 rounded bg-amber-500"></div>

    </div>


    <div class="grid gap-6 md:grid-cols-3">

      <article class="rounded-2xl bg-white p-8 text-center shadow-sm">

        <i class="fa-solid fa-shirt mb-5 text-4xl text-amber-600"></i>

        <h3 class="mb-3 text-xl font-bold"
            data-i18n="service1Title">

          Kleidungsänderungen

        </h3>

        <p class="leading-7 text-slate-600"
           data-i18n="service1Text">

          Kürzen, enger oder weiter machen – zum Beispiel bei Hosen,
          Jeans, Hemden, Jacken und Mänteln.

        </p>

      </article>


      <article class="rounded-2xl bg-white p-8 text-center shadow-sm">

        <i class="fa-solid fa-scissors mb-5 text-4xl text-amber-600"></i>

        <h3 class="mb-3 text-xl font-bold"
            data-i18n="service2Title">

          Reißverschlüsse & Reparaturen

        </h3>

        <p class="leading-7 text-slate-600"
           data-i18n="service2Text">

          Austausch defekter Reißverschlüsse sowie Reparatur
          von Nähten und Futterstoffen.

        </p>

      </article>


      <article class="rounded-2xl bg-white p-8 text-center shadow-sm">

        <i class="fa-solid fa-user-tie mb-5 text-4xl text-amber-600"></i>

        <h3 class="mb-3 text-xl font-bold"
            data-i18n="service3Title">

          Spezial- & Maßanpassungen

        </h3>

        <p class="leading-7 text-slate-600"
           data-i18n="service3Text">

          Individuelle Anpassungen von Anzügen, Kleidern,
          Vorhängen und Gardinen nach Maß.

        </p>

      </article>

    </div>

  </div>

</section>


<!-- CONTACT -->

<section id="contact" class="mx-auto grid max-w-7xl items-center gap-10 px-4 py-20 md:grid-cols-2">

  <div>

    <p class="mb-2 text-sm font-bold uppercase tracking-widest text-amber-700"
       data-i18n="contactEyebrow">

      Wir sind für Sie da

    </p>

    <h2 class="mb-4 text-3xl font-extrabold text-slate-900"
        data-i18n="contactTitle">

      Kontakt & Anfahrt

    </h2>

    <p class="mb-7 leading-7 text-slate-600"
       data-i18n="contactText">

      Besuchen Sie uns in Saarlouis-Roden oder kontaktieren Sie uns telefonisch.

    </p>


    <div class="space-y-5">

      <p class="flex items-start gap-4">

        <i class="fa-solid fa-location-dot mt-1 text-xl text-amber-600"></i>

        <span>
          Lindenstraße 85, 66740 Saarlouis-Roden
        </span>

      </p>


      <p class="flex items-center gap-4">

        <i class="fa-solid fa-phone text-xl text-amber-600"></i>

        <a class="font-bold hover:text-amber-700"
           href="tel:+491791172056">

          +49 179 1172056

        </a>

      </p>


      <p class="flex items-center gap-4">

        <i class="fa-brands fa-whatsapp text-xl text-green-600"></i>

        <a class="font-bold text-green-700 hover:text-green-800"
           href="https://wa.me/491791172056"
           target="_blank"
           rel="noopener noreferrer"
           data-i18n="whatsappContact">

          WhatsApp-Nachricht senden

        </a>

      </p>


      <p class="flex items-center gap-4">

        <i class="fa-solid fa-star text-xl text-amber-600"></i>

        <span data-i18n="googleRating">
          Google-Bewertung: 5,0 ★★★★★
        </span>

      </p>

    </div>


    <!-- SOCIAL MEDIA -->

    <div class="mt-8">

      <h3 class="mb-3 font-bold text-slate-900"
          data-i18n="followUs">

        Folgen Sie uns

      </h3>

      <div class="flex gap-3">

        <a class="social-link"
           href="https://www.facebook.com/p/ÄnderungsschneidereiAlyassin-61586419173903/"
           target="_blank"
           rel="noopener noreferrer"
           aria-label="Facebook">

          <i class="fa-brands fa-facebook-f text-xl"></i>

        </a>


        <a class="social-link"
           href="https://www.instagram.com/yasin1080ua"
           target="_blank"
           rel="noopener noreferrer"
           aria-label="Instagram">

          <i class="fa-brands fa-instagram text-xl"></i>

        </a>


        <a class="social-link"
           href="https://wa.me/491791172056"
           target="_blank"
           rel="noopener noreferrer"
           aria-label="WhatsApp">

          <i class="fa-brands fa-whatsapp text-xl"></i>

        </a>

      </div>

    </div>

  </div>


  <!-- GOOGLE MAPS -->

  <div class="h-80 overflow-hidden rounded-3xl bg-slate-200 shadow-lg">

    <iframe
      title="Google Maps – Änderungsschneiderei Alyassin"
      class="h-full w-full border-0"
      src="https://www.google.com/maps?q=Lindenstra%C3%9Fe%2085%2C%2066740%20Saarlouis-Roden&output=embed"
      loading="lazy"
      referrerpolicy="no-referrer-when-downgrade"
      allowfullscreen>
    </iframe>

  </div>

</section>

</main>


<!-- FOOTER -->

<footer class="bg-slate-950 px-4 py-8 text-center text-sm text-slate-400">

  <div class="mb-4 flex justify-center gap-3">

    <a class="social-link"
       href="https://www.facebook.com/p/ÄnderungsschneidereiAlyassin-61586419173903/"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="Facebook">

      <i class="fa-brands fa-facebook-f"></i>

    </a>


    <a class="social-link"
       href="https://www.instagram.com/yasin1080ua"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="Instagram">

      <i class="fa-brands fa-instagram"></i>

    </a>


    <a class="social-link"
       href="https://wa.me/491791172056"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="WhatsApp">

      <i class="fa-brands fa-whatsapp"></i>

    </a>

  </div>

  <p data-i18n="footer">
    © 2026 Änderungsschneiderei Alyassin, Saarlouis.
    Alle Rechte vorbehalten.
  </p>

</footer>


<!-- LANGUAGE SCRIPT -->

<script>

const translations = {

  de: {

    navAbout:"Über uns",
    navServices:"Leistungen",
    navHours:"Öffnungszeiten",
    navContact:"Kontakt",

    call:"Anrufen",
    whatsapp:"Per WhatsApp schreiben",
    whatsappContact:"WhatsApp-Nachricht senden",

    ratingBadge:"5,0 / 5 – Top-Bewertung in Saarlouis",

    heroEyebrow:"Änderungsschneiderei Alyassin",
    heroTitle:"Perfekte Passform. Sorgfältige Handarbeit.",

    heroText:"Ihre Änderungsschneiderei in Saarlouis-Roden. Wir passen Ihre Kleidung sorgfältig an und kümmern uns um Reparaturen und individuelle Änderungswünsche.",

    directions:"Route auf Google Maps",
    callNow:"Jetzt anrufen",

    addressTitle:"Adresse",
    hoursTitle:"Öffnungszeiten",

    hoursText:"Mo.–Fr.: 08:30–18:30 Uhr<br>Sa.: 08:30–15:00 Uhr<br>So.: Geschlossen",

    qualityTitle:"Qualität & Service",
    qualityText:"Sorgfältige Verarbeitung, freundlicher Service und zuverlässige Ausführung.",

    aboutEyebrow:"Über unseren Betrieb",
    aboutTitle:"Änderungsschneiderei Alyassin in Saarlouis",

    aboutText:"Willkommen bei der Änderungsschneiderei Alyassin in Saarlouis-Roden! Wir kümmern uns um Änderungen, Reparaturen und individuelle Anpassungen Ihrer Kleidungsstücke. Unser Anspruch sind sorgfältige Handarbeit, eine saubere Verarbeitung und ein freundlicher Service.",

    servicesEyebrow:"Was wir anbieten",
    servicesTitle:"Unsere Leistungen",

    service1Title:"Kleidungsänderungen",
    service1Text:"Kürzen, enger oder weiter machen – zum Beispiel bei Hosen, Jeans, Hemden, Jacken und Mänteln.",

    service2Title:"Reißverschlüsse & Reparaturen",
    service2Text:"Austausch defekter Reißverschlüsse sowie Reparatur von Nähten und Futterstoffen.",

    service3Title:"Spezial- & Maßanpassungen",
    service3Text:"Individuelle Anpassungen von Anzügen, Kleidern, Vorhängen und Gardinen nach Maß.",

    contactEyebrow:"Wir sind für Sie da",
    contactTitle:"Kontakt & Anfahrt",

    contactText:"Besuchen Sie uns in Saarlouis-Roden oder kontaktieren Sie uns telefonisch.",

    googleRating:"Google-Bewertung: 5,0 ★★★★★",
    followUs:"Folgen Sie uns",

    footer:"© 2026 Änderungsschneiderei Alyassin, Saarlouis. Alle Rechte vorbehalten."

  },


  ar: {

    navAbout:"من نحن",
    navServices:"الخدمات",
    navHours:"أوقات العمل",
    navContact:"اتصل بنا",

    call:"اتصل الآن",
    whatsapp:"راسلنا عبر واتساب",
    whatsappContact:"إرسال رسالة عبر واتساب",

    ratingBadge:"تقييم 5.0 من 5 في سارلويس",

    heroEyebrow:"خياط الياسين للتعديلات",
    heroTitle:"قياس مثالي. عناية ودقة في العمل.",

    heroText:"محل تعديل الملابس في سارلويس-رودن. نهتم بتعديل ملابسكم بعناية، وإصلاحها، وتنفيذ طلبات التعديل الخاصة.",

    directions:"الاتجاهات عبر خرائط Google",
    callNow:"اتصل الآن",

    addressTitle:"العنوان",
    hoursTitle:"أوقات العمل",

    hoursText:"الاثنين–الجمعة: 08:30–18:30<br>السبت: 08:30–15:00<br>الأحد: مغلق",

    qualityTitle:"الجودة والخدمة",
    qualityText:"عمل متقن، وخدمة ودودة، وإنجاز موثوق.",

    aboutEyebrow:"نبذة عن المحل",
    aboutTitle:"خياط الياسين لتعديل الملابس في سارلويس",

    aboutText:"أهلاً بكم في محل Änderungsschneiderei Alyassin في سارلويس-رودن! نقدم خدمات تعديل الملابس وإصلاحها وضبطها حسب الطلب. نحرص على دقة العمل ونظافة التنفيذ وتقديم خدمة ودودة.",

    servicesEyebrow:"ماذا نقدم؟",
    servicesTitle:"خدماتنا",

    service1Title:"تعديل الملابس",
    service1Text:"تقصير الملابس أو تضييقها أو توسيعها، مثل البناطيل والجينز والقمصان والسترات والمعاطف.",

    service2Title:"السحّابات والإصلاحات",
    service2Text:"استبدال السحّابات التالفة وإصلاح الخياطة والبطانة.",

    service3Title:"تعديلات خاصة حسب المقاس",
    service3Text:"تعديل البدلات والفساتين والستائر وفق المقاسات المطلوبة.",

    contactEyebrow:"نحن في خدمتكم",
    contactTitle:"التواصل والوصول",

    contactText:"يسعدنا استقبالكم في سارلويس-رودن أو التواصل معنا هاتفياً.",

    googleRating:"تقييم Google: 5.0 ★★★★★",
    followUs:"تابعونا على مواقع التواصل",

    footer:"© 2026 خياط الياسين، سارلويس. جميع الحقوق محفوظة."

  },


  en: {

    navAbout:"About us",
    navServices:"Services",
    navHours:"Opening hours",
    navContact:"Contact",

    call:"Call us",
    whatsapp:"Message us on WhatsApp",
    whatsappContact:"Send a WhatsApp message",

    ratingBadge:"5.0 / 5 – Top-rated in Saarlouis",

    heroEyebrow:"Alyassin Alterations & Tailoring",
    heroTitle:"The right fit. Careful craftsmanship.",

    heroText:"Your clothing alterations shop in Saarlouis-Roden. We carefully adjust garments, carry out repairs and handle individual alteration requests.",

    directions:"Get directions on Google Maps",
    callNow:"Call now",

    addressTitle:"Address",
    hoursTitle:"Opening hours",

    hoursText:"Mon–Fri: 08:30–18:30<br>Sat: 08:30–15:00<br>Sun: Closed",

    qualityTitle:"Quality & Service",
    qualityText:"Careful workmanship, friendly service and reliable results.",

    aboutEyebrow:"About our shop",
    aboutTitle:"Alyassin Alterations in Saarlouis",

    aboutText:"Welcome to Änderungsschneiderei Alyassin in Saarlouis-Roden! We provide clothing alterations, repairs and individual adjustments. We focus on careful craftsmanship, neat finishing and friendly service.",

    servicesEyebrow:"What we offer",
    servicesTitle:"Our services",

    service1Title:"Clothing alterations",
    service1Text:"Hemming, taking in or letting out trousers, jeans, shirts, jackets and coats.",

    service2Title:"Zippers & repairs",
    service2Text:"Replacement of faulty zippers and repairs to seams and linings.",

    service3Title:"Special & custom alterations",
    service3Text:"Custom adjustments to suits, dresses, curtains and drapes.",

    contactEyebrow:"We are here to help",
    contactTitle:"Contact & directions",

    contactText:"Visit us in Saarlouis-Roden or contact us by phone.",

    googleRating:"Google rating: 5.0 ★★★★★",
    followUs:"Follow us",

    footer:"© 2026 Änderungsschneiderei Alyassin, Saarlouis. All rights reserved."

  }

};


const languageSelect = document.getElementById("language");


function setLanguage(lang) {

  const dictionary = translations[lang] || translations.de;

  document.documentElement.lang = lang;

  document.documentElement.dir = lang === "ar" ? "rtl" : "ltr";

  document.querySelectorAll("[data-i18n]").forEach((element) => {

    const key = element.dataset.i18n;

    if (Object.prototype.hasOwnProperty.call(dictionary, key)) {

      element.innerHTML = dictionary[key];

    }

  });


  document.title = lang === "ar"
    ? "خياط الياسين لتعديل الملابس | سارلويس"
    : lang === "en"
      ? "Alyassin Alterations | Saarlouis-Roden"
      : "Änderungsschneiderei Alyassin | Saarlouis-Roden";


  try {

    localStorage.setItem("alyassin-language", lang);

  } catch (error) {}

}


languageSelect.addEventListener("change", (event) => {

  setLanguage(event.target.value);

});


let initialLanguage = "de";

try {

  const savedLanguage = localStorage.getItem("alyassin-language");

  if (savedLanguage && translations[savedLanguage]) {

    initialLanguage = savedLanguage;

  }

} catch (error) {}


languageSelect.value = initialLanguage;

setLanguage(initialLanguage);

</script>

</body>
</html>
