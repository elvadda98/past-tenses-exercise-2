<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Controlled Production – Past Tenses</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Epilogue:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg: #0f0e0c;
  --surface: #1a1916;
  --card: #222018;
  --border: #2e2c27;
  --text: #f0ead8;
  --muted: #8a8070;
  --accent: #c9a84c;
  --accent-dim: #3a2e10;
  --green: #4caf7d;
  --green-dim: #0e2e1a;
  --red: #e05c5c;
  --red-dim: #2e0e0e;
  --blue: #5c9fe0;
  --blue-dim: #0e1e2e;
  --section1: #c9a84c;
  --section2: #7dbfcf;
  --section3: #b07dd4;
}

body {
  font-family: 'Epilogue', system-ui, sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  font-size: 15px;
  line-height: 1.7;
}

/* ── NAV TABS ── */
.tab-bar {
  display: flex;
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  padding: 0 1.5rem;
  gap: 0;
  position: sticky;
  top: 0;
  z-index: 10;
}
.tab {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 1rem 1.25rem 0.9rem;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--muted);
  cursor: pointer;
  border-bottom: 2px solid transparent;
  margin-bottom: -1px;
  transition: all 0.2s;
  white-space: nowrap;
}
.tab:hover { color: var(--text); }
.tab.active { color: var(--text); }
.tab[data-section="0"].active { border-color: var(--section1); color: var(--section1); }
.tab[data-section="1"].active { border-color: var(--section2); color: var(--section2); }
.tab[data-section="2"].active { border-color: var(--section3); color: var(--section3); }
.tab-num {
  width: 20px; height: 20px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 10px; font-weight: 500;
  background: var(--border); color: var(--muted);
  flex-shrink: 0; transition: all 0.2s;
}
.tab[data-section="0"].active .tab-num { background: var(--accent-dim); color: var(--section1); }
.tab[data-section="1"].active .tab-num { background: var(--blue-dim); color: var(--section2); }
.tab[data-section="2"].active .tab-num { background: #1e0e2e; color: var(--section3); }

/* ── SECTIONS ── */
.section { display: none; padding: 2rem 1.5rem 4rem; max-width: 700px; margin: 0 auto; }
.section.active { display: block; }

.section-header { margin-bottom: 2rem; }
.section-tag {
  display: inline-block;
  font-size: 10px; font-weight: 500; letter-spacing: 0.1em;
  text-transform: uppercase; padding: 3px 10px;
  border-radius: 20px; margin-bottom: 0.75rem;
}
.s0 .section-tag { background: var(--accent-dim); color: var(--section1); }
.s1 .section-tag { background: var(--blue-dim); color: var(--section2); }
.s2 .section-tag { background: #1e0e2e; color: var(--section3); }

.section-header h2 {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.65rem; font-weight: 700;
  line-height: 1.2; margin-bottom: 0.4rem;
}
.section-header p { font-size: 0.88rem; color: var(--muted); font-style: italic; }

/* ── SCORE BAR ── */
.score-row {
  display: flex; align-items: center; gap: 10px;
  margin-bottom: 1.5rem; font-size: 12px; color: var(--muted);
}
.score-val { font-size: 13px; font-weight: 500; color: var(--text); }
.reset-btn {
  margin-left: auto; font-size: 11px; padding: 4px 12px;
  border-radius: 20px; border: 1px solid var(--border);
  background: transparent; color: var(--muted); cursor: pointer;
  font-family: 'Epilogue', system-ui, sans-serif;
  transition: all 0.15s;
}
.reset-btn:hover { border-color: var(--muted); color: var(--text); }

/* ── EXERCISE CARD ── */
.ex-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 1.4rem 1.6rem;
  margin-bottom: 1rem;
  transition: border-color 0.2s;
}
.ex-card.correct-card { border-color: var(--green); }
.ex-card.wrong-card { border-color: var(--red); }

.ex-num { font-size: 10px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase; color: var(--muted); margin-bottom: 0.6rem; }
.ex-sentence {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1.05rem; line-height: 1.7;
  margin-bottom: 1rem; color: var(--text);
}
.ex-sentence em { font-style: normal; color: var(--accent); font-weight: 400; }

/* gap fill input */
.gap-wrap { display: inline-flex; align-items: center; }
.gap-input {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1rem;
  background: transparent;
  border: none;
  border-bottom: 1.5px solid var(--accent);
  color: var(--accent);
  padding: 0 4px 1px;
  width: 150px;
  outline: none;
  text-align: center;
  transition: border-color 0.2s;
}
.gap-input::placeholder { color: var(--accent-dim); font-style: italic; font-size: 0.85rem; }
.verb-cue { font-family: 'Epilogue', system-ui, sans-serif; font-size: 0.82rem; color: var(--muted); font-style: italic; white-space: nowrap; }
.gap-input:focus { border-color: var(--text); color: var(--text); }
.gap-input.correct-input { border-color: var(--green); color: var(--green); }
.gap-input.wrong-input { border-color: var(--red); color: var(--red); }
.gap-input:disabled { opacity: 0.9; }

/* error correction textarea */
.err-input {
  width: 100%;
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 4px;
  color: var(--text);
  padding: 0.6rem 0.8rem;
  resize: none;
  outline: none;
  line-height: 1.6;
  transition: border-color 0.2s;
  min-height: 52px;
}
.err-input:focus { border-color: var(--muted); }
.err-input.correct-input { border-color: var(--green); }
.err-input.wrong-input { border-color: var(--red); }
.err-input:disabled { opacity: 0.9; }

/* transformation */
.trans-prompt {
  font-size: 0.82rem; color: var(--muted); margin-bottom: 0.5rem;
  font-style: italic;
}
.trans-input {
  width: 100%;
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 1rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 4px;
  color: var(--text);
  padding: 0.6rem 0.8rem;
  resize: none;
  outline: none;
  line-height: 1.6;
  transition: border-color 0.2s;
  min-height: 52px;
}
.trans-input:focus { border-color: var(--muted); }
.trans-input.correct-input { border-color: var(--green); }
.trans-input.wrong-input { border-color: var(--red); }
.trans-input:disabled { opacity: 0.9; }

/* check button */
.check-btn {
  margin-top: 0.85rem;
  font-size: 12px; font-weight: 500;
  padding: 7px 18px; border-radius: 20px;
  border: 1px solid var(--border);
  background: transparent; color: var(--muted);
  cursor: pointer; font-family: 'Epilogue', system-ui, sans-serif;
  letter-spacing: 0.03em;
  transition: all 0.15s;
}
.check-btn:hover { border-color: var(--accent); color: var(--accent); }
.check-btn:disabled { opacity: 0.4; cursor: default; }

/* feedback */
.feedback-block {
  margin-top: 0.85rem;
  padding: 0.75rem 0.9rem;
  border-radius: 4px;
  font-size: 13px;
  line-height: 1.6;
  display: none;
}
.feedback-block.show { display: block; }
.feedback-block.fb-ok { background: var(--green-dim); color: var(--green); border-left: 2px solid var(--green); }
.feedback-block.fb-err { background: var(--red-dim); color: #f0a0a0; border-left: 2px solid var(--red); }
.feedback-block strong { font-weight: 500; color: var(--text); }
.answer-reveal { margin-top: 0.4rem; font-size: 12px; opacity: 0.8; }

/* summary */
.summary {
  margin-top: 2rem;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 2rem;
  text-align: center;
  display: none;
}
.summary.show { display: block; }
.summary-score {
  font-family: 'Playfair Display', Georgia, serif;
  font-size: 3rem; font-weight: 700;
  margin-bottom: 0.4rem;
}
.s0 .summary-score { color: var(--section1); }
.s1 .summary-score { color: var(--section2); }
.s2 .summary-score { color: var(--section3); }
.summary-msg { font-size: 0.9rem; color: var(--muted); font-style: italic; margin-bottom: 1.25rem; }
.sum-restart {
  font-size: 12px; padding: 8px 22px; border-radius: 20px;
  border: 1px solid var(--border); background: transparent;
  color: var(--muted); cursor: pointer; font-family: 'Epilogue', system-ui, sans-serif;
  transition: all 0.15s;
}
.sum-restart:hover { border-color: var(--muted); color: var(--text); }
</style>
</head>
<body>

<div class="tab-bar">
  <div class="tab active" data-section="0" onclick="showSection(0)">
    <span class="tab-num">1</span> Gap Fill
  </div>
  <div class="tab" data-section="1" onclick="showSection(1)">
    <span class="tab-num">2</span> Error Correction
  </div>
  <div class="tab" data-section="2" onclick="showSection(2)">
    <span class="tab-num">3</span> Transformation
  </div>
</div>

<!-- ══════════════ SECTION 1: GAP FILL ══════════════ -->
<div class="section s0 active" id="sec0">
  <div class="section-header">
    <span class="section-tag">Esercizio 1</span>
    <h2>Gap Fill</h2>
    <p>Completa ogni frase con la forma corretta del verbo tra parentesi.</p>
  </div>

  <div class="score-row">
    <span>Punteggio:</span>
    <span class="score-val" id="s0-score">0 / 0</span>
    <button class="reset-btn" onclick="resetSection(0)">Ricomincia</button>
  </div>

  <div id="s0-questions"></div>
  <div class="summary s0" id="s0-summary">
    <div class="summary-score" id="s0-final"></div>
    <div class="summary-msg" id="s0-msg"></div>
    <button class="sum-restart" onclick="resetSection(0)">Riprova</button>
  </div>
</div>

<!-- ══════════════ SECTION 2: ERROR CORRECTION ══════════════ -->
<div class="section s1" id="sec1">
  <div class="section-header">
    <span class="section-tag">Esercizio 2</span>
    <h2>Error Correction</h2>
    <p>Ogni frase contiene un errore. Riscrivila correttamente nel campo di testo.</p>
  </div>

  <div class="score-row">
    <span>Punteggio:</span>
    <span class="score-val" id="s1-score">0 / 0</span>
    <button class="reset-btn" onclick="resetSection(1)">Ricomincia</button>
  </div>

  <div id="s1-questions"></div>
  <div class="summary s1" id="s1-summary">
    <div class="summary-score" id="s1-final"></div>
    <div class="summary-msg" id="s1-msg"></div>
    <button class="sum-restart" onclick="resetSection(1)">Riprova</button>
  </div>
</div>

<!-- ══════════════ SECTION 3: TRANSFORMATION ══════════════ -->
<div class="section s2" id="sec2">
  <div class="section-header">
    <span class="section-tag">Esercizio 3</span>
    <h2>Sentence Transformation</h2>
    <p>Riscrivi ogni frase usando il tempo indicato. Il significato cambia — osserva come!</p>
  </div>

  <div class="score-row">
    <span>Punteggio:</span>
    <span class="score-val" id="s2-score">0 / 0</span>
    <button class="reset-btn" onclick="resetSection(2)">Ricomincia</button>
  </div>

  <div id="s2-questions"></div>
  <div class="summary s2" id="s2-summary">
    <div class="summary-score" id="s2-final"></div>
    <div class="summary-msg" id="s2-msg"></div>
    <button class="sum-restart" onclick="resetSection(2)">Riprova</button>
  </div>
</div>

<script>
// ── DATA ──────────────────────────────────────────────────────────────

const gapFills = [
  { before: "I", verb: "go", after: "to the gym yesterday afternoon.", answers: ["went"], hint: "Azione conclusa con un momento definito.", explanation: "<em>Yesterday afternoon</em> è un momento passato definito → <strong>Past Simple</strong>: <em>went</em>. In italiano: 'sono andato in palestra ieri pomeriggio'." },
  { before: "While she", verb: "cook", after: "dinner, the lights went out.", answers: ["was cooking"], hint: "Azione in corso interrotta da un evento breve.", explanation: "L'azione era in corso quando è arrivata l'interruzione → <strong>Past Continuous</strong>: <em>was cooking</em>. Con <em>while</em> l'azione di sfondo sta al Past Continuous, l'interruzione al Past Simple." },
  { before: "When we got to the station, the train", verb: "leave", after: ".", answers: ["had left"], hint: "Azione avvenuta prima di un'altra azione passata.", explanation: "Il treno è partito PRIMA del nostro arrivo → <strong>Past Perfect</strong>: <em>had left</em>. In italiano: 'il treno era già partito' (Trapassato Prossimo)." },
  { before: "They", verb: "wait", after: "for over an hour when the bus finally arrived.", answers: ["had been waiting"], hint: "Durata di un'attività prima di un momento passato.", explanation: "L'attesa durava da oltre un'ora PRIMA dell'arrivo dell'autobus → <strong>Past Perfect Continuous</strong>: <em>had been waiting</em>. Enfatizza la durata del processo." },
  { before: "She", verb: "see", verbCue: "never + to see", after: "the sea before that holiday.", answers: ["had never seen"], hint: "Esperienza mai avuta prima di un momento passato.", explanation: "Prima di quella vacanza (momento passato) non aveva mai avuto quell'esperienza → <strong>Past Perfect</strong> con <em>never</em>: <em>had never seen</em>." },
  { before: "I", verb: "have", after: "a shower when you called, so I didn't hear the phone.", answers: ["was having"], hint: "Azione in corso nel momento della chiamata.", explanation: "<em>Have a shower</em> è un'azione (fare la doccia), quindi si può usare al Continuous. Era in corso quando hai chiamato → <strong>Past Continuous</strong>: <em>was having</em>." },
  { before: "Columbus", verb: "discover", after: "America in 1492.", answers: ["discovered"], hint: "Evento storico con data precisa.", explanation: "Un evento storico concluso con una data precisa → <strong>Past Simple</strong>: <em>discovered</em>. Nessun altro tempo è possibile qui." },
  { before: "While I", verb: "drive", after: "to work, I", verb2: "see", after2: "an accident on the motorway.", answers: ["was driving","saw"], hint: "Azione di sfondo in corso vs evento breve.", explanation: "<em>Was driving</em> = azione di lunga durata in corso (Past Continuous). <em>Saw</em> = evento breve che si inserisce (Past Simple). È la combinazione più classica dei tempi passati inglesi!", mid: "", dual: true },
  { before: "By the time the police arrived, the thief", verb: "escape", verbCue: "already + to escape", after: ".", answers: ["had already escaped"], hint: "Azione conclusa prima di un limite temporale.", explanation: "Con <em>by the time</em> ('entro il momento in cui') l'azione era già conclusa → <strong>Past Perfect</strong>: <em>had already escaped</em>. In italiano: 'il ladro era già scappato'." },
  { before: "I", verb: "not + to go", after: "to the party because I was tired.", answers: ["didn't go","did not go"], hint: "Negativo del Past Simple.", explanation: "Il negativo del <strong>Past Simple</strong> usa <em>didn't + forma base</em>: <em>didn't go</em>. Mai 'didn't went': il tempo passato è già espresso da <em>did</em>." },
];

const errorCorrections = [
  { wrong: "When she arrived, we already started dinner.", correct: "When she arrived, we had already started dinner.", explanation: "La cena era già cominciata PRIMA del suo arrivo → si usa il <strong>Past Perfect</strong>: <em>we had already started</em>. In italiano: 'avevamo già cominciato'." },
  { wrong: "I was going to the cinema last night.", correct: "I went to the cinema last night.", explanation: "<em>Last night</em> è un momento definito e l'azione è conclusa → <strong>Past Simple</strong>: <em>went</em>. Il Past Continuous descrive un'azione in corso, non completata." },
  { wrong: "He didn't went to work yesterday.", correct: "He didn't go to work yesterday.", explanation: "Dopo <em>didn't</em> il verbo torna alla <strong>forma base</strong>: <em>didn't go</em>. Il tempo passato è già espresso da <em>did</em>." },
  { wrong: "While I was cooking, my brother was arriving home.", correct: "While I was cooking, my brother arrived home.", explanation: "L'arrivo di mio fratello è un <strong>evento breve</strong> che interrompe l'azione di sfondo → <strong>Past Simple</strong>: <em>arrived</em>. <em>While</em> introduce l'azione in corso, non l'interruzione." },
  { wrong: "We were waiting for two hours when the doctor finally called.", correct: "We had been waiting for two hours when the doctor finally called.", explanation: "L'attesa durava due ore PRIMA della chiamata → <strong>Past Perfect Continuous</strong>: <em>we had been waiting</em>. In italiano: 'aspettavamo da due ore'." },
  { wrong: "Did you finished your homework before dinner?", correct: "Did you finish your homework before dinner?", explanation: "Dopo <em>did</em> si usa sempre la <strong>forma base</strong>: <em>Did you finish</em>. Nella domanda il passato è già indicato da <em>did</em>." },
  { wrong: "I have seen him yesterday at the supermarket.", correct: "I saw him yesterday at the supermarket.", explanation: "<em>Yesterday</em> è un riferimento temporale preciso e concluso → <strong>Past Simple</strong>: <em>I saw</em>. Il Present Perfect non si usa mai con indicazioni di tempo passate specifiche." },
  { wrong: "The ground was wet because it rained all night.", correct: "The ground was wet because it had been raining all night.", explanation: "La pioggia è la <strong>causa precedente</strong> del terreno bagnato, con enfasi sulla durata → <strong>Past Perfect Continuous</strong>: <em>it had been raining</em>. In italiano: 'era stato a piovere tutta la notte'." },
  { wrong: "While I was studying, my sister was listening to music.", correct: "While I was studying, my sister was listening to music.", explanation: "✓ Questa frase è in realtà <strong>corretta</strong>! Due azioni parallele in corso allo stesso momento vanno entrambe al <strong>Past Continuous</strong>, spesso unite da <em>while</em>.", isAlreadyCorrect: true },
  { wrong: "He was knowing the answer immediately.", correct: "He knew the answer immediately.", explanation: "<strong>Know</strong> è un verbo di stato e non si usa mai al Continuous, nemmeno al passato. → <strong>Past Simple</strong>: <em>He knew</em>." },
];

const transformations = [
  {
    original: "I was cooking dinner.",
    prompt: "Trasforma in Past Simple → il focus cambia.",
    answers: ["i cooked dinner"],
    model: "I cooked dinner.",
    explanation: "<strong>Was cooking</strong> = azione in corso, come sfondo o scene di un momento passato. <strong>Cooked</strong> = azione conclusa, vista come fatto compiuto. La scena diventa un evento finito."
  },
  {
    original: "I read that book.",
    prompt: "Trasforma in Past Perfect (aggiungendo: '...before I saw the film').",
    answers: ["i had read that book before i saw the film", "i had read that book"],
    model: "I had read that book before I saw the film.",
    explanation: "<strong>Had read</strong> (Past Perfect) = lettura avvenuta <strong>prima</strong> di un altro evento passato (ho visto il film). In italiano: 'avevo già letto quel libro'. Il Past Perfect serve a ordinare due eventi passati."
  },
  {
    original: "The children were playing in the garden when it started to rain.",
    prompt: "Trasforma l'azione di sfondo in Past Perfect Continuous → cosa cambia?",
    answers: ["the children had been playing in the garden when it started to rain"],
    model: "The children had been playing in the garden when it started to rain.",
    explanation: "<strong>Were playing</strong> = giocavano quando è iniziata la pioggia (in quel momento). <strong>Had been playing</strong> = avevano giocato a lungo PRIMA che iniziasse la pioggia (magari erano già rientrati). L'enfasi si sposta sulla durata precedente."
  },
  {
    original: "The phone rang. I was having a shower.",
    prompt: "Unisci le due frasi in una sola, usando 'while'.",
    answers: ["while i was having a shower the phone rang", "the phone rang while i was having a shower"],
    model: "While I was having a shower, the phone rang.",
    explanation: "Azione di sfondo in corso (was having a shower, Past Continuous) + interruzione breve (rang, Past Simple). Con <em>while</em> si introduce l'azione in corso; con <em>when</em> l'evento che interrompe."
  },
  {
    original: "After she finished work, she went home.",
    prompt: "Trasforma il primo verbo in Past Perfect.",
    answers: ["after she had finished work she went home", "after she had finished work she had gone home"],
    model: "After she had finished work, she went home.",
    explanation: "Con <em>after</em> il Past Perfect è <strong>facoltativo</strong> (l'ordine è già chiaro), ma <em>had finished</em> rende la sequenza più esplicita e formale. Attenzione: solo il primo verbo cambia, 'went home' resta al Past Simple."
  },
  {
    original: "She was tired.",
    prompt: "Aggiungi la causa con il Past Perfect Continuous (verbo: work, all day).",
    answers: ["she was tired because she had been working all day"],
    model: "She was tired because she had been working all day.",
    explanation: "La stanchezza passata è l'effetto di un'attività durata tutto il giorno <strong>prima</strong> di quel momento → <strong>Past Perfect Continuous</strong>: <em>she had been working all day</em>. Causa + enfasi sulla durata."
  },
  {
    original: "They had been waiting for an hour.",
    prompt: "Trasforma in Past Perfect semplice → cosa si perde?",
    answers: ["they had waited for an hour", "they had been waiting for an hour"],
    model: "They had waited for an hour.",
    explanation: "<strong>Had been waiting</strong> = enfasi sulla durata e sul processo ('un'ora intera ad aspettare!'). <strong>Had waited</strong> = il fatto neutro di aver aspettato. La versione Continuous è più espressiva ed emotiva."
  },
  {
    original: "We were watching a film.",
    prompt: "Trasforma in Past Simple → la scena cambia.",
    answers: ["we watched a film"],
    model: "We watched a film.",
    explanation: "<strong>Were watching</strong> = azione in corso in un momento passato (magari interrotta o di sfondo). <strong>Watched</strong> = azione compiuta e conclusa. La scena passa dal 'mentre' al 'fatto'."
  },
];

// ── STATE ──
const state = [
  { scores: new Array(gapFills.length).fill(null), answered: 0, correct: 0 },
  { scores: new Array(errorCorrections.length).fill(null), answered: 0, correct: 0 },
  { scores: new Array(transformations.length).fill(null), answered: 0, correct: 0 },
];

// ── HELPERS ──
function normalize(str) {
  return str.toLowerCase().replace(/['']/g, "'").replace(/[^a-z0-9'\s]/g, '').replace(/\s+/g, ' ').trim();
}

function updateScoreDisplay(sec) {
  const s = state[sec];
  document.getElementById('s' + sec + '-score').textContent = s.correct + ' / ' + s.answered;
}

function checkSummary(sec, total) {
  const s = state[sec];
  if (s.answered === total) {
    const el = document.getElementById('s' + sec + '-summary');
    el.classList.add('show');
    document.getElementById('s' + sec + '-final').textContent = s.correct + ' / ' + total;
    const pct = s.correct / total;
    let msg = pct >= 0.9 ? 'Eccellente! Padronanza quasi perfetta.' :
              pct >= 0.7 ? 'Molto bene! Rileggi le spiegazioni degli errori.' :
              pct >= 0.5 ? 'Buon lavoro. Riprova dopo aver riletto le regole.' :
                           'Continua a studiare — rileggi le spiegazioni con attenzione.';
    document.getElementById('s' + sec + '-msg').textContent = msg;
  }
}

// ── TAB SWITCHING ──
function showSection(n) {
  document.querySelectorAll('.tab').forEach(t => t.classList.toggle('active', +t.dataset.section === n));
  document.querySelectorAll('.section').forEach((s, i) => s.classList.toggle('active', i === n));
}

// ── SECTION 0: GAP FILL ──
function buildGapFills() {
  const container = document.getElementById('s0-questions');
  container.innerHTML = '';
  gapFills.forEach((q, i) => {
    const card = document.createElement('div');
    card.className = 'ex-card';
    card.id = 'g' + i;

    let sentenceHTML = '';
    if (q.dual) {
      sentenceHTML = `<span class="ex-sentence">${q.before} <span class="gap-wrap"><input class="gap-input" id="gi${i}a" autocomplete="off"></span> <span class="verb-cue">(to ${q.verb})</span> ${q.after}${q.mid ? ' ' + q.mid : ''} <span class="gap-wrap"><input class="gap-input" id="gi${i}b" autocomplete="off"></span> <span class="verb-cue">(to ${q.verb2})</span> ${q.after2}</span>`;
    } else {
      const cue = q.verbCue ? q.verbCue : 'to ' + q.verb;
      sentenceHTML = `<span class="ex-sentence">${q.before} <span class="gap-wrap"><input class="gap-input" id="gi${i}" autocomplete="off"></span> <span class="verb-cue">(${cue})</span> ${q.after}</span>`;
    }

    card.innerHTML = `
      <div class="ex-num">Domanda ${i + 1} · <em style="font-style:italic;color:var(--muted)">${q.hint}</em></div>
      ${sentenceHTML}
      <button class="check-btn" onclick="checkGap(${i})">Verifica →</button>
      <div class="feedback-block" id="gf${i}"></div>
    `;
    container.appendChild(card);
  });
}

function checkGap(i) {
  if (state[0].scores[i] !== null) return;
  const q = gapFills[i];
  let isCorrect = false;

  if (q.dual) {
    const va = normalize(document.getElementById('gi' + i + 'a').value);
    const vb = normalize(document.getElementById('gi' + i + 'b').value);
    const okA = normalize(q.answers[0]) === va;
    const okB = normalize(q.answers[1]) === vb;
    isCorrect = okA && okB;
    ['a', 'b'].forEach((l, idx) => {
      const inp = document.getElementById('gi' + i + l);
      inp.disabled = true;
      inp.classList.add(idx === 0 ? (okA ? 'correct-input' : 'wrong-input') : (okB ? 'correct-input' : 'wrong-input'));
    });
  } else {
    const val = normalize(document.getElementById('gi' + i).value);
    isCorrect = q.answers.some(a => normalize(a) === val);
    const inp = document.getElementById('gi' + i);
    inp.disabled = true;
    inp.classList.add(isCorrect ? 'correct-input' : 'wrong-input');
  }

  const card = document.getElementById('g' + i);
  card.classList.add(isCorrect ? 'correct-card' : 'wrong-card');
  card.querySelector('.check-btn').disabled = true;

  const fb = document.getElementById('gf' + i);
  fb.className = 'feedback-block show ' + (isCorrect ? 'fb-ok' : 'fb-err');
  fb.innerHTML = (isCorrect ? '✓ Corretto! ' : '✗ Non esatto. ') + q.explanation +
    (!isCorrect ? `<div class="answer-reveal">Risposta: <strong>${q.answers[0]}</strong>${q.dual ? ' / <strong>' + q.answers[1] + '</strong>' : ''}</div>` : '');

  state[0].scores[i] = isCorrect ? 1 : 0;
  state[0].answered++;
  if (isCorrect) state[0].correct++;
  updateScoreDisplay(0);
  checkSummary(0, gapFills.length);
}

// ── SECTION 1: ERROR CORRECTION ──
function buildErrors() {
  const container = document.getElementById('s1-questions');
  container.innerHTML = '';
  errorCorrections.forEach((q, i) => {
    const card = document.createElement('div');
    card.className = 'ex-card';
    card.id = 'e' + i;
    card.innerHTML = `
      <div class="ex-num">Domanda ${i + 1} · Trova e correggi l'errore</div>
      <div class="ex-sentence" style="margin-bottom:0.6rem;color:var(--red);text-decoration:line-through var(--red) 1px;">${q.wrong}</div>
      <textarea class="err-input" id="ei${i}" rows="2" placeholder="Scrivi la frase corretta qui…"></textarea>
      <button class="check-btn" onclick="checkError(${i})">Verifica →</button>
      <div class="feedback-block" id="ef${i}"></div>
    `;
    container.appendChild(card);
  });
}

function checkError(i) {
  if (state[1].scores[i] !== null) return;
  const q = errorCorrections[i];
  const val = normalize(document.getElementById('ei' + i).value);
  const isCorrect = normalize(q.correct) === val || q.isAlreadyCorrect;

  const inp = document.getElementById('ei' + i);
  inp.disabled = true;
  inp.classList.add(isCorrect ? 'correct-input' : 'wrong-input');

  const card = document.getElementById('e' + i);
  card.classList.add(isCorrect ? 'correct-card' : 'wrong-card');
  card.querySelector('.check-btn').disabled = true;

  const fb = document.getElementById('ef' + i);
  fb.className = 'feedback-block show ' + (isCorrect ? 'fb-ok' : 'fb-err');
  fb.innerHTML = (isCorrect ? '✓ Corretto! ' : '✗ Non esatto. ') + q.explanation +
    (!isCorrect ? `<div class="answer-reveal">Risposta corretta: <strong>${q.correct}</strong></div>` : '');

  state[1].scores[i] = isCorrect ? 1 : 0;
  state[1].answered++;
  if (isCorrect) state[1].correct++;
  updateScoreDisplay(1);
  checkSummary(1, errorCorrections.length);
}

// ── SECTION 2: TRANSFORMATION ──
function buildTransformations() {
  const container = document.getElementById('s2-questions');
  container.innerHTML = '';
  transformations.forEach((q, i) => {
    const card = document.createElement('div');
    card.className = 'ex-card';
    card.id = 't' + i;
    card.innerHTML = `
      <div class="ex-num">Domanda ${i + 1}</div>
      <div class="ex-sentence" style="margin-bottom:0.6rem;">${q.original}</div>
      <div class="trans-prompt">${q.prompt}</div>
      <textarea class="trans-input" id="ti${i}" rows="2" placeholder="Scrivi la nuova frase qui…"></textarea>
      <button class="check-btn" onclick="checkTrans(${i})">Verifica →</button>
      <div class="feedback-block" id="tf${i}"></div>
    `;
    container.appendChild(card);
  });
}

function checkTrans(i) {
  if (state[2].scores[i] !== null) return;
  const q = transformations[i];
  const val = normalize(document.getElementById('ti' + i).value);
  const isCorrect = q.answers.some(a => normalize(a) === val);

  const inp = document.getElementById('ti' + i);
  inp.disabled = true;
  inp.classList.add(isCorrect ? 'correct-input' : 'wrong-input');

  const card = document.getElementById('t' + i);
  card.classList.add(isCorrect ? 'correct-card' : 'wrong-card');
  card.querySelector('.check-btn').disabled = true;

  const fb = document.getElementById('tf' + i);
  fb.className = 'feedback-block show ' + (isCorrect ? 'fb-ok' : 'fb-err');
  fb.innerHTML = (isCorrect ? '✓ Corretto! ' : '✗ Non esatto. ') + q.explanation +
    (!isCorrect ? `<div class="answer-reveal">Modello: <strong>${q.model}</strong></div>` : '');

  state[2].scores[i] = isCorrect ? 1 : 0;
  state[2].answered++;
  if (isCorrect) state[2].correct++;
  updateScoreDisplay(2);
  checkSummary(2, transformations.length);
}

// ── RESET ──
function resetSection(sec) {
  state[sec] = {
    scores: new Array([gapFills, errorCorrections, transformations][sec].length).fill(null),
    answered: 0, correct: 0
  };
  document.getElementById('s' + sec + '-summary').classList.remove('show');
  updateScoreDisplay(sec);
  [buildGapFills, buildErrors, buildTransformations][sec]();
}

// ── INIT ──
buildGapFills();
buildErrors();
buildTransformations();
</script>
</body>
</html>
