---
title: "Two · Funzionalita"
type: reference
qmd: "Two Funzionalita indice delle fonti consolidate"
tags: [wiki, reference, laraxot]
updated: 2026-12-23
---

# Two · Funzionalita

Le sezioni conservano i testi delle fonti elencate. Le indicazioni storiche vanno confrontate con le decisioni e i contratti correnti.

- [Conflict Resolution — Theme Two](#conflict-resolution-a4141ba3a2) · `conflict-resolution.md`
- [Alias/superseded rimossi](#aliases-removed-0e2821cd70) · `digests/aliases-removed.md`
- [Sorgenti dei layout email «Buone feste 2026»](#readme-5e09d24460) · `mail-layouts-natale-2026/README.md`
- [01](#01-02b0eb4941) · `prompts/01.md`
- [Homepage Replication & Improvement Plan](#replicate-0e265cc0a8) · `replikate/replicate.md`
- [Inbound marketing e link in ingresso per sottana.com](#inbound-marketing-d68691c51f) · `seo/inbound-marketing.md`
- [sottana.com: piano per il primo posto su Google](#posizionamento-google-f93b14dc0c) · `seo/posizionamento-google.md`
- [sottana.com: profili esterni (Google, Search Console, LinkedIn, Facebook, PagineGialle)](#profili-esterni-432190f52c) · `seo/profili-esterni.md`
- [Analisi Comparativa Siti - TechPlanner vs Consulenza Sicurezza](#site-comparison-6a286bc65e) · `site-comparison.md`
- [Stato Attuale del Progetto di Replica](#stato-replica-b26b9dd92b) · `stato-replica.md`
- [Two - User Research](#user-research-5e269cacf7) · `user-research.md`
- [User Research - Theme Two](#user-research-48c8d57f4a) · `user_research.md`
- [Validazione frontoffice a fondo](#validation-in-depth-54fd79a368) · `validation-in-depth.md`
- [Vite Build Guide - Theme Two](#vite-build-guide-9671408766) · `vite-build-guide.md`
- [walk01](#walk01-e2e9f4d74d) · `walk01.md`
- [Ponytail audit — Two](#ponytail-audit-d481ec70c6) · `wiki/concepts/ponytail-audit.md`
- [Cartelle root maiuscole — tema Two](#theme-root-uppercase-folders-f5fae741d5) · `wiki/concepts/theme-root-uppercase-folders.md`
- [README](#readme-33175a5247) · `wiki/readme.md`

<a id="conflict-resolution-a4141ba3a2"></a>

## Conflict Resolution — Theme Two

Fonte `conflict-resolution.md`

# Conflict Resolution — Theme Two

## Summary
- **Files resolved**: 2
- **Strategy**: Keep HEAD/local (ours) side
- **Root cause**: Nested stash-on-merge conflicts

## Backlinks
- [Root conflict resolution report](../../../../../../docs/conflict-resolution-report.md)


<a id="aliases-removed-0e2821cd70"></a>

## Alias/superseded rimossi

Fonte `digests/aliases-removed.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "Alias/superseded rimossi"
type: digest
status: active
qmd: "digest ceiling 100 aliases-removed"
~~~

</details>

# Alias/superseded rimossi

Rimossi 4 stub alias/superseded:

- `FINAL-SUMMARY.md`
- `REPLICATION-COMPLETE.md`
- `UI-UX-improvement-plan.md`
- `comparative-analysis-2025.md`


<a id="readme-5e09d24460"></a>

## Sorgenti dei layout email «Buone feste 2026»

Fonte `mail-layouts-natale-2026/README.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "Sorgenti dei layout email «Buone feste 2026»"
type: guide
created: 2026-12-11
updated: 2026-12-14
issues:
  - "https://github.com/laraxot/base_techplanner_fila5/issues/427"
related:
  - ../stories/0015-mail-layouts-natale-2026.story.md
  - ../../../../Modules/Notify/docs/adr/0008-seasonal-mail-layouts-are-email-safe.md
~~~

</details>

# Sorgenti dei layout «Buone feste 2026»

I cinque file `resources/mail-layouts/natale-2026-*.html` sono **generati**. Per cambiare una data,
un contatto o un colore, modifica `gen_layouts.py` e rigenera: correggere a mano un solo file fa
divergere gli altri quattro.

| File | Cosa fa |
|---|---|
| `gen_layouts.py` | genera i 5 layout; date, contatti, dark mode e footer sono definiti una volta sola |
| `render-frames.sh` | rende i fotogrammi PNG dell'SVG animato con Chrome headless |
| `encode.mjs` | codifica i fotogrammi in GIF: una palette per tutti i fotogrammi, frame differenziali |
| `verify.mjs` | decodifica la GIF e la confronta con i PNG (errore medio, loop, ritardo) |
| `gen_ferie.py` | genera `natale-2026-8-ferie.html` e `ferie-natale-2026.ics` (ferie 24/12–6/01, rientro giovedì 7/01); importa gli helper di `gen_layouts.py` |
| `gen_scenes.py` | disegna le scene v6 (chiusura) e v7 (raggi X) con l'elefante parametrico ridisegnato (ADR Notify 0009) |
| `gen_topic_icons.py` | icone a tema: accensione, camice piombato, dosimetro, scadenzario, domanda, lampadina |
| `export-png.sh` | esporta SVG in PNG 2× trasparenti con Chrome headless |

```bash
# layout
python3 gen_layouts.py ../../resources/mail-layouts
python3 gen_ferie.py ../../resources/mail-layouts ../../public/images/mail/christmas-2026

# scene v6/v7 (poi rendi e codifica come sotto, con elephant-santa-chiusura / elephant-santa-raggi-x)
python3 gen_scenes.py ../../public/images/mail/christmas-2026

# mascotte animata: 16 fotogrammi da 150 ms, cioè un loop da 2,4 s; tutte le durate CSS dell'SVG lo dividono
export CHROME=~/.cache/puppeteer/chrome-headless-shell/<versione>/chrome-headless-shell-linux64/chrome-headless-shell
./render-frames.sh ../../public/images/mail/christmas-2026/elephant-santa.svg /tmp/frames 1200 16 150
npm install --prefix /tmp/giftool gifenc@1.0.3 pngjs@7.0.0 omggif@1.0.10   # strumenti, non dipendenze del progetto
NODE_PATH=/tmp/giftool/node_modules node encode.mjs /tmp/frames ../../public/images/mail/christmas-2026/elephant-santa.gif 150
```

Le icone stanno in `public/images/mail/christmas-2026/icons/`: ogni `.svg` è la sorgente del `.png`
con lo stesso nome, esportato a 2× con sfondo trasparente.

Sul server di produzione Chrome headless manca di alcune librerie. Si scaricano con
`apt-get download libnss3 libnspr4 libgbm1 libasound2t64 libatk1.0-0t64 libatk-bridge2.0-0t64
libatspi2.0-0t64 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 libxrender1 libxi6`, si estraggono
con `dpkg -x` in una cartella temporanea e si mette quella cartella in `LD_LIBRARY_PATH`. Non serve
root e non si installa nulla nel sistema.

Test: `Themes/Two/tests/Unit/ChristmasMailLayouts2026Test.php` (sorgente) e
`Modules/Notify/tests/Feature/Mail/ChristmasLayoutsThroughSpatieEmailTest.php` (select + SpatieEmail).

La scena `elephant-santa-ferie` è la sera della chiusura con il cartello «fino al 6 gennaio»: la genera `gen_scenes.py`
e si rende come le altre. Gli script `.mjs` vanno copiati nella cartella dove sono installati `gifenc`/`pngjs`/`omggif`:
i moduli ES ignorano `NODE_PATH`.


<a id="01-02b0eb4941"></a>

## 01

Fonte `prompts/01.md`

potresti creare un blade compoent class Head dentro il modulo Cms o il modulo Seo o in entrami che devono tenere al loro interno
 <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>{{ $layoutHead->title }}</title>
        <meta name="description" content="{{ $description ?: $layoutAppName }}">
        @if ($layoutHead->robots !== null)
            <meta name="robots" content="{{ $layoutHead->robots }}">
        @endif
        {{-- Verde istituzionale dell'intestazione (#007a52): colora la barra del browser sul telefono. --}}
        <meta name="theme-color" content="#007a52">
        <meta property="og:type" content="website">
        <meta property="og:site_name" content="{{ $layoutAppName }}">
        <meta property="og:title" content="{{ $layoutHead->title }}">
        <meta property="og:description" content="{{ $description ?: $layoutAppName }}">
        <meta property="og:url" content="{{ url()->current() }}">
        <meta property="og:locale" content="{{ $layoutHead->ogLocale }}">
        <meta name="twitter:card" content="summary">
        <meta name="twitter:title" content="{{ $layoutHead->title }}">
        <meta name="twitter:description" content="{{ $description ?: $layoutAppName }}">
        @if ($bodyPage === 'homepage')
            <script type="application/ld+json">
                {!! json_encode([
                    chr(64).'context' => 'https://schema.org',
                    '@type' => 'WebSite',
                    'name' => $layoutAppName,
                    'url' => url('/'.app()->getLocale()),
                    'inLanguage' => app()->getLocale(),
                    'description' => $description ?: $layoutAppName,
                ], JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE) !!}
            </script>
        @endif
        <x-layouts.seo-links />

        {{-- PHILOSOPHY: TailwindCSS + Alpine.js ONLY. NO Bootstrap Italia JS/CSS. --}}
        {{-- See: docs/architecture/tailwind-alpine-philosophy.md --}}

        {{--
            Dark mode boot: MUST stay inline and run before first paint.
            Vite `app.js` is `type="module"` (deferred) → spostare qui dentro il bundle causerebbe FOUC.
            La chiave `dark_mode` è definita anche in resources/js/theme/dark-mode.js (DRY logico: tenerle allineate).
        --}}
        <script>
            if (typeof Storage !== 'undefined' && localStorage.getItem('dark_mode') === 'true') {
                document.documentElement.classList.add('dark');
            }
        </script>
        {{-- [x-cloak]: definito in resources/css/app.css --}}

        {{--
            Alpine component registration bootstrap.
            Vite app.js e' type="module" defer → arriva dopo Alpine.
            alpine:init si attiva durante il boot di Alpine (dentro @livewireScripts),
            quindi questo listener deve essere registrato PRIMA.
            Pattern: canonico Alpine, identico al dark-mode anti-FOUC sopra.
        --}}
        <script>
            document.addEventListener('alpine:init', function () {
                Alpine.data('mobileMenu', () => ({
                    isOpen: false,
                    isMobileBreakpoint: false,
                    init() {
                        this.checkBreakpoint();
                        window.addEventListener('resize', () => this.checkBreakpoint());
                    },
                    toggle() { this.isOpen = !this.isOpen; },
                    open() { this.isOpen = true; },
                    close() { this.isOpen = false; },
                    checkBreakpoint() {
                        this.isMobileBreakpoint = window.innerWidth < 768;
                        if (!this.isMobileBreakpoint && this.isOpen) this.close();
                    },
                    isMobile() { return this.isMobileBreakpoint; },
                    closeOnItemClick() { if (this.isMobileBreakpoint) this.close(); },
                }));
            });
        </script>

        @livewireStyles
        @filamentStyles
        @vite(['resources/css/app.css'], 'themes/Sixteen')
        {{-- Critical FOUC guard: Vite CSS ~1.4MB; senza questo #head-section resta trasparente 300–600ms --}}
        <style id="sixteen-critical-fouc">
            #head-section.bg-primary { background-color: #007a52 !important; }
            #head-section #welcome-heading,
            #head-section #fc-home-hero-heading,
            #head-section .lead,
            #head-section .title-xsmall-semi-bold,
            #head-section .title-xxxlarge { color: #ffffff !important; }
            #head-section .btn-hero-primary { background:#fff !important; color:#007a52 !important; border:0 !important; }
            #head-section .btn-hero-secondary { background:rgb(255 255 255 / 14%) !important; color:#fff !important; border:2px solid #fff !important; }
            [x-cloak] { display: none !important; }
        </style>
        @stack('styles')
    </head>
    e integrarci dentro anche https://laravel.com/framework/docs/head , https://github.com/laravel/head  poi studia in internet come portare la seo al massimo , ricorda di studiare ed integrare anche https://schema.org/, ti ricordo che in questo progetto stiamo utilizzando il tema Two, e devi controllare che tutto continui a funzionare percio' dovrai utilizzare di sicuro playwright-mcp, puppetter e installati e configurati tutto quello che ti serve per fare screenshots e controllare al meglio visuale andando sempre molto molto a fondo, fai tutto utilizzando https://github.com/affaan-m/ecc + https://pasqualepillitteri.it/news/170/bmad-framework-claude-code-sviluppo-agile + https://github.com/bmad-code-org/bmad-method + https://docs.bmad-method.org/ + https://github.com/bmad-code-org + https://alirezarezvani.github.io/claude-skills/skills/engineering/llm-wiki/ + https://medium.com/@tahirbalarabe2/build-an-ai-second-brain-llm-wiki-pattern-with-claude-code-and-obsidian-fc41cc213d50 , ricorda di andare molto a fondo , ragionare molto, capire a fondo il senso , mettere tutto in discussione, discutere con gli altri agenti ai, implementare controllare , pero' prima devi creare tutti i documenti con ecc e bmad


<a id="replicate-0e265cc0a8"></a>

## Homepage Replication & Improvement Plan

Fonte `replikate/replicate.md`

# Homepage Replication & Improvement Plan

## Target: https://lightseagreen-dogfish-560272.hostingersite.com/
## Our Site: http://127.0.0.1:8000/it

---

## Target Site Analysis (Screenshots taken Feb 2026)

### Section Structure (top to bottom)

1. **Sticky Navigation Bar**
   - Left: Brand name "Marco Sottana" + subtitle "Consulenza Sicurezza"
   - Center: Home | Chi Siamo | Servizi | Blog | FAQ | Contatti
   - Right: CTA button "Richiedi Consulenza" (green bg with phone icon)
   - Dark blue background (#1e3a5f approx), sticky on scroll

2. **Hero Section**
   - Full-width background image (doctor/technician working)
   - Dark overlay (~60% opacity)
   - Large bold title (white, ~48-60px)
   - Description paragraph (white/80%)
   - Two CTAs: Primary (green bg) + Secondary (outline white)
   - **Bottom stats bar**: 3 inline stats ("100% Conformità", "Certificato", "Rapido") with labels

3. **Services Cards** (3 columns)
   - White cards with colored top border (teal/emerald)
   - Circle icon at top
   - Title, description
   - "Scopri di più →" link
   - Clean shadow, rounded corners

4. **Why Critical Section**
   - Pre-title in green uppercase ("SICUREZZA E COMPLIANCE")
   - Bold centered title
   - Subtitle paragraph
   - 4 cards in a row: icon (colored bg), title, description

5. **Sectors/Specializations** (2 columns)
   - Two side-by-side cards with colored gradient headers
   - Left: "Odontoiatria" (teal/green gradient)
   - Right: "Medicina Veterinaria" (dark blue/teal gradient)
   - Each has list items with circle icons

6. **What We Check** (split layout)
   - Left: Title, description paragraph, highlighted callout box (orange/amber bg)
   - Right: Stacked list of items with colored icons

7. **Testimonials** (2x2 grid)
   - Avatar, name, company, location
   - Star rating (5 stars yellow)
   - Italic quoted text
   - Date at bottom
   - Quote icon (large, faded) at top-right

8. **Resources/Downloads**
   - Blue gradient background (similar to hero colors)
   - Title, description
   - 2 download cards with icon, title, description, orange CTA button

9. **Newsletter Signup**
   - Gradient background (dark blue → teal → green)
   - Mail icon
   - Title, description
   - Email input + "Iscriviti" button
   - Disclaimer text

10. **Footer**
    - Dark background
    - 4 columns: Brand info + social, Certifications, Services list, Contact info
    - Bottom bar: Copyright + Privacy/Terms links

---

## Current Site Issues

1. **Layout**: Uses sidebar layout (2-column) - should be full-width
2. **Navigation**: Shows "Laravel" text, no proper nav
3. **Hero**: Has glass panel overlay, DaisyUI classes - needs professional redesign
4. **Content**: Generic TechPlanner content, not domain-specific
5. **Block rendering**: Uses `ui::components.blocks.{type}` - blocks must match type names
6. **Missing blocks**: No sectors, checklist, resources/downloads blocks
7. **Styling**: Mix of DaisyUI and Tailwind - needs consistent Tailwind approach

---

## Implementation Plan

### Phase 1: Layout & Navigation
- [x] Remove sidebar from home.blade.php → full-width
- [x] Update navigation with professional sticky header

### Phase 2: Block Components (in Themes/Two/resources/views/components/blocks/)
- [x] hero/main.blade.php → Full-width hero with stats bar
- [x] services/cards.blade.php → 3 cards with colored top border
- [x] why-critical/grid.blade.php → Pre-title + 4 icon cards
- [x] sectors/cards.blade.php → NEW: 2-column specialty cards with lists
- [x] checklist/split.blade.php → NEW: Split layout with icon list
- [x] testimonials/carousel.blade.php → 2x2 grid with dates
- [x] resources/downloads.blade.php → NEW: Blue gradient + download cards
- [x] newsletter/signup.blade.php → Gradient + email form
- [x] cta/banner.blade.php → Gradient CTA section

### Phase 3: Content (home.json)
- [x] Update all content blocks with TechPlanner-specific content

### Phase 4: SEO & Marketing Improvements
- Proper meta tags, structured data
- Schema.org markup
- Open Graph tags
- Newsletter integration ready
- AdSense placeholder areas

---

## Color Palette (from target, adapted for TechPlanner)
- **Primary Dark**: #1e3a5f (navy blue - navigation, footer)
- **Primary**: #2563eb (blue - accents, links)
- **Accent**: #059669 (emerald - CTAs, highlights)
- **Accent Secondary**: #f97316 (orange - important CTAs)
- **Background**: #f8fafc (light gray sections)
- **Text Primary**: #111827 (near black)
- **Text Secondary**: #6b7280 (gray)

## Typography
- Headings: Inter/System font, bold/extrabold
- Body: Inter/System font, regular
- Hero title: 48-60px
- Section titles: 32-40px
- Body: 16-18px

---

## Improvements Over Target (our site should be BETTER)

1. **Performance**: Lazy loading images, optimized SVGs
2. **Animations**: Subtle scroll animations with Intersection Observer
3. **Accessibility**: WCAG 2.1 AA compliance, proper ARIA labels
4. **SEO**: Schema.org JSON-LD, proper heading hierarchy, meta descriptions
5. **Multilingual**: All content translatable via JSON, hreflang tags
6. **AdSense Ready**: Strategic ad placement areas
7. **Inbound Marketing**: Lead magnets, newsletter, resource downloads
8. **Mobile First**: Superior mobile experience
9. **Dark Mode**: Optional dark mode support
10. **Microinteractions**: Hover effects, smooth transitions

---

*Last updated: February 2026*


<a id="inbound-marketing-d68691c51f"></a>

## Inbound marketing e link in ingresso per sottana.com

Fonte `seo/inbound-marketing.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "Inbound marketing e link in ingresso per sottana.com"
type: guide
created: 2026-12-13
updated: 2026-12-13
related:
  - ./posizionamento-google.md
  - ./profili-esterni.md
  - ../stories/0017-inbound-link-sottana.story.md
qmd: "inbound marketing backlink link in ingresso sottana service radioprotezione outreach ordini ANDI ANMVI fornitori social calendario UTM"
~~~

</details>

# Inbound marketing e link in ingresso (#63)

Obiettivo: far arrivare a sottana.com **link da siti che Google considera autorevoli sul tema** (ordini, associazioni, riviste del
settore dentale e veterinario, fornitori, enti locali) e **contatti di studi** che cercano radioprotezione, controlli RX,
elettromedicali e STRIMS in Veneto.

## Regole (perché alcune cose non si fanno)

- **Niente link comprati, scambi di massa, reti di blog, commenti spam, directory a pagamento senza traffico.** Violano le
  [norme antispam di Google](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) e possono costare la
  penalizzazione del sito. Un link vale se una persona vera lo mette perché la pagina è utile.
- I messaggi agli altri li **manda Marco** dal proprio indirizzo: un'agenzia o un agente che scrive a nome suo a ordini e
  associazioni rovina la relazione. Qui ci sono i testi pronti.
- Link ottenuti grazie a un rapporto commerciale (fornitore, sponsorizzazione di un evento) vanno bene; se pagati, Google chiede
  `rel="sponsored"`: non è un problema, portano comunque visite e fiducia.

## Le pagine da far linkare (asset)

| Pagina | Perché qualcuno la linka |
|---|---|
| [Scadenzario radioprotezione](https://sottana.com/it/blog/scadenzario-radioprotezione-studio) | Tabella di riferimento unica, citabile («puoi linkarla indicando la fonte»): l'asset principale |
| [Notifica di pratica radiologica](https://sottana.com/it/blog/notifica-preventiva-pratica-radiologica) | Risponde a una domanda ricorrente dei neo-titolari («la denuncia dell'apparecchio») |
| [STRIMS](https://sottana.com/it/services/strims) | Obbligo poco conosciuto, ordini e associazioni lo segnalano ai soci |
| [Radioprotezione veterinaria](https://sottana.com/it/blog/radioprotezione-clinica-veterinaria) | Poche guide pratiche in italiano per le cliniche veterinarie |
| [Dosimetro personale](https://sottana.com/it/blog/dosimetro-personale-studio-dentistico) | Domanda tipica delle assistenti alla poltrona |

## Bersagli, in ordine di valore

Verificare sempre il sito ufficiale e il referente prima di scrivere; nessun indirizzo è inventato qui, si cerca sul sito dell'ente.

1. **Profili che già esistono o vanno completati** (link subito, nessuna trattativa): Google Business, Bing Places, Apple Business
   Connect, PagineGialle, LinkedIn aziendale, Instagram. Testi in [profili-esterni.md](raccolta-funzionalita.md#profili-esterni-432190f52c). Stessi NAP ovunque.
2. **Associazioni di categoria dell'impresa**: Confartigianato Marca Trevigiana / CNA Treviso / Confcommercio (elenco associati,
   news «nuovi soci»), Camera di Commercio Treviso-Belluno (scheda impresa). Link stabili, territoriali.
3. **Ordini e associazioni dei clienti**: Commissione Albo Odontoiatri dell'OMCeO di Treviso, Venezia, Padova; ANDI e AIO sezioni
   provinciali; Ordini dei medici veterinari di Treviso/Venezia/Padova; ANMVI. Cosa proporre: **una serata formativa gratuita o
   un webinar** su STRIMS + scadenze (vale come aggiornamento per i soci), e chiedere di segnalare lo scadenzario nella newsletter.
   Pagina evento sul loro sito = link fortissimo.
4. **Riviste e portali di settore**: Odontoiatria33, Il Dentista Moderno, Dental Tribune Italia, AnmviOggi, la Settimana
   Veterinaria. Proporre un **articolo firmato** («STRIMS: cosa deve fare lo studio entro…», «Le 12 scadenze dello studio con RX»)
   con bio e link al sito. Non copiare il testo del blog: scriverlo nuovo, linkando lo scadenzario come fonte.
5. **Fornitori e partner**: depositi dentali e rivenditori di apparecchi RX / CBCT del Veneto, tecnici di assistenza, studi
   di consulenza sicurezza (RSPP) e commercialisti di studi medici. Proposta: pagina «partner» reciproca **solo se c'è davvero
   collaborazione** (installazioni seguite insieme), o una scheda tecnica «dopo l'installazione: notifica, benestare, STRIMS» che
   il rivenditore consegna al cliente con il link.
6. **Territorio**: Comune di Mogliano Veneto (elenco imprese, se esiste), giornali locali (Tribuna di Treviso, OggiTreviso) per una
   notizia vera (nuovo servizio STRIMS, una serata formativa).
7. **Digital PR con dati**: dopo un anno di verifiche, pubblicare dati aggregati e anonimi («su N apparecchi controllati in Veneto,
   il X% aveva…»). I dati originali sono ciò che i giornalisti linkano di più. Da fare solo con numeri veri.

## Testi pronti

### Ordine / associazione — proposta di serata formativa

> Oggetto: Proposta di incontro gratuito per gli iscritti: STRIMS e scadenze di radioprotezione
>
> Gentile Presidente / Segreteria,
> sono Marco Sottana, di Sottana Service (Mogliano Veneto): ci occupiamo di radioprotezione, controlli degli apparecchi RX e
> verifiche elettromedicali per studi dentistici e veterinari del Veneto.
> Molti colleghi ci chiedono chiarimenti sull'obbligo STRIMS (art. 48 D.Lgs 101/2020) e sulle scadenze periodiche dello studio.
> Proponiamo un incontro di un'ora, in sede o online, gratuito e senza contenuti commerciali, con una scheda riassuntiva per gli
> iscritti. Una sintesi è già pubblica qui: https://sottana.com/it/blog/scadenzario-radioprotezione-studio
> Se l'iniziativa interessa, possiamo concordare data e modalità.
> Cordiali saluti, Marco Sottana — Sottana Service — [telefono]

### Rivista di settore — proposta di articolo

> Oggetto: Proposta di articolo: le 12 scadenze dello studio con apparecchi RX
>
> Buongiorno, propongo alla redazione un articolo originale (circa 900 parole) per i lettori odontoiatri: le scadenze di
> radioprotezione, controlli RX, elettromedicali e STRIMS, con i riferimenti normativi aggiornati al D.Lgs 203/2022.
> Lavoro sul campo negli studi del Veneto come Sottana Service. Posso inviare una bozza entro una settimana.

### Fornitore / rivenditore RX

> Ciao [nome], quando installate un apparecchio RX in uno studio, il cliente poi ci chiede sempre notifica, benestare e STRIMS.
> Abbiamo scritto una guida chiara: https://sottana.com/it/blog/notifica-preventiva-pratica-radiologica — se vi è utile potete
> passarla ai clienti o linkarla dal vostro sito. Se vuoi, coordiniamo le prossime installazioni così il cliente non resta fermo.

## Calendario social (LinkedIn aziendale + Instagram)

Un post a settimana, il martedì mattina. Link con UTM per vedere in Analytics/Search Console da dove arrivano le visite.
Su Instagram il link va in bio o in una storia; serve un'immagine (copertina dell'articolo o una slide con la frase chiave).
Su LinkedIn pubblicare dalla pagina aziendale e ricondividere dal profilo personale di Marco (porta più visibilità).

### 2026-12-15 — `scadenzario-radioprotezione-studio`

Quante scadenze ha uno studio dentistico con apparecchi RX? Le abbiamo messe tutte in una tabella: radioprotezione, controlli RX, elettromedicali, formazione, STRIMS. Con la norma di riferimento accanto a ogni riga. Da stampare e appendere in segreteria.

👉 LinkedIn: https://sottana.com/it/blog/scadenzario-radioprotezione-studio?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/scadenzario-radioprotezione-studio?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#studiodentistico #radioprotezione #odontoiatria #veneto

### 2026-12-22 — `notifica-preventiva-pratica-radiologica`

La «denuncia» dell'apparecchio radiologico non esiste più: dal D.Lgs 101/2020 è la notifica preventiva di pratica. Va inviata 10 giorni prima (30 per i veterinari) ad ASL, Ispettorato del lavoro, Vigili del fuoco e ARPA. L'INAIL non c'entra.

👉 LinkedIn: https://sottana.com/it/blog/notifica-preventiva-pratica-radiologica?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/notifica-preventiva-pratica-radiologica?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#radioprotezione #studiodentistico #dlgs101

### 2027-01-05 — `dosimetro-personale-studio-dentistico`

«Dobbiamo mettere il dosimetro all'assistente?» Nella maggior parte degli studi dentistici no: il personale è classificato non esposto. Ecco chi decide, con quali soglie e quando la classificazione va rivista.

👉 LinkedIn: https://sottana.com/it/blog/dosimetro-personale-studio-dentistico?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/dosimetro-personale-studio-dentistico?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#radioprotezione #odontoiatria #sicurezzasullavoro

### 2027-01-12 — `radioprotezione-clinica-veterinaria`

In veterinaria il rischio radiologico ha un punto critico: chi tiene fermo l'animale. Obblighi della clinica, nulla osta per i portatili a domicilio, STRIMS e buone pratiche di contenimento.

👉 LinkedIn: https://sottana.com/it/blog/radioprotezione-clinica-veterinaria?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/radioprotezione-clinica-veterinaria?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#veterinaria #radioprotezione #medicoveterinario

### 2027-01-19 — `sicurezza-elettromedicali`

Ogni quanto vanno verificati riunito, autoclave e lampada polimerizzante? La CEI EN 62353 risponde: come dice il fabbricante, altrimenti tra 6 e 36 mesi, e sempre dopo una riparazione.

👉 LinkedIn: https://sottana.com/it/blog/sicurezza-elettromedicali?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/sicurezza-elettromedicali?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#elettromedicali #studiodentistico #CEI62353

### 2027-01-26 — `esperto-di-radioprotezione-cosa-fa`

Cosa fa davvero l'esperto di radioprotezione nel tuo studio, e quando va nominato? Prima ancora di accendere l'apparecchio RX.

👉 LinkedIn: https://sottana.com/it/blog/esperto-di-radioprotezione-cosa-fa?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/esperto-di-radioprotezione-cosa-fa?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#radioprotezione #odontoiatria

### 2027-02-02 — `formazione-radioprotezione-odontoiatri`

Corso di radioprotezione: due obblighi diversi, per il personale ogni 5 anni e per l'odontoiatra il 15% dei crediti ECM. Cosa ha cambiato il D.Lgs 203/2022.

👉 LinkedIn: https://sottana.com/it/blog/formazione-radioprotezione-odontoiatri?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/formazione-radioprotezione-odontoiatri?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#ECM #odontoiatria #radioprotezione

### 2027-02-09 — `camici-piombati-conservazione-controllo`

Un camice piombato piegato è un camice rotto. Come appenderli, pulirli e controllarli ogni anno, in studio dentistico e veterinario.

👉 LinkedIn: https://sottana.com/it/blog/camici-piombati-conservazione-controllo?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/camici-piombati-conservazione-controllo?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#radioprotezione #studiodentistico #veterinaria

### 2027-02-16 — `novita-dlgs-101-2020`

D.Lgs 101/2020 in pratica: cosa è cambiato per lo studio dentistico rispetto al vecchio 230/95.

👉 LinkedIn: https://sottana.com/it/blog/novita-dlgs-101-2020?utm_source=linkedin&utm_medium=social&utm_campaign=inbound-2027
👉 Instagram (link in bio o storia): https://sottana.com/it/blog/novita-dlgs-101-2020?utm_source=instagram&utm_medium=social&utm_campaign=inbound-2027

#dlgs101 #radioprotezione

## Recensioni Google (il fattore locale più forte)

Dopo ogni intervento chiuso bene, chiedere una recensione con il link diretto della scheda Google Business (si trova in Business
Profile → «Chiedi recensioni»). Rispondere a tutte, nominando il servizio («grazie per la verifica degli elettromedicali…»).
Mai recensioni false o incentivate: vietate da Google e dalla legge (Dir. UE 2019/2161, recepita nel Codice del consumo).

## Misura

- Search Console → Link: link esterni e pagine più linkate, una volta al mese.
- Search Console → Rendimento, filtro pagina: impressioni e clic dello scadenzario e degli articoli.
- Annotare qui sotto ogni link ottenuto (data, sito, pagina linkata).

| Data | Sito | Pagina linkata | Note |
|---|---|---|---|
| | | | |


<a id="posizionamento-google-f93b14dc0c"></a>

## sottana.com: piano per il primo posto su Google

Fonte `seo/posizionamento-google.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "sottana.com: piano per il primo posto su Google"
type: plan
status: active
created: 2026-11-19
updated: 2026-12-12
tags: [seo, google, local-seo, sottana.com, tema-two, techplanner]
qmd: "sottana.com seo google primo posto ricerca locale radioprotezione elettromedicali Treviso"
related:
  - ../../../../config/local/techplanner/metatag.php
  - ../../../../Modules/Cms/app/Actions/Head/BuildHeadSchemaAction.php
  - ../../../../Modules/Seo/app/Console/Commands/WriteRobotsTxtCommand.php
  - ../stories/0016-seo-parole-chiave-sottana.story.md
~~~

</details>

# sottana.com: piano per il primo posto su Google

Sito di **Sottana Service** (radioprotezione, verifiche elettromedicali e autorizzazioni sanitarie per studi dentistici
e cliniche veterinarie, Mogliano Veneto). Tenant `config/local/techplanner`, tema Two.

Nessuno può garantire il primo posto: Google decide da sé. In questa nicchia però la concorrenza locale è debole
(per «radioprotezione studi dentistici Treviso» oggi escono soprattutto tesi universitarie e PDF), quindi con il sito
indicizzato, la scheda Google Business Profile e qualche recensione il primo posto per le ricerche locali è realistico.

## Ricerche da presidiare

| Ricerca | Pagina che deve uscire |
|---|---|
| Sottana Service, sottana.com | home |
| **controllo (di) apparecchiature radiografiche in Veneto**, controllo apparecchi RX studio dentistico | `/it/services/controllo-apparecchiature-radiografiche` |
| controlli di qualità apparecchiature radiologiche, prova di accettazione RX, CBCT/OPT | `/it/services/controllo-apparecchiature-radiografiche` |
| radioprotezione studio dentistico Treviso / Venezia / Padova / Veneto | `/it/services/radioprotezione` |
| esperto di radioprotezione studio dentistico Treviso | `/it/services/radioprotezione` |
| verifiche elettromedicali studio dentistico Treviso, CEI EN 62353 | `/it/services/elettromedicali` |
| autorizzazione sanitaria studio dentistico Veneto | `/it/services/documentazione` |
| radioprotezione clinica veterinaria Veneto | `/it/services/radioprotezione` |
| verifiche elettromedicali ogni quanto / periodicità / costo, CEI 62-148 | `/it/blog/sicurezza-elettromedicali` → elettromedicali |
| esperto di radioprotezione cosa fa / quando serve / elenco | `/it/blog/esperto-di-radioprotezione-cosa-fa` → radioprotezione |
| corso radioprotezione obbligatorio / ogni quanto / odontoiatri / ECM / ASO | `/it/blog/formazione-radioprotezione-odontoiatri` → radioprotezione |
| camici piombati conservazione / come appenderli / lavaggio / controllo | `/it/blog/camici-piombati-conservazione-controllo` → controllo RX |
| d lgs 101 2020 cosa cambia | `/it/blog/novita-dlgs-101-2020` → radioprotezione |
| strims registrazione, portale strims, strims isin, strims studio dentistico / veterinari | `/it/services/strims` |
| denuncia apparecchio radiologico, denuncia inail rx, notifica di pratica art. 46, cessazione pratica | `/it/blog/notifica-preventiva-pratica-radiologica` → documentazione |
| dosimetro personale studio dentistico, lavoratori esposti categoria A/B, dosimetro assistente | `/it/blog/dosimetro-personale-studio-dentistico` → radioprotezione |
| radioprotezione veterinaria, clinica veterinaria raggi x obblighi, rx portatile veterinario nulla osta | `/it/blog/radioprotezione-clinica-veterinaria` → radioprotezione |

Le parole chiave informative (le domande) vengono dai suggerimenti di Google (`hl=it`, 2026-12-12): sono le ricerche
che i titolari fanno prima di cercare un fornitore. Ogni articolo risponde alla domanda nel primo paragrafo, ha le
domande frequenti e porta alla pagina servizio; le pagine servizio rimandano agli articoli («Approfondimenti»).

## Audit del 2026-11-19 (sito in produzione)

| Problema | Effetto | Stato |
|---|---|---|
| `robots.txt` con contenuto giusto ma stato **404** (nginx `location = /robots.txt` cerca il file) | Google lo ignora, compresa la riga `Sitemap:` | Corretto: `php artisan seo:robots` scrive il file a ogni rilascio (`deploy.sh`) |
| Dati strutturati solo `Organization` (nome e logo) | Google non lega il sito a indirizzo, telefono e zona | Corretto: `ProfessionalService` con indirizzo, telefono, P.IVA, zona servita, servizi, profili social |
| Titoli generici («Elettromedicali — Sottana Service») | Nessuna parola cercata nel titolo | Corretto: servizio + norma/zona nel titolo |
| Pagine servizi con circa 100 parole | Troppo poco per posizionarsi | Corretto: 400–650 parole, obblighi di legge, periodicità, domande frequenti |
| Indirizzo scritto in tre modi | Segnale locale incoerente | Corretto: ovunque «Via Augusto Vanzo 86 A, 31021 Mogliano Veneto (TV)» |
| Stili del testo CMS mai caricati (`@stack('styles')` assente) | Privacy, termini, articoli e servizi senza titoli né elenchi formattati | Corretto in `cms::components.head` |
| Sitemap senza `lastmod` | Google non sa quando ripassare | Corretto: data da `updated_at` della pagina |
| Home: redirect `/` → `/it` con 302 | — | Corretto così: per la scelta della lingua Google raccomanda 302 + `x-default` |
| Pagine inglesi dei servizi senza testo | — | Già `noindex` e fuori dalla sitemap: va bene |

## Ricerca «controllo di apparecchiature radiografiche in Veneto» (2026-12-04)

**SERP:** per questa ricerca Google mostra soprattutto PDF di enti e tesi universitarie (piani provinciali, manuali
di qualità regionali, brochure); nessun fornitore ha una pagina dedicata. Una pagina mirata può arrivare in cima.

**Fatto nel codice:**
- Nuova pagina `/it/services/controllo-apparecchiature-radiografiche`: title e H1 con la ricerca esatta, meta description
  con RX endorali, OPT, CBCT e province, circa 1.000 parole (prova di accettazione, controlli di qualità di norma annuali,
  Allegato XXVIII come modificato dal D.Lgs 203/2022, sorveglianza fisica art. 130, cosa si misura, come si svolge,
  zone servite) e 6 domande frequenti.
- **Le pagine dei servizi erano orfane:** nessun link da home, pagina Servizi, menu o footer (solo sitemap). Ora:
  card della home e della pagina Servizi puntano alle pagine dei servizi; il footer elenca i quattro servizi con link
  (il componente `footer/v1` accetta voci `{label, url}`); radioprotezione ed elettromedicali linkano la nuova pagina.
- JSON-LD: offerta «Controllo apparecchiature radiografiche in Veneto» nel catalogo `ProfessionalService` e due voci
  in `knowsAbout`.

**Da fare fuori dal codice (Marco):**
1. Search Console → Controllo URL → `https://sottana.com/it/services/controllo-apparecchiature-radiografiche` →
   «Richiedi indicizzazione», dopo il deploy.
2. Google Business Profile: aggiungere il servizio «Controllo apparecchiature radiografiche» con la stessa descrizione
   e il link alla pagina.
3. Articolo del blog collegato: «Controlli di qualità sugli apparecchi RX dopo il D.Lgs 203/2022» con link alla pagina.
4. Dopo 4–6 settimane: Search Console → Rendimento, filtro query «apparecchiature radiografiche», controllare posizione
   e CTR; se il CTR è basso, provare un title più invitante.

**Locale:** `/sitemap.xml` risponde 500 perché il database locale (sqlite) non ha la tabella `articles`; non dipende da
queste modifiche, va verificato in produzione con `curl -I https://sottana.com/sitemap.xml`.

## Audit del 2026-12-12 e interventi (issue #63)

| Problema | Intervento |
|---|---|
| `/it/about`, `/it/faqs`, `/it/contatti`, `/it/cookie` rispondono 200, indicizzabili e autocanonici, con contenuto diverso dalle pagine vere: il 301 degli alias (`registerCanonicalPathRedirect`) è commentato in `SeoServiceProvider` dal 2026-12-10 | `noindex` via `config/local/techplanner/head.php` (`noindex_slugs`); header linka `chi-siamo` e `faq`. Riaccendere il 301 è una scelta di Marco |
| H1 senza le parole cercate (home, radioprotezione, elettromedicali, documentazione, servizi) | H1 con servizio + destinatari/norma |
| Title dell'articolo elettromedicali a 107 caratteri, articoli di ~330 parole | Articolo riscritto (periodicità, prove, costo, documenti, FAQ), title ≤ 62 caratteri |
| 2 soli articoli, nessun link dagli articoli ai servizi | 3 articoli nuovi, link reciproci articolo ↔ servizio; test `SeoContentContractTest` |
| Riferimento «art. 130» per le verifiche annuali | «artt. 130 e 131» (la periodicità almeno annuale è all'art. 131) |
| IndexNow spento (nessuna chiave) | Chiave in `config/local/techplanner/seo.php`, primo invio: 27 URL, risposta 202 |

Immagini di blog e servizi con `alt=""`: è giusto così. Sono decorative accanto al titolo visibile della card; un alt
con il titolo lo farebbe leggere due volte agli screen reader e non aiuta il posizionamento.

## Audit tecnico 2026-12-13 (indicizzazione)

| Controllo | Esito |
|---|---|
| 28 URL della sitemap: 200, un solo H1, `lang`, canonical, `lastmod` | ok |
| robots.txt 200 con `Sitemap:`; HTML compresso gzip | ok |
| Pagine inglesi senza traduzione (servizi, articoli) | `noindex, follow`, fuori sitemap e senza hreflang: ok |
| `/en/blog` linkava `/en/blog/safety-dental-practices` (404) | corretto: le card puntano ai cinque articoli (in italiano) |
| Articoli con dati strutturati generici `WebPage` | ora `BlogPosting`: titolo, `datePublished` (`created_at` del JSON), `dateModified`, immagine di copertina, autore/editore = `#organization` (`Cms EnrichPageSchemaAction`) |
| Pagine servizio `WebPage` senza entità | ora `mainEntity` `Service` con `provider` = `#organization` e `areaServed` del tenant |
| Immagini senza `width`/`height` nelle card (servizi, blog) | aperto: rischio CLS, modifica di tema da fare a parte |
| HTML `Cache-Control: no-store` (sessione Laravel su ogni pagina pubblica) | aperto: non blocca l'indicizzazione |

## Velocità (2026-12-13)

Immagini dei contenuti ottimizzate sul posto (stesso nome, lato lungo ≤ 1600 px, JPEG progressivo q 70-80, senza
metadati; mappa PNG a 256 colori): hero delle pagine interne 369 → 240 KB, foto veterinaria 628 → 236 KB,
`service-odontoiatria` 731 → 225 KB, `medical-equipment*` 438 → 186 KB, stock 1920 664 → 175 KB, mappa del footer
385 → 158 KB. Il test `SeoContentContractTest` tiene ogni immagine dei contenuti sotto 250 KB.

**Da fare in Ploi (Marco, serve root):** nginx non manda `Cache-Control` per immagini, CSS e JS: ogni visita li
riconvalida. In Ploi → sito sottana.com → Nginx configuration, dentro `server { }` prima di `location /`:

```nginx
location ~* \.(?:css|js|woff2?|svg|ico)$ { expires 1y; add_header Cache-Control "public, max-age=31536000, immutable"; access_log off; try_files $uri =404; }
location ~* \.(?:jpe?g|png|webp|gif|avif)$ { expires 30d; add_header Cache-Control "public, max-age=2592000"; access_log off; try_files $uri =404; }
```

CSS e JS di Vite hanno l'hash nel nome, quindi `immutable` è sicuro; le immagini cambiano nome di rado, 30 giorni.
Poi «Test configuration» e salva. Verifica: `curl -sI https://sottana.com/themes/Two/images/sector-dental.jpg | grep -i cache-control`.

## Servizio STRIMS (2026-12-12)

Nuova pagina `/it/services/strims`: registrazione al portale STRIMS dell'ISIN, inventario iniziale, comunicazioni
trimestrali (nuovi apparecchi) e annuali (dismissioni), variazioni, verifica della posizione. Linkata da home,
pagina servizi, footer, radioprotezione e documentazione; offerta nel catalogo `ProfessionalService` (`metatag.php`).
Il test `SeoContentContractTest` obbliga ogni pagina in `pages/services/` a comparire in home, servizi, footer e
`metatag.php`.

Fonti degli articoli del 2026-12-13: INAIL/ASL Roma 6, «La pratica radiologica nel settore odontoiatrico» (luglio 2021:
notifica art. 46 almeno 10 giorni prima a ASL, ITL, VVF, ARPA; cessazione art. 53 30 giorni; personale «quasi sempre non
esposto»; registri) e «… nel settore veterinario» (giugno 2022: 30 giorni; sorgenti mobili → nulla osta cat. B; cat. B
valutabile con sorveglianza ambientale), portaleagentifisici.it; art. 133 D.Lgs 101/2020 come modificato dal D.Lgs 203/2022.

Fonti dei fatti STRIMS (verificate 2026-12-12):
- ISIN, notizia STRIMS per strutture sanitarie e studi dentistici: obbligo dal 31 marzo 2023 (art. 48 D.Lgs 101/2020),
  nuove detenzioni ogni tre mesi e cessazioni ogni anno, in forma cumulativa (D.Lgs 203/2022).
- FAQ STRIMS (strims.isinucleare.it/faq-it): veterinari non esentati (obbligo dal 20 gennaio 2022); accesso SPID 2/CIE/CNS;
  pratiche firmate con CNS; delegati; comunicazioni non modificabili una volta acquisite.
- ISIN, sintesi D&R webinar 8–9 febbraio e 22–29 marzo 2023: delega a chi ha firma digitale, non frazionabile
  (registrazione e inventario insieme); dichiarare anche le sorgenti non più usate; matricola, kV e mA;
  esclusi gli apparecchi in prova ≤ 30 giorni; sanzione art. 218 c. 2.
- D.Lgs 101/2020 art. 218 c. 2: sanzione amministrativa da 2.000 a 6.000 euro.

Ricerche: volume piccolo (suggerimenti Google: «strims registrazione», «portale strims registrazione», «strims isin»),
concorrenza quasi solo di enti e riviste: la pagina dedicata ha buone probabilità di uscire in cima.
Da verificare con Marco: che Sottana Service abbia la firma digitale (CNS) con cui operare da delegato.

## Cosa deve fare Marco (fuori dal codice), in ordine di impatto

1. **Google Business Profile** (business.google.com): categoria principale «Consulente per la sicurezza» o
   «Servizio di consulenza», secondarie pertinenti; nome **Sottana Service**, indirizzo e telefono identici al sito;
   zona servita (province di Treviso, Venezia, Padova); servizi con le stesse parole delle pagine; link a
   `https://sottana.com/it`. È il fattore più forte per le ricerche «servizio + città».
2. **Google Search Console**: verificare il dominio, inviare `https://sottana.com/sitemap.xml`, chiedere
   l'indicizzazione di home e pagine servizi. Ripetere su **Bing Webmaster Tools** (importa da Search Console).
3. **Recensioni**: chiedere ai clienti soddisfatti una recensione su Google, con il link diretto della scheda.
4. **Citazioni coerenti**: stessa ragione sociale, indirizzo e telefono su PagineGialle, Europages, LinkedIn (pagina
   aziendale), Facebook, eventuali elenchi di associazioni di categoria.
5. **Link da siti del settore**: fornitori di apparecchi, ordini/associazioni, studi clienti che citano il servizio.
6. **Rilascio**: dopo il deploy controllare `curl -I https://sottana.com/robots.txt` (atteso `200`) e il test dei
   risultati multimediali di Google sulla home (deve riconoscere `ProfessionalService`).

## Contenuti da scrivere (uno al mese, in italiano)

Articoli nel blog, ciascuno con link alla pagina servizio collegata:

- ~~Ogni quanto fare le verifiche elettromedicali nello studio dentistico (CEI EN 62353).~~ Fatto 2026-12-12.
- ~~Esperto di radioprotezione: quando serve e cosa fa nello studio dentistico.~~ Fatto 2026-12-12.
- ~~Formazione in radioprotezione: chi e ogni quanto.~~ Fatto 2026-12-12.
- ~~Camici piombati: conservazione e controllo.~~ Fatto 2026-12-12.
- ~~Registro di sorveglianza fisica e denuncia dell'apparecchio radiologico.~~ Fatto 2026-12-13 (notifica di pratica).
- ~~Dosimetro personale: chi deve portarlo.~~ Fatto 2026-12-13.
- ~~Radioprotezione nella clinica veterinaria.~~ Fatto 2026-12-13.
- Voltura dell'autorizzazione sanitaria dello studio dentistico.
- Controlli di qualità sugli apparecchi RX dopo il D.Lgs 203/2022.
- Aprire uno studio dentistico in Veneto: autorizzazione all'esercizio (L.R. 22/2002) passo per passo.

Fonti usate per i testi delle pagine servizi: D.Lgs 101/2020 art. 130 (sorveglianza fisica almeno annuale),
Allegato XXVIII come modificato dal D.Lgs 203/2022 (controlli di qualità «di norma annuali»), artt. 110–111
(formazione almeno quinquennale), CEI EN 62353 (intervallo 6–36 mesi; guida CEI: almeno biennale per locali di
gruppo 1), L.R. Veneto 16 agosto 2002 n. 22.

## Come si verifica

```bash
cd laravel
php artisan seo:robots --dry-run                  # contenuto di robots.txt
./vendor/bin/pest Modules/Cms/tests/Unit/Actions/Head Modules/Seo/tests/Feature/WriteRobotsTxtCommandTest.php
./vendor/bin/pest Modules/TechPlanner/tests       # contratto dei contenuti, link senza prefisso di lingua
```

Misura dei risultati: Search Console → Rendimento (query e posizione media) e Google Business Profile → Rendimento,
una volta al mese.

## Link in ingresso

Risorsa linkabile `/it/blog/scadenzario-radioprotezione-studio` (2026-12-13). Bersagli, testi e calendario social: [inbound-marketing.md](raccolta-funzionalita.md#inbound-marketing-d68691c51f), story [0017](../../stories/0017-inbound-link-sottana.story.md).

## Verifica dei fatti del blog (2026-12-13)

Testo vigente su Normattiva (`urn:nir:stato:decreto.legislativo:2020-07-31;101~artNNN`): art. 111 c. 2 (formazione almeno
quinquennale e comunque all'assunzione, cambio mansione, nuove attrezzature; c. 5 la tengono esperto di radioprotezione e medico
autorizzato), art. 129 (quattro gradi: primo < 400 kV, secondo, terzo sanitario, terzo), art. 130 c. 1 lett. b (benestare
sull'esame preventivo del progetto; prima verifica è un punto distinto), art. 131 c. 1 lett. c (valutazioni almeno annuali),
art. 133 (esposti: 1 mSv, 15 mSv cristallino, 50 mSv pelle/estremità; cat. A: 6 / 15 / 150), art. 162 c. 4 (ECM 15% per
odontoiatri con attività complementare, 10% per gli altri), art. 163 c. 11 (endorali ≤ 70 kV: l'esperto di radioprotezione può
fare i controlli di qualità, previa comunicazione all'organo di vigilanza). Allegato XXVIII: prove di funzionamento «di norma
annuali» (testo corretto dal D.Lgs 203/2022, fonte Cemirad). Elettromedicali ogni 24 mesi nei locali di gruppo 1: guida CEI di
applicazione della CEI EN 62353 (fonti secondarie concordi: NT24, eDentist, Cervino). Camici piombati: controllo annuale da linee
guida e letteratura (es. PMC6611844), nessuna fonte IAEA trovata → non la si cita.


<a id="profili-esterni-432190f52c"></a>

## sottana.com: profili esterni (Google, Search Console, LinkedIn, Facebook, PagineGialle)

Fonte `seo/profili-esterni.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "sottana.com: profili esterni (Google, Search Console, LinkedIn, Facebook, PagineGialle)"
type: runbook
status: active
created: 2026-12-12
tags: [seo, local-seo, google-business-profile, search-console, citazioni, sottana.com]
related:
  - posizionamento-google.md
  - ../../../../config/local/techplanner/metatag.php
~~~

</details>

# Profili esterni di Sottana Service: testi pronti e chi fa cosa

Questi profili si aprono solo con gli account personali di Marco: login, verifica in due passaggi e, per Google
Business Profile, verifica dell'identità dell'attività (video, telefono o cartolina). Un agente non può crearli né
entrarci al suo posto. Qui ci sono i testi da incollare, identici al sito: la coerenza di nome, indirizzo e telefono
(NAP) è un segnale di posizionamento locale.

## Dati identici ovunque (NAP)

| Campo | Valore |
|---|---|
| Nome | Sottana Service |
| Ragione sociale | Sottana Service di Sottana Marco |
| Indirizzo | Via Augusto Vanzo 86 A, 31021 Mogliano Veneto (TV) |
| Telefono | +39 041 455552 |
| Email | studio@sottana.com |
| Sito | https://sottana.com/it |
| P.IVA | 05532540266 |
| Zona servita | Province di Treviso, Venezia, Padova; Veneto |

## Descrizione breve (≤ 250 caratteri)

Radioprotezione, controlli delle apparecchiature RX, verifiche elettromedicali CEI EN 62353, registrazione STRIMS e
autorizzazioni sanitarie per studi dentistici e cliniche veterinarie a Treviso, Venezia e Padova.

## Descrizione lunga (≤ 750 caratteri, Google Business Profile)

Sottana Service segue studi dentistici, poliambulatori e cliniche veterinarie del Veneto in tutti gli adempimenti
sulle apparecchiature: incarico di esperto di radioprotezione secondo il D.Lgs 101/2020, controlli di qualità su RX
endorali, ortopantomografi e CBCT, verifiche di sicurezza elettrica CEI EN 62353 degli elettromedicali,
registrazione e comunicazioni sul portale STRIMS dell'ISIN, autorizzazioni sanitarie e documentazione. Lavoriamo
in studio senza fermare i pazienti, consegniamo relazioni e verbali per ogni apparecchio e teniamo noi lo
scadenzario. Sede a Mogliano Veneto (TV).

## Servizi (stesse parole delle pagine)

| Servizio | Link |
|---|---|
| Radioprotezione per studi dentistici e veterinari | https://sottana.com/it/services/radioprotezione |
| Controllo apparecchiature radiografiche (RX endorali, OPT, CBCT) | https://sottana.com/it/services/controllo-apparecchiature-radiografiche |
| Verifiche elettromedicali CEI EN 62353 | https://sottana.com/it/services/elettromedicali |
| Registrazione STRIMS | https://sottana.com/it/services/strims |
| Autorizzazioni sanitarie e documentazione | https://sottana.com/it/services/documentazione |

## Piattaforme, in ordine di impatto

1. **Google Business Profile** (business.google.com) — Marco: crea o rivendica la scheda, categoria principale
   «Consulente per la sicurezza» (o la più vicina proposta da Google), aggiungi servizi e descrizione sopra, orari,
   foto vere dello studio e dei controlli, zona servita. Completa la verifica. Poi chiedi recensioni ai clienti con
   il link «Chiedi recensioni» della scheda.
2. **Google Search Console** (search.google.com/search-console) — Marco: aggiungi la proprietà di dominio
   `sottana.com` (record DNS TXT) oppure il prefisso `https://sottana.com/` con il file HTML di verifica: se scegli
   il file, mandalo e lo pubblichiamo noi in `public_html`. Invia `https://sottana.com/sitemap.xml`; con «Controllo
   URL» chiedi l'indicizzazione di `/it/services/strims` e dei quattro articoli del blog.
   Per l'automazione: crea in Google Cloud un service account con la Search Console API attiva e aggiungi la sua
   email come utente della proprietà; con la chiave JSON sul server l'agente può inviare la sitemap e leggere
   query e posizioni ogni mese, senza accedere all'account di Marco.
3. **Bing Webmaster Tools** — importa la proprietà da Search Console (un clic). IndexNow è già attivo sul sito.
4. **LinkedIn** — pagina aziendale «Sottana Service» (non solo il profilo personale), con descrizione, sito e
   servizi; condividi ogni nuovo articolo del blog.
5. **Facebook** — pagina attività con gli stessi dati; se la pagina esiste, l'URL va scritto in `metatag.php`
   (`sameAs`, `facebook_href`).
6. **PagineGialle** (paginegialle.it, «Inserisci la tua attività» gratuito) — stessi NAP e descrizione breve,
   categoria radioprotezione/consulenza sicurezza.

## Profili collegati al sito (2026-12-12)

| Piattaforma | URL pubblico | Stato |
|---|---|---|
| LinkedIn (pagina aziendale) | https://www.linkedin.com/company/143362999/ | attiva |
| Instagram | https://www.instagram.com/sottanaservice/ | attivo |
| Facebook | — | da creare: serve l'account personale di Marco (Meta crea le pagine solo da un profilo con login e verifica) |

Footer, pagina contatti e `sameAs` di `metatag.php` usano questi URL; i vecchi `/in/marcosottana` erano segnaposto.
Quando la pagina Facebook esiste: URL in `metatag.php` (`facebook_href` + `sameAs`) e nel `social` di footer e
contatti; il test `SeoContentContractTest` controlla che i link social coincidano con lo `sameAs`.

### Pagina Facebook: dati da usare alla creazione

- Nome: **Sottana Service** · Categoria: «Servizio di consulenza» (secondaria: «Servizio per la sicurezza»)
- Bio (≤ 255): la descrizione breve sopra
- Contatti, indirizzo e sito: tabella NAP · Pulsante: «Contattaci» → https://sottana.com/it/contacts
- Immagine profilo: logo del sito; copertina: `Themes/Two/public/images/social-share.jpg`


<a id="site-comparison-6a286bc65e"></a>

## Analisi Comparativa Siti - TechPlanner vs Consulenza Sicurezza

Fonte `site-comparison.md`

# Analisi Comparativa Siti - TechPlanner vs Consulenza Sicurezza

## Siti Confrontati
- **Locale**: http://127.0.0.1:8000/it (TechPlanner Laravel)
- **Produzione**: https://lightseagreen-dogfish-560272.hostingersite.com/ (Consulenza Sicurezza React)

## Differenze Principali

### 1. Stack Tecnologico
| Caratteristica | TechPlanner (Locale) | Consulenza Sicurezza (Produzione) |
|---------------|---------------------|-----------------------------------|
| Framework | Laravel + Filament v4 | React + Vite |
| Tema | Two (Tailwind) | Hostinger Horizons |
| Lingua | Italiano | Inglese/Italiano |
| Contenuti | Piattaforma HR/Business | Consulenza Sicurezza |

### 2. Struttura Header/Navigation

#### TechPlanner (Locale)
```html
<header class="bg-black text-white">
    <div class="max-w-wide mx-auto p-2">
        <nav class="main-nav flex items-center">
            <div class="text-2xl">
                <a href="/">Laravel</a>
            </div>
        </nav>
    </div>
</header>
```

#### Consulenza Sicurezza (Produzione)
```html
<header class="bg-white shadow-sm">
    <div class="container mx-auto px-4">
        <div class="flex items-center justify-between py-4">
            <!-- Logo -->
            <div class="flex items-center space-x-2">
                <div class="font-bold text-xl text-[#1E5A96]">
                    <span>Consulenza</span>
                    <span class="text-sm font-normal text-[#2D8659] block">Sicurezza</span>
                </div>
            </div>

            <!-- Navigation -->
            <nav class="hidden md:flex items-center space-x-8">
                <a href="/" class="text-gray-700 hover:text-[#1E5A96] transition-colors">Home</a>
                <a href="/services" class="text-gray-700 hover:text-[#1E5A96] transition-colors">Services</a>
                <a href="/about" class="text-gray-700 hover:text-[#1E5A96] transition-colors">About</a>
                <a href="/contatti" class="text-gray-700 hover:text-[#1E5A96] transition-colors">Contacts</a>
            </nav>
        </div>
    </div>
</header>
```

### 3. Color Scheme
| Elemento | TechPlanner | Consulenza Sicurezza |
|----------|------------|----------------------|
| Primary | Black/White | #1E5A96 (Blue) |
| Secondary | Emerald | #2D8659 (Green) |
| Background | Gray-100 | White |
| Text | White/Gray | Gray-700/900 |

### 4. Contenuti Homepage

#### TechPlanner
- Hero section con "Benvenuto in TechPlanner"
- Features: Smart HR Management, Predictive Analytics, Automazione Totale
- Call-to-action: "Inizia la Prova Gratuita", "Guarda come funziona"
- Sidebar con accesso rapido ai moduli

#### Consulenza Sicurezza
- Brand "Consulenza Sicurezza"
- Navigation menu multi-pagina
- Layout pulito e professionale
- Focus su servizi di consulenza

## Azioni Richieste

### 1. Aggiornare Header/Navigation
- Modificare header.blade.php per replicare struttura Consulenza Sicurezza
- Aggiornare header.json con nuovi contenuti
- Implementare color scheme #1E5A96/#2D8659

### 2. Creare Nuovi Blocchi Homepage
- Hero section personalizzato
- Services section
- About section
- Contact section

### 3. Aggiornare Contenuti
- home.json con nuovi blocchi
- Creare blade components per nuovi blocchi
- Implementare responsive design

### 4. Migliorare SEO/Marketing
- Meta tags ottimizzati
- Structured data
- Multilingua support
- Adsense ready

## Prossimi Passi

1. Analizzare header.blade.php e header.json esistenti
2. Creare nuova struttura header basata su Consulenza Sicurezza
3. Implementare nuovi blocchi homepage
4. Testare e validare responsive design
5. Documentare modifiche in docs/

## File da Modificare

- `laravel/Themes/Two/resources/views/components/sections/header.blade.php`
- `laravel/config/local/techplanner/database/content/sections/header.json`
- `laravel/config/local/techplanner/database/content/pages/home.json`
- Nuovi blocchi in `laravel/Themes/Two/resources/views/components/blocks/`


<a id="stato-replica-b26b9dd92b"></a>

## Stato Attuale del Progetto di Replica

Fonte `stato-replica.md`

# Stato Attuale del Progetto di Replica

## Problema Identificato
Ci sono due header nella pagina:
1. **Header nero** con "Laravel" - da rimuovere
2. **Header bianco** con "TechPlanner..." - quello corretto ma con contenuti errati

## Azioni Immediate Richieste

### 1. Sistemare Header
- Rimuovere l'header nero duplicato
- Correggere i contenuti dell'header bianco per usare "Consulenza Sicurezza"

### 2. Creare Pagine Mancanti
- `/pages/services` → replica di `/servizi`
- `/blog` → replica di `/blog`
- `/faq` → replica di `/faq`
- `/contacts` → replica di `/contatti`
- `/about` → replica di `/chi-siamo`

### 3. Implementare GDPR/Privacy
- Utilizzare modulo GDPR esistente
- Aggiungere cookie consent
- Privacy policy e termini

### 4. Migliorare SEO e Marketing
- Meta tag ottimizzati
- Structured data
- Schema markup
- Open Graph tags

## Priorità
1. **Alta**: Sistemare header duplicato
2. **Alta**: Creare pagina services
3. **Media**: Creare altre pagine
4. **Media**: Implementare GDPR
5. **Bassa**: Ottimizzazioni SEO

## File da Modificare
- `laravel/Themes/Two/resources/views/components/sections/header.blade.php`
- `laravel/config/local/techplanner/database/content/sections/header.json`
- Nuove blade per le pagine
- Aggiornare routing e navigazione


<a id="user-research-5e269cacf7"></a>

## Two - User Research

Fonte `user-research.md`

# Two - User Research

> Ricerca utente e ipotesi di validazione. Tema.
> Coverage research stimata: 34% documentato.

## Utenti principali

- utente interno che dipende da **Two**
- amministratore o operatore che lo configura
- sviluppatore che lo integra o estende

## Job To Be Done

- usare il componente senza dover ricostruire il dominio da zero
- capire rapidamente cosa e' supportato e cosa no
- fidarsi di output, UI e documentazione

## Pain points ipotizzati

- ambiguita' tra stato reale e stato dichiarato
- passaggi manuali non documentati
- test o quality gates non sufficientemente vicini al business

## Domande di ricerca

1. Quale problema reale risolve oggi Two?
2. Dove l'esperienza si rompe per admin, utenti o sviluppatori?
3. Quale 20% di miglioramenti sblocca l'80% del valore?

## Evidenze da raccogliere

- bug runtime e regressioni
- issue ricorrenti
- tempi di completamento dei flussi principali
- output testuali o visuali che risultano ambigui

## Decisioni attese

- confermare o restringere lo scope
- spostare i gap in roadmap e sprint
- decidere se rafforzare, convergere o ridurre il componente

## Collegamenti

- [PRD](../../prd.md)
- [Sprint Planning Meeting](sprint-planning-meeting.md)
- [Indice centrale](../../../../docs/project/PRODUCT_DOCS_INDEX_2026_03_12.md)


<a id="user-research-48c8d57f4a"></a>

## User Research - Theme Two

Fonte `user_research.md`

# User Research - Theme Two

## Vue.js Frontend Theme

**Document Version:** 1.0
**Research Period:** Q4 2025 - Q1 2026
**Last Updated:** March 12, 2026
**Owner:** Theme Product Team

---

## Executive Summary

This document presents user research findings for Theme Two, the Vue.js frontend theme currently in alpha. Research was conducted between December 2025 and February 2026, involving 28 participants across Vue developers, Laravel teams, and digital agencies.

### Key Findings Summary

1. **Vue + Laravel is Common Stack:** 72% of respondents use both technologies
2. **Integration Pain Point:** 81% report Laravel-Vue integration complexity
3. **Component Library Need:** 78% build components from scratch per project
4. **SPA Demand Growing:** 65% planning more SPA/PWA projects
5. **Alpha Feedback Positive:** Early testers rate Vue DX 4.1/5

---

## Research Goals

### Primary Objectives

1. **Understand Vue/Laravel Needs:** Identify pain points in Vue-Laravel development
2. **Validate Alpha Direction:** Confirm Theme Two priorities align with needs
3. **Identify Completion Gaps:** Uncover missing components blocking adoption
4. **Inform Roadmap:** Gather input for component prioritization
5. **Benchmark Experience:** Establish Vue DX baseline

### Research Questions

| ID | Question | Priority |
|----|----------|----------|
| RQ1 | What are top frustrations with Vue-Laravel integration? | P0 |
| RQ2 | How do Vue developers evaluate frontend themes? | P0 |
| RQ3 | What components are most needed for Vue projects? | P0 |
| RQ4 | What prevents switching to a new Vue theme? | P1 |
| RQ5 | Inertia.js vs. API approach preference? | P1 |
| RQ6 | What Vue support resources are most valued? | P1 |
| RQ7 | Willingness to pay for Vue-specific features? | P2 |
| RQ8 | How do teams collaborate on Vue components? | P2 |

---

## Methodology

### Research Mix

| Method | Participants | Duration | Output |
|--------|--------------|----------|--------|
| In-depth Interviews | 10 | 45 min | Qualitative insights |
| Surveys | 80 | 10 min | Quantitative data |
| Usability Testing | 6 | 60 min | UX findings |
| Alpha Feedback | 12 | Ongoing | Behavioral data |

### Participant Segments

#### Segment 1: Vue Specialists (n=12)
- **Role:** Frontend developers specializing in Vue
- **Experience:** 3-10 years with Vue
- **Projects:** 10-30 annually
- **Tech Stack:** Vue 3, TypeScript, Pinia, Vite

#### Segment 2: Laravel + Vue Developers (n=10)
- **Role:** Full-stack developers
- **Experience:** 5-15 years total, 2-5 years Vue
- **Projects:** 5-20 annually
- **Tech Stack:** Laravel, Vue, Inertia or API

#### Segment 3: Agency Decision Makers (n=6)
- **Role:** Tech leads, agency owners
- **Experience:** 10-20 years
- **Focus:** Stack standardization, efficiency

### Timeline

| Phase | Dates | Activities |
|-------|-------|------------|
| Planning | Dec 1-15, 2025 | Research design |
| Recruitment | Dec 16-31, 2025 | Participant sourcing |
| Interviews | Jan 1-31, 2026 | In-depth interviews |
| Survey | Jan 15-Feb 15, 2026 | Online survey |
| Usability | Feb 1-28, 2026 | Task-based testing |
| Analysis | Mar 1-15, 2026 | Synthesis, reporting |

---

## Key Findings

### Finding 1: Vue + Laravel is Common Combination

**Evidence:**
- 72% of respondents use Vue with Laravel
- Average projects using stack: 8/year
- 68% prefer Vue over React for Laravel projects

**User Quotes:**
> "Vue feels more natural with Laravel. The philosophy matches - both are elegant and developer-friendly."
> — Davide, Vue Specialist

> "We tried React but kept coming back to Vue. It just works better with Laravel's conventions."
> — Chiara, Full-Stack Developer

**Implications:**
- Vue/Laravel integration is validated market need
- Theme Two addresses real developer workflow
- Integration patterns are key differentiator

---

### Finding 2: Integration Complexity is Primary Pain Point

**Evidence:**
- 81% report Laravel-Vue integration as challenging
- Average setup time: 4-8 hours per project
- 75% have inconsistent integration patterns across projects

**Integration Challenges:**

| Challenge | % Respondents |
|-----------|---------------|
| Authentication setup | 68% |
| API state management | 65% |
| Build configuration | 58% |
| TypeScript integration | 52% |
| Error handling | 48% |

**Implications:**
- Pre-configured integration highly valued
- Authentication patterns critical
- Build configuration should be zero-setup

---

### Finding 3: Component Reusability Gap

**Evidence:**
- 78% build components from scratch per project
- Average component rebuild: 40-60 per project
- 85% would pay for reusable component library

**Most Needed Components:**

| Component | % Needing | Priority |
|-----------|-----------|----------|
| Form inputs | 92% | P0 |
| Data tables | 88% | P0 |
| Modals | 85% | P0 |
| Navigation | 82% | P0 |
| Cards | 80% | P0 |
| Charts | 72% | P1 |
| Date pickers | 70% | P1 |

**Implications:**
- Complete component library essential
- Form and data components highest priority
- Reusability is key value proposition

---

### Finding 4: Inertia vs. API Split Preference

**Evidence:**
- 45% prefer Inertia.js approach
- 40% prefer API + Axios approach
- 15% want both options

**Preference by Experience:**

| Experience Level | Inertia | API | Both |
|-----------------|---------|-----|------|
| Vue Beginner | 60% | 25% | 15% |
| Vue Intermediate | 45% | 40% | 15% |
| Vue Expert | 35% | 50% | 15% |

**Implications:**
- Support both integration approaches
- Inertia better for Vue beginners
- API approach preferred by experts
- Documentation for both patterns needed

---

### Finding 5: SPA/PWA Demand Growing

**Evidence:**
- 65% planning more SPA/PWA projects
- 58% have client requests for offline support
- 42% interested in push notifications

**SPA/PWA Interest by Segment:**

| Segment | SPA Interest | PWA Interest |
|---------|--------------|--------------|
| Startups | 85% | 70% |
| Agencies | 60% | 55% |
| Enterprise | 50% | 45% |

**Implications:**
- PWA capabilities differentiator
- Offline support increasingly important
- Push notifications valued by startups

---

### Finding 6: Alpha Feedback Validates Direction

**Evidence:**
- Alpha testers rate Vue DX 4.1/5
- 82% would recommend to colleagues
- Top request: more components, better docs

**Alpha Feedback Summary:**

| Aspect | Rating | Feedback |
|--------|--------|----------|
| Vue Integration | 4.3/5 | "Clean patterns" |
| Component API | 4.0/5 | "Vue-like, intuitive" |
| Documentation | 3.5/5 | "Good start, needs more" |
| Component Count | 3.0/5 | "Need more for production" |
| Overall DX | 4.1/5 | "Best Vue+Laravel option" |

**Implications:**
- Core value proposition validated
- Component completion critical
- Documentation expansion needed

---

## Personas

### Persona 1: Davide - The Vue Specialist

**Demographics:**
- Age: 32
- Role: Senior Frontend Developer, Vue specialist
- Experience: 8 years Vue, 12 years total
- Projects: 20+ annually

**Goals:**
- Leverage Vue expertise
- Build maintainable SPAs
- Reuse components across projects

**Frustrations:**
- Starting Vue projects from scratch
- Inconsistent patterns
- Laravel integration setup

**Quote:**
> "I want to focus on building great Vue features, not setting up the same integration over and over."

**Theme Two Fit:** ⭐⭐⭐⭐⭐

---

### Persona 2: Chiara - The Full-Stack Developer

**Demographics:**
- Age: 29
- Role: Full-Stack Developer at startup
- Experience: 5 years Laravel, 3 years Vue
- Projects: 10 annually

**Goals:**
- Build modern frontend quickly
- Learn Vue best practices
- Create responsive UIs

**Frustrations:**
- Limited Vue experience
- Need production patterns
- Time pressure

**Quote:**
> "I'm confident with Laravel but Vue still feels new. I need patterns I can trust."

**Theme Two Fit:** ⭐⭐⭐⭐

---

### Persona 3: Roberto - The Agency Owner

**Demographics:**
- Age: 42
- Role: Owner, Vue-focused agency
- Experience: 18 years
- Team: 12 developers

**Goals:**
- Standardize Vue stack
- Reduce onboarding time
- Consistent quality

**Frustrations:**
- Training developers
- Inconsistent code
- Project estimation

**Quote:**
> "Standardization lets us scale our Vue practice without sacrificing quality."

**Theme Two Fit:** ⭐⭐⭐⭐

---

## Recommendations

### Product Recommendations

#### P0 - Immediate (Q2 2026)

1. **Complete Core Components**
   - Finish all P0 components (forms, tables, modals)
   - Ensure Vue 3 Composition API patterns
   - Full documentation
   - **Owner:** Engineering
   - **Effort:** 8 weeks

2. **Integration Patterns**
   - Inertia.js complete integration
   - API approach documentation
   - Authentication patterns
   - **Owner:** Engineering
   - **Effort:** 4 weeks

3. **Documentation Expansion**
   - Working examples for all components
   - Vue integration guides
   - Video tutorials
   - **Owner:** Documentation
   - **Effort:** 6 weeks

---

#### P1 - Short Term (Q3 2026)

4. **Page Templates**
   - 15+ common pages
   - Admin dashboard
   - Authentication flows
   - **Owner:** Engineering
   - **Effort:** 6 weeks

5. **Testing Infrastructure**
   - Vue Test Utils setup
   - Cypress E2E
   - CI/CD integration
   - **Owner:** Engineering
   - **Effort:** 4 weeks

6. **PWA Capabilities**
   - Service worker
   - Offline support
   - Push notifications
   - **Owner:** Engineering
   - **Effort:** 5 weeks

---

#### P2 - Medium Term (Q4 2026)

7. **TypeScript Support**
   - Full TypeScript coverage
   - Type-safe components
   - API type generation
   - **Owner:** Engineering
   - **Effort:** 6 weeks

8. **CLI Tools**
   - Component generators
   - Project scaffolding
   - **Owner:** Engineering
   - **Effort:** 5 weeks

9. **Advanced Components**
   - Charts, data visualization
   - Date/time pickers
   - Rich text editor
   - **Owner:** Engineering
   - **Effort:** 8 weeks

---

### Marketing Recommendations

1. **Content Strategy**
   - Vue + Laravel tutorials
   - Integration guides
   - Case studies
   - Newsletter

2. **Community Building**
   - Vue/Laravel Discord
   - Office hours
   - Vue meetups
   - Conference presence

3. **Partner Program**
   - Vue agency partnerships
   - Training partners
   - Integration partners

---

## Measurement Plan

### Success Metrics

| Metric | Baseline | Q4 Target |
|--------|----------|-----------|
| NPS Score | 38 | 60 |
| DX Satisfaction | 4.1/5 | 4.5/5 |
| Documentation Satisfaction | 60% | 90% |
| Time to First Component | 25 min | 15 min |
| Community Members | 12 | 150 |

### Research Cadence

| Activity | Frequency |
|----------|-----------|
| User Interviews | Monthly |
| Satisfaction Survey | Quarterly |
| Usability Testing | Per release |
| Alpha/Beta Feedback | Ongoing |

---

## Appendix

### Related Documents
- [Product Requirements Document](../../prd.md)
- [Product Roadmap](../../product_roadmap.md)
- [Product Strategy](../../product_strategy.md)
- [Sprint Planning](raccolta-storie-e-requisiti.md#sprint-planning-cea677b2e9)

---

**Research Team**
- Lead Researcher: [TBD]
- Product Owner: [TBD]

**Acknowledgments**
Thank you to all 28 research participants and 12 alpha testers.


<a id="validation-in-depth-54fd79a368"></a>

## Validazione frontoffice a fondo

Fonte `validation-in-depth.md`

# Validazione frontoffice a fondo

Procedura completa per validare markup, performance, accessibilità e best practices del frontoffice, con uso di script, API, incolla HTML e MCP dove applicabile.

## Riepilogo strumenti

| Strumento | Cosa valida | Come | Automazione |
|-----------|-------------|------|-------------|
| **PageSpeed Insights** | Performance, Accessibility, Best Practices, SEO | Web manuale o Lighthouse CLI | Manuale; API con quota limitata |
| **W3C Nu Validator** | Markup HTML5 | URL, **incolla HTML**, o POST API | Script bash + API (senza quota su POST) |
| **axe-core CLI** | Accessibilità (WCAG) | URL o HTML salvato | `npx @axe-core/cli` |
| **A11y MCP** | Accessibilità (axe-core) | **URL o incolla HTML** via tool MCP | `test_accessibility` / `test_html_string` |
| **Browser MCP** | Apertura pagine/siti validazione | Navigazione e snapshot | Limitato (snapshot non sempre adatto a form) |

---

## 1. PageSpeed Insights

- **Web**: [PageSpeed Insights](https://pagespeed.web.dev/) — incolla URL, clic **Analyze**.
- **Lighthouse CLI** (opzionale):
  ```bash
  npm install -g lighthouse
  lighthouse https://sottana.net/it --view --output=html --output-path=./reports/psi-it.html
  ```
- **Elenco URL**: `laravel/docs/pagespeed-frontoffice-urls.txt`.
- Dettaglio: [pagespeed-frontoffice-validation.md](pagespeed-frontoffice-validation.md).

---

## 2. W3C Nu Validator (markup HTML)

### 2.1 Validazione per URL

- Sito: [https://validator.w3.org/nu/](https://validator.w3.org/nu/).
- Inserire l’URL (es. `https://sottana.net/it`) e avviare il check.

### 2.2 Validazione per incolla HTML (Direct Input)

Utile per una singola pagina senza passare da URL pubblico:

1. Aprire [https://validator.w3.org/nu/#textarea](https://validator.w3.org/nu/#textarea).
2. **Validate by Direct Input**: incollare l’HTML completo della pagina nel textarea.
3. Cliccare **Check**.

Per ottenere l’HTML:

- Dal browser: tasto destro → “Visualizza sorgente pagina” → seleziona tutto e copia.
- Da script: lo script sotto salva l’HTML in `reports/validation/{slug}.html`; aprire il file e incollare in Nu.

### 2.3 API (POST) e script automatico

Il validator accetta **HTML in POST** senza quota per URL:

- Endpoint: `https://validator.w3.org/nu/?out=json`
- Header: `Content-Type: text/html; charset=utf-8`
- Body: corpo della risposta HTML della pagina

**Script bash** (root progetto):

```bash
./bashscripts/validation/validate-frontoffice-w3c.sh
```

- Per ogni URL: scarica l’HTML in `laravel/storage/validation/w3c/{slug}.html`, invia POST al Nu Validator, salva il report in `laravel/storage/validation/w3c/{slug}.json`.
- In console: conteggio errori e warning per pagina e totali.

Report aggregato (se necessario) può essere generato a partire dai JSON in `laravel/storage/validation/w3c/`.

---

## 3. axe-core (accessibilità)

Oltre a PageSpeed (Accessibility), si può usare axe-core da riga di comando:

```bash
# Per URL
npx @axe-core/cli https://sottana.net/it

# Output in JSON
npx @axe-core/cli https://sottana.net/it --save axe-report.json
```

Installazione globale (opzionale): `npm install -g @axe-core/cli`.

---

## 4. Uso di MCP per la validazione

### 4.1 Cursor IDE Browser (cursor-ide-browser)

- **Cosa fa**: apre pagine nel browser, permette navigazione e snapshot del DOM.
- **Utilizzo possibile**:
  - Aprire PageSpeed Insights o validator.w3.org/nu e incollare URL manualmente.
  - Verificare che la pagina di risultati sia caricata (snapshot).
- **Limitazione**: l’automazione completa (compilare form, cliccare Analyze, estrarre punteggi) non è affidabile perché lo snapshot può restituire “Unsupported content type” o strutture non adatte al targeting degli input; l’uso è quindi **di supporto** (aprire il sito di validazione) più che fully automated.

### 4.2 A11y MCP (accessibilità – incolla HTML o URL)

Esistono **MCP server** che espongono axe-core per test di accessibilità. Puoi validare **per URL** oppure **incollando HTML** (utile per pagine non pubblicate o snippet).

**Opzione A – a11y-mcp-server** (ronantakizawa/a11ymcp):

- **Tool**: `test_accessibility` (URL) e **`test_html_string`** (HTML incollato).
- Tag WCAG: es. `["wcag2aa"]`. Viewport opzionale (es. mobile 390×844).
- Config Cursor: in root progetto il file `.mcp.json` include già il server `a11y-accessibility`; dopo aver riavviato Cursor puoi usare i tool dall’assistente.

**Opzione B – a11y-mcp** (priyankark/a11y-mcp):

- **Tool**: `audit_webpage` (URL) e `get_summary` (URL). Include snippet HTML nei risultati.
- Config: `"command": "npx", "args": ["a11y-mcp"]`.

**Flusso “incolla HTML”**:

1. Ottieni l’HTML (sorgente pagina dal browser oppure da `reports/validation/{slug}.html` dopo lo script W3C).
2. Usa il tool **`test_html_string`** (Opzione A) con parametro `html` = contenuto incollato.
3. Interpreta il JSON restituito (violations, contrast, ARIA, ecc.).

Riferimenti: [a11y-mcp-server](https://github.com/ronantakizawa/a11ymcp), [a11y-mcp](https://github.com/priyankark/a11y-mcp), [mcpservers.org](https://mcpservers.org).

### 4.3 Altri MCP

- **mcp_web_fetch**: utile per scaricare HTML di una pagina (es. per POST al W3C o per incollarlo in Nu / in `test_html_string`).
- Nessun MCP dedicato “PageSpeed” o “W3C validator”: il flusso principale resta script (W3C) + uso manuale o Lighthouse (PageSpeed) + axe-core CLI o A11y MCP.

---

## 5. Categorie di errori W3C (tema Two)

Dai report generati dallo script, le categorie ricorrenti sono:

| Categoria | Esempio | Note |
|-----------|---------|------|
| **Alpine.js** | `x-data`, `:class`, `@click`, `x-show`, `x-transition:*` “not allowed” / “not serializable as XML 1.0” | Il validator HTML5 non conosce i custom attribute; spesso accettabili per app Alpine. |
| **Livewire** | `wire:key`, `wire:snapshot`, `wire:effects`, `wire:id`, `wire:name` “not allowed” | Stesso motivo: markup runtime, accettabile in contesto Livewire. |
| **Trailing slash su void elements** | `/>` su `<link>`, `<input>` | Info; in HTML5 lo slash finale è opzionale. |
| **iframe** | `width="100%"` / `height="100%"` “Expected a digit” | In HTML5 strict alcuni validatori si aspettano numeri; in pratica `100%` è usato e supportato. |
| **iframe dentro `<a>`** | “iframe must not appear as descendant of a” | **Da correggere**: rimuovere il link che avvolge l’iframe o spostare il link. |
| **Duplicate attribute `class`** | Due `class` sullo stesso elemento (es. `class="..."` + `:class="..."` che diventa `class="..."` dopo Alpine) | **Da correggere**: unire in un solo attributo o gestire con Alpine senza duplicare `class`. |
| **Heading skip** | “h4 follows h2, skipping heading level” | **Da correggere**: usare h3 prima di h4 dove serve. |
| **`<style>` in body** | “Element style not allowed as child of body in this context” | **Da correggere**: spostare in `<head>` o caricare CSS esterno. |

Le voci “Da correggere” sono prioritarie per conformità markup; Alpine/Livewire/trailing slash possono restare documentate come scelta nota.

---

## 6. Dove “incollare HTML” (riepilogo)

| Obiettivo | Dove incollare | Strumento |
|-----------|----------------|-----------|
| **Markup HTML5** | [validator.w3.org/nu/#textarea](https://validator.w3.org/nu/#textarea) | Validate by Direct Input → Check |
| **Accessibilità WCAG** | Tool MCP `test_html_string` (parametro `html`) | A11y MCP (a11y-mcp-server) |

L’HTML da incollare si ottiene: “Visualizza sorgente pagina” nel browser, oppure dai file `reports/validation/{slug}.html` generati dallo script W3C.

## 7. Checklist validazione pre-release

- [ ] PageSpeed: tutte le URL in `docs/pagespeed-frontoffice-urls.txt` verificate (manuale o Lighthouse).
- [ ] W3C: eseguito `./bashscripts/validation/validate-frontoffice-w3c.sh` e letti i totali; eventuale **incolla HTML** su [Nu #textarea](https://validator.w3.org/nu/#textarea) per pagine critiche.
- [ ] Accessibilità: axe-core (`npx @axe-core/cli <url>`) oppure **A11y MCP** (`test_accessibility` per URL o `test_html_string` per HTML incollato).
- [ ] Errori W3C “Da correggere” (iframe in `<a>`, duplicate `class`, heading skip, `style` in body) affrontati e documentati.

---

## Collegamenti

- [PageSpeed frontoffice](pagespeed-frontoffice-validation.md)
- [Deployment e validazione](deployment-and-validation.md)
- [WCAG compliance plan](wcag-compliance-plan.md)
- [Report W3C aggregato](../../../reports/validation/w3c-report.md)
- [W3C Nu Validator](https://validator.w3.org/nu/)
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [axe-core CLI](https://github.com/dequelabs/axe-core-npm/tree/develop/packages/cli)


<a id="vite-build-guide-9671408766"></a>

## Vite Build Guide - Theme Two

Fonte `vite-build-guide.md`

# Vite Build Guide - Theme Two

## Overview
Theme Two uses Vite with Laravel Vite Plugin to build CSS and JS assets. The build output goes to `public_html/themes/Two/` so that the `@vite()` directive can find the manifest.

## Architecture

```
laravel/Themes/Two/
├── vite.config.js          # Vite configuration
├── package.json            # NPM dependencies
├── resources/
│   ├── css/app.css         # Main CSS entry (Tailwind + Filament)
│   └── js/app.js           # Main JS entry
└── ...

public_html/
└── themes/
    └── Two/
        ├── manifest.json   # Vite manifest (auto-generated)
        └── assets/         # Built CSS/JS files
```

## Vite Configuration

### Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `publicDirectory` | `'../../../public_html'` | Points to the web root |
| `buildDirectory` | `'themes/Two'` | Subdirectory within publicDirectory for output |
| `input` | `['resources/css/app.css', 'resources/js/app.js']` | Entry points |

### Why These Paths?
From `laravel/Themes/Two/` to `public_html/`:
- Up 1: `Two/` -> `Themes/`
- Up 2: `Themes/` -> `laravel/`
- Up 3: `laravel/` -> project root
- Then into `public_html/`

Result: `../../../public_html`

The `buildDirectory: 'themes/Two'` creates a subdirectory so the final manifest is at `public_html/themes/Two/manifest.json`.

## @vite Directive

Every `@vite()` call in Blade templates MUST include the second parameter matching `buildDirectory`:

```blade
@vite('resources/css/app.css', 'themes/Two')
@vite('resources/js/app.js', 'themes/Two')
```

### Common Mistakes
- `@vite(['resources/css/app.css'])` - Missing second param, looks in default `build/` directory
- `@vite(['resources/css/app.css'], 'themes/Two/build')` - Wrong path
- `@vite(['resources/css/app.css'], 'themes/Two/dist')` - Wrong path

## CSS Imports for Filament v5

From `resources/css/app.css`, the path to Laravel's vendor directory is 4 levels up:

```
resources/css/ -> resources/ -> Two/ -> Themes/ -> laravel/
```

So all Filament CSS imports use `../../../../vendor/filament/`:

```css
@import 'tailwindcss';

@import '../../../../vendor/filament/support/resources/css/index.css';
@import '../../../../vendor/filament/actions/resources/css/index.css';
@import '../../../../vendor/filament/forms/resources/css/index.css';
@import '../../../../vendor/filament/infolists/resources/css/index.css';
@import '../../../../vendor/filament/notifications/resources/css/index.css';
@import '../../../../vendor/filament/schemas/resources/css/index.css';
@import '../../../../vendor/filament/tables/resources/css/index.css';
@import '../../../../vendor/filament/widgets/resources/css/index.css';

@variant dark (&:where(.dark, .dark *));
```

## Build Commands

```bash
# Install dependencies
cd laravel/Themes/Two && npm install

# Production build
cd laravel/Themes/Two && npm run build

# Development with HMR
cd laravel/Themes/Two && npm run dev
```

## Verification

After build, verify:
1. `public_html/themes/Two/manifest.json` exists
2. Manifest contains entries for both `resources/css/app.css` and `resources/js/app.js`
3. Referenced asset files exist in `public_html/themes/Two/assets/`

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| Vite manifest not found | Wrong publicDirectory/buildDirectory | Fix vite.config.js |
| Unable to locate file in Vite manifest | Missing second param in @vite | Add `'themes/Two'` |
| CSS imports not resolved | Wrong relative path depth | Use `../../../../vendor/` |
| Empty CSS output | Missing `@import 'tailwindcss'` | Add as first line |
| DaisyUI warning `@property` | CSS spec warning, harmless | Can be ignored |


<a id="walk01-e2e9f4d74d"></a>

## walk01

Fonte `walk01.md`

Walkthrough
6 minutes ago

Review
Walkthrough: Theme Two Infrastructure Update & MCP Integration
I have successfully resolved the Vite manifest error in Theme Two and upgraded the project's infrastructure and documentation to support the latest standards.

🚀 Theme Two Updates
Filament v5.1 Upgrade: Switched to modular installation of core components (tables, forms, actions, etc.) for better performance.
Tailwind CSS v4: Integrated the new @tailwindcss/vite plugin and updated
app.css
 to use the v4 @import syntax.
Corrected Asset Loading: Fixed the @vite directive to correctly use the theme path: @vite(['resources/js/app.js'], 'themes/Two')
Build Optimized: Configured
vite.config.js
 with a minimal, efficient setup.
📚 Documentation & Rules
Themes/Two/docs: Created
mcp-integration.md
 documenting the update and recommended MCP servers.
Modules/TechPlanner/docs: Created
content-blocks.md
 explaining the Filament Builder logic for home.json.
Global Prompts:
Updated
mcp.txt
 with extensive new UI/UX resources.
Updated
filament-rules.md
 for v5.1 modularity.
Enhanced
super_mucca.txt
 to prioritize Design Excellence and UI/UX beauty.
🛠️ MCP Servers for UI/UX
The following servers were researched and documented for future use:

daisyUI Blueprint: Rapid high-quality UI prototyping.
flowbite-mcp: Figma-to-code and component consistency.
Magic UI MCP: High-end animations and visual flair.
Tailwind Gemini MCP: Accurate Tailwind v4 suggestions for Gemini agents.
✅ Verification
Ran composer update and npm install in Themes/Two.
Successfully executed npm run build and npm run copy.
Assets now reside in public_html/themes/Two/dist/ with a valid manifest.json.


<a id="ponytail-audit-d481ec70c6"></a>

## Ponytail audit — Two

Fonte `wiki/concepts/ponytail-audit.md`

# Ponytail audit — Two

**Delta tema only here.** Ranked list, gate e remediation globale negli hub progetto.

- [Hub audit](../../../../../../docs/audit/ponytail-audit.md)
- [Remediation](../../../../../../docs/project/ponytail-audit-remediation.md)
- [Findings Two](../../ponytail-audit-over-engineering.md)

Aggiornare solo finding e stato specifici di questo tema.


<a id="theme-root-uppercase-folders-f5fae741d5"></a>

## Cartelle root maiuscole — tema Two

Fonte `wiki/concepts/theme-root-uppercase-folders.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "Cartelle root maiuscole — tema Two"
type: concept
module: Two
status: active
tags: [theme-structure, archive]
updated: "2026-06-30"
related:
  - ../../../../../../docs/project/module-root-structure-analysis.md
~~~

</details>

# Cartelle root maiuscole — Two

## Rilevate alla root

| Cartella | Nota |
|----------|------|
| `Http/` | Possibile legacy pre-`app/` |
| `Main_files/` | Asset di riferimento |
| `Resources/` | Dovrebbe essere `resources/` (Laravel standard) |

## Stato

Solo inventario (2026-06-30). Discussione merge/rinomina `.bak` in fase successiva.


<a id="readme-33175a5247"></a>

## README

Fonte `wiki/readme.md`

<details><summary>Metadati della fonte</summary>

~~~yaml
title: "README"
type: note
tags: [documentation]
created: 2026-10-06
updated: 2026-10-06
qmd: "README"
issues: []
discussions: []
~~~

</details>

# Two Docs Wiki

This folder is the theme's LLM wiki (docs/wiki). Use it to store synthesized, curated docs optimized for LLM ingestion.

Structure: see [index.md](../index.md) (real folders: `concepts/` with 4 pages; the others are empty). Source docs live in `../raw/` (currently empty).

Use qmd to serve or convert these documents (https://github.com/tobi/qmd).
