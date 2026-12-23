```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday, Vandana Asnani ✨</title>
  <!-- Load Tailwind CSS for responsive styling -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Quicksand & Dancing Script for romantic/cute pastel aesthetic -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Quicksand:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Quicksand', 'sans-serif'],
            script: ['"Dancing Script"', 'cursive'],
          },
          colors: {
            pastel: {
              pink: '#ffe6f0',
              rose: '#ff85b3',
              deepRose: '#d63384',
              lavender: '#f3e8ff',
              lilac: '#d8b4fe',
              cream: '#fff9fb',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Smooth pastel cloud & floating heart background */
    body {
      font-family: 'Quicksand', sans-serif;
      background: linear-gradient(155deg, #ffe9f3 0%, #f7ebff 48%, #ffe3ef 100%);
      min-height: 100vh;
      overflow-x: hidden;
      color: #4a2338;
      user-select: none;
    }

    .font-script {
      font-family: 'Dancing Script', cursive;
    }

    /* Soft ambient pastel clouds */
    .pastel-cloud {
      position: fixed;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.58);
      filter: blur(28px);
      pointer-events: none;
      z-index: 0;
    }

    /* Floating background hearts */
    @keyframes floatHeart {
      0% {
        transform: translateY(105vh) scale(0.75) rotate(0deg);
        opacity: 0;
      }
      15% {
        opacity: 0.65;
      }
      85% {
        opacity: 0.6;
      }
      100% {
        transform: translateY(-12vh) scale(1.15) rotate(18deg);
        opacity: 0;
      }
    }

    .floating-heart {
      position: fixed;
      bottom: -40px;
      pointer-events: none;
      z-index: 1;
      animation: floatHeart linear infinite;
    }

    /* Step entrance animation */
    @keyframes stepFadeIn {
      0% {
        opacity: 0;
        transform: translateY(18px) scale(0.98);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .step-enter {
      animation: stepFadeIn 0.45s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Shake animation for wrong passcode */
    @keyframes shakeHorizontal {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-6px); }
      80% { transform: translateX(6px); }
    }

    .shake-error {
      animation: shakeHorizontal 0.35s ease-in-out;
    }

    /* Balloon gentle sway */
    @keyframes balloonSway {
      0%, 100% { transform: translateY(0px) rotate(-2deg); }
      50% { transform: translateY(-8px) rotate(2deg); }
    }

    .balloon-float {
      animation: balloonSway 3s ease-in-out infinite;
    }

    /* Candle flame flicker */
    @keyframes flameFlicker {
      0%, 100% { transform: scale(1) rotate(-2deg); opacity: 0.96; }
      25% { transform: scale(1.07, 0.94) rotate(2deg); opacity: 1; }
      50% { transform: scale(0.95, 1.06) rotate(-1deg); opacity: 0.92; }
      75% { transform: scale(1.04, 0.98) rotate(3deg); opacity: 0.98; }
    }

    .flame-active {
      transform-origin: bottom center;
      animation: flameFlicker 0.35s infinite ease-in-out;
    }

    /* Gift bounce */
    @keyframes gentleBounce {
      0%, 100% { transform: translateY(0) scale(1); }
      50% { transform: translateY(-10px) scale(1.04); }
    }

    .gift-bounce {
      animation: gentleBounce 2s ease-in-out infinite;
    }

    /* Confetti fall */
    @keyframes confettiFall {
      0% {
        transform: translateY(-20px) rotate(0deg);
        opacity: 1;
      }
      100% {
        transform: translateY(105vh) rotate(720deg);
        opacity: 0;
      }
    }

    .confetti-piece {
      position: fixed;
      top: -20px;
      pointer-events: none;
      z-index: 60;
      animation: confettiFall linear forwards;
    }

    /* Custom subtle scrollbar for modal/letter */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(214, 51, 132, 0.25);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="relative flex flex-col items-center justify-center min-h-screen p-3 sm:p-6">
  <!-- Decorative Soft Pastel Clouds -->
  <div class="pastel-cloud w-72 h-72 -top-16 -left-16"></div>
  <div class="pastel-cloud w-80 h-80 top-1/3 -right-20"></div>
  <div class="pastel-cloud w-96 h-96 -bottom-24 left-1/4"></div>

  <!-- Container for Ambient Floating Hearts -->
  <div id="ambientHearts" aria-hidden="true"></div>

  <!-- Container for Celebration Confetti -->
  <div id="confettiContainer" aria-hidden="true"></div>

  <!-- Top Utility Bar (Customize & Sound Toggle) -->
  <header class="fixed top-3 right-3 sm:top-5 sm:right-5 z-40 flex items-center gap-2">
    <button
      id="musicToggleBtn"
      type="button"
      onclick="toggleBackgroundMelody()"
      class="flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-white/85 hover:bg-white text-pink-700 text-xs sm:text-sm font-semibold shadow-md border border-pink-200/80 backdrop-blur-md transition active:scale-95"
      title="Toggle soft birthday melody"
    >
      <span id="musicIcon">🎵</span>
      <span id="musicLabel" class="hidden sm:inline">Melody</span>
    </button>

    <button
      id="customizeBtn"
      type="button"
      onclick="openCustomizeModal()"
      class="flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white text-xs sm:text-sm font-semibold shadow-md shadow-pink-300/60 transition active:scale-95"
      title="Customize name, passcode, messages & photos"
    >
      <span>✨</span>
      <span>Customize</span>
    </button>
  </header>

  <!-- Main Stage Container -->
  <main
    id="appStage"
    class="relative z-10 w-full max-w-xl mx-auto rounded-3xl bg-white/75 backdrop-blur-xl border border-white/90 shadow-[0_20px_60px_rgba(219,95,152,0.18)] p-5 sm:p-8 min-h-[540px] flex flex-col justify-center items-center text-center transition-all duration-500"
  >
    <!-- Dynamic Step Views Will Render Here -->
  </main>

  <!-- Subtle Step Progress Dots (Hidden on Lock Screen until unlocked) -->
  <nav
    id="stepIndicator"
    aria-label="Surprise progress"
    class="relative z-10 mt-4 flex items-center justify-center gap-2 opacity-0 pointer-events-none transition-opacity duration-300"
  ></nav>

  <!-- Non-blocking Toast Banner (Replaces alert) -->
  <div
    id="toastBanner"
    role="status"
    aria-live="polite"
    class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 px-5 py-2.5 rounded-full bg-pink-900/90 text-white text-xs sm:text-sm font-medium shadow-xl opacity-0 pointer-events-none transition-all duration-300 translate-y-3"
  ></div>

  <!-- Customize Modal -->
  <div
    id="customizeModal"
    class="fixed inset-0 z-50 hidden items-center justify-center bg-pink-950/40 backdrop-blur-sm p-3 sm:p-5"
    role="dialog"
    aria-modal="true"
    aria-labelledby="customizeTitle"
  >
    <div class="w-full max-w-lg max-h-[88vh] overflow-y-auto rounded-3xl bg-white p-5 sm:p-7 shadow-2xl border border-pink-100 text-left">
      <div class="flex items-center justify-between pb-3 border-b border-pink-100">
        <div>
          <h2 id="customizeTitle" class="text-xl font-bold text-pink-700">Customize Birthday Surprise ✨</h2>
          <p class="text-xs text-pink-500 mt-0.5">Personalize details &amp; preview immediately</p>
        </div>
        <button
          type="button"
          onclick="closeCustomizeModal()"
          class="w-9 h-9 rounded-full bg-pink-50 hover:bg-pink-100 text-pink-700 font-bold flex items-center justify-center transition"
          aria-label="Close customize modal"
        >
          ✕
        </button>
      </div>

      <form id="customizeForm" class="space-y-4 mt-4 text-sm">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-pink-800 mb-1" for="inputRecipientName">Recipient Name</label>
            <input
              id="inputRecipientName"
              type="text"
              required
              class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40"
            />
          </div>
          <div>
            <label class="block font-semibold text-pink-800 mb-1" for="inputPasscode">4-Digit Passcode</label>
            <input
              id="inputPasscode"
              type="text"
              maxlength="4"
              pattern="[0-9]{4}"
              required
              class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40 tracking-widest font-bold"
            />
          </div>
        </div>

        <div>
          <label class="block font-semibold text-pink-800 mb-1" for="inputPasscodeHint">Lock Screen Hint</label>
          <input
            id="inputPasscodeHint"
            type="text"
            class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40"
          />
        </div>

        <div>
          <label class="block font-semibold text-pink-800 mb-1" for="inputBalloonWords">4 Balloon Words (comma separated)</label>
          <input
            id="inputBalloonWords"
            type="text"
            placeholder="You, are, so, special"
            class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40"
          />
        </div>

        <div>
          <label class="block font-semibold text-pink-800 mb-1" for="inputLetterBody">Heartfelt Letter Message</label>
          <textarea
            id="inputLetterBody"
            rows="4"
            class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40 resize-none"
          ></textarea>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block font-semibold text-pink-800 mb-1" for="inputFinalTitle">Final Card Title</label>
            <input
              id="inputFinalTitle"
              type="text"
              class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40"
            />
          </div>
          <div>
            <label class="block font-semibold text-pink-800 mb-1" for="inputFinalSubtitle">Final Card Note</label>
            <input
              id="inputFinalSubtitle"
              type="text"
              class="w-full px-3.5 py-2 rounded-xl border border-pink-200 focus:border-pink-400 focus:ring-2 focus:ring-pink-200 outline-none bg-pink-50/40"
            />
          </div>
        </div>

        <!-- Photo upload manager inside modal -->
        <div class="p-3.5 rounded-2xl bg-pink-50/70 border border-pink-200/70">
          <div class="flex items-center justify-between gap-2 mb-2">
            <span class="font-semibold text-pink-800">Sweet Moment Photos</span>
            <label class="cursor-pointer px-3 py-1.5 rounded-full bg-white hover:bg-pink-100 text-pink-700 font-semibold text-xs border border-pink-200 transition">
              + Add Photos
              <input
                type="file"
                accept="image/*"
                multiple
                class="hidden"
                onchange="handleModalPhotoUpload(event)"
              />
            </label>
          </div>
          <div id="modalPhotoList" class="flex flex-wrap gap-2"></div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pt-3 border-t border-pink-100">
          <button
            type="button"
            onclick="resetDefaults()"
            class="px-4 py-2 rounded-xl text-pink-600 hover:bg-pink-50 font-semibold transition"
          >
            Reset Defaults
          </button>
          <div class="flex items-center gap-2">
            <button
              type="button"
              onclick="closeCustomizeModal()"
              class="px-4 py-2 rounded-xl bg-gray-100 hover:bg-gray-200 text-gray-700 font-semibold transition"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="px-5 py-2 rounded-xl bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white font-bold shadow-md transition"
            >
              Save &amp; Apply
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <script>
    /**
     * =========================================================================
     * ARCHITECTURAL STATE & DEFAULT CONFIGURATION
     * =========================================================================
     * All app data lives in `state`. Changes via Customize modal or memory card
     * uploads dynamically update the UI and persist in localStorage safely.
     */
    const DEFAULT_STATE = {
      recipientName: 'Vandana Asnani',
      passcode: '0208',
      passcodeHint: 'Something special is waiting for you',
      balloonWords: ['You', 'are', 'so', 'special'],
      letterHeading: 'Dear Vandana Asnani,',
      letterBody:
        'Happy Birthday to someone truly special! ✨\n\nYou are always there, super loyal, true bestie, and I am so grateful to have you in my life. You bring so much warmth, laughter, and sunshine into every moment.',
      finalTitle: 'Lots of love for you',
      finalSubtitle: 'Once again, Happy Birthday Vandana 💖',
      memories: [
        {
          caption: "You're the best 💖",
          subtext: 'Every moment with you feels brighter',
          image: 'https://placehold.co/420x480/ffe4f0/c2185b?text=Sweet+Memory+%231',
          fallback: 'https://placehold.co/420x480/ffe4f0/c2185b?text=Sweet+Memory+%231',
        },
        {
          caption: 'Endless smiles & laughs 🌸',
          subtext: 'My favorite memories always include you',
          image: 'https://placehold.co/420x480/f3e5ff/7b1fa2?text=Sweet+Memory+%232',
          fallback: 'https://placehold.co/420x480/f3e5ff/7b1fa2?text=Sweet+Memory+%232',
        },
        {
          caption: 'Wishing you magic today ✨',
          subtext: 'May all your dreams come true',
          image: 'https://placehold.co/420x480/fff0f6/d81b60?text=Sweet+Memory+%233',
          fallback: 'https://placehold.co/420x480/fff0f6/d81b60?text=Sweet+Memory+%233',
        },
      ],
    };

    const TOTAL_STEPS = 8; // Step 1: Lock, Step 2: Greeting, Step 3: Balloons, Step 4: Candle, Step 5: Bouquet, Step 6: Cards, Step 7: Envelope, Step 8: Final Gift

    let appData = loadSavedData();
    let currentStep = 1;
    let enteredPin = '';
    let poppedIndices = new Set();
    let noDodgeCount = 0;
    let candleBlown = false;
    let wishOverlayActive = false;
    let currentCardIndex = 0;
    let envelopeOpened = false;
    let giftOpened = false;
    let audioCtx = null;
    let melodyTimer = null;
    let melodyPlaying = false;

    /**
     * Safely loads saved customization from localStorage with fallback to defaults.
     */
    function loadSavedData() {
      try {
        const raw = localStorage.getItem('pastelBirthdayApp_v1');
        if (!raw) return structuredCloneSafe(DEFAULT_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...structuredCloneSafe(DEFAULT_STATE),
          ...parsed,
          balloonWords: Array.isArray(parsed.balloonWords) && parsed.balloonWords.length === 4
            ? parsed.balloonWords
            : [...DEFAULT_STATE.balloonWords],
          memories: Array.isArray(parsed.memories) && parsed.memories.length > 0
            ? parsed.memories
            : structuredCloneSafe(DEFAULT_STATE.memories),
        };
      } catch (err) {
        console.warn('Could not read saved data, using defaults:', err);
        return structuredCloneSafe(DEFAULT_STATE);
      }
    }

    /**
     * Deep clone helper compatible across all browsers.
     */
    function structuredCloneSafe(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    /**
     * Saves current customization to localStorage.
     */
    function saveData() {
      try {
        localStorage.setItem('pastelBirthdayApp_v1', JSON.stringify(appData));
      } catch (err) {
        console.warn('Could not persist data to localStorage:', err);
      }
    }

    /**
     * Displays a non-blocking toast message instead of alert().
     */
    function showToast(message) {
      const toast = document.getElementById('toastBanner');
      if (!toast) return;
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-3');
      toast.classList.add('opacity-100', 'translate-y-0');

      clearTimeout(showToast._timer);
      showToast._timer = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-3');
      }, 2600);
    }

    /**
     * Creates gentle floating pastel hearts in the background.
     */
    function initAmbientHearts() {
      const container = document.getElementById('ambientHearts');
      if (!container) return;
      container.innerHTML = '';
      const symbols = ['💗', '💖', '🌸', '💕', '✨'];
      const count = 14;

      for (let i = 0; i < count; i++) {
        const el = document.createElement('span');
        el.className = 'floating-heart text-base sm:text-xl';
        el.textContent = symbols[i % symbols.length];
        el.style.left = `${(i * 7.5 + Math.random() * 5) % 96}%`;
        el.style.animationDuration = `${9 + Math.random() * 7}s`;
        el.style.animationDelay = `${Math.random() * 8}s`;
        container.appendChild(el);
      }
    }

    /**
     * Launches colorful celebration confetti across the screen.
     */
    function launchConfetti(pieceCount = 70) {
      const container = document.getElementById('confettiContainer');
      if (!container) return;
      const colors = ['#ff69b4', '#ffd166', '#b565f2', '#ff8fab', '#72efdd', '#fca311'];

      for (let i = 0; i < pieceCount; i++) {
        const piece = document.createElement('div');
        piece.className = 'confetti-piece rounded-sm';
        const size = 7 + Math.random() * 8;
        piece.style.width = `${size}px`;
        piece.style.height = `${size * (0.6 + Math.random() * 0.8)}px`;
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.backgroundColor = colors[i % colors.length];
        piece.style.animationDuration = `${2.4 + Math.random() * 2.2}s`;
        piece.style.animationDelay = `${Math.random() * 0.45}s`;
        container.appendChild(piece);

        setTimeout(() => {
          piece.remove();
        }, 5000);
      }
    }

    /**
     * Soft WebAudio chime helper (no external audio files needed).
     */
    function playChime(freq = 523.25, duration = 0.18, type = 'sine') {
      try {
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (!AudioContextClass) return;
          audioCtx = new AudioContextClass();
        }
        if (audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.06, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.0008, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (err) {
        // Ignore audio errors on restricted devices
      }
    }

    /**
     * Plays/stops a gentle looping music-box birthday melody using WebAudio.
     */
    function toggleBackgroundMelody() {
      const icon = document.getElementById('musicIcon');
      const label = document.getElementById('musicLabel');

      if (melodyPlaying) {
        melodyPlaying = false;
        clearInterval(melodyTimer);
        if (icon) icon.textContent = '🎵';
        if (label) label.textContent = 'Melody';
        showToast('Melody paused');
        return;
      }

      melodyPlaying = true;
      if (icon) icon.textContent = '🎶';
      if (label) label.textContent = 'Playing';
      showToast('Playing soft birthday melody ✨');

      // Notes for "Happy Birthday" in C major
      const notes = [
        261.63, 261.63, 293.66, 261.63, 349.23, 329.63,
        261.63, 261.63, 293.66, 261.63, 392.00, 349.23,
        261.63, 261.63, 523.25, 440.00, 349.23, 329.63, 293.66,
        466.16, 466.16, 440.00, 349.23, 392.00, 349.23
      ];
      let idx = 0;

      const stepNote = () => {
        if (!melodyPlaying) return;
        playChime(notes[idx % notes.length], 0.34, 'triangle');
        idx++;
      };

      stepNote();
      melodyTimer = setInterval(stepNote, 430);
    }

    /**
     * =========================================================================
     * NAVIGATION & STEP RENDERING
     * =========================================================================
     */
    function goToStep(stepNumber) {
      currentStep = Math.max(1, Math.min(TOTAL_STEPS, stepNumber));
      renderStepIndicator();
      renderCurrentStep();
    }

    function renderStepIndicator() {
      const nav = document.getElementById('stepIndicator');
      if (!nav) return;

      if (currentStep === 1) {
        nav.classList.add('opacity-0', 'pointer-events-none');
        return;
      }

      nav.classList.remove('opacity-0', 'pointer-events-none');
      let dotsHtml = '';
      for (let s = 2; s <= TOTAL_STEPS; s++) {
        const active = s === currentStep;
        const completed = s < currentStep;
        dotsHtml += `
          <button
            type="button"
            onclick="goToStep(${s})"
            aria-label="Go to step ${s - 1}"
            class="h-2.5 rounded-full transition-all duration-300 ${
              active
                ? 'w-7 bg-pink-500 shadow-sm'
                : completed
                ? 'w-2.5 bg-pink-300 hover:bg-pink-400'
                : 'w-2.5 bg-pink-200/80 hover:bg-pink-300'
            }"
          ></button>
        `;
      }
      nav.innerHTML = dotsHtml;
    }

    function renderCurrentStep() {
      const stage = document.getElementById('appStage');
      if (!stage) return;

      // Reset dark wish mode if leaving candle step
      if (currentStep !== 4) {
        wishOverlayActive = false;
        stage.classList.remove('!bg-slate-900/95', '!text-pink-100', '!border-slate-700');
      }

      let html = '';
      switch (currentStep) {
        case 1:
          html = buildLockScreenHtml();
          break;
        case 2:
          html = buildGreetingStepHtml();
          break;
        case 3:
          html = buildBalloonStepHtml();
          break;
        case 4:
          html = buildCandleStepHtml();
          break;
        case 5:
          html = buildBouquetStepHtml();
          break;
        case 6:
          html = buildMemoriesStepHtml();
          break;
        case 7:
          html = buildEnvelopeStepHtml();
          break;
        case 8:
          html = buildFinalGiftStepHtml();
          break;
        default:
          html = buildLockScreenHtml();
      }

      stage.innerHTML = `<div class="step-enter w-full flex flex-col items-center justify-center">${html}</div>`;

      // Attach step-specific interactive listeners
      if (currentStep === 1) bindKeypadKeyboard();
      if (currentStep === 6) bindSwipeGestures();
    }

    /**
     * =========================================================================
     * STEP 1: PASSCODE LOCK SCREEN
     * =========================================================================
     */
    function buildLockScreenHtml() {
      const slots = [0, 1, 2, 3]
        .map((i) => {
          const digit = enteredPin[i] ?? '';
          const filled = digit !== '';
          return `
            <div class="w-12 h-14 sm:w-14 sm:h-16 rounded-2xl border-2 flex items-center justify-center text-2xl font-bold transition-all duration-200 ${
              filled
                ? 'border-pink-500 bg-pink-500 text-white shadow-md scale-105'
                : 'border-pink-200 bg-white/90 text-pink-300'
            }">
              ${filled ? digit : '•'}
            </div>
          `;
        })
        .join('');

      const digits = ['1', '2', '3', '4', '5', '6', '7', '8', '9'];
      const keypadButtons = digits
        .map(
          (num) => `
          <button
            type="button"
            onclick="pressPinDigit('${num}')"
            class="h-13 sm:h-14 py-3 rounded-2xl bg-white/90 hover:bg-pink-100 active:bg-pink-200 text-pink-800 font-bold text-xl shadow-sm border border-pink-100 transition active:scale-95"
          >
            ${num}
          </button>
        `
        )
        .join('');

      return `
        <!-- Cute Heart Lock & Key SVG Illustration -->
        <div class="mb-3">
          <svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto drop-shadow-sm" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M40 44V32C40 20.9543 48.9543 12 60 12C71.0457 12 80 20.9543 80 32V44" stroke="#ec4899" stroke-width="7" stroke-linecap="round"/>
            <rect x="26" y="42" width="68" height="60" rx="20" fill="url(#lockGrad)" stroke="#fbcfe8" stroke-width="3"/>
            <path d="M60 85C60 85 45 75.2 45 65.5C45 60.8 48.8 57 53.5 57C56.3 57 58.8 58.4 60 60.5C61.2 58.4 63.7 57 66.5 57C71.2 57 75 60.8 75 65.5C75 75.2 60 85 60 85Z" fill="#fff"/>
            <circle cx="88" cy="28" r="9" fill="#fde047" stroke="#f59e0b" stroke-width="2.5"/>
            <rect x="78" y="25.5" width="6" height="5" rx="2" fill="#f59e0b"/>
            <defs>
              <linearGradient id="lockGrad" x1="26" y1="42" x2="94" y2="102" gradientUnits="userSpaceOnUse">
                <stop stop-color="#ff85b3"/>
                <stop offset="1" stop-color="#d8b4fe"/>
              </linearGradient>
            </defs>
          </svg>
        </div>

        <h1 class="text-2xl sm:text-3xl font-extrabold tracking-wide text-pink-700">ENTER PASSCODE</h1>
        <p class="text-sm sm:text-base text-pink-500 font-medium mt-1">${escapeHtml(appData.passcodeHint)}</p>

        <!-- Passcode Display Boxes -->
        <div id="pinBoxes" class="flex items-center justify-center gap-2.5 sm:gap-3 my-5">
          ${slots}
        </div>

        <!-- Clear Hint -->
        <p class="text-xs text-pink-600/80 bg-pink-100/70 px-3.5 py-1 rounded-full mb-4">
          Hint: Try <span class="font-bold tracking-wider">${escapeHtml(appData.passcode)}</span> (any 4 digits also work if you tap quick hint)
        </p>

        <!-- Numeric Keypad (0-9 + Clear/Backspace) -->
        <div class="grid grid-cols-3 gap-2.5 sm:gap-3 w-full max-w-[260px]">
          ${keypadButtons}
          <button
            type="button"
            onclick="clearAllPin()"
            class="h-13 sm:h-14 py-3 rounded-2xl bg-pink-50 hover:bg-pink-100 text-pink-600 font-bold text-sm shadow-sm border border-pink-200/70 transition active:scale-95"
            title="Clear all"
          >
            CLR
          </button>
          <button
            type="button"
            onclick="pressPinDigit('0')"
            class="h-13 sm:h-14 py-3 rounded-2xl bg-white/90 hover:bg-pink-100 active:bg-pink-200 text-pink-800 font-bold text-xl shadow-sm border border-pink-100 transition active:scale-95"
          >
            0
          </button>
          <button
            type="button"
            onclick="backspacePin()"
            class="h-13 sm:h-14 py-3 rounded-2xl bg-pink-50 hover:bg-pink-100 text-pink-600 font-bold text-lg shadow-sm border border-pink-200/70 transition active:scale-95"
            title="Backspace"
            aria-label="Backspace"
          >
            ⌫
          </button>
        </div>
      `;
    }

    function pressPinDigit(digit) {
      if (enteredPin.length >= 4) return;
      playChime(587.33, 0.1, 'sine');
      enteredPin += digit;
      renderCurrentStep();

      if (enteredPin.length === 4) {
        setTimeout(() => {
          if (enteredPin === appData.passcode) {
            playChime(783.99, 0.25, 'triangle');
            launchConfetti(35);
            enteredPin = '';
            goToStep(2);
          } else {
            playChime(220, 0.25, 'sawtooth');
            const boxes = document.getElementById('pinBoxes');
            if (boxes) {
              boxes.classList.add('shake-error');
            }
            showToast(`Incorrect code! Hint: ${appData.passcode}`);
            setTimeout(() => {
              enteredPin = '';
              renderCurrentStep();
            }, 420);
          }
        }, 180);
      }
    }

    function backspacePin() {
      playChime(440, 0.08, 'sine');
      enteredPin = enteredPin.slice(0, -1);
      renderCurrentStep();
    }

    function clearAllPin() {
      playChime(392, 0.08, 'sine');
      enteredPin = '';
      renderCurrentStep();
    }

    function bindKeypadKeyboard() {
      if (bindKeypadKeyboard._handler) {
        window.removeEventListener('keydown', bindKeypadKeyboard._handler);
      }
      bindKeypadKeyboard._handler = (e) => {
        if (currentStep !== 1) return;
        if (document.getElementById('customizeModal')?.classList.contains('flex')) return;
        if (/^[0-9]$/.test(e.key)) {
          pressPinDigit(e.key);
        } else if (e.key === 'Backspace') {
          backspacePin();
        } else if (e.key === 'Escape') {
          clearAllPin();
        }
      };
      window.addEventListener('keydown', bindKeypadKeyboard._handler);
    }

    /**
     * =========================================================================
     * STEP 2: BIRTHDAY GREETING + BEAR & PANDA CAKE ILLUSTRATION
     * =========================================================================
     */
    function buildGreetingStepHtml() {
      return `
        <p class="text-xs sm:text-sm uppercase tracking-widest font-bold text-pink-400 mb-1">A Special Surprise For You</p>
        <h1 class="font-script text-4xl sm:text-5xl font-bold text-pink-600 leading-tight mb-3">
          Happy Birthday,<br />${escapeHtml(appData.recipientName)}
        </h1>

        <!-- Cute Bear & Panda Holding a Birthday Cake SVG -->
        <div class="my-2 w-52 h-48 sm:w-60 sm:h-52">
          <svg class="w-full h-full drop-shadow-sm" viewBox="0 0 260 220" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- Bunting flags -->
            <path d="M35 28 Q130 58 225 28" stroke="#f472b6" stroke-width="2.5" fill="none"/>
            <polygon points="55,34 65,52 75,37" fill="#fda4af"/>
            <polygon points="90,41 100,59 110,43" fill="#fde047"/>
            <polygon points="125,44 135,62 145,44" fill="#c4b5fd"/>
            <polygon points="160,41 170,58 180,39" fill="#93c5fd"/>
            <polygon points="195,35 205,52 215,32" fill="#f9a8d4"/>

            <!-- Cute Bear (Left) -->
            <circle cx="62" cy="76" r="14" fill="#c68b59"/>
            <circle cx="104" cy="76" r="14" fill="#c68b59"/>
            <ellipse cx="83" cy="102" rx="28" ry="25" fill="#d49a6a"/>
            <circle cx="73" cy="98" r="3.5" fill="#3b2314"/>
            <circle cx="93" cy="98" r="3.5" fill="#3b2314"/>
            <ellipse cx="83" cy="105" rx="9" ry="7" fill="#f7d9be"/>
            <circle cx="83" cy="103" r="3" fill="#3b2314"/>
            <path d="M79 108 Q83 112 87 108" stroke="#3b2314" stroke-width="2" stroke-linecap="round"/>
            <ellipse cx="66" cy="105" rx="5" ry="3" fill="#ff9ebb" opacity="0.7"/>
            <ellipse cx="100" cy="105" rx="5" ry="3" fill="#ff9ebb" opacity="0.7"/>
            <!-- Bear body & party hat -->
            <path d="M58 128 Q83 122 108 128 L113 176 L53 176 Z" fill="#d49a6a"/>
            <polygon points="83,52 70,80 96,80" fill="#f472b6"/>
            <circle cx="83" cy="51" r="4.5" fill="#fde047"/>

            <!-- Cute Panda (Right) -->
            <circle cx="156" cy="76" r="13" fill="#33293a"/>
            <circle cx="198" cy="76" r="13" fill="#33293a"/>
            <ellipse cx="177" cy="102" rx="28" ry="25" fill="#ffffff" stroke="#e9d5ff" stroke-width="2"/>
            <ellipse cx="167" cy="100" rx="6.5" ry="8" transform="rotate(-15 167 100)" fill="#33293a"/>
            <ellipse cx="187" cy="100" rx="6.5" ry="8" transform="rotate(15 187 100)" fill="#33293a"/>
            <circle cx="167" cy="99" r="2.2" fill="#fff"/>
            <circle cx="187" cy="99" r="2.2" fill="#fff"/>
            <ellipse cx="177" cy="106" rx="4" ry="2.8" fill="#33293a"/>
            <path d="M172 110 Q177 114 182 110" stroke="#33293a" stroke-width="2" stroke-linecap="round"/>
            <ellipse cx="159" cy="107" rx="5" ry="3" fill="#ff9ebb" opacity="0.65"/>
            <ellipse cx="195" cy="107" rx="5" ry="3" fill="#ff9ebb" opacity="0.65"/>
            <!-- Panda body & party hat -->
            <path d="M152 128 Q177 122 202 128 L207 176 L147 176 Z" fill="#ffffff" stroke="#e9d5ff" stroke-width="2"/>
            <polygon points="177,52 164,80 190,80" fill="#a78bfa"/>
            <circle cx="177" cy="51" r="4.5" fill="#f472b6"/>

            <!-- Birthday Cake Held Together -->
            <rect x="86" y="144" width="88" height="46" rx="12" fill="#ff9ebb" stroke="#fff" stroke-width="2.5"/>
            <path d="M86 156 Q97 166 108 156 Q119 166 130 156 Q141 166 152 156 Q163 166 174 156 L174 148 Q130 140 86 148 Z" fill="#fff5f8"/>
            <!-- Candle -->
            <rect x="126" y="124" width="8" height="20" rx="3" fill="#fde047" stroke="#f59e0b" stroke-width="1.5"/>
            <path d="M130 110 C135 116 135 122 130 124 C125 122 125 116 130 110 Z" fill="#fb7185"/>
          </svg>
        </div>

        <p class="text-base sm:text-lg font-semibold text-pink-800 mt-1 mb-4">
          Are you excited for what&apos;s next?
        </p>

        <!-- Yes & Playful No Buttons -->
        <div class="relative flex items-center justify-center gap-4 min-h-[64px] w-full">
          <button
            type="button"
            onclick="playChime(659.25, 0.2, 'triangle'); goToStep(3);"
            class="px-8 py-3 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold text-base shadow-lg shadow-pink-300/60 transition transform hover:scale-105 active:scale-95"
          >
            Yes 💖
          </button>

          <button
            id="playfulNoBtn"
            type="button"
            onmouseenter="dodgeNoButton()"
            onclick="dodgeNoButton()"
            class="px-6 py-3 rounded-full bg-pink-100 hover:bg-pink-200 text-pink-600 font-semibold text-sm border border-pink-200 transition-all duration-200"
          >
            No
          </button>
        </div>
      `;
    }

    function dodgeNoButton() {
      const btn = document.getElementById('playfulNoBtn');
      if (!btn) return;
      noDodgeCount++;
      playChime(330 + noDodgeCount * 35, 0.1, 'sine');

      const messages = [
        'Nice try! Tap Yes 😉',
        'Nope, this button is shy! 💕',
        'Come on, excitement awaits! ✨',
        'You know you want to click Yes 🥰',
      ];
      showToast(messages[(noDodgeCount - 1) % messages.length]);

      const dx = (Math.random() > 0.5 ? 1 : -1) * (45 + Math.random() * 65);
      const dy = (Math.random() > 0.5 ? 1 : -1) * (18 + Math.random() * 28);
      btn.style.transform = `translate(${dx}px, ${dy}px)`;
    }

    /**
     * =========================================================================
     * STEP 3: POP ALL 4 BALLOONS ("You", "are", "so", "special")
     * =========================================================================
     */
    function buildBalloonStepHtml() {
      const palette = [
        { fill: '#ff9ebb', rim: '#f472b6', string: '#f472b6', text: 'text-pink-600' },
        { fill: '#c4b5fd', rim: '#a78bfa', string: '#a78bfa', text: 'text-purple-600' },
        { fill: '#99f6e4', rim: '#2dd4bf', string: '#2dd4bf', text: 'text-teal-600' },
        { fill: '#fbcfe8', rim: '#ec4899', string: '#ec4899', text: 'text-rose-600' },
      ];

      const balloonsHtml = [0, 1, 2, 3]
        .map((idx) => {
          const isPopped = poppedIndices.has(idx);
          const word = appData.balloonWords[idx] || '';
          const theme = palette[idx];

          if (isPopped) {
            return `
              <div class="h-36 sm:h-40 rounded-2xl bg-white/70 border border-pink-100 flex flex-col items-center justify-center p-3 shadow-inner transition-all duration-300">
                <span class="text-xs font-semibold uppercase tracking-wider text-pink-300 mb-1">Popped ✨</span>
                <span class="font-script text-3xl sm:text-4xl font-bold ${theme.text} step-enter">
                  ${escapeHtml(word)}
                </span>
              </div>
            `;
          }

          return `
            <button
              type="button"
              onclick="popBalloon(${idx})"
              aria-label="Pop balloon ${idx + 1}"
              class="group h-36 sm:h-40 rounded-2xl bg-white/50 hover:bg-white/80 border border-pink-100/90 flex flex-col items-center justify-center p-2 transition cursor-pointer active:scale-90"
            >
              <svg
                class="w-20 h-28 sm:w-24 sm:h-32 balloon-float group-hover:scale-105 transition-transform"
                style="animation-delay: ${idx * 0.35}s"
                viewBox="0 0 100 130"
                fill="none"
                xmlns="http://www.w3.org/2000/svg"
              >
                <path d="M50 88 Q43 104 53 122" stroke="${theme.string}" stroke-width="2.2" stroke-linecap="round"/>
                <polygon points="45,86 55,86 50,80" fill="${theme.rim}"/>
                <ellipse cx="50" cy="46" rx="34" ry="38" fill="${theme.fill}"/>
                <ellipse cx="37" cy="31" rx="7" ry="12" transform="rotate(-24 37 31)" fill="#ffffff" opacity="0.55"/>
              </svg>
            </button>
          `;
        })
        .join('');

      return `
        <h2 class="text-2xl sm:text-3xl font-extrabold text-pink-700 mb-1">Pop all 4 balloons</h2>
        <p class="text-xs sm:text-sm text-pink-500 mb-5">Tap each balloon to uncover a secret word</p>

        <div class="grid grid-cols-2 gap-3 sm:gap-4 w-full max-w-md">
          ${balloonsHtml}
        </div>

        <p class="text-xs font-semibold text-pink-600 mt-5">
          ${poppedIndices.size} of 4 popped
        </p>
      `;
    }

    function popBalloon(index) {
      if (poppedIndices.has(index)) return;
      poppedIndices.add(index);
      const freqs = [523.25, 587.33, 659.25, 783.99];
      playChime(freqs[index % freqs.length], 0.16, 'triangle');
      renderCurrentStep();

      if (poppedIndices.size === 4) {
        launchConfetti(25);
        setTimeout(() => {
          goToStep(4);
        }, 1250);
      }
    }

    /**
     * =========================================================================
     * STEP 4: BLOW THE CANDLE & WISH MOMENT
     * =========================================================================
     */
    function buildCandleStepHtml() {
      return `
        <h2 class="text-2xl sm:text-3xl font-extrabold text-pink-700 mb-4">
          Blow the candle, ${escapeHtml(appData.recipientName)}
        </h2>

        <!-- Cake & Candle SVG -->
        <div class="my-2">
          <svg class="w-48 h-48 sm:w-56 sm:h-56 mx-auto" viewBox="0 0 220 210" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- Plate -->
            <ellipse cx="110" cy="176" rx="84" ry="15" fill="#fbcfe8" stroke="#f9a8d4" stroke-width="2"/>
            <!-- Cake Base -->
            <rect x="46" y="106" width="128" height="66" rx="18" fill="#ff8fab" stroke="#ffffff" stroke-width="3"/>
            <!-- Creamy Frosting Drip -->
            <path
              d="M46 124 Q60 140 74 124 Q88 142 102 124 Q116 140 130 124 Q144 142 158 124 Q168 134 174 124 L174 114 Q110 100 46 114 Z"
              fill="#fff7fa"
            />
            <!-- Sprinkles -->
            <circle cx="72" cy="150" r="3" fill="#fde047"/>
            <circle cx="105" cy="156" r="3" fill="#c4b5fd"/>
            <circle cx="138" cy="148" r="3" fill="#99f6e4"/>
            <circle cx="155" cy="158" r="3" fill="#fde047"/>

            <!-- Candle Stick -->
            <rect x="103" y="66" width="14" height="42" rx="5" fill="#fef08a" stroke="#f59e0b" stroke-width="2"/>
            <path d="M104 76 L116 84 M104 88 L116 96" stroke="#fb7185" stroke-width="2.5"/>

            <!-- Lit Flame (Hidden once blown out) -->
            ${
              !candleBlown
                ? `
              <g class="flame-active">
                <ellipse cx="110" cy="52" rx="14" ry="18" fill="#fde047" opacity="0.35"/>
                <path d="M110 34 C119 45 119 59 110 64 C101 59 101 45 110 34 Z" fill="#fb7185"/>
                <path d="M110 42 C114.5 48 114.5 56 110 60 C105.5 56 105.5 48 110 42 Z" fill="#fef08a"/>
              </g>
            `
                : `
              <!-- Soft Smoke Puff -->
              <path d="M110 60 Q102 48 112 38 Q120 28 110 18" stroke="#cbd5e1" stroke-width="2.5" stroke-linecap="round" fill="none" opacity="0.8"/>
            `
            }
          </svg>
        </div>

        ${
          !candleBlown
            ? `
          <div class="flex flex-col sm:flex-row items-center justify-center gap-3 mt-3">
            <button
              type="button"
              onclick="tryMicBlow()"
              class="px-6 py-3 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold shadow-lg shadow-pink-300/60 transition active:scale-95"
            >
              🎤 Blow into the mic
            </button>
            <button
              type="button"
              onclick="extinguishCandle()"
              class="px-5 py-3 rounded-full bg-white hover:bg-pink-50 text-pink-700 font-semibold border border-pink-200 shadow-sm transition active:scale-95"
            >
              💨 Tap to Blow Out
            </button>
          </div>
          <p id="micStatusText" class="text-xs text-pink-500 mt-3">
            Tip: Use your mic or tap &ldquo;Blow Out&rdquo; if mic isn&apos;t available
          </p>
        `
            : `
          <div class="mt-3 px-6 py-4 rounded-2xl bg-slate-800/90 text-pink-100 shadow-xl step-enter">
            <p class="font-script text-3xl sm:text-4xl text-pink-200 mb-1">Close your eyes &amp; make a wish ✨</p>
            <p class="text-xs text-pink-200/80">Taking you to your next surprise...</p>
          </div>
        `
        }
      `;
    }

    async function tryMicBlow() {
      const statusEl = document.getElementById('micStatusText');
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        if (statusEl) statusEl.textContent = 'Microphone not supported here — tapping to blow out!';
        extinguishCandle();
        return;
      }

      try {
        if (statusEl) statusEl.textContent = 'Listening... blow softly toward your mic!';
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioContextClass();
        const source = ctx.createMediaStreamSource(stream);
        const analyser = ctx.createAnalyser();
        analyser.fftSize = 256;
        source.connect(analyser);

        const dataArray = new Uint8Array(analyser.frequencyBinCount);
        const startTime = Date.now();

        const checkVolume = () => {
          if (candleBlown || currentStep !== 4) {
            stream.getTracks().forEach((t) => t.stop());
            ctx.close();
            return;
          }
          analyser.getByteFrequencyData(dataArray);
          const avg = dataArray.reduce((a, b) => a + b, 0) / dataArray.length;

          if (avg > 42) {
            stream.getTracks().forEach((t) => t.stop());
            ctx.close();
            extinguishCandle();
            return;
          }

          if (Date.now() - startTime < 6500) {
            requestAnimationFrame(checkVolume);
          } else {
            stream.getTracks().forEach((t) => t.stop());
            ctx.close();
            if (statusEl) statusEl.textContent = 'Did not hear a blow — tapping candle for you!';
            extinguishCandle();
          }
        };

        requestAnimationFrame(checkVolume);
      } catch (err) {
        if (statusEl) statusEl.textContent = 'Mic permission declined — blowing out the candle!';
        extinguishCandle();
      }
    }

    function extinguishCandle() {
      if (candleBlown) return;
      candleBlown = true;
      wishOverlayActive = true;
      playChime(392, 0.25, 'sine');

      const stage = document.getElementById('appStage');
      if (stage) {
        stage.classList.add('!bg-slate-900/95', '!text-pink-100', '!border-slate-700');
      }

      renderCurrentStep();

      setTimeout(() => {
        candleBlown = false;
        wishOverlayActive = false;
        goToStep(5);
      }, 2400);
    }

    /**
     * =========================================================================
     * STEP 5: YOUR ROSE BOUQUET REVEAL
     * =========================================================================
     */
    function buildBouquetStepHtml() {
      return `
        <h2 class="font-script text-4xl sm:text-5xl font-bold text-pink-600 mb-3">
          Your Rose Bouquet 🌹
        </h2>

        <!-- Illustrated Red Rose Bouquet SVG -->
        <div class="my-2 w-56 h-56 sm:w-64 sm:h-64">
          <svg class="w-full h-full drop-shadow-md" viewBox="0 0 240 240" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- Greenery leaves -->
            <ellipse cx="74" cy="96" rx="22" ry="10" transform="rotate(-35 74 96)" fill="#4ade80"/>
            <ellipse cx="166" cy="96" rx="22" ry="10" transform="rotate(35 166 96)" fill="#4ade80"/>
            <ellipse cx="120" cy="54" rx="12" ry="22" fill="#22c55e"/>

            <!-- Bouquet Wrapper Cone -->
            <polygon points="58,92 182,92 120,214" fill="#fff5f8" stroke="#fbcfe8" stroke-width="3"/>
            <polygon points="74,98 166,98 120,196" fill="#ffe4ef"/>

            <!-- Red Roses Cluster -->
            <circle cx="88" cy="86" r="20" fill="#e11d48"/>
            <path d="M80 84 Q88 76 96 84 Q88 94 80 84 Z" fill="#fda4af" opacity="0.65"/>

            <circle cx="152" cy="86" r="20" fill="#be123c"/>
            <path d="M144 84 Q152 76 160 84 Q152 94 144 84 Z" fill="#fda4af" opacity="0.65"/>

            <circle cx="120" cy="70" r="22" fill="#f43f5e"/>
            <path d="M111 68 Q120 58 129 68 Q120 79 111 68 Z" fill="#fecdd3" opacity="0.7"/>

            <circle cx="104" cy="98" r="18" fill="#db2777"/>
            <circle cx="136" cy="98" r="18" fill="#e11d48"/>
            <circle cx="120" cy="92" r="19" fill="#f43f5e"/>

            <!-- Satin Ribbon Bow -->
            <path d="M98 138 L78 158 L104 156 Z" fill="#fb7185"/>
            <path d="M142 138 L162 158 L136 156 Z" fill="#fb7185"/>
            <circle cx="120" cy="144" r="9" fill="#e11d48" stroke="#fff" stroke-width="2"/>
          </svg>
        </div>

        <p class="text-sm text-pink-500 max-w-xs mb-5">
          Freshly picked virtual roses just to brighten your special day
        </p>

        <button
          type="button"
          onclick="playChime(587.33, 0.16, 'triangle'); goToStep(6);"
          class="px-8 py-3 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold shadow-lg shadow-pink-300/60 transition transform hover:scale-105 active:scale-95"
        >
          Continue &rarr;
        </button>
      `;
    }

    /**
     * =========================================================================
     * STEP 6: SOME SWEET MOMENTS (SWIPEABLE / CLICKABLE CARDS + UPLOAD)
     * =========================================================================
     */
    function buildMemoriesStepHtml() {
      const total = appData.memories.length;
      const safeIdx = ((currentCardIndex % total) + total) % total;
      const card = appData.memories[safeIdx];

      return `
        <h2 class="text-2xl sm:text-3xl font-extrabold text-pink-700">Some Sweet Moments</h2>
        <p class="text-xs sm:text-sm text-pink-500 mb-4">(Swipe or tap the card)</p>

        <!-- Interactive Memory Card -->
        <div
          id="memoryCardEl"
          onclick="nextMemoryCard()"
          class="w-full max-w-xs rounded-3xl bg-white p-3.5 shadow-xl border border-pink-100 cursor-pointer transition-transform duration-300 hover:-translate-y-1"
        >
          <div class="w-full aspect-[4/4.3] rounded-2xl overflow-hidden bg-pink-50 relative">
            <img
              src="${escapeAttr(card.image)}"
              alt="${escapeAttr(card.caption)}"
              onerror="this.onerror=null; this.src='${escapeAttr(card.fallback)}';"
              class="w-full h-full object-cover"
            />
            <span class="absolute top-2.5 right-2.5 px-2.5 py-1 rounded-full bg-white/85 backdrop-blur text-pink-700 text-xs font-bold shadow-sm">
              ${safeIdx + 1} / ${total}
            </span>
          </div>

          <div class="pt-3 pb-1 px-1">
            <p class="font-script text-3xl font-bold text-pink-600">${escapeHtml(card.caption)}</p>
            <p class="text-xs text-pink-500 mt-0.5">${escapeHtml(card.subtext || '')}</p>
          </div>
        </div>

        <!-- Card Controls & Custom Photo Upload -->
        <div class="flex flex-wrap items-center justify-center gap-2.5 mt-4">
          <button
            type="button"
            onclick="prevMemoryCard()"
            class="px-4 py-2 rounded-full bg-white hover:bg-pink-50 text-pink-700 font-semibold text-xs sm:text-sm border border-pink-200 transition active:scale-95"
          >
            &larr; Prev
          </button>

          <label class="cursor-pointer px-4 py-2 rounded-full bg-pink-100 hover:bg-pink-200 text-pink-700 font-semibold text-xs sm:text-sm border border-pink-200 transition active:scale-95">
            📷 Upload Photo
            <input
              type="file"
              accept="image/*"
              multiple
              class="hidden"
              onchange="handleQuickMemoryUpload(event)"
            />
          </label>

          <button
            type="button"
            onclick="nextMemoryCard()"
            class="px-4 py-2 rounded-full bg-white hover:bg-pink-50 text-pink-700 font-semibold text-xs sm:text-sm border border-pink-200 transition active:scale-95"
          >
            Next &rarr;
          </button>
        </div>

        <button
          type="button"
          onclick="goToStep(7)"
          class="mt-5 px-7 py-2.5 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold text-sm shadow-md transition active:scale-95"
        >
          Read Heartfelt Message &rarr;
        </button>
      `;
    }

    function prevMemoryCard() {
      playChime(493.88, 0.1, 'sine');
      currentCardIndex = (currentCardIndex - 1 + appData.memories.length) % appData.memories.length;
      renderCurrentStep();
    }

    function nextMemoryCard() {
      playChime(587.33, 0.1, 'sine');
      currentCardIndex = (currentCardIndex + 1) % appData.memories.length;
      renderCurrentStep();
    }

    function bindSwipeGestures() {
      const cardEl = document.getElementById('memoryCardEl');
      if (!cardEl) return;
      let startX = 0;

      cardEl.addEventListener(
        'touchstart',
        (e) => {
          if (e.touches && e.touches.length > 0) {
            startX = e.touches[0].clientX;
          }
        },
        { passive: true }
      );

      cardEl.addEventListener(
        'touchend',
        (e) => {
          if (!e.changedTouches || e.changedTouches.length === 0) return;
          const endX = e.changedTouches[0].clientX;
          const diffX = endX - startX;
          if (Math.abs(diffX) > 40) {
            if (diffX < 0) nextMemoryCard();
            else prevMemoryCard();
          }
        },
        { passive: true }
      );
    }

    function handleQuickMemoryUpload(event) {
      const files = Array.from(event.target.files || []);
      if (files.length === 0) return;
      addImageFilesToMemories(files);
      event.target.value = '';
    }

    function addImageFilesToMemories(files) {
      let added = 0;
      files.forEach((file) => {
        if (!file.type.startsWith('image/')) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          const dataUrl = ev.target?.result;
          if (typeof dataUrl === 'string') {
            appData.memories.unshift({
              caption: `Special memory with ${appData.recipientName} 💖`,
              subtext: file.name.replace(/\.[^/.]+$/, ''),
              image: dataUrl,
              fallback: DEFAULT_STATE.memories[0].fallback,
            });
            currentCardIndex = 0;
            saveData();
            added++;
            showToast(`Added ${added} custom photo${added > 1 ? 's' : ''} ✨`);
            if (currentStep === 6) renderCurrentStep();
            renderModalPhotoList();
          }
        };
        reader.readAsDataURL(file);
      });
    }

    /**
     * =========================================================================
     * STEP 7: A MESSAGE FROM MY HEART (INTERACTIVE ENVELOPE -> LETTER)
     * =========================================================================
     */
    function buildEnvelopeStepHtml() {
      if (!envelopeOpened) {
        return `
          <h2 class="text-2xl sm:text-3xl font-extrabold text-pink-700 mb-2">A Message From My Heart</h2>
          <p class="text-xs sm:text-sm text-pink-500 mb-6">Tap the envelope to open your birthday letter</p>

          <button
            type="button"
            onclick="openLetterEnvelope()"
            aria-label="Open birthday message envelope"
            class="group relative w-64 sm:w-72 h-44 rounded-2xl bg-gradient-to-br from-pink-100 to-rose-200 border-2 border-amber-200/90 shadow-xl hover:scale-105 transition-transform duration-300 flex items-center justify-center cursor-pointer"
          >
            <!-- Envelope Flap -->
            <svg class="w-full h-full" viewBox="0 0 280 180" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect x="4" y="4" width="272" height="172" rx="16" fill="#ffe4ef" stroke="#f5d08a" stroke-width="3"/>
              <path d="M6 10 L140 104 L274 10" fill="#ffd1e6" stroke="#f5d08a" stroke-width="3"/>
              <circle cx="140" cy="104" r="18" fill="#fb7185" stroke="#fff" stroke-width="2.5"/>
              <path d="M140 112 C140 112 131 106 131 101 C131 98.5 133 96.5 135.5 96.5 C137.2 96.5 138.8 97.4 140 98.8 C141.2 97.4 142.8 96.5 144.5 96.5 C147 96.5 149 98.5 149 101 C149 106 140 112 140 112 Z" fill="#fff"/>
            </svg>
          </button>
        `;
      }

      const formattedBody = escapeHtml(appData.letterBody).replace(/\n/g, '<br />');

      return `
        <h2 class="text-xl sm:text-2xl font-extrabold text-pink-700 mb-3">A Message From My Heart</h2>

        <div class="relative w-full max-w-md rounded-3xl bg-[#fffdf9] border-2 border-pink-200/80 shadow-xl p-5 sm:p-6 text-left step-enter">
          <!-- Top-right cute heart badge -->
          <span class="absolute top-4 right-4 w-8 h-8 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center text-sm">
            💌
          </span>

          <p class="font-script text-2xl sm:text-3xl font-bold text-pink-600 mb-2">
            Dear ${escapeHtml(appData.recipientName)},
          </p>

          <p class="text-sm sm:text-[15px] leading-relaxed text-pink-900/90 pr-4">
            ${formattedBody}
          </p>

          <!-- Cute Corner Bear Accent -->
          <div class="flex items-end justify-between mt-4 pt-2 border-t border-pink-100">
            <button
              type="button"
              onclick="envelopeOpened = false; renderCurrentStep();"
              class="text-xs font-semibold text-pink-400 hover:text-pink-600 transition"
            >
              &larr; Fold Envelope
            </button>

            <svg class="w-14 h-14 shrink-0" viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
              <circle cx="24" cy="24" r="9" fill="#c68b59"/>
              <circle cx="56" cy="24" r="9" fill="#c68b59"/>
              <circle cx="40" cy="42" r="20" fill="#d49a6a"/>
              <circle cx="33" cy="40" r="2.5" fill="#3b2314"/>
              <circle cx="47" cy="40" r="2.5" fill="#3b2314"/>
              <ellipse cx="40" cy="45" rx="6" ry="4.5" fill="#f7d9be"/>
              <circle cx="40" cy="44" r="2" fill="#3b2314"/>
              <path d="M56 58 C56 58 48 53 48 49 C48 47 49.6 45.5 51.5 45.5 C52.8 45.5 54 46.2 56 47.5 C58 46.2 59.2 45.5 60.5 45.5 C62.4 45.5 64 47 64 49 C64 53 56 58 56 58 Z" fill="#fb7185"/>
            </svg>
          </div>
        </div>

        <button
          type="button"
          onclick="playChime(659.25, 0.18, 'triangle'); goToStep(8);"
          class="mt-5 px-8 py-3 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold shadow-lg shadow-pink-300/60 transition transform hover:scale-105 active:scale-95"
        >
          One Last Thing &rarr;
        </button>
      `;
    }

    function openLetterEnvelope() {
      playChime(659.25, 0.2, 'triangle');
      envelopeOpened = true;
      renderCurrentStep();
    }

    /**
     * =========================================================================
     * STEP 8: ONE LAST THING... TAP THE GIFT & FINAL COUPLE CARD
     * =========================================================================
     */
    function buildFinalGiftStepHtml() {
      if (!giftOpened) {
        return `
          <h2 class="font-script text-4xl sm:text-5xl font-bold text-pink-600 mb-2">One Last Thing...</h2>
          <p class="text-sm text-pink-500 font-medium mb-6">Tap the gift</p>

          <button
            type="button"
            onclick="openFinalGift()"
            aria-label="Open final birthday gift"
            class="relative w-36 h-36 sm:w-40 sm:h-40 rounded-3xl bg-gradient-to-br from-pink-100 to-purple-100 border-2 border-pink-200 shadow-xl gift-bounce flex items-center justify-center cursor-pointer"
          >
            <!-- Notification Badge -->
            <span class=" -top-2 -right-2 absolute w-7 h-7 rounded-full bg-rose-500 text-white text-xs font-extrabold flex items-center justify-center shadow-md">
              1
            </span>

            <!-- Gift Box SVG -->
            <svg class="w-24 h-24" viewBox="0 0 110 110" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M55 34 C44 20 30 26 36 36 C40 41 55 34 55 34 Z" fill="#f472b6"/>
              <path d="M55 34 C66 20 80 26 74 36 C70 41 55 34 55 34 Z" fill="#ec4899"/>
              <rect x="18" y="34" width="74" height="16" rx="6" fill="#ff85b3" stroke="#fff" stroke-width="2"/>
              <rect x="24" y="50" width="62" height="44" rx="8" fill="#fbcfe8" stroke="#fff" stroke-width="2"/>
              <rect x="50" y="34" width="10" height="60" fill="#ec4899"/>
            </svg>
          </button>
        `;
      }

      return `
        <div class="w-full max-w-md rounded-3xl bg-white/95 border border-pink-200 p-5 sm:p-6 shadow-xl step-enter">
          <!-- Cute Couple Characters SVG -->
          <div class="w-48 h-36 mx-auto mb-2">
            <svg class="w-full h-full" viewBox="0 0 220 150" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Left Character (Bunny/Friend) -->
              <ellipse cx="68" cy="36" rx="7" ry="18" fill="#ffffff" stroke="#f9a8d4" stroke-width="2.5"/>
              <ellipse cx="86" cy="36" rx="7" ry="18" fill="#ffffff" stroke="#f9a8d4" stroke-width="2.5"/>
              <circle cx="77" cy="66" r="22" fill="#ffffff" stroke="#f9a8d4" stroke-width="2.5"/>
              <circle cx="70" cy="64" r="2.8" fill="#4a2338"/>
              <circle cx="84" cy="64" r="2.8" fill="#4a2338"/>
              <path d="M73 71 Q77 75 81 71" stroke="#fb7185" stroke-width="2" stroke-linecap="round"/>
              <path d="M55 90 Q77 84 99 90 L103 132 L51 132 Z" fill="#ffd6e7"/>
              <!-- Little flower held -->
              <circle cx="104" cy="96" r="7" fill="#fb7185"/>
              <circle cx="104" cy="96" r="3" fill="#fde047"/>

              <!-- Right Character (Brown Bear) -->
              <circle cx="128" cy="48" r="9" fill="#a47148"/>
              <circle cx="162" cy="48" r="9" fill="#a47148"/>
              <circle cx="145" cy="66" r="22" fill="#b07d56"/>
              <circle cx="138" cy="64" r="2.8" fill="#2d1a10"/>
              <circle cx="152" cy="64" r="2.8" fill="#2d1a10"/>
              <ellipse cx="145" cy="70" rx="6" ry="4.5" fill="#edd0b4"/>
              <circle cx="145" cy="69" r="2" fill="#2d1a10"/>
              <path d="M123 90 Q145 84 167 90 L171 132 L119 132 Z" fill="#b07d56"/>
              <!-- Gift held -->
              <rect x="112" y="92" width="22" height="20" rx="4" fill="#fde047" stroke="#f59e0b" stroke-width="2"/>
            </svg>
          </div>

          <h2 class="font-script text-3xl sm:text-4xl font-bold text-pink-600">
            ${escapeHtml(appData.finalTitle)} 💖
          </h2>
          <p class="text-sm sm:text-base font-semibold text-pink-800 mt-1 mb-5">
            ${escapeHtml(appData.finalSubtitle)}
          </p>

          <div class="flex flex-wrap items-center justify-center gap-3">
            <button
              type="button"
              onclick="replayExperience()"
              class="px-5 py-2.5 rounded-full bg-pink-100 hover:bg-pink-200 text-pink-700 font-bold text-sm transition active:scale-95"
            >
              ↻ Replay
            </button>

            <button
              type="button"
              onclick="openCustomizeModal()"
              class="px-5 py-2.5 rounded-full bg-gradient-to-r from-pink-500 to-rose-400 hover:from-pink-600 hover:to-rose-500 text-white font-bold text-sm shadow-md transition active:scale-95"
            >
              ✨ Customize Yours
            </button>
          </div>
        </div>
      `;
    }

    function openFinalGift() {
      giftOpened = true;
      playChime(783.99, 0.25, 'triangle');
      launchConfetti(85);
      renderCurrentStep();
    }

    function replayExperience() {
      playChime(523.25, 0.16, 'sine');
      enteredPin = '';
      poppedIndices.clear();
      noDodgeCount = 0;
      candleBlown = false;
      wishOverlayActive = false;
      currentCardIndex = 0;
      envelopeOpened = false;
      giftOpened = false;
      goToStep(2);
      showToast('Replaying surprise ✨');
    }

    /**
     * =========================================================================
     * CUSTOMIZE MODAL LOGIC
     * =========================================================================
     */
    function openCustomizeModal() {
      const modal = document.getElementById('customizeModal');
      if (!modal) return;

      document.getElementById('inputRecipientName').value = appData.recipientName;
      document.getElementById('inputPasscode').value = appData.passcode;
      document.getElementById('inputPasscodeHint').value = appData.passcodeHint;
      document.getElementById('inputBalloonWords').value = appData.balloonWords.join(', ');
      document.getElementById('inputLetterBody').value = appData.letterBody;
      document.getElementById('inputFinalTitle').value = appData.finalTitle;
      document.getElementById('inputFinalSubtitle').value = appData.finalSubtitle;

      renderModalPhotoList();
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeCustomizeModal() {
      const modal = document.getElementById('customizeModal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderModalPhotoList() {
      const list = document.getElementById('modalPhotoList');
      if (!list) return;

      list.innerHTML = appData.memories
        .map(
          (m, i) => `
          <div class="relative w-16 h-16 rounded-xl overflow-hidden border border-pink-200 bg-white shadow-sm">
            <img
              src="${escapeAttr(m.image)}"
              alt="Memory ${i + 1}"
              onerror="this.onerror=null; this.src='${escapeAttr(m.fallback)}';"
              class="w-full h-full object-cover"
            />
            ${
              appData.memories.length > 1
                ? `<button
                    type="button"
                    onclick="removeMemoryAt(${i})"
                    class="absolute top-0.5 right-0.5 w-5 h-5 rounded-full bg-rose-500 text-white text-[10px] font-bold flex items-center justify-center"
                    title="Remove photo"
                  >✕</button>`
                : ''
            }
          </div>
        `
        )
        .join('');
    }

    function removeMemoryAt(idx) {
      if (appData.memories.length <= 1) return;
      appData.memories.splice(idx, 1);
      currentCardIndex = 0;
      renderModalPhotoList();
    }

    function handleModalPhotoUpload(event) {
      const files = Array.from(event.target.files || []);
      if (files.length === 0) return;
      addImageFilesToMemories(files);
      event.target.value = '';
    }

    function resetDefaults() {
      appData = structuredCloneSafe(DEFAULT_STATE);
      currentCardIndex = 0;
      saveData();
      openCustomizeModal();
      renderCurrentStep();
      showToast('Restored default birthday template');
    }

    document.getElementById('customizeForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const nameVal = document.getElementById('inputRecipientName').value.trim() || DEFAULT_STATE.recipientName;
      const pinRaw = document.getElementById('inputPasscode').value.replace(/\D/g, '').slice(0, 4);
      const pinVal = pinRaw.length === 4 ? pinRaw : DEFAULT_STATE.passcode;
      const hintVal = document.getElementById('inputPasscodeHint').value.trim() || DEFAULT_STATE.passcodeHint;

      const wordsSplit = document
        .getElementById('inputBalloonWords')
        .value.split(',')
        .map((w) => w.trim())
        .filter(Boolean);

      const balloonWords = [0, 1, 2, 3].map((i) => wordsSplit[i] || DEFAULT_STATE.balloonWords[i]);

      appData.recipientName = nameVal;
      appData.passcode = pinVal;
      appData.passcodeHint = hintVal;
      appData.balloonWords = balloonWords;
      appData.letterBody = document.getElementById('inputLetterBody').value.trim() || DEFAULT_STATE.letterBody;
      appData.finalTitle = document.getElementById('inputFinalTitle').value.trim() || DEFAULT_STATE.finalTitle;
      appData.finalSubtitle = document.getElementById('inputFinalSubtitle').value.trim() || DEFAULT_STATE.finalSubtitle;

      saveData();
      closeCustomizeModal();
      renderCurrentStep();
      showToast('Customization saved ✨');
    });

    /**
     * =========================================================================
     * SECURITY & ESCAPE HELPERS
     * =========================================================================
     */
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function escapeAttr(str) {
      return escapeHtml(str);
    }

    /**
     * =========================================================================
     * INITIALIZATION
     * =========================================================================
     */
    window.addEventListener('DOMContentLoaded', () => {
      initAmbientHearts();
      renderStepIndicator();
      renderCurrentStep();
    });
  </script>
</body>
</html>
```
