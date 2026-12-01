<!DOCTYPE html>  
<html lang="it" class="dark">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>UNIQUEDRESS S.R.L. – Abito Iconico Sartoriale (#UD-2026-NANO)</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
  <link rel="preconnect" href="https://fonts.googleapis.com" />  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />  
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />  
  <script>  
    tailwind.config = {  
      darkMode: 'class',  
      theme: {  
        extend: {  
          fontFamily: {  
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'sans-serif']  
          },  
          colors: {  
            luxuryBase: '#0b0b0b',  
            luxurySurface: '#141414',  
            luxuryElevated: '#1c1c1c',  
            luxuryGold: '#d4af37',  
            luxuryBordeaux: '#4a0e1b',  
            luxuryBordeauxBright: '#6e1529'  
          }  
        }  
      }  
    };  
  </script>  
  <style>  
    /* Stile dark luxury con nero (#0b0b0b / #141414), oro (#d4af37) e bordeaux scuro (#4a0e1b / #6e1529) */  
    body {  
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;  
      background-color: #0b0b0b;  
      color: #f5f3ee;  
      -webkit-tap-highlight-color: transparent;  
      overflow-x: hidden;  
    }  
  
    .luxury-ambient {  
      background-image:  
        radial-gradient(circle at 50% 0%, rgba(110, 21, 41, 0.30), transparent 48%),  
        radial-gradient(circle at 15% 22%, rgba(74, 14, 27, 0.22), transparent 44%),  
        radial-gradient(circle at 88% 16%, rgba(212, 175, 55, 0.12), transparent 42%);  
    }  
  
    .bordeaux-card {  
      background: linear-gradient(155deg, #1d0b11 0%, #141414 58%, #0f080b 100%);  
    }  
  
    .fixed-dock-glass {  
      background: rgba(11, 11, 11, 0.94);  
      backdrop-filter: blur(14px);  
      -webkit-backdrop-filter: blur(14px);  
    }  
  
    @keyframes fadeSlideUp {  
      0% {  
        opacity: 0;  
        transform: translateY(6px);  
      }  
      100% {  
        opacity: 1;  
        transform: translateY(0);  
      }  
    }  
  
    .animate-luxury-in {  
      animation: fadeSlideUp 0.22s cubic-bezier(0.22, 1, 0.36, 1) forwards;  
    }  
  </style>  
</head>  
<body class="min-h-screen w-full bg-[#0b0b0b] luxury-ambient text-[#f5f3ee] antialiased">  
  
  <!-- Contenitore principale mobile-first con spazio inferiore per la barra fissa -->  
  <div class="w-full max-w-md sm:max-w-lg mx-auto px-3.5 sm:px-5 pt-4 pb-36 space-y-4">  
  
    <!-- Intestazione DPP con stemma vettoriale SVG intrecciato UD -->  
    <header class="rounded-3xl bordeaux-card border border-[#6e1529]/75 p-4 sm:p-5 shadow-2xl space-y-3.5">  
      <div class="flex items-start justify-between gap-3">  
        <div class="flex items-center gap-3 min-w-0">  
          <!-- Stemma vettoriale SVG intrecciato "UD" in bianco/oro su fondo bordeaux/nero -->  
          <div  
            aria-label="Stemma monogramma UD Uniquedress"  
            class="w-14 h-14 rounded-2xl overflow-hidden border border-[#d4af37]/60 bg-[#4a0e1b] shrink-0 shadow-lg flex items-center justify-center"  
          >  
            <svg viewBox="0 0 120 120" class="w-full h-full" role="img" aria-label="Monogramma intrecciato UD">  
              <defs>  
                <linearGradient id="udGoldAccent" x1="0%" y1="0%" x2="100%" y2="100%">  
                  <stop offset="0%" stop-color="#fff8e7" />  
                  <stop offset="65%" stop-color="#f6efe8" />  
                  <stop offset="100%" stop-color="#d4af37" />  
                </linearGradient>  
              </defs>  
              <rect width="120" height="120" fill="#4a0e1b" />  
              <rect x="4" y="4" width="112" height="112" rx="18" fill="none" stroke="#d4af37" stroke-opacity="0.35" stroke-width="1.5" />  
              <!-- Lettera U -->  
              <path  
                d="M24 22 H40 V25.5 H35.5 V66 C35.5 79.5 42.5 87 52.5 87 C62.5 87 69.5 79.5 69.5 66 V25.5 H65 V22 H79 V25.5 H74.5 V66 C74.5 82.5 65.5 91.5 52.5 91.5 C39.5 91.5 30.5 82.5 30.5 66 V25.5 H24 Z"  
                fill="url(#udGoldAccent)"  
              />  
              <!-- Maschera di separazione per l'intreccio tra U e D -->  
              <path  
                d="M47 36 C78 36 98 51 98 71 C98 90 79 102 52 102 L44 102 L44 98.5 L49.5 98.5 L49.5 40.5 L44 40.5 L44 37 Z"  
                fill="none"  
                stroke="#4a0e1b"  
                stroke-width="6.5"  
                stroke-linecap="round"  
                stroke-linejoin="round"  
              />  
              <!-- Lettera D intrecciata -->  
              <path  
                d="M46 37 H68 C89 37 101 51 101 70 C101 89 88 102 67 102 H46 V98.5 H51.5 V40.5 H46 Z M57 40.5 V98.5 H66.5 C83.5 98.5 94.5 87.5 94.5 70 C94.5 52.5 83.5 40.5 66.5 40.5 Z"  
                fill="url(#udGoldAccent)"  
              />  
            </svg>  
          </div>  
  
          <div class="min-w-0 space-y-1">  
            <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-[#4a0e1b]/85 border border-[#d4af37]/50 text-[#f5f3ee] text-[10px] font-bold tracking-wider uppercase">  
              <span class="w-1.5 h-1.5 rounded-full bg-[#d4af37]"></span>  
              <span>Digital Product Passport</span>  
            </span>  
            <p class="text-[11px] font-semibold uppercase tracking-[0.14em] text-[#d4af37] truncate">  
              UNIQUEDRESS S.R.L. • Pozzuoli &amp; Napoli  
            </p>  
          </div>  
        </div>  
  
        <span class="px-2.5 py-1 rounded-full bg-[#4a0e1b] border border-[#d4af37]/50 text-[11px] font-mono font-bold text-[#d4af37] shrink-0">  
          #UD-2026-NANO  
        </span>  
      </div>  
  
      <h1 class="text-xl sm:text-2xl font-extrabold tracking-tight text-white leading-snug">  
        UNIQUEDRESS S.R.L. – Abito Iconico Sartoriale  
      </h1>  
  
      <div class="flex flex-wrap items-center justify-between gap-2 pt-2.5 border-t border-[#6e1529]/55 text-xs">  
        <div class="inline-flex items-center gap-2 px-2.5 py-1 rounded-xl bg-[#4a0e1b]/70 border border-[#d4af37]/40">  
          <svg viewBox="0 0 120 120" class="w-4 h-4 rounded-sm shrink-0" role="img" aria-label="Mini stemma UD">  
            <rect width="120" height="120" fill="#4a0e1b" />  
            <path d="M24 22 H40 V25.5 H35.5 V66 C35.5 79.5 42.5 87 52.5 87 C62.5 87 69.5 79.5 69.5 66 V25.5 H65 V22 H79 V25.5 H74.5 V66 C74.5 82.5 65.5 91.5 52.5 91.5 C39.5 91.5 30.5 82.5 30.5 66 V25.5 H24 Z" fill="#f6efe8" />  
            <path d="M46 37 H68 C89 37 101 51 101 70 C101 89 88 102 67 102 H46 V98.5 H51.5 V40.5 H46 Z M57 40.5 V98.5 H66.5 C83.5 98.5 94.5 87.5 94.5 70 C94.5 52.5 83.5 40.5 66.5 40.5 Z" fill="#d4af37" />  
          </svg>  
          <span class="text-[11px] font-bold text-white">Passaporto:</span>  
          <span class="font-mono font-bold text-[#d4af37] text-[11px]">#UD-2026-NANO</span>  
        </div>  
  
        <span class="text-zinc-300">Direzione Creativa: <strong class="text-white font-semibold">Noemi Nasti</strong></span>  
      </div>  
    </header>  
  
    <!-- Sezioni principali del Digital Product Passport -->  
    <section aria-label="Dati principali del Digital Product Passport" class="space-y-3">  
  
      <!-- Tracciabilità -->  
      <article class="rounded-2xl bg-[#141414] border border-[#6e1529]/50 p-4 space-y-1.5 shadow-xl">  
        <div class="flex items-center justify-between gap-2">  
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#d4af37]">  
            Tracciabilità  
          </span>  
          <span class="text-[11px] font-mono text-zinc-400">#UD-2026-NANO</span>  
        </div>  
        <p class="text-sm font-bold text-white leading-snug">  
          📍 Pozzuoli / Napoli (Filiera 100% Campania)  
        </p>  
        <p class="text-xs text-zinc-400 leading-relaxed">  
          Lavorazione sartoriale e controllo qualità radicati tra Pozzuoli e Napoli lungo una filiera campana certificata.  
        </p>  
      </article>  
  
      <!-- Impatto -->  
      <article class="rounded-2xl bg-[#141414] border border-[#6e1529]/50 p-4 space-y-1.5 shadow-xl">  
        <div class="flex items-center justify-between gap-2">  
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#d4af37]">  
            Impatto  
          </span>  
          <span class="px-2 py-0.5 rounded-full bg-[#4a0e1b]/85 border border-[#d4af37]/40 text-[10px] font-semibold text-[#d4af37]">  
            Metriche DPP  
          </span>  
        </div>  
        <p class="text-sm font-bold text-white leading-snug">  
          🌱 Risparmio Idrico -42% | Sostanze Tossiche 0%  
        </p>  
        <p class="text-xs text-zinc-400 leading-relaxed">  
          Riduzione del consumo d'acqua del 42% e assenza totale di sostanze tossiche nei processi produttivi.  
        </p>  
      </article>  
  
      <!-- Evento -->  
      <article class="rounded-2xl bordeaux-card border border-[#6e1529]/75 p-4 space-y-1.5 shadow-xl">  
        <div class="flex items-center justify-between gap-2">  
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#d4af37]">  
            Evento  
          </span>  
          <span class="text-[11px] font-semibold text-zinc-200">  
            Napoli  
          </span>  
        </div>  
        <p class="text-sm font-bold text-white leading-snug">  
          ✨ Exclusive Sustainability Event &amp; Limited Drop (Party a Napoli)  
        </p>  
        <p class="text-xs text-zinc-300 leading-relaxed">  
          Appuntamento riservato ai possessori del Passaporto Digitale UNIQUEDRESS S.R.L. a Napoli.  
        </p>  
      </article>  
  
    </section>  
  
    <!-- Selettore capo + Calcolo interattivo Circular Vault + Percorso Re-pack Box a 3 passaggi -->  
    <section aria-label="Circular Vault e Re-pack Box" class="rounded-3xl bg-[#141414] border border-[#6e1529]/55 p-4 sm:p-5 shadow-2xl space-y-4">  
  
      <div class="space-y-1">  
        <span class="text-[11px] font-bold uppercase tracking-wider text-[#d4af37]">  
          Economia Circolare &amp; Rientro  
        </span>  
        <h2 class="text-base sm:text-lg font-bold text-white">  
          Circular Vault &amp; Re-pack Box  
        </h2>  
      </div>  
  
      <!-- Selezione capo per simulare il valore circolare -->  
      <div role="group" aria-label="Seleziona il capo per il calcolo" class="grid grid-cols-2 gap-2">  
        <button  
          id="btn-garment-abito"  
          type="button"  
          aria-pressed="true"  
          class="rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#4a0e1b] border-[#d4af37] text-white shadow-md"  
        >  
          <span class="block text-[10px] font-extrabold uppercase tracking-wider text-[#d4af37]">Capo 01</span>  
          <span class="block text-xs sm:text-sm font-bold mt-0.5 leading-snug">Abito Iconico</span>  
          <span class="block text-xs font-semibold text-zinc-200 mt-0.5">€ 140,00</span>  
        </button>  
  
        <button  
          id="btn-garment-body"  
          type="button"  
          aria-pressed="false"  
          class="rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-white hover:border-[#6e1529]"  
        >  
          <span class="block text-[10px] font-bold uppercase tracking-wider text-[#d4af37]">Capo 02</span>  
          <span class="block text-xs sm:text-sm font-bold mt-0.5 leading-snug">Body Second-Skin</span>  
          <span class="block text-xs font-semibold text-zinc-300 mt-0.5">€ 79,00</span>  
        </button>  
      </div>  
  
      <!-- Calcolo interattivo Circular Vault (35% entro 12 mesi, 20% tra 12 e 24 mesi) -->  
      <div class="rounded-2xl bordeaux-card border border-[#6e1529]/75 p-4 space-y-3.5">  
        <div class="flex items-center justify-between gap-2">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-[#d4af37]">  
              Calcolo Interattivo Circular Vault  
            </span>  
            <h3 class="text-sm font-bold text-white mt-0.5">  
              Seleziona la finestra di rientro  
            </h3>  
          </div>  
          <span id="vault-badge" class="px-2.5 py-1 rounded-full bg-[#d4af37] text-[#0b0b0b] text-[11px] font-extrabold shrink-0">  
            35% • ≤ 12 mesi  
          </span>  
        </div>  
  
        <div class="grid grid-cols-2 gap-2">  
          <button  
            id="btn-vault-12m"  
            type="button"  
            aria-pressed="true"  
            class="py-2.5 px-2.5 rounded-xl text-xs font-bold border transition-all active:scale-[0.98] cursor-pointer bg-[#6e1529]/60 border-[#d4af37] text-white"  
          >  
            Entro 12 mesi (35%)  
          </button>  
          <button  
            id="btn-vault-24m"  
            type="button"  
            aria-pressed="false"  
            class="py-2.5 px-2.5 rounded-xl text-xs font-semibold border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-zinc-300 hover:border-[#6e1529]"  
          >  
            12–24 mesi (20%)  
          </button>  
        </div>  
  
        <div class="grid grid-cols-2 gap-2.5">  
          <div class="rounded-xl bg-[#0b0b0b]/90 border border-white/10 p-3">  
            <span class="block text-[10px] uppercase tracking-wider text-zinc-400">Valore Capo</span>  
            <span id="vault-base-val" class="block text-base font-extrabold text-white mt-0.5">€ 140,00</span>  
          </div>  
          <div class="rounded-xl bg-[#0b0b0b]/90 border border-[#d4af37]/55 p-3">  
            <span class="block text-[10px] uppercase tracking-wider text-[#d4af37]">Credito Vault</span>  
            <span id="vault-credit-val" class="block text-base font-extrabold text-[#d4af37] mt-0.5">€ 49,00</span>  
          </div>  
        </div>  
  
        <p id="vault-summary-text" class="text-[11px] text-zinc-200 leading-relaxed">  
          Rientro entro 12 mesi su Abito Iconico (€ 140,00): credito del 35% pari a € 49,00 nel Circular Vault.  
        </p>  
      </div>  
  
      <!-- Percorso Re-pack Box a 3 passaggi -->  
      <div class="rounded-2xl bg-[#0b0b0b] border border-white/10 p-4 space-y-3">  
        <div class="flex items-center justify-between gap-2">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-[#d4af37]">  
              Logistica Circolare  
            </span>  
            <h3 class="text-sm font-bold text-white mt-0.5">  
              Percorso Re-pack Box (3 Passaggi)  
            </h3>  
          </div>  
          <span id="repack-step-badge" class="text-[11px] font-mono font-bold text-[#d4af37]">  
            Step 1 / 3  
          </span>  
        </div>  
  
        <div class="grid grid-cols-3 gap-1.5">  
          <button  
            type="button"  
            data-repack="1"  
            class="repack-btn py-2 px-2 rounded-xl text-[11px] font-bold border transition-all cursor-pointer bg-[#6e1529] text-white border-[#d4af37]"  
          >  
            1. Richiedi  
          </button>  
          <button  
            type="button"  
            data-repack="2"  
            class="repack-btn py-2 px-2 rounded-xl text-[11px] font-semibold border transition-all cursor-pointer bg-[#141414] text-zinc-300 border-white/15 hover:border-[#6e1529]"  
          >  
            2. Riponi  
          </button>  
          <button  
            type="button"  
            data-repack="3"  
            class="repack-btn py-2 px-2 rounded-xl text-[11px] font-semibold border transition-all cursor-pointer bg-[#141414] text-zinc-300 border-white/15 hover:border-[#6e1529]"  
          >  
            3. Accredita  
          </button>  
        </div>  
  
        <div id="repack-card" class="rounded-xl bg-[#141414] border border-[#6e1529]/45 p-3 space-y-1 animate-luxury-in">  
          <p id="repack-title" class="text-xs font-bold text-[#d4af37]">  
            Passaggio 1 • Richiedi il Re-pack Box (#UD-2026-NANO)  
          </p>  
          <p id="repack-desc" class="text-xs text-zinc-300 leading-relaxed">  
            Avvia la richiesta del Re-pack Box riutilizzabile collegato al Passaporto Digitale #UD-2026-NANO per spedire il capo in sicurezza.  
          </p>  
        </div>  
      </div>  
  
    </section>  
  
    <!-- Pannello interattivo aggiornato dai tasti/trattini della barra in basso -->  
    <section  
      id="interactive-panel"  
      aria-live="polite"  
      class="rounded-3xl bordeaux-card border border-[#d4af37]/60 p-4 sm:p-5 shadow-2xl space-y-3"  
    >  
      <div class="flex items-center justify-between gap-2">  
        <span id="panel-badge" class="px-2.5 py-0.5 rounded-full bg-[#4a0e1b] border border-[#d4af37]/50 text-[#d4af37] text-[10px] font-bold uppercase tracking-wider">  
          Styling Noemi • #UD-2026-NANO  
        </span>  
        <span id="panel-code" class="text-[11px] font-mono text-zinc-300">  
          Tasto 1 / 6  
        </span>  
      </div>  
  
      <h3 id="panel-title" class="text-base sm:text-lg font-extrabold text-white leading-snug">  
        ▶️ Styling Noemi – Abito Iconico Sartoriale  
      </h3>  
  
      <p id="panel-body" class="text-xs sm:text-sm text-zinc-200 leading-relaxed">  
        Consigli di stile con Noemi Nasti per valorizzare il capo #UD-2026-NANO tra look serali sartoriali e dettagli essenziali in tono nero, oro e bordeaux.  
      </p>  
  
      <div class="rounded-2xl bg-[#0b0b0b]/85 border border-white/10 p-3">  
        <p id="panel-extra" class="text-xs text-[#d4af37] font-semibold leading-relaxed">  
          Passaporto Digitale attivo: #UD-2026-NANO • Filiera Pozzuoli / Napoli.  
        </p>  
      </div>  
  
      <div class="flex flex-wrap items-center justify-between gap-2 pt-1">  
        <button  
          id="panel-action-btn"  
          type="button"  
          class="px-4 py-2.5 rounded-xl bg-[#d4af37] hover:bg-[#e2bf4b] text-[#0b0b0b] text-xs font-extrabold transition-all active:scale-95 cursor-pointer"  
        >  
          Conferma sezione  
        </button>  
        <span id="panel-confirm-state" class="text-xs font-semibold text-[#d4af37]"></span>  
      </div>  
    </section>  
  
  </div>  
  
  <!-- Barra di navigazione fissa in basso con tasti/trattini cliccabili -->  
  <nav  
    aria-label="Navigazione rapida Digital Product Passport"  
    class="fixed bottom-0 inset-x-0 z-40 fixed-dock-glass border-t border-[#6e1529]/80 shadow-2xl"  
  >  
    <div class="w-full max-w-md sm:max-w-lg mx-auto px-2.5 sm:px-4 pt-2 pb-3 space-y-1.5">  
  
      <!-- Trattini indicatori superiori sincronizzati con i 6 tasti -->  
      <div class="grid grid-cols-6 gap-1.5 px-1" aria-hidden="true">  
        <span data-dash="styling" class="dock-dash h-1 rounded-full transition-all bg-[#d4af37]"></span>  
        <span data-dash="invite" class="dock-dash h-1 rounded-full transition-all bg-white/15"></span>  
        <span data-dash="vault" class="dock-dash h-1 rounded-full transition-all bg-white/15"></span>  
        <span data-dash="traceability" class="dock-dash h-1 rounded-full transition-all bg-white/15"></span>  
        <span data-dash="impact" class="dock-dash h-1 rounded-full transition-all bg-white/15"></span>  
        <span data-dash="repack" class="dock-dash h-1 rounded-full transition-all bg-white/15"></span>  
      </div>  
  
      <!-- 6 Tasti/trattini cliccabili in basso -->  
      <div class="grid grid-cols-3 sm:grid-cols-6 gap-1.5">  
        <button  
          type="button"  
          data-nav-key="styling"  
          aria-pressed="true"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#4a0e1b] border-[#d4af37] text-white shadow-md flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-[#d4af37]"></span>  
          <span class="text-[10px] font-extrabold leading-tight">Styling Noemi</span>  
        </button>  
  
        <button  
          type="button"  
          data-nav-key="invite"  
          aria-pressed="false"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-white/25"></span>  
          <span class="text-[10px] font-bold leading-tight">Invito DPP</span>  
        </button>  
  
        <button  
          type="button"  
          data-nav-key="vault"  
          aria-pressed="false"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-white/25"></span>  
          <span class="text-[10px] font-bold leading-tight">Vault -35%</span>  
        </button>  
  
        <button  
          type="button"  
          data-nav-key="traceability"  
          aria-pressed="false"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-white/25"></span>  
          <span class="text-[10px] font-bold leading-tight">Tracciabilità</span>  
        </button>  
  
        <button  
          type="button"  
          data-nav-key="impact"  
          aria-pressed="false"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-white/25"></span>  
          <span class="text-[10px] font-bold leading-tight">Impatto</span>  
        </button>  
  
        <button  
          type="button"  
          data-nav-key="repack"  
          aria-pressed="false"  
          class="dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5"  
        >  
          <span class="w-4 h-0.5 rounded-full bg-white/25"></span>  
          <span class="text-[10px] font-bold leading-tight">Re-pack Box</span>  
        </button>  
      </div>  
  
    </div>  
  </nav>  
  
  <script>  
    (function () {  
      'use strict';  
  
      // Capi disponibili per il calcolo del Circular Vault  
      const GARMENTS = {  
        abito: {  
          name: 'Abito Iconico',  
          price: 140  
        },  
        body: {  
          name: 'Body Second-Skin',  
          price: 79  
        }  
      };  
  
      // 3 passaggi del percorso Re-pack Box  
      const REPACK_STEPS = {  
        1: {  
          badge: 'Step 1 / 3',  
          title: 'Passaggio 1 • Richiedi il Re-pack Box (#UD-2026-NANO)',  
          desc: 'Avvia la richiesta del Re-pack Box riutilizzabile collegato al Passaporto Digitale #UD-2026-NANO per spedire il capo in sicurezza.'  
        },  
        2: {  
          badge: 'Step 2 / 3',  
          title: 'Passaggio 2 • Riponi il capo nel Re-pack Box',  
          desc: 'Inserisci il capo in buone condizioni all’interno del Re-pack Box mantenendo attivo il codice identificativo #UD-2026-NANO.'  
        },  
        3: {  
          badge: 'Step 3 / 3',  
          title: 'Passaggio 3 • Accredita il valore nel Circular Vault',  
          desc: 'Completata la verifica, il credito maturato (35% entro 12 mesi oppure 20% tra 12 e 24 mesi) viene accreditato nel Circular Vault.'  
        }  
      };  
  
      // Elementi DOM  
      const btnGarmentAbito = document.getElementById('btn-garment-abito');  
      const btnGarmentBody = document.getElementById('btn-garment-body');  
      const btnVault12m = document.getElementById('btn-vault-12m');  
      const btnVault24m = document.getElementById('btn-vault-24m');  
      const vaultBadgeEl = document.getElementById('vault-badge');  
      const vaultBaseValEl = document.getElementById('vault-base-val');  
      const vaultCreditValEl = document.getElementById('vault-credit-val');  
      const vaultSummaryTextEl = document.getElementById('vault-summary-text');  
  
      const repackBtns = Array.from(document.querySelectorAll('.repack-btn'));  
      const repackStepBadgeEl = document.getElementById('repack-step-badge');  
      const repackCardEl = document.getElementById('repack-card');  
      const repackTitleEl = document.getElementById('repack-title');  
      const repackDescEl = document.getElementById('repack-desc');  
  
      const dockBtns = Array.from(document.querySelectorAll('.dock-tab-btn'));  
      const dockDashes = Array.from(document.querySelectorAll('.dock-dash'));  
      const panelEl = document.getElementById('interactive-panel');  
      const panelBadgeEl = document.getElementById('panel-badge');  
      const panelCodeEl = document.getElementById('panel-code');  
      const panelTitleEl = document.getElementById('panel-title');  
      const panelBodyEl = document.getElementById('panel-body');  
      const panelExtraEl = document.getElementById('panel-extra');  
      const panelActionBtn = document.getElementById('panel-action-btn');  
      const panelConfirmStateEl = document.getElementById('panel-confirm-state');  
  
      // Stato  
      let currentGarmentKey = 'abito';  
      let currentVaultWindow = '12m'; // '12m' -> 35%, '24m' -> 20%  
      let currentNavKey = 'styling';  
  
      const confirmedMap = {  
        styling: false,  
        invite: false,  
        vault: false,  
        traceability: false,  
        impact: false,  
        repack: false  
      };  
  
      function formatEuro(num) {  
        return '€ ' + Number(num || 0).toFixed(2).replace('.', ',');  
      }  
  
      function restartAnim(el) {  
        if (!el) return;  
        el.classList.remove('animate-luxury-in');  
        void el.offsetWidth;  
        el.classList.add('animate-luxury-in');  
      }  
  
      // Calcola e aggiorna Circular Vault (35% entro 12 mesi, 20% tra 12 e 24 mesi)  
      function updateVaultCalculator() {  
        const garment = GARMENTS[currentGarmentKey] || GARMENTS.abito;  
        const isAbito = currentGarmentKey === 'abito';  
        const is12m = currentVaultWindow === '12m';  
        const rate = is12m ? 35 : 20;  
        const credit = (garment.price * rate) / 100;  
  
        btnGarmentAbito.setAttribute('aria-pressed', String(isAbito));  
        btnGarmentBody.setAttribute('aria-pressed', String(!isAbito));  
  
        if (isAbito) {  
          btnGarmentAbito.className = 'rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#4a0e1b] border-[#d4af37] text-white shadow-md';  
          btnGarmentBody.className = 'rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-white hover:border-[#6e1529]';  
        } else {  
          btnGarmentBody.className = 'rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#4a0e1b] border-[#d4af37] text-white shadow-md';  
          btnGarmentAbito.className = 'rounded-2xl p-3 text-left border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-white hover:border-[#6e1529]';  
        }  
  
        btnVault12m.setAttribute('aria-pressed', String(is12m));  
        btnVault24m.setAttribute('aria-pressed', String(!is12m));  
  
        if (is12m) {  
          btnVault12m.className = 'py-2.5 px-2.5 rounded-xl text-xs font-bold border transition-all active:scale-[0.98] cursor-pointer bg-[#6e1529]/60 border-[#d4af37] text-white';  
          btnVault24m.className = 'py-2.5 px-2.5 rounded-xl text-xs font-semibold border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-zinc-300 hover:border-[#6e1529]';  
          vaultBadgeEl.textContent = '35% • ≤ 12 mesi';  
          vaultSummaryTextEl.textContent = `Rientro entro 12 mesi su ${garment.name} (${formatEuro(garment.price)}): credito del 35% pari a ${formatEuro(credit)} nel Circular Vault.`;  
        } else {  
          btnVault24m.className = 'py-2.5 px-2.5 rounded-xl text-xs font-bold border transition-all active:scale-[0.98] cursor-pointer bg-[#6e1529]/60 border-[#d4af37] text-white';  
          btnVault12m.className = 'py-2.5 px-2.5 rounded-xl text-xs font-semibold border transition-all active:scale-[0.98] cursor-pointer bg-[#0b0b0b] border-white/15 text-zinc-300 hover:border-[#6e1529]';  
          vaultBadgeEl.textContent = '20% • 12–24 mesi';  
          vaultSummaryTextEl.textContent = `Rientro tra 12 e 24 mesi su ${garment.name} (${formatEuro(garment.price)}): credito del 20% pari a ${formatEuro(credit)} nel Circular Vault.`;  
        }  
  
        vaultBaseValEl.textContent = formatEuro(garment.price);  
        vaultCreditValEl.textContent = formatEuro(credit);  
      }  
  
      // Aggiorna percorso Re-pack Box a 3 passaggi  
      function setRepackStep(stepNum) {  
        const valid = [1, 2, 3].includes(stepNum) ? stepNum : 1;  
        const step = REPACK_STEPS[valid];  
  
        repackBtns.forEach((btn) => {  
          const active = Number(btn.getAttribute('data-repack')) === valid;  
          btn.className = active  
            ? 'repack-btn py-2 px-2 rounded-xl text-[11px] font-bold border transition-all cursor-pointer bg-[#6e1529] text-white border-[#d4af37]'  
            : 'repack-btn py-2 px-2 rounded-xl text-[11px] font-semibold border transition-all cursor-pointer bg-[#141414] text-zinc-300 border-white/15 hover:border-[#6e1529]';  
        });  
  
        repackStepBadgeEl.textContent = step.badge;  
        repackTitleEl.textContent = step.title;  
        repackDescEl.textContent = step.desc;  
        restartAnim(repackCardEl);  
      }  
  
      // Costruisce il contenuto del pannello interattivo per il tasto/trattino selezionato  
      function buildPanelData(key) {  
        const garment = GARMENTS[currentGarmentKey] || GARMENTS.abito;  
        const rate = currentVaultWindow === '12m' ? 35 : 20;  
        const credit = formatEuro((garment.price * rate) / 100);  
  
        const dataByKey = {  
          styling: {  
            badge: 'Styling Noemi • #UD-2026-NANO',  
            code: 'Tasto 1 / 6',  
            title: '▶️ Styling con Noemi – Abito Iconico Sartoriale',  
            body: `Indicazioni di styling con Noemi per ${garment.name} (#UD-2026-NANO): contrasti cromatici nero, oro e bordeaux, accessori minimali e portamento sartoriale.`,  
            extra: 'Sessione styling curata da Noemi Nasti • Codice passaporto #UD-2026-NANO.',  
            cta: confirmedMap.styling ? 'Styling confermato' : 'Conferma styling',  
            confirmedText: confirmedMap.styling ? 'Stato: Styling con Noemi salvato sul DPP.' : ''  
          },  
          invite: {  
            badge: 'Invito DPP • Evento Napoli',  
            code: 'Tasto 2 / 6',  
            title: '🎟️ Riserva il tuo invito tramite DPP',  
            body: 'Accesso riservato tramite Passaporto Digitale #UD-2026-NANO per l’Exclusive Sustainability Event & Limited Drop (Party a Napoli).',  
            extra: '✨ Exclusive Sustainability Event & Limited Drop (Party a Napoli).',  
            cta: confirmedMap.invite ? 'Invito DPP riservato' : 'Riserva invito DPP',  
            confirmedText: confirmedMap.invite ? 'Stato: Invito DPP riservato per il party a Napoli.' : ''  
          },  
          vault: {  
            badge: 'Circular Vault • -35% Drop',  
            code: 'Tasto 3 / 6',  
            title: '♻️ Circular Vault (-35% sul prossimo drop)',  
            body: `Vantaggio -35% sul prossimo drop collegato a #UD-2026-NANO. Con ${garment.name} (${formatEuro(garment.price)}) il credito stimato nella finestra attiva (${rate}%) è ${credit}.`,  
            extra: `Soglie Circular Vault: 35% entro 12 mesi • 20% tra 12 e 24 mesi • Credito attuale: ${credit}.`,  
            cta: confirmedMap.vault ? 'Circular Vault attivato' : 'Attiva Circular Vault -35%',  
            confirmedText: confirmedMap.vault ? 'Stato: Accesso Circular Vault (-35%) attivato.' : ''  
          },  
          traceability: {  
            badge: 'Tracciabilità • Filiera Campania',  
            code: 'Tasto 4 / 6',  
            title: '📍 Tracciabilità – Pozzuoli / Napoli',  
            body: '📍 Pozzuoli / Napoli (Filiera 100% Campania). Ogni fase del capo #UD-2026-NANO è associata al Passaporto Digitale UNIQUEDRESS S.R.L.',  
            extra: 'Filiera 100% Campania • Pozzuoli & Napoli • ID #UD-2026-NANO.',  
            cta: confirmedMap.traceability ? 'Tracciabilità verificata' : 'Verifica filiera',  
            confirmedText: confirmedMap.traceability ? 'Stato: Filiera Pozzuoli / Napoli verificata.' : ''  
          },  
          impact: {  
            badge: 'Impatto • Metriche Ambientali',  
            code: 'Tasto 5 / 6',  
            title: '🌱 Impatto – Risparmio Idrico -42% | Sostanze Tossiche 0%',  
            body: '🌱 Risparmio Idrico -42% | Sostanze Tossiche 0%. Dati ambientali associati al codice #UD-2026-NANO per una produzione sartoriale più responsabile.',  
            extra: 'Risparmio Idrico -42% • Sostanze Tossiche 0% • Certificazione DPP.',  
            cta: confirmedMap.impact ? 'Impatto confermato' : 'Conferma metriche impatto',  
            confirmedText: confirmedMap.impact ? 'Stato: Metriche impatto (-42% acqua / 0% tossiche) confermate.' : ''  
          },  
          repack: {  
            badge: 'Re-pack Box • 3 Passaggi',  
            code: 'Tasto 6 / 6',  
            title: '📦 Percorso Re-pack Box (3 Passaggi)',  
            body: `Gestisci il rientro del capo in 3 passaggi: 1) Richiedi il Re-pack Box, 2) Riponi il capo con codice #UD-2026-NANO, 3) Accredita il credito (${credit}) nel Circular Vault.`,  
            extra: '3 Passaggi attivi: 1. Richiedi • 2. Riponi • 3. Accredita.',  
            cta: confirmedMap.repack ? 'Re-pack Box avviato' : 'Avvia Re-pack Box',  
            confirmedText: confirmedMap.repack ? 'Stato: Procedura Re-pack Box a 3 passaggi avviata.' : ''  
          }  
        };  
  
        return dataByKey[key] || dataByKey.styling;  
      }  
  
      // Aggiorna tasti/trattini in basso e pannello interattivo  
      function selectDockTab(key, shouldScroll) {  
        currentNavKey = key;  
        const data = buildPanelData(key);  
  
        dockBtns.forEach((btn) => {  
          const btnKey = btn.getAttribute('data-nav-key');  
          const isActive = btnKey === key;  
          const barEl = btn.querySelector('span:first-child');  
  
          btn.setAttribute('aria-pressed', String(isActive));  
  
          if (isActive) {  
            btn.className = 'dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#4a0e1b] border-[#d4af37] text-white shadow-md flex flex-col items-center justify-center gap-0.5';  
            if (barEl) barEl.className = 'w-5 h-0.5 rounded-full bg-[#d4af37]';  
          } else {  
            btn.className = 'dock-tab-btn rounded-xl py-2 px-1.5 text-center border transition-all active:scale-95 cursor-pointer bg-[#141414] border-white/10 text-zinc-300 hover:border-[#6e1529] flex flex-col items-center justify-center gap-0.5';  
            if (barEl) barEl.className = 'w-4 h-0.5 rounded-full bg-white/25';  
          }  
        });  
  
        dockDashes.forEach((dash) => {  
          const dashKey = dash.getAttribute('data-dash');  
          dash.className = dashKey === key  
            ? 'dock-dash h-1 rounded-full transition-all bg-[#d4af37]'  
            : 'dock-dash h-1 rounded-full transition-all bg-white/15';  
        });  
  
        panelBadgeEl.textContent = data.badge;  
        panelCodeEl.textContent = data.code;  
        panelTitleEl.textContent = data.title;  
        panelBodyEl.textContent = data.body;  
        panelExtraEl.textContent = data.extra;  
        panelActionBtn.textContent = data.cta;  
        panelConfirmStateEl.textContent = data.confirmedText;  
        restartAnim(panelEl);  
  
        if (shouldScroll) {  
          panelEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });  
        }  
      }  
  
      // Registrazione eventi  
      window.addEventListener('DOMContentLoaded', () => {  
        updateVaultCalculator();  
        setRepackStep(1);  
        selectDockTab('styling', false);  
  
        btnGarmentAbito.addEventListener('click', () => {  
          currentGarmentKey = 'abito';  
          updateVaultCalculator();  
          selectDockTab(currentNavKey, false);  
        });  
  
        btnGarmentBody.addEventListener('click', () => {  
          currentGarmentKey = 'body';  
          updateVaultCalculator();  
          selectDockTab(currentNavKey, false);  
        });  
  
        btnVault12m.addEventListener('click', () => {  
          currentVaultWindow = '12m';  
          updateVaultCalculator();  
          selectDockTab(currentNavKey, false);  
        });  
  
        btnVault24m.addEventListener('click', () => {  
          currentVaultWindow = '24m';  
          updateVaultCalculator();  
          selectDockTab(currentNavKey, false);  
        });  
  
        repackBtns.forEach((btn) => {  
          btn.addEventListener('click', () => {  
            const step = Number(btn.getAttribute('data-repack'));  
            setRepackStep(step);  
          });  
        });  
  
        dockBtns.forEach((btn) => {  
          btn.addEventListener('click', () => {  
            const key = btn.getAttribute('data-nav-key');  
            selectDockTab(key, true);  
          });  
        });  
  
        panelActionBtn.addEventListener('click', () => {  
          confirmedMap[currentNavKey] = true;  
          selectDockTab(currentNavKey, false);  
        });  
      });  
    })();  
  </script>  
</body>  
</html>  
