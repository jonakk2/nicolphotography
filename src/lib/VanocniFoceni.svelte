<script>
  import NavBar from './NavBar.svelte';
  import Footer from './Footer.svelte';
  import Lightbox from './Lightbox.svelte';

  // Real Christmas 2026 Sample Photos
  const samplePhotos = [
    { src: '/images/portfolio/christmas/IMG_3801.jpg', thumb: '/images/thumbnails/christmas/IMG_3801.webp', alt: 'Vánoční scéna u kamenného sklípku' },
    { src: '/images/portfolio/christmas/IMG_3848.jpg', thumb: '/images/thumbnails/christmas/IMG_3848.webp', alt: 'Kouzelná sváteční atmosféra v přírodě' },
    { src: '/images/portfolio/christmas/IMG_3812.jpg', thumb: '/images/thumbnails/christmas/IMG_3812.webp', alt: 'Přirozené momentky bez nucených póz' },
    { src: '/images/portfolio/christmas/IMG_3829.jpg', thumb: '/images/thumbnails/christmas/IMG_3829.webp', alt: 'Vánoční minifocení s vůní jehličí' },
    { src: '/images/portfolio/christmas/IMG_3776.jpg', thumb: '/images/thumbnails/christmas/IMG_3776.webp', alt: 'Autentické vánoční okamžiky u sklípku' },
    { src: '/images/portfolio/christmas/IMG_3929.jpg', thumb: '/images/thumbnails/christmas/IMG_3929.webp', alt: 'Venkovní vánoční dekorace a hřejivá atmosféra' },
    { src: '/images/portfolio/christmas/IMG_3893.jpg', thumb: '/images/thumbnails/christmas/IMG_3893.webp', alt: 'Útulná zimní scenérie na zahradě' },
    { src: '/images/portfolio/christmas/IMG_3954.jpg', thumb: '/images/thumbnails/christmas/IMG_3954.webp', alt: 'Vánoční detaily a sváteční lucerna' },
    { src: '/images/portfolio/christmas/IMG_3873.jpg', thumb: '/images/thumbnails/christmas/IMG_3873.webp', alt: 'Teplé kakao, čaj a vánoční pohoda' },
    { src: '/images/portfolio/christmas/IMG_3908.jpg', thumb: '/images/thumbnails/christmas/IMG_3908.webp', alt: 'Radost z vánočního focení pro celou rodinu' },
    { src: '/images/portfolio/christmas/IMG_3736.jpg', thumb: '/images/thumbnails/christmas/IMG_3736.webp', alt: 'Sváteční portrét u kamenného sklípku' },
    { src: '/images/portfolio/christmas/IMG_3963.jpg', thumb: '/images/thumbnails/christmas/IMG_3963.webp', alt: 'Vánoční minifocení v uvolněném stylu' },
    { src: '/images/portfolio/christmas/IMG_3978.jpg', thumb: '/images/thumbnails/christmas/IMG_3978.webp', alt: 'Kouzlo Vánoc pod širým nebem' }
  ];

  let lightboxOpen = false;
  let currentImageIndex = 0;

  function openLightbox(index) {
    currentImageIndex = index;
    lightboxOpen = true;
  }

  function scrollToGallery(e) {
    if (e && e.preventDefault) e.preventDefault();
    const el = document.getElementById('xmas-gallery-section');
    if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }

  // FAQ Accordion
  let openFaq = null;
  function toggleFaq(index) {
    openFaq = openFaq === index ? null : index;
  }

  const faqs = [
    {
      q: 'Kdy proběhne další ročník vánočního minifocení?',
      a: 'Vánoční minifocení u kamenného sklípku probíhá pravidelně každý rok v listopadu a na začátku prosince. Nové termíny vyhlašuji vždy během října na webu a na svém Instagramu @n.i.c.o.l_photography.'
    },
    {
      q: 'Co když chci fotit mimo vánoční sezónu?',
      a: 'Celoročně fotím rodiny, páry, nastávající maminky, osobní portréty i focení s pejsky v přírodě v okolí Hranic na Moravě a celého Olomouckého kraje. Stačí si vybrat balíček v ceníku a ozvat se přes kontaktní formulář.'
    },
    {
      q: 'Můžu si objednat dárkový poukaz na focení?',
      a: 'Ano! Dárkový poukaz s platností 1 rok vystavím na jakýkoliv balíček z ceníku nebo na vybranou hodnotu. Nabízím jak tištěnou dárkovou variantu, tak expresní elektronický poukaz.'
    }
  ];
</script>

<svelte:head>
  <title>Vánoční minifocení 2026 (ukončeno) – kamenný sklípek u Hranic | Nicol Juráňová</title>
  <meta name="description" content="Letošní vánoční minifocení 2026 u kamenného sklípku u Hranic na Moravě již skončilo. Prohlédněte si ukázkovou galerii a objednejte si běžné rodinné, párové či portrétní focení v přírodě." />
  <meta name="keywords" content="vánoční minifocení Hranice na Moravě, vánoční focení Olomouc, rodinné focení Hranice, fotografka Nicol Juráňová" />
  <link rel="canonical" href="https://nicolphotography.cz/vanocni-foceni" />
  <meta property="og:title" content="Vánoční minifocení 2026 (ukončeno) | Nicol Juráňová" />
  <meta property="og:description" content="Děkujeme všem za krásnou vánoční sezónu 2026! Prohlédněte si ukázky z focení u sklípku a domluvte si běžný termín focení v přírodě." />
  <meta property="og:url" content="https://nicolphotography.cz/vanocni-foceni" />
  <meta property="og:image" content="https://nicolphotography.cz/images/portfolio/christmas/IMG_3801.jpg" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Vánoční minifocení 2026 (ukončeno) | Nicol Juráňová" />
  <meta name="twitter:description" content="Letošní vánoční minifocení je u konce. Prohlédněte si ukázky nebo si rezervujte běžné focení v přírodě." />
  <meta name="twitter:image" content="https://nicolphotography.cz/images/portfolio/christmas/IMG_3801.jpg" />
  {@html `<script type="application/ld+json">${JSON.stringify({
    "@context": "https://schema.org",
    "@graph": [
      {
        "@type": "Event",
        "name": "Vánoční focení 2026 – venkovní scenérie u kamenného sklípku",
        "description": "Sezónní vánoční minifocení u kamenného sklípku u Hranic na Moravě (sezóna 2026 ukončena).",
        "startDate": "2026-11-07T13:00:00+01:00",
        "endDate": "2026-12-05T16:00:00+01:00",
        "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
        "eventStatus": "https://schema.org/EventScheduled",
        "location": {
          "@type": "Place",
          "name": "Venkovní zahrada s kamenným sklípkem",
          "address": {
            "@type": "PostalAddress",
            "addressLocality": "Hranice na Moravě a okolí",
            "addressRegion": "Olomoucký kraj",
            "addressCountry": "CZ"
          }
        },
        "image": "https://nicolphotography.cz/images/portfolio/christmas/IMG_3801.jpg",
        "organizer": {
          "@type": "Person",
          "name": "Nicol Juráňová",
          "url": "https://nicolphotography.cz"
        },
        "offers": {
          "@type": "Offer",
          "url": "https://nicolphotography.cz/vanocni-foceni",
          "price": "1800",
          "priceCurrency": "CZK",
          "availability": "https://schema.org/SoldOut",
          "validFrom": "2026-10-01"
        }
      },
      {
        "@type": "FAQPage",
        "mainEntity": faqs.map(f => ({
          "@type": "Question",
          "name": f.q,
          "acceptedAnswer": {
            "@type": "Answer",
            "text": f.a
          }
        }))
      },
      {
        "@type": "BreadcrumbList",
        "itemListElement": [
          {
            "@type": "ListItem",
            "position": 1,
            "name": "Domů",
            "item": "https://nicolphotography.cz/"
          },
          {
            "@type": "ListItem",
            "position": 2,
            "name": "Vánoční focení",
            "item": "https://nicolphotography.cz/vanocni-foceni"
          }
        ]
      }
    ]
  })}</script>`}
</svelte:head>

<div class="xmas-page">
  <NavBar forceScrolled={true} />

  <!-- Hero Header -->
  <section class="xmas-hero">
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <span class="xmas-badge">🎄 Sezóna 2026 ukončena</span>
      <h1>Vánoční focení 2026 skončilo</h1>
      <p class="hero-subtitle">
        Moc děkuji všem rodinám, párům, dětem i čtyřnohým mazlíčkům, kteří za mnou letos dorazili ke kamennému sklípku. Všechny termíny sezóny 2026 už proběhly – níže si můžete prohlédnout ukázky výsledných fotek nebo se ozvat na běžné focení v přírodě.
      </p>
      <div class="hero-actions">
        <a href="/kontakt" class="btn btn-gold">Domluvit běžné focení</a>
        <button type="button" class="btn btn-outline" on:click={scrollToGallery}>Prohlédnout ukázky 2026</button>
      </div>
    </div>
  </section>

  <!-- Package Details (Retrospective) -->
  <section class="details-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Ohlédnutí za sezónou</span>
        <h2>Jak probíhalo letošní vánoční focení</h2>
        <p>Přirozená venkovní atmosféra na zahradě u sklípku bez strojených ateliérových póz a s horkým kakaem na zahřátí.</p>
      </div>

      <div class="cards-grid">
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3801.webp" alt="Vánoční scéna u sklípku" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>Vánoční scéna u sklípku</h3>
            <p>Venkovní scéna na zahradě s kamenným sklípkem v pozadí, vůní jehličí, vlněnou dekou a sváteční lucernou v autentickém přírodním světle.</p>
          </div>
        </div>
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3873.webp" alt="Teplé kakao, čaj i mazlíčci" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>Pohodová atmosféra & mazlíčci</h3>
            <p>Děti si pochutnaly na teplém kakau a pejsci se mohli proběhnout po zahradě, díky čemuž vznikly naprosto uvolněné a upřímné momentky.</p>
          </div>
        </div>
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3848.webp" alt="Sváteční vzpomínky" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>Další ročník opět na podzim</h3>
            <p>Nové vánoční termíny budeme vypisovat opět na přelomu října a listopadu příštího roku. Sledujte mě na Instagramu, ať vám otevření rezervací neuteče.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Real Photos Showcase Gallery Section -->
  <section id="xmas-gallery-section" class="xmas-gallery-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Ukázky ze sezóny 2026</span>
        <h2>Vánoční focení u sklípku v obrazech</h2>
        <p>Prohlédněte si výběr snímků z naší vánoční zahrady. Kliknutím fotografii zvětšíte.</p>
      </div>

      <div class="xmas-gallery-grid">
        {#each samplePhotos as photo, i}
          <button 
            type="button" 
            class="xmas-gallery-item"
            on:click={() => openLightbox(i)}
            aria-label={`Zvětšit fotografii: ${photo.alt}`}
          >
            <img src={photo.thumb} alt={photo.alt} loading="lazy" decoding="async" />
            <div class="gallery-item-overlay">
              <span class="zoom-badge">🔍 Zvětšit</span>
            </div>
          </button>
        {/each}
      </div>
    </div>
  </section>

  <!-- Season Ended Notice / Regular Booking CTA -->
  <section id="booking-section" class="booking-section">
    <div class="container">
      <div class="ended-box">
        <div class="ended-icon">📸</div>
        <h2>Rezervace vánočních termínů jsou uzavřené</h2>
        <p class="ended-sub">
          Letošní vánoční minifocení je u konce a všechny termíny už proběhly. Pokud byste ale chtěli zachytit rodinné chvilky, zimní či jarní procházku v přírodě, párové fotky nebo portréty, jsem vám k dispozici po celý rok.
        </p>

        <div class="ended-actions">
          <a href="/kontakt" class="btn btn-gold">Domluvit běžné focení</a>
          <a href="/cenik" class="btn btn-outline">Zobrazit ceník & poukazy</a>
          <a href="https://www.instagram.com/n.i.c.o.l_photography/" target="_blank" rel="noopener noreferrer" class="btn btn-outline">Sledovat na Instagramu</a>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ Section -->
  <section class="faq-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Časté otázky</span>
        <h2>Vše, co potřebujete vědět</h2>
      </div>

      <div class="faq-list">
        {#each faqs as faq, i}
          <div class="faq-item" class:open={openFaq === i}>
            <button class="faq-question" on:click={() => toggleFaq(i)}>
              <span>{faq.q}</span>
              <span class="faq-toggle">{openFaq === i ? '−' : '+'}</span>
            </button>
            {#if openFaq === i}
              <div class="faq-answer">
                <p>{faq.a}</p>
              </div>
            {/if}
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- Lightbox for Christmas Samples -->
  <Lightbox
    isOpen={lightboxOpen}
    images={samplePhotos}
    currentIndex={currentImageIndex}
    categoryName="Vánoční minifocení 2026"
    on:close={() => (lightboxOpen = false)}
    on:change={(e) => (currentImageIndex = e.detail.index)}
  />

  <Footer />
</div>

<style>
  .xmas-page {
    background-color: #0d0d0d;
    color: #e5e5e5;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    min-height: 100vh;
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  /* Hero */
  .xmas-hero {
    position: relative;
    padding: 9rem 1.5rem 6rem;
    background: radial-gradient(circle at 50% 20%, rgba(192, 57, 43, 0.18) 0%, rgba(10, 10, 10, 0.95) 70%),
                linear-gradient(180deg, #161210 0%, #0d0d0d 100%);
    text-align: center;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  }

  .hero-content {
    max-width: 780px;
    margin: 0 auto;
  }

  .xmas-badge {
    display: inline-block;
    background: rgba(201, 168, 124, 0.15);
    border: 1px solid rgba(201, 168, 124, 0.4);
    color: #e5b982;
    padding: 0.4rem 1.1rem;
    border-radius: 50px;
    font-size: 0.88rem;
    font-weight: 500;
    letter-spacing: 0.04em;
    margin-bottom: 1.5rem;
  }

  .xmas-hero h1 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 2.75rem;
    line-height: 1.2;
    color: #f7f7f7;
    margin-bottom: 1.25rem;
  }

  @media (min-width: 768px) {
    .xmas-hero h1 {
      font-size: 3.5rem;
    }
  }

  .hero-subtitle {
    font-size: 1.15rem;
    line-height: 1.7;
    color: #b3b3b3;
    margin-bottom: 2.25rem;
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1rem;
    margin-top: 2rem;
  }

  .btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.95rem 2rem;
    border-radius: 8px;
    font-weight: 500;
    font-size: 1rem;
    text-decoration: none;
    cursor: pointer;
    transition: all 0.25s ease;
    border: none;
  }

  .btn-gold {
    background: linear-gradient(135deg, #c9a87c 0%, #b89261 100%);
    color: #121212;
    box-shadow: 0 4px 20px rgba(201, 168, 124, 0.35);
  }

  .btn-gold:hover {
    background: linear-gradient(135deg, #d8b88d 0%, #c49e6d 100%);
    transform: translateY(-2px);
    box-shadow: 0 6px 25px rgba(201, 168, 124, 0.5);
  }

  .btn-outline {
    background: transparent;
    border: 1px solid #c9a87c;
    color: #c9a87c;
  }

  .btn-outline:hover {
    background: #c9a87c;
    color: #121212;
  }

  /* Section Titles */
  .section-title {
    text-align: center;
    max-width: 680px;
    margin: 0 auto 3rem;
  }

  .section-title .sub {
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    color: #c9a87c;
    display: block;
    margin-bottom: 0.5rem;
  }

  .section-title h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 2.25rem;
    color: #f7f7f7;
    margin-bottom: 0.75rem;
  }

  .section-title p {
    color: #a8a8a8;
    line-height: 1.6;
    font-size: 1rem;
  }

  /* Details Section */
  .details-section {
    padding: 5rem 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  }

  .cards-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  @media (min-width: 768px) {
    .cards-grid {
      grid-template-columns: repeat(3, 1fr);
    }
  }

  .card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.07);
    padding: 2rem 1.75rem;
    border-radius: 12px;
    transition: transform 0.3s ease, border-color 0.3s ease;
  }

  .card.has-photo {
    padding: 0;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  .card-photo {
    width: 100%;
    height: 220px;
    overflow: hidden;
    position: relative;
    background: #141312;
  }

  .card-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .card:hover .card-photo img {
    transform: scale(1.05);
  }

  .card-body {
    padding: 1.75rem 1.75rem 2rem;
    flex: 1;
  }

  .card:hover {
    transform: translateY(-4px);
    border-color: rgba(201, 168, 124, 0.4);
  }

  .card h3 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 1.35rem;
    color: #f5f5f5;
    margin-bottom: 0.75rem;
  }

  .card p {
    color: #a0a0a0;
    line-height: 1.6;
    font-size: 0.95rem;
  }

  /* Real Photos Showcase Gallery */
  .xmas-gallery-section {
    padding: 5rem 0;
    background: #0d0c0c;
    border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  }

  .xmas-gallery-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }

  @media (min-width: 640px) {
    .xmas-gallery-grid {
      grid-template-columns: repeat(3, 1fr);
      gap: 1.25rem;
    }
  }

  @media (min-width: 1024px) {
    .xmas-gallery-grid {
      grid-template-columns: repeat(4, 1fr);
      gap: 1.5rem;
    }
  }

  .xmas-gallery-item {
    position: relative;
    aspect-ratio: 4 / 5;
    overflow: hidden;
    border-radius: 10px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    background: #141312;
    cursor: pointer;
    padding: 0;
    width: 100%;
    display: block;
    text-align: left;
    transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
  }

  .xmas-gallery-item:hover {
    transform: translateY(-4px);
    border-color: rgba(201, 168, 124, 0.5);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
  }

  .xmas-gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .xmas-gallery-item:hover img {
    transform: scale(1.06);
  }

  .gallery-item-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(0, 0, 0, 0.75) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.3s ease;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    padding: 1.25rem;
  }

  .xmas-gallery-item:hover .gallery-item-overlay {
    opacity: 1;
  }

  .zoom-badge {
    background: rgba(201, 168, 124, 0.95);
    color: #0e0d0c;
    font-size: 0.85rem;
    font-weight: 600;
    padding: 0.4rem 0.9rem;
    border-radius: 9999px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
    backdrop-filter: blur(4px);
  }

  /* Booking Section (Season Ended) */
  .booking-section {
    scroll-margin-top: 80px;
    padding: 5rem 0;
    background: #111010;
    border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  }

  .ended-box {
    max-width: 720px;
    margin: 0 auto;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(201, 168, 124, 0.35);
    border-radius: 14px;
    padding: 3rem 2rem;
    text-align: center;
  }

  .ended-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
  }

  .ended-box h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 2rem;
    color: #f7f7f7;
    margin-bottom: 0.85rem;
  }

  .ended-sub {
    color: #b3b3b3;
    font-size: 1.05rem;
    line-height: 1.65;
    margin-bottom: 2rem;
  }

  .ended-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1rem;
  }

  /* FAQ */
  .faq-section {
    padding: 5rem 0;
  }

  .faq-list {
    max-width: 780px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 0.85rem;
  }

  .faq-item {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.07);
    border-radius: 8px;
    overflow: hidden;
    transition: border-color 0.2s ease;
  }

  .faq-item.open {
    border-color: rgba(201, 168, 124, 0.4);
  }

  .faq-question {
    width: 100%;
    padding: 1.25rem 1.5rem;
    background: none;
    border: none;
    color: #f0f0f0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    text-align: left;
    font-size: 1.05rem;
    font-weight: 500;
  }

  .faq-toggle {
    font-size: 1.35rem;
    color: #c9a87c;
    margin-left: 1rem;
  }

  .faq-answer {
    padding: 0 1.5rem 1.25rem;
    color: #a8a8a8;
    line-height: 1.6;
    font-size: 0.95rem;
  }
</style>
