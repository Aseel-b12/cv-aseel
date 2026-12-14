<!doctype html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>أسيل باوجيه | مطورة واجهات ومصممة UI/UX</title>
  <meta name="description" content="الموقع الشخصي لـ أسيل باوجيه: مشاريع، أعمال، ووسائل تواصل." />
  <meta name="theme-color" content="#FBF2ED" />

  <!-- Fonts: Tajawal (Arabic) + Inter (English) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: "#FBF2ED",
            sage: "#CDD5C6",
            sand: "#EDE9BD",
            mist: "#E7EAF4",
            ink: "#1E221D",
            ink2: "#50574E"
          },
          fontFamily: {
            ar: ["Tajawal", "system-ui", "sans-serif"],
            en: ["Inter", "system-ui", "sans-serif"]
          }
        }
      }
    };
  </script>

  <style>
    :root {
      --bg: #FBF2ED;
      --sage: #CDD5C6;
      --sand: #EDE9BD;
      --mist: #E7EAF4;
      --ink: #1E221D;
      --ink2: #50574E;
      --line: rgba(30, 34, 29, 0.12);
    }

    html[dir="rtl"] body { font-family: "Tajawal", system-ui, sans-serif; }
    html[dir="ltr"] body { font-family: "Inter", system-ui, sans-serif; }

    body {
      background:
        radial-gradient(900px 520px at 88% -8%, rgba(205, 213, 198, 0.55), transparent 62%),
        radial-gradient(840px 520px at 10% 6%, rgba(237, 233, 189, 0.62), transparent 60%),
        radial-gradient(920px 600px at 50% 96%, rgba(231, 234, 244, 0.65), transparent 62%),
        var(--bg);
      color: var(--ink);
    }

    /* Subtle organic grain */
    .noise {
      background-image:
        radial-gradient(rgba(30, 34, 29, 0.03) 1px, transparent 0),
        radial-gradient(rgba(30, 34, 29, 0.025) 1px, transparent 0);
      background-size: 26px 26px;
      background-position: 0 0, 13px 13px;
    }

    /* Card surface */
    .soft-card {
      background: rgba(255, 255, 255, 0.62);
      border: 1px solid rgba(30, 34, 29, 0.10);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      box-shadow: 0 18px 46px rgba(30, 34, 29, 0.06);
      transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
    }
    .soft-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 24px 58px rgba(30, 34, 29, 0.10);
      border-color: rgba(30, 34, 29, 0.18);
    }

    .pill {
      border: 1px solid rgba(30, 34, 29, 0.14);
      background: rgba(255, 255, 255, 0.65);
    }

    /* Reveal animation */
    .reveal {
      opacity: 0;
      transform: translateY(14px);
      transition: opacity 0.65s ease, transform 0.65s ease;
    }
    .reveal.in {
      opacity: 1;
      transform: translateY(0);
    }

    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
      .soft-card { transition: none; }
    }
  </style>
</head>

<body class="noise min-h-screen antialiased selection:bg-[#CDD5C6] selection:text-[#1E221D]">
  <!-- Top Nav -->
  <header class="sticky top-0 z-40 border-b border-black/10 bg-[#FBF2ED]/80 backdrop-blur-md">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3.5 sm:px-6">
      <a href="#top" class="flex items-center gap-3 font-extrabold tracking-tight">
        <span class="grid h-10 w-10 place-items-center rounded-2xl border border-black/10 bg-[#CDD5C6]/75 shadow-sm">
          <!-- Simple geometric monogram SVG -->
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M5 18L12 5L19 18" stroke="#1E221D" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M7.6 14.2H16.4" stroke="#1E221D" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </span>
        <div class="leading-tight">
          <div class="text-base sm:text-lg" data-i18n="brandName">أسيل باوجيه</div>
          <div class="text-xs font-medium text-[#50574E]" data-i18n="brandSub">Front-End & UI/UX</div>
        </div>
      </a>

      <!-- Desktop nav -->
      <nav class="hidden items-center gap-7 text-sm font-semibold text-[#50574E] md:flex" aria-label="Primary">
        <a href="#about" class="transition hover:text-[#1E221D]" data-i18n="navAbout">نبذة عني</a>
        <a href="#work" class="transition hover:text-[#1E221D]" data-i18n="navWork">المشاريع</a>
        <a href="#skills" class="transition hover:text-[#1E221D]" data-i18n="navSkills">المهارات</a>
        <a href="#contact" class="transition hover:text-[#1E221D]" data-i18n="navContact">التواصل</a>
      </nav>

      <div class="flex items-center gap-2">
        <!-- Language Toggle -->
        <button id="langToggle" type="button"
          class="pill inline-flex items-center gap-2 rounded-full px-3.5 py-2 text-xs font-extrabold text-[#1E221D] shadow-sm transition hover:bg-white">
          <span class="h-2 w-2 rounded-full bg-[#1E221D]"></span>
          <span id="langLabel">English</span>
        </button>

        <!-- Primary CTA -->
        <a href="#contact"
          class="hidden rounded-full bg-[#1E221D] px-4 py-2 text-xs font-extrabold text-[#FBF2ED] shadow-sm transition hover:opacity-90 sm:inline-flex"
          data-i18n="navCta">تواصلي معي</a>

        <!-- Mobile Menu Button -->
        <button id="menuBtn" type="button" aria-expanded="false" aria-controls="mobileMenu"
          class="pill grid h-9 w-9 place-items-center rounded-full md:hidden" title="Menu">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M4 7H20M4 12H20M4 17H20" stroke="#1E221D" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Mobile Nav -->
    <div id="mobileMenu" class="hidden border-t border-black/10 bg-[#FBF2ED]/95 px-4 py-3 md:hidden">
      <div class="flex flex-col gap-2 text-sm font-bold text-[#1E221D]">
        <a href="#about" class="rounded-xl px-3 py-2 hover:bg-white/70" data-i18n="navAbout">نبذة عني</a>
        <a href="#work" class="rounded-xl px-3 py-2 hover:bg-white/70" data
