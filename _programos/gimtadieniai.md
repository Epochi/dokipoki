---
layout: programa
title: "Gimtadieniai"
display_title: "Vaikų gimtadieniai su animatoriais"
order: 1
intro: "Vaikų gimtadieniai su DOKI POKI – daug juoko, judrių žaidimų ir linksmybių visiems šventės svečiams."
image: "/gallery/top/IMG_0604.webp"
permalink: /programos/gimtadieniai/
body_class: page-programa page-programa-gimtadieniai
link: /programos/gimtadieniai/
seo_title: "Vaikų gimtadienio programa su animatoriais Vilniuje | DOKI POKI"
description: "Vaikų gimtadienio programa su žaidimais, šokiais, veidukų piešimu, balionais ir tatuiruotėmis. Gimtadienio programą suderiname pagal vaikų skaičių, šventės vietą ir pasirinktą personažą."
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Pagrindinis", "item": "{{ "/" | absolute_url }}" },
        { "@type": "ListItem", "position": 2, "name": "Programos", "item": "{{ "/programos/" | absolute_url }}" },
        { "@type": "ListItem", "position": 3, "name": "{{ page.title }}", "item": "{{ page.url | absolute_url }}" }
      ]
    },
    {
      "@type": "Service",
      "name": "{{ page.title }}",
      "url": "{{ page.url | absolute_url }}",
      "image": "{{ page.image | absolute_url }}",
      "description": "{{ page.intro | strip_newlines | escape }}",
      "provider": {
        "@type": "Organization",
        "name": "DOKI POKI",
        "url": "{{ "/" | absolute_url }}"
      },
      "areaServed": [
        { "@type": "City", "name": "Vilnius" },
        { "@type": "City", "name": "Kaunas" },
        { "@type": "Country", "name": "Lietuva" }
      ]
    }
  ]
}
</script>

<div class="row" style="margin-top: 18px;">
  <div class="col s12">
    <h2 class="section-header center-align">Programos variantai</h2>
  </div>
</div>

<div class="row">
  <div class="col s12">
    <div class="dp-grid dp-masonry">

      <div class="dp-item">
        <div class="card">
          <div class="card-image">
            <img src="/gallery/top/IMG_0635.webp" alt="Gimtadienio programa su aktyviais žaidimais" loading="lazy" decoding="async" width="1500" height="1071">
          </div>

          <div class="card-content">
            <h3 class="section-header">Gimtadienis su DOKI POKI personažais</h3>

            <ul class="kg-font kg-font--small dp-bullets">
              <li>- Judrūs komandiniai žaidimai, šokiai ir muzika</li>
              <li>- Veidukų piešimas arba blizgučių terapija</li>
              <li>- Balionėlių lankstymas</li>
              <li>- Laikinos tatuiruotės</li>
            </ul>

            <p class="kg-font kg-font--small">
              Prieš šventę aptariame vaikų amžių, erdvę ir tai, kas vaikui labiausiai patinka.
              Rinktis galite iš visų mūsų <a href="/personazai/">personažų vaikų gimtadieniui</a>.
            </p>
          </div>
        </div>
      </div>

      <div class="dp-item">
        <div class="card">
          <div class="card-image">
            <img src="/gallery/geriausianimatoriai.webp" alt="Teminis vaikų gimtadienis su personažais" loading="lazy" decoding="async" width="911" height="1500">
          </div>

          <div class="card-content">
            <h3 class="section-header">Teminis gimtadienis pagal vaiko pomėgius</h3>

            <ul class="kg-font kg-font--small dp-bullets">
              <li>- Herojų ir pasakų tematikos</li>
              <li>- Personalizuotos užduotys</li>
              <li>- Įtraukianti gimtadienio eiga</li>
              <li>- Daug juoko ir šventinės energijos</li>
            </ul>

            <p class="kg-font kg-font--small">
              Padėsime Jums išsirinkti <a href="/personazai/">tinkamą personažą vaikų šventei</a>, atitinkantį šventės tematiką.
            </p>
          </div>
        </div>
      </div>

      <div class="dp-item dp-cta-item">
        <div class="card">
          <div class="card-image dp-cta-logo-wrap">
            <img src="/img/social/og-default.webp" alt="DOKI POKI personažai logotipas" loading="lazy" decoding="async">
          </div>

          <div class="card-content center-align" style="padding: 28px 26px 34px 26px;">
            <h3 class="section-header">REZERVUOKITE GIMTADIENIO PROGRAMĄ</h3>

            <p class="kg-font kg-font--small" style="margin: 12px 0 20px 0;">
              Parašykite, kur ir kada vyks šventė, kiek vaikų dalyvaus ir kokio personažo norėtumėte.
            </p>

            <a
              href="{{ site.messenger_url }}"
              class="btn-large waves-effect waves-light dp-btn section-header cta-btn"
              data-cta-scope="programa"
              data-cta-type="messenger"
              data-programa="gimtadieniai"
              target="_blank"
              rel="noopener"
            >
              Rašyti dėl gimtadienio →
            </a>
          </div>
        </div>
      </div>

    </div>
  </div>
</div>
