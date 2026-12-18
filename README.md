# forgecards.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CardForge — Document to Anki Flashcards</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              200: '#c7d2fe',
              300: '#a5b4fc',
              400: '#818cf8',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
              800: '#3730a3',
              900: '#312e81',
            },
          },
        },
      },
    };
  </script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
  <style>
    * { box-sizing: border-box; }
    body { font-family: 'Inter', system-ui, -apple-system, sans-serif; }
    .perspective { perspective: 1200px; }
    .card-inner {
      transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
      position: relative;
    }
    .card-inner.flipped { transform: rotateY(180deg); }
    .card-face {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .card-back { transform: rotateY(180deg); }
    .cloze-blank {
      display: inline-block;
      padding: 0.05rem 0.5rem;
      margin: 0 0.1rem;
      border-radius: 0.375rem;
      background-color: rgba(99, 102, 241, 0.15);
      color: #4f46e5;
      font-weight: 600;
      border-bottom: 2px solid #6366f1;
    }
    .dark .cloze-blank {
      background-color: rgba(129, 140, 248, 0.2);
      color: #a5b4fc;
      border-bottom-color: #818cf8;
    }
    .cloze-reveal {
      display: inline-block;
      padding: 0.05rem 0.45rem;
      margin: 0 0.1rem;
      border-radius: 0.375rem;
      background-color: rgba(16, 185, 129, 0.16);
      color: #047857;
      font-weight: 600;
    }
    .dark .cloze-reveal {
      background-color: rgba(52, 211, 153, 0.2);
      color: #6ee7b7;
    }
    .dropzone-active {
      border-color: #6366f1 !important;
      background-color: rgba(99, 102, 241, 0.06) !important;
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in { animation: fadeInUp 0.22s ease-out; }
    /* Thin custom scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.4); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(148, 163, 184, 0.65); }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200">
  <!-- App Shell -->
  <div class="flex flex-col min-h-screen">
    <!-- Top Header -->
    <header class="sticky top-0 z-30 bg-white/85 dark:bg-slate-900/85 backdrop-blur border-b border-slate-200 dark:border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <button id="brandBtn" class="flex items-center gap-2.5 text-left focus:outline-none group">
          <div class="w-9 h-9 rounded-xl bg-brand-600 text-white flex items-center justify-center shadow-sm group-hover:bg-brand-700 transition-colors">
            <i data-lucide="layers" class="w-5 h-5"></i>
          </div>
          <div class="leading-tight">
            <div class="font-bold text-base tracking-tight">CardForge</div>
            <div class="text-[11px] text-slate-500 dark:text-slate-400 hidden sm:block">Anki-style SRS Flashcards</div>
          </div>
        </button>

        <!-- Nav Tabs -->
        <nav class="flex items-center gap-1 bg-slate-100 dark:bg-slate-800/80 p-1 rounded-xl overflow-x-auto max-w-full">
          <button data-tab="decks" class="nav-tab px-3 py-1.5 rounded-lg text-sm font-medium flex items-center gap-1.5 whitespace-nowrap transition-all">
            <i data-lucide="book-open" class="w-4 h-4"></i>
            <span>Decks</span>
          </button>
          <button data-tab="generate" class="nav-tab px-3 py-1.5 rounded-lg text-sm font-medium flex items-center gap-1.5 whitespace-nowrap transition-all">
            <i data-lucide="file-up" class="w-4 h-4"></i>
            <span>Upload</span>
          </button>
          <button data-tab="browse" class="nav-tab px-3 py-1.5 rounded-lg text-sm font-medium flex items-center gap-1.5 whitespace-nowrap transition-all">
            <i data-lucide="search" class="w-4 h-4"></i>
            <span>Browse</span>
          </button>
          <button data-tab="stats" class="nav-tab px-3 py-1.5 rounded-lg text-sm font-medium flex items-center gap-1.5 whitespace-nowrap transition-all">
            <i data-lucide="bar-chart-3" class="w-4 h-4"></i>
            <span class="hidden sm:inline">Stats</span>
          </button>
        </nav>

        <div class="flex items-center gap-2">
          <button id="themeToggle" title="Toggle theme" class="p-2 rounded-lg text-slate-500 hover:text-slate-800 dark:text-slate-400 dark:hover:text-slate-100 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
            <i data-lucide="moon" class="w-4 h-4 dark:hidden"></i>
            <i data-lucide="sun" class="w-4 h-4 hidden dark:block"></i>
          </button>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">
      <!-- VIEW: DECKS -->
      <section id="view-decks" class="view-section animate-fade-in">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
          <div>
            <h1 class="text-2xl font-bold tracking-tight">Your Decks</h1>
            <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Study with SM-2 spaced repetition or upload notes to forge new cards.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="openUploadFromDecks" class="px-3.5 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-medium flex items-center gap-1.5 shadow-sm transition-colors">
              <i data-lucide="file-up" class="w-4 h-4"></i>
              Upload Document
            </button>
            <button id="openNewDeckBtn" class="px-3.5 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800 text-sm font-medium flex items-center gap-1.5 transition-colors">
              <i data-lucide="folder-plus" class="w-4 h-4"></i>
              New Deck
            </button>
          </div>
        </div>

        <!-- Summary Strip -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 mb-6" id="decksSummary"></div>

        <!-- Deck List -->
        <div id="deckList" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <!-- VIEW: STUDY -->
      <section id="view-study" class="view-section hidden animate-fade-in">
        <div class="max-w-2xl mx-auto">
          <div class="flex items-center justify-between gap-3 mb-5">
            <button id="backToDecksBtn" class="inline-flex items-center gap-1.5 text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-brand-600 dark:hover:text-brand-400 transition-colors">
              <i data-lucide="arrow-left" class="w-4 h-4"></i>
              Back to Decks
            </button>
            <div class="flex items-center gap-2">
              <span id="studyDeckTitle" class="text-sm font-semibold truncate max-w-[180px] sm:max-w-xs"></span>
              <span id="studyQueueBadge" class="text-xs px-2 py-0.5 rounded-full bg-brand-50 text-brand-700 dark:bg-brand-900/40 dark:text-brand-300 font-medium"></span>
            </div>
          </div>

          <!-- Progress Bar -->
          <div class="h-1.5 w-full bg-slate-200 dark:bg-slate-800 rounded-full overflow-hidden mb-6">
            <div id="studyProgressBar" class="h-full bg-brand-600 transition-all duration-300" style="width: 0%"></div>
          </div>

          <!-- Active Study Card Area -->
          <div id="studyCardContainer" class="perspective">
            <div id="flashcardInner" class="card-inner min-h-[290px] sm:min-h-[320px] cursor-pointer" role="button" tabindex="0" aria-label="Flip flashcard">
              <!-- Front Face -->
              <div class="card-face absolute inset-0 bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm p-6 sm:p-8 flex flex-col justify-between">
                <div class="flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
                  <span id="cardTypeBadgeFront" class="uppercase tracking-wider font-semibold px-2 py-0.5 rounded bg-slate-100 dark:bg-slate-800"></span>
                  <span id="cardStateBadgeFront" class="font-medium"></span>
                </div>
                <div id="cardFrontText" class="text-lg sm:text-xl font-medium text-center leading-relaxed my-6 whitespace-pre-wrap break-words"></div>
                <div class="text-center text-xs text-slate-400 flex items-center justify-center gap-1.5">
                  <i data-lucide="rotate-cw" class="w-3.5 h-3.5"></i>
                  Click card or press <kbd class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800 font-mono text-[11px]">Space</kbd> to show answer
                </div>
              </div>

              <!-- Back Face -->
              <div class="card-face card-back absolute inset-0 bg-white dark:bg-slate-900 border border-brand-200 dark:border-brand-800/80 rounded-2xl shadow-md p-6 sm:p-8 flex flex-col justify-between">
                <div class="flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
                  <span id="cardTypeBadgeBack" class="uppercase tracking-wider font-semibold px-2 py-0.5 rounded bg-brand-50 text-brand-700 dark:bg-brand-900/40 dark:text-brand-300"></span>
                  <button id="editCurrentCardBtn" class="text-slate-400 hover:text-brand-600 dark:hover:text-brand-400 flex items-center gap-1">
                    <i data-lucide="pencil" class="w-3.5 h-3.5"></i> Edit
                  </button>
                </div>
                <div class="my-4 space-y-4 overflow-y-auto max-h-[200px]">
                  <div id="cardBackPrompt" class="text-sm text-slate-500 dark:text-slate-400 text-center pb-3 border-b border-slate-100 dark:border-slate-800 whitespace-pre-wrap break-words"></div>
                  <div id="cardBackText" class="text-lg sm:text-xl font-semibold text-center leading-relaxed whitespace-pre-wrap break-words text-slate-900 dark:text-white"></div>
                  <div id="cardBackTags" class="flex flex-wrap justify-center gap-1.5 pt-1"></div>
                </div>
                <div class="text-center text-[11px] text-slate-400">
                  Rate how well you recalled this card (<kbd class="font-mono">1</kbd>–<kbd class="font-mono">4</kbd>)
                </div>
              </div>
            </div>
          </div>

          <!-- Show Answer / Rating Controls -->
          <div id="studyControls" class="mt-6">
            <button id="showAnswerBtn" class="w-full py-3.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-semibold text-sm shadow-sm transition-colors">
              Show Answer
            </button>
            <div id="ratingButtons" class="hidden grid grid-cols-2 sm:grid-cols-4 gap-2.5">
              <button data-quality="1" class="rate-btn py-3 px-3 rounded-xl border border-rose-200 dark:border-rose-900/60 bg-rose-50 hover:bg-rose-100 dark:bg-rose-950/50 dark:hover:bg-rose-900/50 text-rose-700 dark:text-rose-300 transition-colors text-center">
                <div class="font-semibold text-sm">Again <span class="text-[10px] opacity-65 ml-0.5">[1]</span></div>
                <div class="text-xs opacity-80 mt-0.5" id="intervalAgain">&lt;1m</div>
              </button>
              <button data-quality="3" class="rate-btn py-3 px-3 rounded-xl border border-amber-200 dark:border-amber-900/60 bg-amber-50 hover:bg-amber-100 dark:bg-amber-950/50 dark:hover:bg-amber-900/50 text-amber-700 dark:text-amber-300 transition-colors text-center">
                <div class="font-semibold text-sm">Hard <span class="text-[10px] opacity-65 ml-0.5">[2]</span></div>
                <div class="text-xs opacity-80 mt-0.5" id="intervalHard">12h</div>
              </button>
              <button data-quality="4" class="rate-btn py-3 px-3 rounded-xl border border-emerald-200 dark:border-emerald-900/60 bg-emerald-50 hover:bg-emerald-100 dark:bg-emerald-950/50 dark:hover:bg-emerald-900/50 text-emerald-700 dark:text-emerald-300 transition-colors text-center">
                <div class="font-semibold text-sm">Good <span class="text-[10px] opacity-65 ml-0.5">[3]</span></div>
                <div class="text-xs opacity-80 mt-0.5" id="intervalGood">1d</div>
              </button>
              <button data-quality="5" class="rate-btn py-3 px-3 rounded-xl border border-sky-200 dark:border-sky-900/60 bg-sky-50 hover:bg-sky-100 dark:bg-sky-950/50 dark:hover:bg-sky-900/50 text-sky-700 dark:text-sky-300 transition-colors text-center">
                <div class="font-semibold text-sm">Easy <span class="text-[10px] opacity-65 ml-0.5">[4]</span></div>
                <div class="text-xs opacity-80 mt-0.5" id="intervalEasy">4d</div>
              </button>
            </div>
          </div>

          <!-- Session Complete State -->
          <div id="studyComplete" class="hidden bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-8 text-center shadow-sm">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-emerald-100 dark:bg-emerald-900/40 text-emerald-600 dark:text-emerald-400 flex items-center justify-center mb-4">
              <i data-lucide="check-circle-2" class="w-8 h-8"></i>
            </div>
            <h2 class="text-xl font-bold">Session Complete!</h2>
            <p class="text-sm text-slate-500 dark:text-slate-400 mt-2 max-w-sm mx-auto">
              You've finished all due cards in this deck for now. Come back when your next reviews are scheduled, or practice ahead.
            </p>
            <div class="flex flex-wrap justify-center gap-2.5 mt-6">
              <button id="studyAheadBtn" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-medium transition-colors">
                Practice All Cards Ahead
              </button>
              <button id="finishReturnDecksBtn" class="px-4 py-2 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800 text-sm font-medium transition-colors">
                Back to Decks
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- VIEW: UPLOAD & GENERATE -->
      <section id="view-generate" class="view-section hidden animate-fade-in">
        <div class="mb-6">
          <h1 class="text-2xl font-bold tracking-tight">Upload Document & Generate Cards</h1>
          <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">
            Drop a <span class="font-medium text-slate-700 dark:text-slate-200">PDF, DOCX, TXT, Markdown, CSV, or TSV</span> file—or paste notes below—to automatically extract Anki-style Basic Q&amp;A and Cloze cards right in your browser.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-5 gap-6">
          <!-- Left: Input & Settings -->
          <div class="lg:col-span-2 space-y-5">
            <!-- Dropzone -->
            <div id="dropzone" class="bg-white dark:bg-slate-900 border-2 border-dashed border-slate-300 dark:border-slate-700 rounded-2xl p-6 text-center cursor-pointer hover:border-brand-400 dark:hover:border-brand-500 transition-colors">
              <input id="docFileInput" type="file" accept=".pdf,.docx,.txt,.md,.markdown,.csv,.tsv,.json" class="hidden" />
              <div class="w-12 h-12 rounded-2xl bg-brand-50 dark:bg-brand-900/40 text-brand-600 dark:text-brand-400 flex items-center justify-center mx-auto mb-3">
                <i data-lucide="upload-cloud" class="w-6 h-6"></i>
              </div>
              <div class="text-sm font-semibold">Click to upload or drag &amp; drop</div>
              <div class="text-xs text-slate-500 dark:text-slate-400 mt-1">PDF, DOCX, TXT, MD, CSV, TSV, or JSON backup</div>
              <div id="uploadedFileInfo" class="hidden mt-3 inline-flex items-center gap-1.5 text-xs px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300 font-medium"></div>
            </div>

            <!-- Or Paste Text -->
            <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4 space-y-2.5">
              <div class="flex items-center justify-between">
                <label for="sourceTextInput" class="text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Source Text</label>
                <div class="flex items-center gap-2">
                  <button id="loadSampleDocBtn" class="text-xs font-medium text-brand-600 dark:text-brand-400 hover:underline">Load sample notes</button>
                  <button id="clearSourceBtn" class="text-xs text-slate-400 hover:text-rose-500">Clear</button>
                </div>
              </div>
              <textarea id="sourceTextInput" rows="7" placeholder="Paste lecture notes, textbook excerpts, definitions (Term: Definition), Q&A pairs, or CSV rows..." class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 p-3 focus:outline-none focus:ring-2 focus:ring-brand-500 resize-y"></textarea>
              <div class="flex items-center justify-between text-[11px] text-slate-400">
                <span id="sourceCharCount">0 characters</span>
                <span id="parseStatusText"></span>
              </div>
            </div>

            <!-- Generator Options -->
            <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4 space-y-4">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">Generation Settings</div>

              <div>
                <label for="targetDeckSelect" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Save cards to deck</label>
                <div class="flex gap-2">
                  <select id="targetDeckSelect" class="flex-1 text-sm rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500"></select>
                  <button id="quickNewDeckBtn" title="Create new deck from filename" class="px-2.5 py-2 rounded-lg border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-xs font-medium">
                    <i data-lucide="plus" class="w-4 h-4"></i>
                  </button>
                </div>
              </div>

              <div>
                <label for="cardModeSelect" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Card format</label>
                <select id="cardModeSelect" class="w-full text-sm rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500">
                  <option value="both">Mixed (Basic Q&amp;A + Cloze Deletions)</option>
                  <option value="basic">Basic Q&amp;A / Definitions Only</option>
                  <option value="cloze">Cloze Deletions ({{c1::...}}) Only</option>
                  <option value="csv">Exact CSV / TSV Pairs (Front, Back)</option>
                </select>
              </div>

              <div>
                <div class="flex items-center justify-between text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">
                  <label for="maxCardsRange">Max cards to generate</label>
                  <span id="maxCardsValue" class="font-semibold text-brand-600 dark:text-brand-400">20</span>
                </div>
                <input id="maxCardsRange" type="range" min="3" max="80" value="20" class="w-full accent-brand-600" />
              </div>

              <div>
                <label for="defaultTagInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Tag (optional)</label>
                <input id="defaultTagInput" type="text" placeholder="e.g. chapter-3, biology" class="w-full text-sm rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500" />
              </div>

              <button id="generateCardsBtn" class="w-full py-2.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-sm transition-colors">
                <i data-lucide="sparkles" class="w-4 h-4"></i>
                Generate Flashcards
              </button>
            </div>
          </div>

          <!-- Right: Preview & Import -->
          <div class="lg:col-span-3 flex flex-col bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl overflow-hidden">
            <div class="p-4 border-b border-slate-200 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2">
              <div>
                <h2 class="text-sm font-semibold">Draft Card Preview</h2>
                <p id="previewCountLabel" class="text-xs text-slate-500 dark:text-slate-400">Upload a document or paste notes, then click Generate.</p>
              </div>
              <div class="flex items-center gap-2">
                <button id="toggleSelectAllDraftsBtn" class="hidden text-xs font-medium text-slate-600 dark:text-slate-300 hover:text-brand-600 px-2.5 py-1.5 rounded-lg border border-slate-200 dark:border-slate-700">
                  Deselect all
                </button>
                <button id="importDraftsBtn" disabled class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 disabled:opacity-40 disabled:cursor-not-allowed text-white text-xs font-semibold flex items-center gap-1.5 transition-colors">
                  <i data-lucide="check" class="w-3.5 h-3.5"></i>
                  Add Selected to Deck
                </button>
              </div>
            </div>

            <div id="draftPreviewList" class="flex-1 p-4 space-y-3 overflow-y-auto max-h-[640px]">
              <div class="text-center py-16 text-slate-400">
                <i data-lucide="inbox" class="w-10 h-10 mx-auto mb-3 opacity-50"></i>
                <p class="text-sm font-medium text-slate-500 dark:text-slate-400">No draft cards yet</p>
                <p class="text-xs mt-1">Try clicking <span class="text-brand-600 dark:text-brand-400 font-medium">"Load sample notes"</span> on the left to see how extraction works.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- VIEW: BROWSE & MANAGE -->
      <section id="view-browse" class="view-section hidden animate-fade-in">
        <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-5">
          <div>
            <h1 class="text-2xl font-bold tracking-tight">Card Browser</h1>
            <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Search, edit, add manually, or export your decks for desktop Anki.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button id="openAddCardModalBtn" class="px-3.5 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-medium flex items-center gap-1.5 shadow-sm transition-colors">
              <i data-lucide="plus" class="w-4 h-4"></i>
              Add Card
            </button>
            <button id="exportAnkiTsvBtn" class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800 text-sm font-medium flex items-center gap-1.5 transition-colors">
              <i data-lucide="download" class="w-4 h-4"></i>
              Export Anki TSV
            </button>
            <button id="exportJsonBtn" class="px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800 text-sm font-medium flex items-center gap-1.5 transition-colors">
              <i data-lucide="archive" class="w-4 h-4"></i>
              JSON
            </button>
          </div>
        </div>

        <!-- Filters -->
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-3.5 mb-4 flex flex-col sm:flex-row gap-3">
          <div class="relative flex-1">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
            <input id="browseSearchInput" type="text" placeholder="Search front, back, or tags..." class="w-full pl-9 pr-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 focus:outline-none focus:ring-2 focus:ring-brand-500" />
          </div>
          <select id="browseDeckFilter" class="text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500"></select>
          <select id="browseStatusFilter" class="text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500">
            <option value="all">All Statuses</option>
            <option value="new">New</option>
            <option value="due">Due Now</option>
            <option value="learning">Scheduled</option>
            <option value="mastered">Mastered (21d+)</option>
          </select>
        </div>

        <!-- Table -->
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 dark:bg-slate-800/60 text-xs uppercase tracking-wider text-slate-500 dark:text-slate-400 border-b border-slate-200 dark:border-slate-800">
                <tr>
                  <th class="py-3 px-4 font-semibold">Front</th>
                  <th class="py-3 px-4 font-semibold hidden md:table-cell">Back</th>
                  <th class="py-3 px-4 font-semibold">Deck</th>
                  <th class="py-3 px-4 font-semibold">Type</th>
                  <th class="py-3 px-4 font-semibold">Status</th>
                  <th class="py-3 px-4 font-semibold text-right">Actions</th>
                </tr>
              </thead>
              <tbody id="browseTableBody" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
            </table>
          </div>
          <div id="browseEmptyState" class="hidden text-center py-12 text-slate-400 text-sm">No matching cards found.</div>
        </div>
      </section>

      <!-- VIEW: STATS -->
      <section id="view-stats" class="view-section hidden animate-fade-in">
        <div class="mb-6">
          <h1 class="text-2xl font-bold tracking-tight">Study Statistics</h1>
          <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Track your spaced repetition progress and card maturity.</p>
        </div>

        <div id="statsCardsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-6"></div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
            <h2 class="text-sm font-semibold mb-4">Card Maturity Breakdown</h2>
            <div id="maturityBreakdown" class="space-y-4"></div>
          </div>
          <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
            <h2 class="text-sm font-semibold mb-4">Deck Progress</h2>
            <div id="deckStatsList" class="space-y-3"></div>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- MODAL: NEW / RENAME DECK -->
  <div id="deckModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/50 backdrop-blur-sm">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-xl w-full max-w-md p-6 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <h3 id="deckModalTitle" class="text-lg font-bold">New Deck</h3>
        <button data-close="deckModal" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="deckForm" class="space-y-4">
        <input type="hidden" id="deckEditId" />
        <div>
          <label for="deckNameInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Deck Name</label>
          <input id="deckNameInput" type="text" required placeholder="e.g. Anatomy Chapter 4" class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2.5 focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>
        <div>
          <label for="deckDescInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Description (optional)</label>
          <input id="deckDescInput" type="text" placeholder="Short note about this deck" class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2.5 focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" data-close="deckModal" class="px-4 py-2 rounded-xl border border-slate-200 dark:border-slate-700 text-sm font-medium hover:bg-slate-50 dark:hover:bg-slate-800">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold">Save Deck</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: ADD / EDIT CARD -->
  <div id="cardModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/50 backdrop-blur-sm">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-xl w-full max-w-lg p-6 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <h3 id="cardModalTitle" class="text-lg font-bold">Add Flashcard</h3>
        <button data-close="cardModal" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="cardForm" class="space-y-4">
        <input type="hidden" id="cardEditId" />
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label for="cardDeckInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Deck</label>
            <select id="cardDeckInput" required class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500"></select>
          </div>
          <div>
            <label for="cardTypeInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Type</label>
            <select id="cardTypeInput" class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500">
              <option value="basic">Basic (Front / Back)</option>
              <option value="cloze">Cloze ({{c1::...}})</option>
            </select>
          </div>
        </div>
        <div>
          <label for="cardFrontInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Front <span id="clozeHint" class="hidden text-brand-600 dark:text-brand-400 font-normal">— wrap hidden words like {{c1::answer}}</span></label>
          <textarea id="cardFrontInput" rows="3" required placeholder="Question or cloze sentence..." class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 p-3 focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>
        </div>
        <div>
          <label for="cardBackInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Back / Extra Note</label>
          <textarea id="cardBackInput" rows="3" placeholder="Answer (optional for Cloze)" class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 p-3 focus:outline-none focus:ring-2 focus:ring-brand-500"></textarea>
        </div>
        <div>
          <label for="cardTagsInput" class="block text-xs font-medium text-slate-600 dark:text-slate-300 mb-1">Tags (comma-separated)</label>
          <input id="cardTagsInput" type="text" placeholder="e.g. biology, exam-1" class="w-full text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-950 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" data-close="cardModal" class="px-4 py-2 rounded-xl border border-slate-200 dark:border-slate-700 text-sm font-medium hover:bg-slate-50 dark:hover:bg-slate-800">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold">Save Card</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: CONFIRM DELETE -->
  <div id="confirmModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/50 backdrop-blur-sm">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-xl w-full max-w-sm p-6 animate-fade-in">
      <h3 id="confirmTitle" class="text-base font-bold">Are you sure?</h3>
      <p id="confirmMessage" class="text-sm text-slate-500 dark:text-slate-400 mt-1.5"></p>
      <div class="flex justify-end gap-2 mt-5">
        <button data-close="confirmModal" class="px-4 py-2 rounded-xl border border-slate-200 dark:border-slate-700 text-sm font-medium hover:bg-slate-50 dark:hover:bg-slate-800">Cancel</button>
        <button id="confirmActionBtn" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold">Delete</button>
      </div>
    </div>
  </div>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <script>
    // =========================================================================
    // CONFIG & STATE
    // =========================================================================
    const STORAGE_KEY = 'cardforge_anki_state_v1';
    const THEME_KEY = 'cardforge_theme_v1';
    const DAY_MS = 24 * 60 * 60 * 1000;

    if (window.pdfjsLib) {
      window.pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    }

    function uid(prefix = 'id') {
      return `${prefix}_${Date.now().toString(36)}_${Math.random().toString(36).slice(2, 7)}`;
    }

    function todayKey() {
      const d = new Date();
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
    }

    function createStarterState() {
      const now = Date.now();
      const deckId = 'deck_starter_bio';
      return {
        decks: [
          {
            id: deckId,
            name: 'Cell Biology Basics',
            description: 'Sample deck mixing Basic Q&A and Anki Cloze deletions.',
            createdAt: now,
          },
        ],
        cards: [
          {
            id: 'card_s1',
            deckId,
            type: 'basic',
            front: 'What is the primary function of mitochondria?',
            back: 'Generating most of the cell\'s supply of ATP (chemical energy) through cellular respiration.',
            tags: ['biology', 'organelles'],
            reps: 0,
            interval: 0,
            ease: 2.5,
            due: now,
            lastReviewed: null,
            lapses: 0,
          },
          {
            id: 'card_s2',
            deckId,
            type: 'cloze',
            front: 'The {{c1::ribosome}} synthesizes proteins by translating messenger RNA (mRNA).',
            back: 'Found freely in the cytoplasm or attached to the rough endoplasmic reticulum.',
            tags: ['biology', 'genetics'],
            reps: 0,
            interval: 0,
            ease: 2.5,
            due: now,
            lastReviewed: null,
            lapses: 0,
          },
          {
            id: 'card_s3',
            deckId,
            type: 'basic',
            front: 'Define osmosis.',
            back: 'The net movement of water molecules across a selectively permeable membrane from a region of lower solute concentration to higher solute concentration.',
            tags: ['biology', 'transport'],
            reps: 0,
            interval: 0,
            ease: 2.5,
            due: now,
            lastReviewed: null,
            lapses: 0,
          },
          {
            id: 'card_s4',
            deckId,
            type: 'cloze',
            front: 'During {{c1::mitosis}}, a single eukaryotic cell divides into two genetically identical daughter cells.',
            back: 'Key phases: Prophase, Metaphase, Anaphase, Telophase.',
            tags: ['biology', 'cell-cycle'],
            reps: 0,
            interval: 0,
            ease: 2.5,
            due: now,
            lastReviewed: null,
            lapses: 0,
          },
          {
            id: 'card_s5',
            deckId,
            type: 'basic',
            front: 'What distinguishes prokaryotic cells from eukaryotic cells?',
            back: 'Prokaryotic cells lack a membrane-bound nucleus and membrane-bound organelles, whereas eukaryotic cells possess both.',
            tags: ['biology'],
            reps: 1,
            interval: 1,
            ease: 2.5,
            due: now - 3600 * 1000,
            lastReviewed: now - DAY_MS,
            lapses: 0,
          },
          {
            id: 'card_s6',
            deckId,
            type: 'cloze',
            front: 'The {{c1::Golgi apparatus}} modifies, sorts, and packages proteins and lipids for secretion or delivery.',
            back: 'Often described as the cell\'s post office.',
            tags: ['biology', 'organelles'],
            reps: 3,
            interval: 24,
            ease: 2.6,
            due: now + 24 * DAY_MS,
            lastReviewed: now,
            lapses: 0,
          },
        ],
        reviewsToday: { date: todayKey(), count: 0 },
        totalReviews: 0,
        streak: { count: 0, lastDate: null },
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createStarterState();
        const parsed = JSON.parse(raw);
        if (!parsed || !Array.isArray(parsed.decks) || !Array.isArray(parsed.cards)) {
          return createStarterState();
        }
        return parsed;
      } catch {
        return createStarterState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch {
        // Storage unavailable in private/sandbox mode
      }
    }

    let state = loadState();
    let currentTab = 'decks';
    let studyState = {
      deckId: null,
      queue: [],
      totalInSession: 0,
      completedInSession: 0,
      isFlipped: false,
    };
    let draftCards = [];
    let lastUploadedFileName = '';
    let pendingConfirmFn = null;

    // =========================================================================
    // THEME
    // =========================================================================
    function initTheme() {
      try {
        const saved = localStorage.getItem(THEME_KEY);
        if (saved === 'dark' || (!saved && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
          document.documentElement.classList.add('dark');
        }
      } catch {
        // Ignore
      }
    }

    function toggleTheme() {
      const isDark = document.documentElement.classList.toggle('dark');
      try {
        localStorage.setItem(THEME_KEY, isDark ? 'dark' : 'light');
      } catch {
        // Ignore
      }
    }

    // =========================================================================
    // HELPERS & TOASTS
    // =========================================================================
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const colors = {
        success: 'bg-emerald-600 text-white',
        error: 'bg-rose-600 text-white',
        info: 'bg-slate-900 text-white dark:bg-white dark:text-slate-900',
      };
      toast.className = `pointer-events-auto px-4 py-2.5 rounded-xl shadow-lg text-sm font-medium flex items-center gap-2 animate-fade-in ${colors[type] || colors.info}`;
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transition = 'opacity 0.25s';
        setTimeout(() => toast.remove(), 260);
      }, 2800);
    }

    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
      refreshIcons();
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    function confirmDialog(title, message, onConfirm, actionLabel = 'Delete') {
      document.getElementById('confirmTitle').textContent = title;
      document.getElementById('confirmMessage').textContent = message;
      document.getElementById('confirmActionBtn').textContent = actionLabel;
      pendingConfirmFn = onConfirm;
      openModal('confirmModal');
    }

    function refreshIcons() {
      if (window.lucide && typeof window.lucide.createIcons === 'function') {
        window.lucide.createIcons();
      }
    }

    function getDeckById(id) {
      return state.decks.find((d) => d.id === id);
    }

    function getCardStatus(card) {
      const now = Date.now();
      if (card.reps === 0 && !card.lastReviewed) return 'new';
      if (card.due <= now) return 'due';
      if (card.interval >= 21) return 'mastered';
      return 'learning';
    }

    function formatInterval(days) {
      if (days <= 0) return '<1m';
      if (days < 1) {
        const hrs = Math.max(1, Math.round(days * 24));
        return `${hrs}h`;
      }
      if (days < 30) return `${Math.round(days)}d`;
      if (days < 365) return `${(days / 30).toFixed(1).replace(/\.0$/, '')}mo`;
      return `${(days / 365).toFixed(1).replace(/\.0$/, '')}y`;
    }

    // =========================================================================
    // SM-2 SPACED REPETITION ENGINE
    // =========================================================================
    function computeNextReview(card, quality) {
      let reps = card.reps || 0;
      let interval = card.interval || 0;
      let ease = card.ease || 2.5;
      let lapses = card.lapses || 0;

      if (quality === 1) {
        // Again
        reps = 0;
        interval = 0;
        lapses += 1;
        ease = Math.max(1.3, +(ease - 0.2).toFixed(2));
        return {
          reps,
          interval,
          ease,
          lapses,
          due: Date.now() + 60 * 1000, // 1 min re-queue
          label: '<1m',
        };
      }

      if (quality === 3) {
        // Hard
        if (reps === 0) {
          interval = 0.5; // 12h
          reps = 1;
        } else {
          interval = Math.max(1, Math.round(interval * 1.2));
          reps += 1;
        }
        ease = Math.max(1.3, +(ease - 0.15).toFixed(2));
      } else if (quality === 4) {
        // Good
        if (reps === 0) interval = 1;
        else if (reps === 1) interval = 6;
        else interval = Math.max(1, Math.round(interval * ease));
        reps += 1;
      } else if (quality === 5) {
        // Easy
        if (reps === 0) interval = 4;
        else if (reps === 1) interval = 10;
        else interval = Math.max(1, Math.round(interval * ease * 1.3));
        reps += 1;
        ease = Math.min(3.5, +(ease + 0.15).toFixed(2));
      }

      return {
        reps,
        interval,
        ease,
        lapses,
        due: Date.now() + interval * DAY_MS,
        label: formatInterval(interval),
      };
    }

    function recordReviewCount() {
      const today = todayKey();
      if (!state.reviewsToday || state.reviewsToday.date !== today) {
        state.reviewsToday = { date: today, count: 0 };
      }
      state.reviewsToday.count += 1;
      state.totalReviews = (state.totalReviews || 0) + 1;

      if (!state.streak) state.streak = { count: 0, lastDate: null };
      if (state.streak.lastDate !== today) {
        const yesterday = new Date(Date.now() - DAY_MS);
        const yKey = `${yesterday.getFullYear()}-${String(yesterday.getMonth() + 1).padStart(2, '0')}-${String(yesterday.getDate()).padStart(2, '0')}`;
        state.streak.count = state.streak.lastDate === yKey ? state.streak.count + 1 : 1;
        state.streak.lastDate = today;
      }
    }

    // =========================================================================
    // CLOZE RENDERING
    // =========================================================================
    const CLOZE_REGEX = /\{\{c\d+::([^:}]+)(?:::([^}]+))?\}\}/g;

    function renderClozeFront(text) {
      return escapeHtml(text).replace(CLOZE_REGEX, (_, _ans, hint) => {
        const label = hint ? `[${hint}]` : '[...]';
        return `<span class="cloze-blank">${label}</span>`;
      });
    }

    function renderClozeBack(text) {
      return escapeHtml(text).replace(CLOZE_REGEX, (_, ans) => {
        return `<span class="cloze-reveal">${ans}</span>`;
      });
    }

    // =========================================================================
    // NAVIGATION
    // =========================================================================
    function switchTab(tab) {
      currentTab = tab;
      document.querySelectorAll('.view-section').forEach((sec) => sec.classList.add('hidden'));
      const target = document.getElementById(`view-${tab}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-tab').forEach((btn) => {
        const active = btn.dataset.tab === tab;
        btn.classList.toggle('bg-white', active);
        btn.classList.toggle('dark:bg-slate-900', active);
        btn.classList.toggle('text-brand-600', active);
        btn.classList.toggle('dark:text-brand-400', active);
        btn.classList.toggle('shadow-sm', active);
        btn.classList.toggle('text-slate-600', !active);
        btn.classList.toggle('dark:text-slate-300', !active);
      });

      if (tab === 'decks') renderDecksView();
      if (tab === 'generate') populateDeckSelects();
      if (tab === 'browse') renderBrowseView();
      if (tab === 'stats') renderStatsView();
      refreshIcons();
    }

    // =========================================================================
    // VIEW: DECKS
    // =========================================================================
    function renderDecksView() {
      const now = Date.now();
      const totalCards = state.cards.length;
      const newCount = state.cards.filter((c) => getCardStatus(c) === 'new').length;
      const dueCount = state.cards.filter((c) => c.due <= now).length;
      const reviewedToday = state.reviewsToday && state.reviewsToday.date === todayKey() ? state.reviewsToday.count : 0;

      document.getElementById('decksSummary').innerHTML = `
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4">
          <div class="text-xs font-medium text-slate-500 dark:text-slate-400">Due Now</div>
          <div class="text-2xl font-bold mt-1 text-emerald-600 dark:text-emerald-400">${dueCount}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4">
          <div class="text-xs font-medium text-slate-500 dark:text-slate-400">New Cards</div>
          <div class="text-2xl font-bold mt-1 text-sky-600 dark:text-sky-400">${newCount}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4">
          <div class="text-xs font-medium text-slate-500 dark:text-slate-400">Reviewed Today</div>
          <div class="text-2xl font-bold mt-1 text-brand-600 dark:text-brand-400">${reviewedToday}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-4">
          <div class="text-xs font-medium text-slate-500 dark:text-slate-400">Total Cards</div>
          <div class="text-2xl font-bold mt-1">${totalCards}</div>
        </div>
      `;

      const listEl = document.getElementById('deckList');
      if (state.decks.length === 0) {
        listEl.innerHTML = `
          <div class="col-span-full bg-white dark:bg-slate-900 border border-dashed border-slate-300 dark:border-slate-700 rounded-2xl p-10 text-center">
            <i data-lucide="folder-open" class="w-10 h-10 mx-auto text-slate-400 mb-3"></i>
            <p class="font-semibold">No decks yet</p>
            <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Create a deck or upload a document to generate your first flashcards.</p>
          </div>
        `;
        refreshIcons();
        return;
      }

      listEl.innerHTML = state.decks.map((deck) => {
        const cards = state.cards.filter((c) => c.deckId === deck.id);
        const dNew = cards.filter((c) => getCardStatus(c) === 'new').length;
        const dDue = cards.filter((c) => c.due <= now && getCardStatus(c) !== 'new').length;
        const dMastered = cards.filter((c) => getCardStatus(c) === 'mastered').length;
        const totalReady = dNew + dDue;
        const pct = cards.length ? Math.round((dMastered / cards.length) * 100) : 0;

        return `
          <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5 flex flex-col justify-between shadow-sm hover:border-brand-300 dark:hover:border-brand-700 transition-colors">
            <div>
              <div class="flex items-start justify-between gap-2">
                <h2 class="font-bold text-base leading-snug">${escapeHtml(deck.name)}</h2>
                <div class="flex items-center gap-1 shrink-0">
                  <button data-rename-deck="${deck.id}" title="Edit deck" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 dark:hover:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                  </button>
                  <button data-delete-deck="${deck.id}" title="Delete deck" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/40">
                    <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                  </button>
                </div>
              </div>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-1 line-clamp-2 min-h-[2rem]">${escapeHtml(deck.description || 'No description')}</p>

              <div class="flex items-center gap-3 mt-4 text-xs font-semibold">
                <span class="px-2 py-0.5 rounded-md bg-sky-50 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300">${dNew} new</span>
                <span class="px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300">${dDue} due</span>
                <span class="text-slate-400 font-medium ml-auto">${cards.length} total</span>
              </div>

              <div class="mt-3">
                <div class="h-1.5 w-full bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
                  <div class="h-full bg-emerald-500 transition-all" style="width: ${pct}%"></div>
                </div>
                <div class="text-[11px] text-slate-400 mt-1">${pct}% mastered</div>
              </div>
            </div>

            <div class="flex items-center gap-2 mt-5 pt-3 border-t border-slate-100 dark:border-slate-800">
              <button data-study-deck="${deck.id}" class="flex-1 py-2 px-3 rounded-xl ${totalReady > 0 ? 'bg-brand-600 hover:bg-brand-700 text-white' : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700'} text-sm font-semibold transition-colors">
                ${totalReady > 0 ? `Study (${totalReady})` : 'Practice Ahead'}
              </button>
              <button data-browse-deck="${deck.id}" title="Browse cards" class="p-2 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300">
                <i data-lucide="list" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');

      listEl.querySelectorAll('[data-study-deck]').forEach((btn) => {
        btn.addEventListener('click', () => startStudySession(btn.dataset.studyDeck, false));
      });
      listEl.querySelectorAll('[data-browse-deck]').forEach((btn) => {
        btn.addEventListener('click', () => {
          switchTab('browse');
          document.getElementById('browseDeckFilter').value = btn.dataset.browseDeck;
          renderBrowseTable();
        });
      });
      listEl.querySelectorAll('[data-rename-deck]').forEach((btn) => {
        btn.addEventListener('click', () => openDeckModal(btn.dataset.renameDeck));
      });
      listEl.querySelectorAll('[data-delete-deck]').forEach((btn) => {
        btn.addEventListener('click', () => {
          const deck = getDeckById(btn.dataset.deleteDeck);
          if (!deck) return;
          confirmDialog(
            `Delete "${deck.name}"?`,
            'This will permanently remove the deck and all flashcards inside it.',
            () => {
              state.decks = state.decks.filter((d) => d.id !== deck.id);
              state.cards = state.cards.filter((c) => c.deckId !== deck.id);
              saveState();
              populateDeckSelects();
              renderDecksView();
              showToast('Deck deleted', 'info');
            }
          );
        });
      });

      refreshIcons();
    }

    function openDeckModal(editId = null) {
      document.getElementById('deckEditId').value = editId || '';
      if (editId) {
        const d = getDeckById(editId);
        document.getElementById('deckModalTitle').textContent = 'Edit Deck';
        document.getElementById('deckNameInput').value = d ? d.name : '';
        document.getElementById('deckDescInput').value = d ? d.description || '' : '';
      } else {
        document.getElementById('deckModalTitle').textContent = 'New Deck';
        document.getElementById('deckNameInput').value = '';
        document.getElementById('deckDescInput').value = '';
      }
      openModal('deckModal');
      setTimeout(() => document.getElementById('deckNameInput').focus(), 50);
    }

    // =========================================================================
    // VIEW: STUDY
    // =========================================================================
    function startStudySession(deckId, studyAhead = false) {
      const deck = getDeckById(deckId);
      if (!deck) return;
      const allDeckCards = state.cards.filter((c) => c.deckId === deckId);
      if (allDeckCards.length === 0) {
        showToast('This deck has no cards yet. Upload a document or add cards first.', 'info');
        return;
      }

      const now = Date.now();
      let queue = studyAhead ? [...allDeckCards] : allDeckCards.filter((c) => c.due <= now);
      if (queue.length === 0 && !studyAhead) {
        queue = [...allDeckCards];
        showToast('All caught up! Practicing ahead.', 'info');
      }

      // Shuffle slightly within new/due order
      queue.sort((a, b) => a.due - b.due);

      studyState = {
        deckId,
        queue: queue.map((c) => c.id),
        totalInSession: queue.length,
        completedInSession: 0,
        isFlipped: false,
      };

      document.getElementById('studyDeckTitle').textContent = deck.name;
      switchTab('study');
      renderStudyCard();
    }

    function renderStudyCard() {
      const cardContainer = document.getElementById('studyCardContainer');
      const controls = document.getElementById('studyControls');
      const complete = document.getElementById('studyComplete');
      const inner = document.getElementById('flashcardInner');

      studyState.isFlipped = false;
      inner.classList.remove('flipped');
      document.getElementById('showAnswerBtn').classList.remove('hidden');
      document.getElementById('ratingButtons').classList.add('hidden');

      const pct = studyState.totalInSession
        ? Math.min(100, Math.round((studyState.completedInSession / studyState.totalInSession) * 100))
        : 0;
      document.getElementById('studyProgressBar').style.width = `${pct}%`;

      if (studyState.queue.length === 0) {
        cardContainer.classList.add('hidden');
        controls.classList.add('hidden');
        complete.classList.remove('hidden');
        document.getElementById('studyQueueBadge').textContent = '0 left';
        refreshIcons();
        return;
      }

      const cardId = studyState.queue[0];
      const card = state.cards.find((c) => c.id === cardId);
      if (!card) {
        studyState.queue.shift();
        renderStudyCard();
        return;
      }

      cardContainer.classList.remove('hidden');
      controls.classList.remove('hidden');
      complete.classList.add('hidden');
      document.getElementById('studyQueueBadge').textContent = `${studyState.queue.length} left`;

      const status = getCardStatus(card);
      const statusLabels = { new: 'New', due: 'Due', learning: 'Review', mastered: 'Mastered' };
      document.getElementById('cardTypeBadgeFront').textContent = card.type === 'cloze' ? 'Cloze' : 'Basic';
      document.getElementById('cardTypeBadgeBack').textContent = card.type === 'cloze' ? 'Cloze Answer' : 'Answer';
      document.getElementById('cardStateBadgeFront').textContent = statusLabels[status] || '';

      if (card.type === 'cloze') {
        document.getElementById('cardFrontText').innerHTML = renderClozeFront(card.front);
        document.getElementById('cardBackPrompt').classList.add('hidden');
        document.getElementById('cardBackText').innerHTML = renderClozeBack(card.front) +
          (card.back ? `<div class="text-sm font-normal text-slate-500 dark:text-slate-400 mt-3 pt-3 border-t border-slate-100 dark:border-slate-800">${escapeHtml(card.back)}</div>` : '');
      } else {
        document.getElementById('cardFrontText').textContent = card.front;
        document.getElementById('cardBackPrompt').classList.remove('hidden');
        document.getElementById('cardBackPrompt').textContent = card.front;
        document.getElementById('cardBackText').textContent = card.back;
      }

      const tagsEl = document.getElementById('cardBackTags');
      tagsEl.innerHTML = (card.tags || [])
        .map((t) => `<span class="text-[11px] px-2 py-0.5 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-500 dark:text-slate-400">#${escapeHtml(t)}</span>`)
        .join('');

      // Preview intervals for rating buttons
      document.getElementById('intervalAgain').textContent = computeNextReview(card, 1).label;
      document.getElementById('intervalHard').textContent = computeNextReview(card, 3).label;
      document.getElementById('intervalGood').textContent = computeNextReview(card, 4).label;
      document.getElementById('intervalEasy').textContent = computeNextReview(card, 5).label;
      refreshIcons();
    }

    function flipStudyCard() {
      if (currentTab !== 'study' || studyState.queue.length === 0) return;
      studyState.isFlipped = !studyState.isFlipped;
      const inner = document.getElementById('flashcardInner');
      inner.classList.toggle('flipped', studyState.isFlipped);
      if (studyState.isFlipped) {
        document.getElementById('showAnswerBtn').classList.add('hidden');
        document.getElementById('ratingButtons').classList.remove('hidden');
      }
    }

    function rateCurrentCard(quality) {
      if (studyState.queue.length === 0) return;
      const cardId = studyState.queue.shift();
      const card = state.cards.find((c) => c.id === cardId);
      if (!card) {
        renderStudyCard();
        return;
      }

      const res = computeNextReview(card, quality);
      card.reps = res.reps;
      card.interval = res.interval;
      card.ease = res.ease;
      card.lapses = res.lapses;
      card.due = res.due;
      card.lastReviewed = Date.now();
      recordReviewCount();

      if (quality === 1) {
        // Re-queue shortly inside this session, Anki-style
        const insertAt = Math.min(2, studyState.queue.length);
        studyState.queue.splice(insertAt, 0, card.id);
      } else {
        studyState.completedInSession += 1;
      }

      saveState();
      renderStudyCard();
    }

    // =========================================================================
    // DOCUMENT PARSING (PDF, DOCX, TXT, MD, CSV, TSV, JSON)
    // =========================================================================
    async function handleFileUpload(file) {
      if (!file) return;
      const ext = file.name.split('.').pop().toLowerCase();
      lastUploadedFileName = file.name.replace(/\.[^.]+$/, '');

      const infoEl = document.getElementById('uploadedFileInfo');
      const statusEl = document.getElementById('parseStatusText');
      infoEl.classList.remove('hidden');
      infoEl.textContent = `Reading ${file.name}...`;
      statusEl.textContent = 'Parsing...';

      try {
        // Handle JSON backup import directly
        if (ext === 'json') {
          const text = await file.text();
          const parsed = JSON.parse(text);
          if (parsed && Array.isArray(parsed.decks) && Array.isArray(parsed.cards)) {
            confirmDialog(
              'Import JSON Backup?',
              `This will merge ${parsed.decks.length} deck(s) and ${parsed.cards.length} card(s) into your library.`,
              () => {
                const existingDeckIds = new Set(state.decks.map((d) => d.id));
                const existingCardIds = new Set(state.cards.map((c) => c.id));
                parsed.decks.forEach((d) => {
                  if (!existingDeckIds.has(d.id)) state.decks.push(d);
                });
                parsed.cards.forEach((c) => {
                  if (!existingCardIds.has(c.id)) state.cards.push(c);
                });
                saveState();
                populateDeckSelects();
                showToast(`Imported ${parsed.cards.length} cards`, 'success');
                switchTab('decks');
              },
              'Import'
            );
            infoEl.textContent = file.name;
            statusEl.textContent = 'JSON backup detected';
            return;
          }
        }

        let extractedText = '';

        if (ext === 'pdf') {
          if (!window.pdfjsLib) {
            throw new Error('PDF parser unavailable. Please paste text or upload TXT/MD/DOCX.');
          }
          const arrayBuffer = await file.arrayBuffer();
          const pdf = await window.pdfjsLib.getDocument({ data: arrayBuffer }).promise;
          const pages = [];
          for (let i = 1; i <= pdf.numPages; i++) {
            const page = await pdf.getPage(i);
            const content = await page.getTextContent();
            const strings = content.items.map((item) => item.str);
            pages.push(strings.join(' '));
          }
          extractedText = pages.join('\n\n');
        } else if (ext === 'docx') {
          if (!window.mammoth) {
            throw new Error('DOCX parser unavailable. Please paste text or upload TXT/MD.');
          }
          const arrayBuffer = await file.arrayBuffer();
          const result = await window.mammoth.extractRawText({ arrayBuffer });
          extractedText = result.value || '';
        } else {
          extractedText = await file.text();
        }

        if (!extractedText.trim()) {
          throw new Error('No readable text found in this document.');
        }

        const textarea = document.getElementById('sourceTextInput');
        textarea.value = extractedText.trim();
        document.getElementById('sourceCharCount').textContent = `${textarea.value.length.toLocaleString()} characters`;
        infoEl.textContent = `${file.name} (${Math.round(file.size / 1024)} KB)`;
        statusEl.textContent = 'Ready to generate';

        if (ext === 'csv' || ext === 'tsv') {
          document.getElementById('cardModeSelect').value = 'csv';
        }

        if (!document.getElementById('defaultTagInput').value.trim()) {
          document.getElementById('defaultTagInput').value = lastUploadedFileName
            .toLowerCase()
            .replace(/[^a-z0-9]+/g, '-')
            .replace(/^-|-$/g, '')
            .slice(0, 24);
        }

        showToast(`Loaded "${file.name}"`, 'success');
        generateDraftCards();
      } catch (err) {
        infoEl.textContent = `Could not read ${file.name}`;
        statusEl.textContent = err.message || 'Parse error';
        showToast(err.message || 'Failed to parse document', 'error');
      }
    }

    // =========================================================================
    // CLIENT-SIDE FLASHCARD EXTRACTION ENGINE
    // =========================================================================
    const STOP_WORDS = new Set([
      'the', 'and', 'for', 'that', 'this', 'with', 'from', 'are', 'was', 'were',
      'have', 'has', 'had', 'not', 'but', 'can', 'will', 'would', 'should', 'could',
      'about', 'into', 'over', 'after', 'before', 'between', 'under', 'also', 'such',
      'more', 'most', 'some', 'many', 'very', 'often', 'when', 'where', 'which', 'while',
      'their', 'there', 'these', 'those', 'then', 'than', 'they', 'them', 'been', 'being',
      'each', 'other', 'only', 'both', 'during', 'through', 'because', 'used', 'using',
      'make', 'made', 'like', 'just', 'known', 'called', 'found', 'includes', 'including',
    ]);

    function pickClozeTerm(sentence) {
      // 1. Prefer markdown bolded **term**
      const boldMatch = sentence.match(/\*\*([^*]{2,40})\*\*/);
      if (boldMatch) return boldMatch[1].trim();

      // 2. Prefer dates / numbers with units
      const numMatch = sentence.match(/\b(\d{4}|\d+(?:\.\d+)?\s?(?:%|°C|°F|mg|kg|km|m\/s|Hz|ATP|nm|ms|min|hrs|years|days))\b/);
      if (numMatch) return numMatch[1].trim();

      // 3. Prefer capitalized multi-word or distinctive terms (not at sentence start)
      const trimmed = sentence.trim();
      const withoutFirst = trimmed.replace(/^[A-Z][a-z]+/, '');
      const capMatch = withoutFirst.match(/\b([A-Z][a-z]{2,}(?:\s+[A-Z][a-z]{2,})?)\b/);
      if (capMatch && !STOP_WORDS.has(capMatch[1].toLowerCase())) {
        return capMatch[1].trim();
      }

      // 4. Prefer technical / longer meaningful word
      const words = trimmed
        .replace(/[^a-zA-Z0-9\s-]/g, ' ')
        .split(/\s+/)
        .filter((w) => w.length >= 6 && !STOP_WORDS.has(w.toLowerCase()));
      if (words.length > 0) {
        words.sort((a, b) => b.length - a.length);
        return words[0];
      }
      return null;
    }

    function cleanMarkdown(text) {
      return text.replace(/\*\*([^*]+)\*\*/g, '$1').replace(/__([^_]+)__/g, '$1').replace(/`([^`]+)`/g, '$1').trim();
    }

    function parseDelimitedLine(line, delimiter) {
      const result = [];
      let current = '';
      let inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          if (inQuotes && line[i + 1] === '"') {
            current += '"';
            i++;
          } else {
            inQuotes = !inQuotes;
          }
        } else if (ch === delimiter && !inQuotes) {
          result.push(current.trim());
          current = '';
        } else {
          current += ch;
        }
      }
      result.push(current.trim());
      return result;
    }

    function extractFlashcards(rawText, mode, maxCards, defaultTag) {
      const text = rawText.replace(/\r\n/g, '\n').trim();
      if (!text) return [];
      const tags = defaultTag
        ? defaultTag.split(',').map((t) => t.trim()).filter(Boolean)
        : [];
      const generated = [];
      const seenFronts = new Set();

      function pushCard(type, front, back = '') {
        const f = front.trim();
        const b = back.trim();
        if (!f || f.length < 4) return;
        const norm = f.toLowerCase().replace(/\s+/g, ' ');
        if (seenFronts.has(norm)) return;
        seenFronts.add(norm);
        generated.push({
          id: uid('draft'),
          selected: true,
          type,
          front: f,
          back: b,
          tags: [...tags],
        });
      }

      // Mode: Exact CSV / TSV
      if (mode === 'csv') {
        const lines = text.split('\n').map((l) => l.trim()).filter(Boolean);
        lines.forEach((line) => {
          if (line.startsWith('#')) return;
          const delimiter = line.includes('\t') ? '\t' : (line.includes(';') ? ';' : ',');
          const parts = parseDelimitedLine(line, delimiter);
          if (parts.length >= 2 && parts[0] && parts[1]) {
            const isHeader = /^(front|question|term)$/i.test(parts[0]) && /^(back|answer|definition)$/i.test(parts[1]);
            if (!isHeader) {
              const isCloze = /\{\{c\d+::/.test(parts[0]);
              pushCard(isCloze ? 'cloze' : 'basic', parts[0], parts[1]);
            }
          }
        });
        return generated.slice(0, maxCards);
      }

      const lines = text.split('\n').map((l) => l.trim()).filter(Boolean);

      // 1. Explicit Q&A pairs (Q: ... / A: ...)
      if (mode === 'basic' || mode === 'both') {
        for (let i = 0; i < lines.length - 1; i++) {
          const qMatch = lines[i].match(/^(?:Q(?:uestion)?\s*\d*\s*[:.)]\s*)(.+)$/i);
          const aMatch = lines[i + 1].match(/^(?:A(?:nswer)?\s*\d*\s*[:.)]\s*)(.+)$/i);
          if (qMatch && aMatch) {
            pushCard('basic', cleanMarkdown(qMatch[1]), cleanMarkdown(aMatch[1]));
            i++;
          }
        }
      }

      // 2. Term: Definition or Bullet - Term: Definition or Term — Definition
      if (mode === 'basic' || mode === 'both') {
        for (const rawLine of lines) {
          if (generated.length >= maxCards) break;
          const line = rawLine.replace(/^[-*•\d.)]+\s*/, '').trim();
          if (/^#+\s/.test(rawLine)) continue;
          if (/^(?:Q|A)(?:uestion|nswer)?\s*\d*\s*[:.)]/i.test(line)) continue;

          // Pattern: Term: Definition (keep term concise)
          const colonMatch = line.match(/^\*{0,2}([^:*]{2,60}?)\*{0,2}\s*:\s+(.{10,})$/);
          if (colonMatch) {
            const term = cleanMarkdown(colonMatch[1]);
            const def = cleanMarkdown(colonMatch[2]);
            if (term.split(/\s+/).length <= 7 && !term.endsWith('?')) {
              pushCard('basic', `What is ${term}?`, def);
              continue;
            }
          }

          // Pattern: Term — Definition or Term - Definition
          const dashMatch = line.match(/^\*{0,2}([^—–-]{2,55}?)\*{0,2}\s+(?:—|–|-)\s+(.{12,})$/);
          if (dashMatch) {
            const term = cleanMarkdown(dashMatch[1]);
            const def = cleanMarkdown(dashMatch[2]);
            if (term.split(/\s+/).length <= 6 && !term.toLowerCase().startsWith('note')) {
              pushCard('basic', `Define or explain: ${term}`, def);
            }
          }
        }
      }

      // 3. Sentence-based extraction (Definitions & Cloze)
      const paragraphs = text
        .replace(/^#+\s.*$/gm, '')
        .replace(/\n+/g, ' ');
      const sentences = paragraphs
        .split(/(?<=[.!?])\s+/)
        .map((s) => s.replace(/^[-*•]\s*/, '').trim())
        .filter((s) => s.length >= 30 && s.length <= 260);

      for (const sent of sentences) {
        if (generated.length >= maxCards) break;

        // "X is a/an/the Y" pattern for basic cards
        if (mode === 'basic' || mode === 'both') {
          const defMatch = sent.match(/^\*{0,2}([A-Za-z][A-Za-z0-9\s()-]{1,42}?)\*{0,2}\s+(?:is|are|refers to|means|represents|consists of)\s+(?:a|an|the\s)?(.{15,})$/i);
          if (defMatch && defMatch[1].split(/\s+/).length <= 5) {
            const subject = cleanMarkdown(defMatch[1]);
            const lowerSubj = subject.toLowerCase();
            if (!['it', 'this', 'that', 'these', 'those', 'there', 'they', 'which'].includes(lowerSubj)) {
              const fullDef = cleanMarkdown(sent);
              if (mode === 'basic') {
                pushCard('basic', `What is ${subject}?`, fullDef);
                continue;
              } else if (generated.length % 2 === 0) {
                pushCard('basic', `What is ${subject}?`, fullDef);
                continue;
              }
            }
          }
        }

        // Cloze deletion cards
        if (mode === 'cloze' || mode === 'both') {
          const term = pickClozeTerm(sent);
          if (term) {
            const cleanSent = cleanMarkdown(sent);
            const escapedTerm = term.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
            const clozeText = cleanSent.replace(new RegExp(`\\b${escapedTerm}\\b`), `{{c1::${term}}}`);
            if (clozeText.includes('{{c1::')) {
              pushCard('cloze', clozeText, '');
            }
          }
        }
      }

      return generated.slice(0, maxCards);
    }

    function generateDraftCards() {
      const source = document.getElementById('sourceTextInput').value;
      if (!source.trim()) {
        showToast('Upload a document or paste some text first.', 'info');
        return;
      }
      const mode = document.getElementById('cardModeSelect').value;
      const maxCards = Number(document.getElementById('maxCardsRange').value) || 20;
      const defaultTag = document.getElementById('defaultTagInput').value.trim();

      draftCards = extractFlashcards(source, mode, maxCards, defaultTag);
      renderDraftPreview();

      if (draftCards.length === 0) {
        showToast('Could not detect card patterns. Try adding "Term: Definition" lines or switching to Cloze mode.', 'info');
      } else {
        showToast(`Generated ${draftCards.length} draft flashcard${draftCards.length === 1 ? '' : 's'}`, 'success');
      }
    }

    function renderDraftPreview() {
      const list = document.getElementById('draftPreviewList');
      const importBtn = document.getElementById('importDraftsBtn');
      const selectAllBtn = document.getElementById('toggleSelectAllDraftsBtn');
      const label = document.getElementById('previewCountLabel');

      const selectedCount = draftCards.filter((c) => c.selected).length;
      if (draftCards.length === 0) {
        label.textContent = 'No cards generated yet.';
        importBtn.disabled = true;
        selectAllBtn.classList.add('hidden');
        list.innerHTML = `
          <div class="text-center py-16 text-slate-400">
            <i data-lucide="inbox" class="w-10 h-10 mx-auto mb-3 opacity-50"></i>
            <p class="text-sm font-medium text-slate-500 dark:text-slate-400">No draft cards yet</p>
            <p class="text-xs mt-1">Paste notes with definitions, Q&amp;A pairs, or factual sentences and click Generate.</p>
          </div>
        `;
        refreshIcons();
        return;
      }

      label.textContent = `${selectedCount} of ${draftCards.length} selected for import`;
      importBtn.disabled = selectedCount === 0;
      selectAllBtn.classList.remove('hidden');
      selectAllBtn.textContent = selectedCount === draftCards.length ? 'Deselect all' : 'Select all';

      list.innerHTML = draftCards.map((c, idx) => `
        <div class="border ${c.selected ? 'border-brand-200 dark:border-brand-800/80 bg-brand-50/30 dark:bg-brand-950/20' : 'border-slate-200 dark:border-slate-800 opacity-65'} rounded-xl p-3.5 transition-all">
          <div class="flex items-start gap-3">
            <input type="checkbox" data-draft-check="${c.id}" ${c.selected ? 'checked' : ''} class="mt-1 w-4 h-4 accent-brand-600 rounded cursor-pointer" />
            <div class="flex-1 min-w-0 space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded ${c.type === 'cloze' ? 'bg-violet-100 text-violet-700 dark:bg-violet-900/40 dark:text-violet-300' : 'bg-sky-100 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300'}">${c.type === 'cloze' ? 'Cloze' : 'Basic'} #${idx + 1}</span>
                <button data-draft-remove="${c.id}" class="text-slate-400 hover:text-rose-500 p-0.5" title="Remove draft">
                  <i data-lucide="x" class="w-3.5 h-3.5"></i>
                </button>
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider text-slate-400 mb-0.5">Front</label>
                <textarea data-draft-front="${c.id}" rows="2" class="w-full text-sm rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 px-2.5 py-1.5 focus:outline-none focus:ring-1 focus:ring-brand-500 resize-y">${escapeHtml(c.front)}</textarea>
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider text-slate-400 mb-0.5">${c.type === 'cloze' ? 'Extra Note (optional)' : 'Back'}</label>
                <textarea data-draft-back="${c.id}" rows="2" class="w-full text-sm rounded-lg border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-900 px-2.5 py-1.5 focus:outline-none focus:ring-1 focus:ring-brand-500 resize-y">${escapeHtml(c.back)}</textarea>
              </div>
            </div>
          </div>
        </div>
      `).join('');

      list.querySelectorAll('[data-draft-check]').forEach((el) => {
        el.addEventListener('change', () => {
          const item = draftCards.find((d) => d.id === el.dataset.draftCheck);
          if (item) item.selected = el.checked;
          renderDraftPreview();
        });
      });
      list.querySelectorAll('[data-draft-remove]').forEach((el) => {
        el.addEventListener('click', () => {
          draftCards = draftCards.filter((d) => d.id !== el.dataset.draftRemove);
          renderDraftPreview();
        });
      });
      list.querySelectorAll('[data-draft-front]').forEach((el) => {
        el.addEventListener('input', () => {
          const item = draftCards.find((d) => d.id === el.dataset.draftFront);
          if (item) item.front = el.value;
        });
      });
      list.querySelectorAll('[data-draft-back]').forEach((el) => {
        el.addEventListener('input', () => {
          const item = draftCards.find((d) => d.id === el.dataset.draftBack);
          if (item) item.back = el.value;
        });
      });

      refreshIcons();
    }

    function importSelectedDrafts() {
      const selected = draftCards.filter((c) => c.selected && c.front.trim());
      if (selected.length === 0) return;

      let deckId = document.getElementById('targetDeckSelect').value;
      if (!deckId || !getDeckById(deckId)) {
        const name = lastUploadedFileName || 'Imported Deck';
        const newDeck = { id: uid('deck'), name, description: 'Generated from uploaded document.', createdAt: Date.now() };
        state.decks.push(newDeck);
        deckId = newDeck.id;
      }

      const now = Date.now();
      selected.forEach((d) => {
        state.cards.push({
          id: uid('card'),
          deckId,
          type: /\{\{c\d+::/.test(d.front) ? 'cloze' : d.type,
          front: d.front.trim(),
          back: d.back.trim(),
          tags: d.tags || [],
          reps: 0,
          interval: 0,
          ease: 2.5,
          due: now,
          lastReviewed: null,
          lapses: 0,
        });
      });

      saveState();
      populateDeckSelects();
      draftCards = draftCards.filter((c) => !c.selected);
      renderDraftPreview();
      const deckName = getDeckById(deckId)?.name || 'deck';
      showToast(`Added ${selected.length} cards to "${deckName}"!`, 'success');
    }

    // =========================================================================
    // VIEW: BROWSE
    // =========================================================================
    function populateDeckSelects() {
      const optionsHtml = state.decks
        .map((d) => `<option value="${d.id}">${escapeHtml(d.name)}</option>`)
        .join('');

      const targetSel = document.getElementById('targetDeckSelect');
      const prevTarget = targetSel.value;
      targetSel.innerHTML = optionsHtml || '<option value="">(Create deck on import)</option>';
      if (prevTarget && getDeckById(prevTarget)) targetSel.value = prevTarget;

      const browseSel = document.getElementById('browseDeckFilter');
      const prevBrowse = browseSel.value;
      browseSel.innerHTML = `<option value="all">All Decks</option>${optionsHtml}`;
      if (prevBrowse && (prevBrowse === 'all' || getDeckById(prevBrowse))) browseSel.value = prevBrowse;

      const cardDeckSel = document.getElementById('cardDeckInput');
      cardDeckSel.innerHTML = optionsHtml;
    }

    function renderBrowseView() {
      populateDeckSelects();
      renderBrowseTable();
    }

    function renderBrowseTable() {
      const query = document.getElementById('browseSearchInput').value.trim().toLowerCase();
      const deckFilter = document.getElementById('browseDeckFilter').value;
      const statusFilter = document.getElementById('browseStatusFilter').value;

      const filtered = state.cards.filter((c) => {
        if (deckFilter !== 'all' && c.deckId !== deckFilter) return false;
        if (statusFilter !== 'all' && getCardStatus(c) !== statusFilter) return false;
        if (query) {
          const hay = `${c.front} ${c.back} ${(c.tags || []).join(' ')}`.toLowerCase();
          if (!hay.includes(query)) return false;
        }
        return true;
      });

      const tbody = document.getElementById('browseTableBody');
      const empty = document.getElementById('browseEmptyState');

      if (filtered.length === 0) {
        tbody.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }
      empty.classList.add('hidden');

      const statusStyles = {
        new: 'bg-sky-50 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300',
        due: 'bg-emerald-50 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300',
        learning: 'bg-amber-50 text-amber-700 dark:bg-amber-900/40 dark:text-amber-300',
        mastered: 'bg-brand-50 text-brand-700 dark:bg-brand-900/40 dark:text-brand-300',
      };

      tbody.innerHTML = filtered.map((c) => {
        const deck = getDeckById(c.deckId);
        const status = getCardStatus(c);
        return `
          <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/40 transition-colors">
            <td class="py-3 px-4 max-w-[260px]">
              <div class="truncate font-medium">${escapeHtml(c.front)}</div>
              ${(c.tags || []).length ? `<div class="text-[11px] text-slate-400 truncate mt-0.5">${c.tags.map((t) => `#${escapeHtml(t)}`).join(' ')}</div>` : ''}
            </td>
            <td class="py-3 px-4 max-w-[240px] hidden md:table-cell text-slate-500 dark:text-slate-400">
              <div class="truncate">${escapeHtml(c.back || '—')}</div>
            </td>
            <td class="py-3 px-4 text-xs text-slate-600 dark:text-slate-300 whitespace-nowrap">${escapeHtml(deck ? deck.name : 'Unknown')}</td>
            <td class="py-3 px-4 text-xs uppercase font-semibold text-slate-500">${c.type}</td>
            <td class="py-3 px-4 whitespace-nowrap">
              <span class="text-xs px-2 py-0.5 rounded-md font-medium ${statusStyles[status]}">${status === 'learning' ? formatInterval(c.interval) : status}</span>
            </td>
            <td class="py-3 px-4 text-right whitespace-nowrap">
              <button data-edit-card="${c.id}" class="p-1.5 rounded-lg text-slate-400 hover:text-brand-600 hover:bg-brand-50 dark:hover:bg-brand-950/40" title="Edit">
                <i data-lucide="pencil" class="w-4 h-4"></i>
              </button>
              <button data-delete-card="${c.id}" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50 dark:hover:bg-rose-950/40" title="Delete">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </td>
          </tr>
        `;
      }).join('');

      tbody.querySelectorAll('[data-edit-card]').forEach((btn) => {
        btn.addEventListener('click', () => openCardModal(btn.dataset.editCard));
      });
      tbody.querySelectorAll('[data-delete-card]').forEach((btn) => {
        btn.addEventListener('click', () => {
          confirmDialog('Delete Flashcard?', 'This card will be permanently removed.', () => {
            state.cards = state.cards.filter((c) => c.id !== btn.dataset.deleteCard);
            saveState();
            renderBrowseTable();
            showToast('Card deleted', 'info');
          });
        });
      });

      refreshIcons();
    }

    function openCardModal(editId = null) {
      if (state.decks.length === 0) {
        showToast('Create a deck first.', 'info');
        openDeckModal();
        return;
      }
      populateDeckSelects();
      document.getElementById('cardEditId').value = editId || '';
      if (editId) {
        const c = state.cards.find((x) => x.id === editId);
        document.getElementById('cardModalTitle').textContent = 'Edit Flashcard';
        document.getElementById('cardDeckInput').value = c.deckId;
        document.getElementById('cardTypeInput').value = c.type;
        document.getElementById('cardFrontInput').value = c.front;
        document.getElementById('cardBackInput').value = c.back || '';
        document.getElementById('cardTagsInput').value = (c.tags || []).join(', ');
      } else {
        document.getElementById('cardModalTitle').textContent = 'Add Flashcard';
        const filterDeck = document.getElementById('browseDeckFilter').value;
        if (filterDeck && filterDeck !== 'all') document.getElementById('cardDeckInput').value = filterDeck;
        document.getElementById('cardTypeInput').value = 'basic';
        document.getElementById('cardFrontInput').value = '';
        document.getElementById('cardBackInput').value = '';
        document.getElementById('cardTagsInput').value = '';
      }
      document.getElementById('clozeHint').classList.toggle('hidden', document.getElementById('cardTypeInput').value !== 'cloze');
      openModal('cardModal');
    }

    // =========================================================================
    // EXPORTS
    // =========================================================================
    function downloadFile(content, filename, mime) {
      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    function exportAnkiTsv() {
      const deckFilter = document.getElementById('browseDeckFilter').value;
      const cards = state.cards.filter((c) => deckFilter === 'all' || c.deckId === deckFilter);
      if (cards.length === 0) {
        showToast('No cards to export.', 'info');
        return;
      }
      const rows = cards.map((c) => {
        const cleanFront = c.front.replace(/\t/g, ' ').replace(/\r?\n/g, '<br>');
        const cleanBack = (c.back || '').replace(/\t/g, ' ').replace(/\r?\n/g, '<br>');
        const tagStr = (c.tags || []).join(' ');
        return `${cleanFront}\t${cleanBack}\t${tagStr}`;
      });
      const deckName = deckFilter !== 'all' ? (getDeckById(deckFilter)?.name || 'deck') : 'all-decks';
      const safeName = deckName.toLowerCase().replace(/[^a-z0-9]+/g, '-');
      downloadFile(rows.join('\n'), `${safeName}-anki.tsv`, 'text/tab-separated-values;charset=utf-8');
      showToast(`Exported ${cards.length} cards for Anki`, 'success');
    }

    function exportJsonBackup() {
      downloadFile(JSON.stringify(state, null, 2), `cardforge-backup-${todayKey()}.json`, 'application/json');
      showToast('Backup JSON downloaded', 'success');
    }

    // =========================================================================
    // VIEW: STATS
    // =========================================================================
    function renderStatsView() {
      const total = state.cards.length;
      const counts = { new: 0, due: 0, learning: 0, mastered: 0 };
      state.cards.forEach((c) => { counts[getCardStatus(c)] += 1; });

      const reviewedToday = state.reviewsToday && state.reviewsToday.date === todayKey() ? state.reviewsToday.count : 0;
      const avgEase = total
        ? (state.cards.reduce((sum, c) => sum + (c.ease || 2.5), 0) / total).toFixed(2)
        : '2.50';

      document.getElementById('statsCardsGrid').innerHTML = `
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
          <div class="text-xs text-slate-500 dark:text-slate-400">Study Streak</div>
          <div class="text-2xl font-bold mt-1 text-amber-500">${state.streak?.count || 0} day${state.streak?.count === 1 ? '' : 's'}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
          <div class="text-xs text-slate-500 dark:text-slate-400">Reviewed Today</div>
          <div class="text-2xl font-bold mt-1 text-brand-600 dark:text-brand-400">${reviewedToday}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
          <div class="text-xs text-slate-500 dark:text-slate-400">Lifetime Reviews</div>
          <div class="text-2xl font-bold mt-1">${state.totalReviews || 0}</div>
        </div>
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl p-5">
          <div class="text-xs text-slate-500 dark:text-slate-400">Average Ease</div>
          <div class="text-2xl font-bold mt-1 text-emerald-600 dark:text-emerald-400">${Math.round(avgEase * 100)}%</div>
        </div>
      `;

      const barData = [
        { label: 'New', count: counts.new, color: 'bg-sky-500' },
        { label: 'Due Now', count: counts.due, color: 'bg-emerald-500' },
        { label: 'Scheduled (<21d)', count: counts.learning, color: 'bg-amber-500' },
        { label: 'Mastered (21d+)', count: counts.mastered, color: 'bg-brand-600' },
      ];

      document.getElementById('maturityBreakdown').innerHTML = barData.map((b) => {
        const pct = total ? Math.round((b.count / total) * 100) : 0;
        return `
          <div>
            <div class="flex justify-between text-xs font-medium mb-1">
              <span>${b.label}</span>
              <span class="text-slate-500 dark:text-slate-400">${b.count} (${pct}%)</span>
            </div>
            <div class="h-2.5 w-full bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden">
              <div class="h-full ${b.color} rounded-full transition-all duration-300" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('deckStatsList').innerHTML = state.decks.length === 0
        ? '<p class="text-sm text-slate-400">No decks created yet.</p>'
        : state.decks.map((d) => {
            const dc = state.cards.filter((c) => c.deckId === d.id);
            const dm = dc.filter((c) => getCardStatus(c) === 'mastered').length;
            const pct = dc.length ? Math.round((dm / dc.length) * 100) : 0;
            return `
              <div class="flex items-center gap-3">
                <div class="flex-1 min-w-0">
                  <div class="text-sm font-medium truncate">${escapeHtml(d.name)}</div>
                  <div class="h-1.5 w-full bg-slate-100 dark:bg-slate-800 rounded-full overflow-hidden mt-1.5">
                    <div class="h-full bg-emerald-500" style="width: ${pct}%"></div>
                  </div>
                </div>
                <span class="text-xs font-semibold text-slate-500 dark:text-slate-400 shrink-0">${dc.length} cards</span>
              </div>
            `;
          }).join('');
    }

    // =========================================================================
    // EVENT BINDINGS
    // =========================================================================
    document.addEventListener('DOMContentLoaded', () => {
      initTheme();

      // Nav
      document.getElementById('brandBtn').addEventListener('click', () => switchTab('decks'));
      document.querySelectorAll('.nav-tab').forEach((btn) => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });
      document.getElementById('themeToggle').addEventListener('click', toggleTheme);

      // Decks actions
      document.getElementById('openUploadFromDecks').addEventListener('click', () => switchTab('generate'));
      document.getElementById('openNewDeckBtn').addEventListener('click', () => openDeckModal());
      document.getElementById('quickNewDeckBtn').addEventListener('click', () => openDeckModal());

      // Deck modal form
      document.getElementById('deckForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const editId = document.getElementById('deckEditId').value;
        const name = document.getElementById('deckNameInput').value.trim();
        const desc = document.getElementById('deckDescInput').value.trim();
        if (!name) return;

        if (editId) {
          const deck = getDeckById(editId);
          if (deck) {
            deck.name = name;
            deck.description = desc;
          }
          showToast('Deck updated', 'success');
        } else {
          const created = { id: uid('deck'), name, description: desc, createdAt: Date.now() };
          state.decks.push(created);
          showToast(`Created "${name}"`, 'success');
          populateDeckSelects();
          document.getElementById('targetDeckSelect').value = created.id;
        }
        saveState();
        closeModal('deckModal');
        if (currentTab === 'decks') renderDecksView();
        if (currentTab === 'browse') renderBrowseView();
      });

      // Card modal form
      document.getElementById('cardTypeInput').addEventListener('change', (e) => {
        document.getElementById('clozeHint').classList.toggle('hidden', e.target.value !== 'cloze');
      });

      document.getElementById('cardForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const editId = document.getElementById('cardEditId').value;
        const deckId = document.getElementById('cardDeckInput').value;
        const type = document.getElementById('cardTypeInput').value;
        const front = document.getElementById('cardFrontInput').value.trim();
        const back = document.getElementById('cardBackInput').value.trim();
        const tags = document.getElementById('cardTagsInput').value
          .split(',')
          .map((t) => t.trim())
          .filter(Boolean);

        if (!front) return;
        if (editId) {
          const card = state.cards.find((c) => c.id === editId);
          if (card) {
            card.deckId = deckId;
            card.type = type;
            card.front = front;
            card.back = back;
            card.tags = tags;
          }
          showToast('Card updated', 'success');
        } else {
          state.cards.push({
            id: uid('card'),
            deckId,
            type,
            front,
            back,
            tags,
            reps: 0,
            interval: 0,
            ease: 2.5,
            due: Date.now(),
            lastReviewed: null,
            lapses: 0,
          });
          showToast('Card added', 'success');
        }

        saveState();
        closeModal('cardModal');
        if (currentTab === 'study') renderStudyCard();
        if (currentTab === 'browse') renderBrowseTable();
        if (currentTab === 'decks') renderDecksView();
      });

      // Confirm modal
      document.getElementById('confirmActionBtn').addEventListener('click', () => {
        closeModal('confirmModal');
        if (typeof pendingConfirmFn === 'function') {
          pendingConfirmFn();
          pendingConfirmFn = null;
        }
      });

      // Close buttons & backdrop click
      document.querySelectorAll('[data-close]').forEach((btn) => {
        btn.addEventListener('click', () => closeModal(btn.dataset.close));
      });
      ['deckModal', 'cardModal', 'confirmModal'].forEach((id) => {
        document.getElementById(id).addEventListener('click', (e) => {
          if (e.target.id === id) closeModal(id);
        });
      });

      // Study view controls
      document.getElementById('backToDecksBtn').addEventListener('click', () => switchTab('decks'));
      document.getElementById('finishReturnDecksBtn').addEventListener('click', () => switchTab('decks'));
      document.getElementById('studyAheadBtn').addEventListener('click', () => {
        if (studyState.deckId) startStudySession(studyState.deckId, true);
      });
      document.getElementById('flashcardInner').addEventListener('click', (e) => {
        if (e.target.closest('#editCurrentCardBtn')) return;
        flipStudyCard();
      });
      document.getElementById('showAnswerBtn').addEventListener('click', () => {
        if (!studyState.isFlipped) flipStudyCard();
      });
      document.getElementById('editCurrentCardBtn').addEventListener('click', (e) => {
        e.stopPropagation();
        if (studyState.queue.length > 0) openCardModal(studyState.queue[0]);
      });
      document.querySelectorAll('.rate-btn').forEach((btn) => {
        btn.addEventListener('click', () => rateCurrentCard(Number(btn.dataset.quality)));
      });

      // Keyboard shortcuts for study
      document.addEventListener('keydown', (e) => {
        if (currentTab !== 'study') return;
        if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement?.tagName)) return;
        if (!document.getElementById('cardModal').classList.contains('hidden')) return;
        if (studyState.queue.length === 0) return;

        if (e.code === 'Space' || e.code === 'Enter') {
          e.preventDefault();
          flipStudyCard();
        } else if (studyState.isFlipped) {
          if (e.key === '1') rateCurrentCard(1);
          if (e.key === '2') rateCurrentCard(3);
          if (e.key === '3') rateCurrentCard(4);
          if (e.key === '4') rateCurrentCard(5);
        }
      });

      // Upload & Generate
      const dropzone = document.getElementById('dropzone');
      const fileInput = document.getElementById('docFileInput');
      dropzone.addEventListener('click', () => fileInput.click());
      fileInput.addEventListener('change', (e) => {
        if (e.target.files && e.target.files[0]) handleFileUpload(e.target.files[0]);
        e.target.value = '';
      });
      ['dragenter', 'dragover'].forEach((evt) => {
        dropzone.addEventListener(evt, (e) => {
          e.preventDefault();
          dropzone.classList.add('dropzone-active');
        });
      });
      ['dragleave', 'drop'].forEach((evt) => {
        dropzone.addEventListener(evt, (e) => {
          e.preventDefault();
          dropzone.classList.remove('dropzone-active');
        });
      });
      dropzone.addEventListener('drop', (e) => {
        const file = e.dataTransfer?.files?.[0];
        if (file) handleFileUpload(file);
      });

      document.getElementById('sourceTextInput').addEventListener('input', (e) => {
        document.getElementById('sourceCharCount').textContent = `${e.target.value.length.toLocaleString()} characters`;
      });
      document.getElementById('maxCardsRange').addEventListener('input', (e) => {
        document.getElementById('maxCardsValue').textContent = e.target.value;
      });
      document.getElementById('clearSourceBtn').addEventListener('click', () => {
        document.getElementById('sourceTextInput').value = '';
        document.getElementById('sourceCharCount').textContent = '0 characters';
        document.getElementById('uploadedFileInfo').classList.add('hidden');
        document.getElementById('parseStatusText').textContent = '';
      });
      document.getElementById('loadSampleDocBtn').addEventListener('click', () => {
        const sample = `Photosynthesis: The process by which green plants and some organisms use sunlight to synthesize foods from carbon dioxide and water.
Chloroplast — A membrane-bound organelle containing chlorophyll where photosynthesis takes place.
Q: What are the two main stages of photosynthesis?
A: The light-dependent reactions (in the thylakoid membranes) and the Calvin cycle (in the stroma).
ATP synthase is a protein enzyme that catalyzes the synthesis of ATP from ADP and inorganic phosphate.
During the Calvin cycle, carbon dioxide is fixed into organic sugars using NADPH and ATP.`;
        const ta = document.getElementById('sourceTextInput');
        ta.value = sample;
        document.getElementById('sourceCharCount').textContent = `${sample.length.toLocaleString()} characters`;
        document.getElementById('defaultTagInput').value = 'photosynthesis';
        generateDraftCards();
      });
      document.getElementById('generateCardsBtn').addEventListener('click', generateDraftCards);
      document.getElementById('toggleSelectAllDraftsBtn').addEventListener('click', () => {
        const allSelected = draftCards.every((c) => c.selected);
        draftCards.forEach((c) => { c.selected = !allSelected; });
        renderDraftPreview();
      });
      document.getElementById('importDraftsBtn').addEventListener('click', importSelectedDrafts);

      // Browse view
      document.getElementById('openAddCardModalBtn').addEventListener('click', () => openCardModal());
      document.getElementById('exportAnkiTsvBtn').addEventListener('click', exportAnkiTsv);
      document.getElementById('exportJsonBtn').addEventListener('click', exportJsonBackup);
      document.getElementById('browseSearchInput').addEventListener('input', renderBrowseTable);
      document.getElementById('browseDeckFilter').addEventListener('change', renderBrowseTable);
      document.getElementById('browseStatusFilter').addEventListener('change', renderBrowseTable);

      // Initial render
      populateDeckSelects();
      switchTab('decks');
    });
  </script>
</body>
</html>
