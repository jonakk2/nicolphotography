<script>
  import { onMount } from 'svelte';
  import NavBar from './NavBar.svelte';
  import Footer from './Footer.svelte';
  import Lightbox from './Lightbox.svelte';

  // Available days for Christmas mini-sessions (Saturdays in Nov & Dec 2026)
  const novemberSlots = ['12:15', '13:00', '13:45', '14:30', '15:15'];
  const lateNovemberSlots = ['11:45', '12:30', '13:15', '14:00', '14:45'];
  const decemberSlots = ['12:30', '13:15', '14:00', '14:45'];

  // Termíny, které již proběhly nebo jsou plně obsazené
  const closedSlots = [
    // 7. 11. (proběhlo)
    '2026-11-07 12:15',
    '2026-11-07 13:00',
    '2026-11-07 13:45',
    '2026-11-07 14:30',
    '2026-11-07 15:15',
    // 14. 11. (proběhlo)
    '2026-11-14 12:15',
    '2026-11-14 13:00',
    '2026-11-14 13:45',
    '2026-11-14 14:30',
    '2026-11-14 15:15',
    // 28. 11. (proběhlo)
    '2026-11-28 11:45',
    '2026-11-28 12:30',
    '2026-11-28 13:15',
    '2026-11-28 14:00',
    '2026-11-28 14:45'
  ];

  const days = [
    { date: '2026-11-07', label: 'Sobota 7. 11.', month: 'Listopad 2026', slots: novemberSlots },
    { date: '2026-11-14', label: 'Sobota 14. 11.', month: 'Listopad 2026', slots: novemberSlots },
    { date: '2026-11-28', label: 'Sobota 28. 11.', month: 'Listopad 2026', slots: lateNovemberSlots },
    { date: '2026-12-05', label: 'Sobota 5. 12.', month: 'Prosinec 2026', slots: decemberSlots }
  ];

  function getSlotsForDay(day) {
    return day?.slots || novemberSlots;
  }

  function isDayPast(dayDate) {
    if (typeof window === 'undefined') return dayDate < '2026-12-04';
    const now = new Date();
    const todayIso = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`;
    return dayDate < todayIso;
  }

  function isSlotPast(dayDate, time) {
    if (isDayPast(dayDate)) return true;
    if (typeof window === 'undefined') return false;
    return new Date(`${dayDate}T${time}:00`) <= new Date();
  }

  function getDaySubLabel(day) {
    if (isDayPast(day.date) || day.date < '2026-12-04') {
      return `${day.month} (Proběhlo)`;
    }
    if (day.date === '2026-12-05') {
      return `${day.month} (Poslední termín)`;
    }
    return day.month;
  }

  // Výchozí den nastaven automaticky na nejbližší volnou sobotu (Sobota 5. 12.)
  let selectedDay = days.find(d => !isDayPast(d.date)) || days[days.length - 1];
  let selectedSlot = null;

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

  let customerName = '';
  let customerPhone = '';
  let customerEmail = '';
  let customerNote = '';

  let bookedSlots = [];
  let isLoadingSlots = false;
  let isSubmitting = false;
  let bookingSuccess = false;
  let bookingResult = null;
  let bookingError = '';

  const crmSlotsUrl = import.meta.env.VITE_CRM_SLOTS_URL || 'http://localhost:8092/api/v1/PhotoInquiry/slots?serviceType=vanocni';
  const crmApiUrl = import.meta.env.VITE_CRM_API_URL || 'http://localhost:8092/api/v1/PhotoInquiry/create';

  function scrollToBooking(e) {
    if (e && e.preventDefault) {
      e.preventDefault();
      e.stopPropagation();
    }
    const el = document.getElementById('booking-section');
    if (el) {
      el.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  }

  onMount(async () => {
    await fetchBookedSlots();
    if (typeof window !== 'undefined') {
      const hash = window.location.hash;
      const search = window.location.search;
      if (hash === '#booking-section' || hash === '#rezervace' || search.includes('rezervace')) {
        setTimeout(() => {
          scrollToBooking();
        }, 250);
      }
    }
  });

  async function fetchBookedSlots() {
    isLoadingSlots = true;
    try {
      const res = await fetch(crmSlotsUrl);
      if (res.ok) {
        const data = await res.json();
        if (data.bookedSlots) {
          bookedSlots = data.bookedSlots;
        }
      }
    } catch (e) {
      console.warn('Nepodařilo se načíst obsazené sloty z CRM:', e);
    } finally {
      isLoadingSlots = false;
    }
  }

  function isSlotBooked(dayDate, time, currentBooked = bookedSlots) {
    const key = `${dayDate} ${time}`;
    if (isSlotPast(dayDate, time)) return true;
    if (closedSlots.some(s => s.startsWith(key))) return true;
    return currentBooked.some(s => s.startsWith(key));
  }

  function getFreeSlotsCount(day, currentBooked = bookedSlots) {
    const slots = getSlotsForDay(day);
    return slots.filter(time => !isSlotBooked(day.date, time, currentBooked)).length;
  }

  function selectSlot(time) {
    if (isSlotBooked(selectedDay.date, time, bookedSlots)) return;
    selectedSlot = time;
    bookingError = '';
    // Smooth scroll to form on mobile
    if (typeof window !== 'undefined' && window.innerWidth < 768) {
      setTimeout(() => {
        const formEl = document.getElementById('booking-form-box');
        if (formEl) formEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }, 50);
    }
  }

  async function handleBookingSubmit(e) {
    e.preventDefault();
    if (!selectedSlot) {
      bookingError = 'Vyberte si prosím časový termín focení.';
      return;
    }

    isSubmitting = true;
    bookingError = '';

    const slotDateTime = `${selectedDay.date} ${selectedSlot}:00`;

    const payload = {
      name: customerName,
      phone: customerPhone,
      email: customerEmail,
      service: 'Vánoční focení 2026 – venkovní scenérie (1 800 Kč / 8 fotek)',
      serviceType: 'vanocni',
      slotStart: slotDateTime,
      durationMinutes: 45,
      message: customerNote
        ? `Vánoční focení: ${customerNote} | Balíček 1 800 Kč (8 fotek), záloha 500 Kč`
        : 'Rezervace vánočního focení z webu (1 800 Kč / 8 fotek, záloha 500 Kč).'
    };

    try {
      const res = await fetch(crmApiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const data = await res.json();
      if (data.success) {
        bookedSlots = [...bookedSlots, `${selectedDay.date} ${selectedSlot}`];
        bookingSuccess = true;
        bookingResult = {
          dayLabel: selectedDay.label,
          time: selectedSlot,
          name: customerName,
          email: customerEmail,
          phone: customerPhone
        };
        if (typeof window !== 'undefined' && window.gtag) {
          window.gtag('event', 'generate_lead', {
            event_category: 'Booking',
            event_label: `Vánoční minifocení: ${selectedDay.label} ${selectedSlot}`,
            value: 1800,
            currency: 'CZK'
          });
        }
      } else {
        throw new Error(data.message || 'Chyba při rezervaci termínu.');
      }
    } catch (err) {
      console.warn('CRM nedostupné, odesílám přes Web3Forms zálohu:', err);
      try {
        const fbResponse = await fetch('https://api.web3forms.com/submit', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            access_key: '457c855c-6bc1-49a9-a26d-b2212ad21ed2',
            subject: `🎄 Rezervace Vánočního focení: ${customerName} (${selectedDay.label} v ${selectedSlot})`,
            from_name: customerName,
            email: customerEmail,
            phone: customerPhone,
            message: `Rezervovaný termín: ${selectedDay.label} v ${selectedSlot}\nBalíček: 8 fotek (1 800 Kč, záloha 500 Kč, 150 Kč/další fotka)\nDárek nad 10 fotek: 5× tisk + fotomagnetka (garance do Vánoc)\nPoznámka: ${customerNote || 'Žádná'}`
          })
        });

        const fbData = await fbResponse.json();
        if (fbData.success) {
          bookedSlots = [...bookedSlots, `${selectedDay.date} ${selectedSlot}`];
          bookingSuccess = true;
          bookingResult = {
            dayLabel: selectedDay.label,
            time: selectedSlot,
            name: customerName,
            email: customerEmail,
            phone: customerPhone
          };
          if (typeof window !== 'undefined' && window.gtag) {
            window.gtag('event', 'generate_lead', {
              event_category: 'Booking',
              event_label: `Vánoční minifocení: ${selectedDay.label} ${selectedSlot}`,
              value: 1800,
              currency: 'CZK'
            });
          }
        } else {
          throw new Error('Nepodařilo se odeslat rezervaci.');
        }
      } catch (fbErr) {
        bookingError = 'Omlouváme se, rezervaci se nepodařilo odeslat. Napište mi prosím přímo na info@nicolphotography.cz nebo zavolejte.';
      }
    } finally {
      isSubmitting = false;
    }
  }

  function resetBooking() {
    bookingSuccess = false;
    selectedSlot = null;
    customerName = '';
    customerPhone = '';
    customerEmail = '';
    customerNote = '';
  }

  // FAQ Accordion
  let openFaq = null;
  function toggleFaq(index) {
    openFaq = openFaq === index ? null : index;
  }

  const faqs = [
    {
      q: 'Co všechno obsahuje vánoční balíček a jaká je cena?',
      a: 'Základní vánoční balíček stojí 1 800 Kč a zahrnuje 30–45 minut pohodového focení na venkovní vánoční scéně na zahradě před netradičním kamenným sklípkem a 8 profesionálně upravených fotografií v plném rozlišení. Další vybrané snímky nad rámec balíčku jsou za 150 Kč / ks. A pokud si vyberete nad 10 fotografií, dostanete ode mě vánoční dárek: 5 tištěných fotek na prémiovém fotopapíře a sváteční fotomagnetku na lednici s garancí dodání do Vánoc!'
    },
    {
      q: 'Co si máme vzít na sebe na venkovní vánoční focení?',
      a: 'Doporučuji teplé vrstvy v přírodních, zemitých či svátečních tónech – krémovou, béžovou, hnědou, tmavě zelenou (jehličí) nebo decentní vínovou. Nádherně vypadají pletené svetry, teplé šály, čepice či flanel. Prosím vyvarujte se velkým nápisům a křiklavým neonovým barvám.'
    },
    {
      q: 'Můžeme s sebou vzít pejska nebo jiného domácího mazlíčka?',
      a: 'Určitě ano, domácí mazlíčci jsou u nás srdečně vítáni! Zahrada je prostorná a bezpečná a zvířátka se venku cítí přirozeně a uvolněně. Jen mi prosím napište do poznámky v rezervaci, že dorazíte i s pejskem.'
    },
    {
      q: 'Bude na místě něco teplého na zahřátí?',
      a: 'Ano! Pro děti máme připravené lahodné teplé kakao a drobné cukroví, pro dospělé horký čaj z termosky a kávu. Během focení se tak můžete kdykoliv ohřát v teplé vlněné dece s hrníčkem v ruce.'
    },
    {
      q: 'Kdy a jak obdržíme hotové fotografie? Stihne se to pod stromeček?',
      a: 'Garantujeme dodání do Vánoc! Do 48 hodin po focení vám zašlu odkaz na soukromou online galerii s náhledy, kde si v klidu domova naklikáte své oblíbené snímky. Vyretušované fotografie v plném rozlišení (včetně případných tisků a magnetky při výběru nad 10 ks) obdržíte spolehlivě včas před Štědrým dnem.'
    },
    {
      q: 'Jak funguje záloha a storno termínu?',
      a: 'Rezervační poplatek činí 500 Kč a hradí se převodem po potvrzení termínu. Zbývajících 1 300 Kč se doplácí v den focení (hotově nebo přes QR platbu). Pokud by někdo z rodiny onemocněl, po včasné domluvě ráda najdu náhradní termín.'
    }
  ];
</script>

<svelte:head>
  <title>Vánoční minifocení 2026 – kamenný sklípek u Hranic | Nicol Juráňová photography</title>
  <meta name="description" content="Rezervujte si termín pro vánoční minifocení 2026 u Hranic na Moravě. Venkovní scenérie u kamenného sklípku, vůně jehličí a kakaa. 30–45 minut, 8 fotek za 1 800 Kč, pejsci vítáni, dárek nad 10 fotek." />
  <meta name="keywords" content="vánoční minifocení 2026, vánoční focení Hranice na Moravě, vánoční focení Olomouc, minifocení se psem, venkovní vánoční focení, vánoční fotky dětí" />
  <link rel="canonical" href="https://nicolphotography.cz/vanocni-foceni" />
  <meta property="og:title" content="Vánoční minifocení 2026 – kamenný sklípek u Hranic | Nicol Juráňová" />
  <meta property="og:description" content="Venkovní vánoční scenérie u netradičního kamenného sklípku, vůně jehličí, kakao pro děti a teplá deka. 8 fotek za 1 800 Kč, mazlíčci vítáni." />
  <meta property="og:url" content="https://nicolphotography.cz/vanocni-foceni" />
  <meta property="og:image" content="https://nicolphotography.cz/images/portfolio/vanocni-foceni.png" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Vánoční minifocení 2026 – kamenný sklípek u Hranic | Nicol Juráňová" />
  <meta name="twitter:description" content="Venkovní vánoční minifocení u kamenného sklípku. 8 fotek za 1 800 Kč, kakao pro děti, mazlíčci vítáni." />
  <meta name="twitter:image" content="https://nicolphotography.cz/images/portfolio/vanocni-foceni.png" />
  {@html `<script type="application/ld+json">${JSON.stringify({
    "@context": "https://schema.org",
    "@graph": [
      {
        "@type": "Event",
        "name": "Vánoční focení 2026 – venkovní scenérie u kamenného sklípku",
        "description": "Sezónní vánoční minifocení s vůní jehličí a kakaa u kamenného sklípku. 8 upravených fotografií, garance dodání do Vánoc, mazlíčci vítáni.",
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
        "image": "https://nicolphotography.cz/images/portfolio/vanocni-foceni.png",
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
          "availability": "https://schema.org/InStock",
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
      <span class="xmas-badge">✨ Limitovaná sezónní nabídka 2026</span>
      <h1>Vánoční focení 2026 – venkovní scenérie</h1>
      <p class="hero-subtitle">
        Zastavte se v předvánočním shonu a přijeďte si vytvořit společné vzpomínky a ideální dárek pro vaše blízké. V pozadí netradiční kamenný sklípek, vůně jehličí a kakaa a útulná atmosféra. Vítáni jsou i vaši čtyřnozí mazlíčci.
      </p>
      <div class="hero-highlights">
        <div class="hl-item">
          <span class="hl-icon">⏱️</span>
          <span><strong>30–45 minut</strong> pohodového focení</span>
        </div>
        <div class="hl-item">
          <span class="hl-icon">📸</span>
          <span><strong>8 fotografií</strong> v plném rozlišení</span>
        </div>
        <div class="hl-item">
          <span class="hl-icon">🏷️</span>
          <span><strong>1 800 Kč</strong> (záloha 500 Kč)</span>
        </div>
        <div class="hl-item">
          <span class="hl-icon">🎁</span>
          <span><strong>Dárek nad 10 fotek:</strong> 5× tisk + magnetka</span>
        </div>
      </div>
      <button type="button" class="btn btn-gold" on:click={scrollToBooking}>Vybrat termín & rezervovat online</button>
    </div>
  </section>

  <!-- Package Details -->
  <section class="details-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Co vás čeká</span>
        <h2>Kouzlo Vánoc bez nucených póz</h2>
        <p>Vánoční focení na zahradě je navrženo tak, aby bylo svižné, uvolněné a plné radosti pro celou rodinu i vaše mazlíčky.</p>
      </div>

      <div class="cards-grid">
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3801.webp" alt="Vánoční scéna u sklípku" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>Vánoční scéna u sklípku</h3>
            <p>Kouzelná venkovní scéna na zahradě s netradičním kamenným sklípkem v pozadí. Vůně jehličí a kakaa, útulná atmosféra, hřejivé vlněné deky a sváteční lucernička. Žádné umělé ateliérové pozadí, ale autentická severská atmosféra.</p>
          </div>
        </div>
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3873.webp" alt="Teplé kakao, čaj i mazlíčci" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>Teplé kakao, čaj i mazlíčci</h3>
            <p>Pro děti máme připravené lahodné teplé kakao a drobné cukroví, pro dospělé horký čaj z termosky na zahřátí. Doba 30–45 minut je ideální délka. Domácí mazlíčci jsou srdečně vítáni – pejsci se venku cítí skvěle a bezpečně.</p>
          </div>
        </div>
        <div class="card has-photo">
          <div class="card-photo">
            <img src="/images/thumbnails/christmas/IMG_3848.webp" alt="8 fotek a dárek k výběru" loading="lazy" />
          </div>
          <div class="card-body">
            <h3>8 fotek & dárek k výběru</h3>
            <p>V ceně 1 800 Kč je 8 upravených fotografií (další za 150 Kč/ks). Pokud si vyberete nad 10 fotografií, automaticky ode mě dostanete vánoční dárek: 5 tištěných fotek a fotomagnetku s garancí dodání do Vánoc pod stromeček!</p>
          </div>
        </div>
      </div>

      <!-- Special Gift Bonus Banner -->
      <div class="gift-banner">
        <div class="gift-banner-icon">🎁</div>
        <div class="gift-banner-text">
          <h4>Vánoční bonus: Nad 10 vybraných fotek získáte dárek</h4>
          <p>Vyberte si ze své online galerie více než 10 fotografií a automaticky ode mě dostanete <strong>5× prémiový tisk fotografií</strong> a <strong>vánoční fotomagnetku</strong> na lednici s garancí dodání do Vánoc pod stromeček. Každá další fotografie nad rámec balíčku je za 150 Kč.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Real Photos Showcase Gallery Section -->
  <section class="xmas-gallery-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Ukázka z letošního focení</span>
        <h2>Jak vypadá vánoční focení u sklípku</h2>
        <p>Prohlédněte si skutečné záběry z naší vánoční zahrady. Autentické momentky, vůně jehličí, lucernička a sváteční atmosféra. Kliknutím fotografii zvětšíte.</p>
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

  <!-- Interactive Booking Section -->
  <section id="booking-section" class="booking-section">
    <div class="container">
      <div class="section-title">
        <span class="sub">Online rezervace</span>
        <h2>Vyberte si svůj volný termín</h2>
        <p>Klikněte na preferovanou sobotu a vyberte volný časový slot. Termín se po vyplnění formuláře ihned zarezervuje v kalendáři.</p>
      </div>

      {#if bookingSuccess}
        <!-- Success State -->
        <div class="success-box">
          <div class="success-icon">🎄</div>
          <h2>Termín máte zarezervovaný!</h2>
          <p class="success-sub">Děkuji za vaši rezervaci. Záznam byl úspěšně vytvořen v mém kalendáři.</p>
          
          <div class="summary-card">
            <div class="sum-row">
              <span>Termín:</span>
              <strong>{bookingResult.dayLabel}, {bookingResult.time}</strong>
            </div>
            <div class="sum-row">
              <span>Místo:</span>
              <span>Zahrada před kamenným sklípkem (přesnou adresu pošlu v potvrzení)</span>
            </div>
            <div class="sum-row">
              <span>Balíček:</span>
              <span>Vánoční focení 2026 (8 upravených fotografií, 30–45 min)</span>
            </div>
            <div class="sum-row">
              <span>Cena / Záloha:</span>
              <span>1 800 Kč (rezervační záloha 500 Kč, doplatek 1 300 Kč v den focení)</span>
            </div>
            <div class="sum-row">
              <span>Fotka navíc / Dárek:</span>
              <span>150 Kč / ks (nad 10 fotek dárek: 5× tisk + fotomagnetka s garancí do Vánoc)</span>
            </div>
            <div class="sum-row">
              <span>Kontakt:</span>
              <span>{bookingResult.name} ({bookingResult.phone})</span>
            </div>
          </div>

          <div class="next-steps">
            <h4>Co se stane dál?</h4>
            <p>Do 24 hodin se vám ozvu s podrobnými instrukcemi, informacemi k platbě zálohy (500 Kč) a tipy, jak se na focení teple obléknout.</p>
          </div>

          <button class="btn btn-outline" on:click={resetBooking}>Rezervovat další termín</button>
        </div>
      {:else}
        <!-- Booking Interface -->
        <div class="booking-wrapper">
          <!-- Step 1: Select Day -->
          <div class="step-card">
            <div class="step-header">
              <span class="step-num">1</span>
              <div>
                <h3>Zvolte si den focení</h3>
                <span class="step-hint">Listopad & Prosinec 2026</span>
              </div>
            </div>

            <div class="days-list">
              {#each days as day}
                {@const freeCount = getFreeSlotsCount(day, bookedSlots)}
                <button
                  type="button"
                  class="day-btn"
                  class:active={selectedDay.date === day.date}
                  class:full={freeCount === 0}
                  on:click={() => { selectedDay = day; selectedSlot = null; }}
                >
                  <div class="day-info">
                    <span class="day-label">{day.label}</span>
                    <span class="day-sub">{getDaySubLabel(day)}</span>
                  </div>
                  <span class="day-spots" class:full={freeCount === 0}>
                    {#if freeCount === 0}
                      Obsazeno
                    {:else if freeCount === 1}
                      1 volný čas
                    {:else if freeCount >= 2 && freeCount <= 4}
                      {freeCount} volné časy
                    {:else}
                      {freeCount} volných časů
                    {/if}
                  </span>
                </button>
              {/each}
            </div>
            <p class="single-term-note">
              ✨ <em>Všechny termíny probíhají v sobotu odpoledne pro nejkrásnější měkké přirozené světlo.</em>
            </p>
          </div>

          <!-- Step 2: Select Slot & Fill Form -->
          <div class="step-card" id="booking-form-box">
            <div class="step-header">
              <span class="step-num">2</span>
              <div>
                <h3>Časový slot pro {selectedDay.label}</h3>
                <span class="step-hint">Zvolte čas (focení trvá 30–45 minut)</span>
              </div>
            </div>

            <div class="slots-grid">
              {#each getSlotsForDay(selectedDay) as time}
                {@const isBooked = isSlotBooked(selectedDay.date, time, bookedSlots)}
                <button
                  type="button"
                  class="slot-btn"
                  class:booked={isBooked}
                  class:selected={selectedSlot === time}
                  disabled={isBooked}
                  on:click={() => selectSlot(time)}
                >
                  <span class="slot-time">{time}</span>
                  <span class="slot-status">{isBooked ? 'Obsazeno' : 'Volno'}</span>
                </button>
              {/each}
            </div>

            <!-- Form -->
            {#if selectedSlot}
              <form class="slot-form" on:submit={handleBookingSubmit}>
                <div class="selected-summary">
                  <div class="summary-top">
                    <span>Vybraný termín:</span>
                    <strong>{selectedDay.label} v {selectedSlot}</strong>
                  </div>
                  <div class="summary-details">
                    <span>🏷️ 1 800 Kč / 8 fotografií (záloha 500 Kč)</span>
                    <span>🎁 Nad 10 fotek: 5× tisk + fotomagnetka</span>
                  </div>
                </div>

                <div class="form-row">
                  <div class="form-group">
                    <label for="c-name">Jméno a příjmení *</label>
                    <input
                      id="c-name"
                      type="text"
                      bind:value={customerName}
                      placeholder="např. Lucie Nováková"
                      required
                    />
                  </div>
                  <div class="form-group">
                    <label for="c-phone">Telefonní číslo *</label>
                    <input
                      id="c-phone"
                      type="tel"
                      bind:value={customerPhone}
                      placeholder="+420 777 000 000"
                      required
                    />
                  </div>
                </div>

                <div class="form-group">
                  <label for="c-email">E-mailová adresa *</label>
                  <input
                    id="c-email"
                    type="email"
                    bind:value={customerEmail}
                    placeholder="lucie@email.cz"
                    required
                  />
                </div>

                <div class="form-group">
                  <label for="c-note">Kdo na focení dorazí? (děti, pejsci / mazlíčci, poznámka)</label>
                  <textarea
                    id="c-note"
                    bind:value={customerNote}
                    rows="3"
                    placeholder="např. 2 dospělí a 2 děti, dorazíme i s pejskem (border kolie)..."
                  ></textarea>
                </div>

                {#if bookingError}
                  <div class="error-banner">
                    ⚠️ {bookingError}
                  </div>
                {/if}

                <button type="submit" class="btn btn-gold btn-block" disabled={isSubmitting}>
                  {#if isSubmitting}
                    Ukládám rezervaci...
                  {:else}
                    Závazně rezervovat termín ({selectedSlot})
                  {/if}
                </button>
                <p class="form-disclaimer">
                  🔒 Rezervace je nezávazná do uhrazení rezervačního poplatku 500 Kč. Doplatek 1 300 Kč probíhá v den focení. Žádné skryté poplatky.
                </p>
              </form>
            {:else}
              <div class="select-prompt">
                {#if getFreeSlotsCount(selectedDay, bookedSlots) === 0}
                  <span class="prompt-icon">📅</span>
                  <p>Všechny časy pro tento den jsou již obsazené. Zvolte prosím vlevo některou z dalších volných sobot.</p>
                {:else}
                  <span class="prompt-icon">👆</span>
                  <p>Klikněte prosím výše na jeden ze zelených časových slotů, který vám nejvíce vyhovuje.</p>
                {/if}
              </div>
            {/if}
          </div>
        </div>
      {/if}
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

  .hero-highlights {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
    margin-bottom: 2.5rem;
    text-align: left;
  }

  @media (min-width: 768px) {
    .hero-highlights {
      grid-template-columns: repeat(4, 1fr);
    }
  }

  .hl-item {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.08);
    padding: 0.85rem 1rem;
    border-radius: 10px;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    font-size: 0.92rem;
  }

  .hl-icon {
    font-size: 1.35rem;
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

  .btn-block {
    width: 100%;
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

  /* Special Gift Banner */
  .gift-banner {
    margin-top: 2rem;
    background: linear-gradient(135deg, rgba(201, 168, 124, 0.12) 0%, rgba(255, 255, 255, 0.03) 100%);
    border: 1px solid rgba(201, 168, 124, 0.35);
    border-radius: 12px;
    padding: 1.5rem 1.75rem;
    display: flex;
    align-items: center;
    gap: 1.25rem;
  }

  .gift-banner-icon {
    font-size: 2.25rem;
    flex-shrink: 0;
  }

  .gift-banner-text h4 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 1.2rem;
    color: #e5b982;
    margin: 0 0 0.35rem;
  }

  .gift-banner-text p {
    margin: 0;
    color: #d0d0d0;
    font-size: 0.95rem;
    line-height: 1.5;
  }

  /* Booking Section */
  .booking-section {
    scroll-margin-top: 80px;
    padding: 5rem 0;
    background: #111010;
    border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  }

  .booking-wrapper {
    display: grid;
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  @media (min-width: 860px) {
    .booking-wrapper {
      grid-template-columns: 1fr 1.35fr;
    }
  }

  .step-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 14px;
    padding: 1.75rem;
  }

  .step-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1.5rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.07);
  }

  .step-num {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: #c9a87c;
    color: #121212;
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
  }

  .step-header h3 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 1.25rem;
    color: #f5f5f5;
    margin: 0;
  }

  .step-hint {
    font-size: 0.85rem;
    color: #8c8c8c;
  }

  /* Days List */
  .days-list {
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
  }

  .day-btn {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.95rem 1.15rem;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 8px;
    color: #ddd;
    cursor: pointer;
    font-size: 0.95rem;
    transition: all 0.2s ease;
    text-align: left;
  }

  .day-btn:hover {
    background: rgba(255, 255, 255, 0.07);
    border-color: rgba(201, 168, 124, 0.3);
  }

  .day-btn.active {
    background: rgba(201, 168, 124, 0.12);
    border-color: #c9a87c;
    color: #fff;
  }

  .day-info {
    display: flex;
    flex-direction: column;
    gap: 0.15rem;
    text-align: left;
  }

  .day-label {
    font-weight: 600;
    font-size: 1rem;
    color: #f5f5f5;
  }

  .day-sub {
    font-size: 0.78rem;
    color: #8c8c8c;
  }

  .day-btn.active .day-sub {
    color: #e5b982;
  }

  .day-spots {
    font-size: 0.8rem;
    color: #2ecc71;
    background: rgba(46, 204, 113, 0.12);
    padding: 0.25rem 0.65rem;
    border-radius: 20px;
    font-weight: 500;
  }

  .day-spots.full {
    background: rgba(231, 76, 60, 0.15);
    color: #e74c3c;
  }

  .day-btn.full {
    opacity: 0.6;
  }

  .single-term-note {
    margin-top: 1rem;
    font-size: 0.85rem;
    color: #8c8c8c;
    line-height: 1.5;
  }

  .single-term-note em {
    color: #b5b5b5;
  }

  /* Slots Grid */
  .slots-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.85rem;
    margin-bottom: 1.75rem;
  }

  @media (min-width: 600px) {
    .slots-grid {
      grid-template-columns: repeat(4, 1fr);
    }
  }

  .slot-btn {
    min-width: 0;
    padding: 0.95rem 1rem;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 8px;
    color: #fff;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.25rem;
    transition: all 0.2s ease;
  }

  .slot-btn:hover:not(:disabled) {
    border-color: #c9a87c;
    background: rgba(201, 168, 124, 0.08);
  }

  .slot-btn.selected {
    background: #c9a87c;
    border-color: #c9a87c;
    color: #121212;
  }

  .slot-btn.selected .slot-status {
    color: #121212;
  }

  .slot-btn.booked {
    opacity: 0.35;
    background: rgba(255, 255, 255, 0.02);
    border-color: rgba(255, 255, 255, 0.05);
    cursor: not-allowed;
    text-decoration: line-through;
  }

  .slot-time {
    font-size: 1.05rem;
    font-weight: 600;
  }

  .slot-status {
    font-size: 0.72rem;
    color: #2ecc71;
    letter-spacing: 0.03em;
  }

  .slot-btn.booked .slot-status {
    color: #e74c3c;
    text-decoration: none;
  }

  .select-prompt {
    text-align: center;
    padding: 2.5rem 1rem;
    background: rgba(255, 255, 255, 0.02);
    border: 1px dashed rgba(255, 255, 255, 0.1);
    border-radius: 10px;
    color: #8c8c8c;
  }

  .prompt-icon {
    font-size: 2rem;
    display: block;
    margin-bottom: 0.5rem;
  }

  /* Form */
  .slot-form {
    background: rgba(255, 255, 255, 0.02);
    border: 1px solid rgba(201, 168, 124, 0.35);
    border-radius: 10px;
    padding: 1.5rem;
  }

  .selected-summary {
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
    background: rgba(201, 168, 124, 0.1);
    border: 1px solid rgba(201, 168, 124, 0.35);
    padding: 1rem 1.15rem;
    border-radius: 8px;
    margin-bottom: 1.5rem;
  }

  .summary-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 1rem;
    color: #f5f5f5;
  }

  .summary-top strong {
    color: #e5b982;
  }

  .summary-details {
    display: flex;
    flex-wrap: wrap;
    gap: 0.85rem;
    font-size: 0.82rem;
    color: #c9a87c;
    border-top: 1px solid rgba(201, 168, 124, 0.2);
    padding-top: 0.5rem;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  @media (min-width: 580px) {
    .form-row {
      grid-template-columns: 1fr 1fr;
    }
  }

  .form-group {
    margin-bottom: 1.15rem;
    text-align: left;
  }

  .form-group label {
    display: block;
    font-size: 0.88rem;
    color: #c9a87c;
    margin-bottom: 0.4rem;
  }

  .form-group input,
  .form-group textarea {
    width: 100%;
    background: rgba(0, 0, 0, 0.5);
    border: 1px solid rgba(255, 255, 255, 0.15);
    border-radius: 6px;
    padding: 0.75rem 0.9rem;
    color: #fff;
    font-size: 0.95rem;
    transition: border-color 0.2s ease;
    box-sizing: border-box;
  }

  .form-group input:focus,
  .form-group textarea:focus {
    outline: none;
    border-color: #c9a87c;
  }

  .form-disclaimer {
    font-size: 0.78rem;
    color: #777;
    text-align: center;
    margin-top: 0.85rem;
    margin-bottom: 0;
  }

  .error-banner {
    background: rgba(231, 76, 60, 0.15);
    border: 1px solid rgba(231, 76, 60, 0.4);
    color: #ff7675;
    padding: 0.75rem 1rem;
    border-radius: 6px;
    font-size: 0.9rem;
    margin-bottom: 1.15rem;
  }

  /* Success View */
  .success-box {
    max-width: 650px;
    margin: 0 auto;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(201, 168, 124, 0.4);
    border-radius: 14px;
    padding: 2.5rem 2rem;
    text-align: center;
  }

  .success-icon {
    font-size: 3.5rem;
    margin-bottom: 1rem;
  }

  .success-box h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 2rem;
    color: #f7f7f7;
    margin-bottom: 0.5rem;
  }

  .success-sub {
    color: #a8a8a8;
    margin-bottom: 2rem;
  }

  .summary-card {
    background: rgba(0, 0, 0, 0.4);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 10px;
    padding: 1.25rem 1.5rem;
    margin-bottom: 2rem;
    text-align: left;
  }

  .sum-row {
    display: flex;
    justify-content: space-between;
    padding: 0.6rem 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    font-size: 0.92rem;
  }

  .sum-row:last-child {
    border-bottom: none;
  }

  .sum-row span:first-child {
    color: #8c8c8c;
  }

  .sum-row strong,
  .sum-row span:last-child {
    color: #e5b982;
  }

  .next-steps {
    text-align: left;
    background: rgba(201, 168, 124, 0.08);
    border-left: 3px solid #c9a87c;
    padding: 1rem 1.25rem;
    border-radius: 0 8px 8px 0;
    margin-bottom: 2rem;
  }

  .next-steps h4 {
    margin: 0 0 0.35rem 0;
    color: #f5f5f5;
    font-size: 0.98rem;
  }

  .next-steps p {
    margin: 0;
    color: #b0b0b0;
    font-size: 0.88rem;
    line-height: 1.5;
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
