<script>
  import { onMount } from 'svelte';
  import Story from '#lib/components/Story.svelte';
  import seeds from '#lib/data/flashcards-seeds.json';

  const KEY = 'flashcards.v1';
  const DAY = 864e5;
  const MIN = 60000;
  const LEARN_AHEAD = 20 * MIN; // learning cards due soon can be studied early

  // Anki-style learning steps (minutes), graduation intervals (days), and SM-2 ease bounds
  const LEARN_STEPS = [1, 10];
  const RELEARN_STEPS = [10];
  const GRADUATING_INTERVAL = 1;
  const EASY_INTERVAL = 4;
  const MIN_EASE = 1.3;
  const MAX_EASE = 3;
  const EASY_BONUS = 1.3;
  const SRS_VERSION = 2;

  let decks = $state([]);
  let settings = $state({ newPerDay: 50, newDay: '', newCount: 0, srsVersion: SRS_VERSION, seeds: [] });
  let hydrated = $state(false);
  let now = $state(Date.now());

  let view = $state('sets'); // sets | deck | study
  let deckId = $state(null);
  let queue = $state([]);
  let flipped = $state(false);
  let reviewed = $state(0);

  let front = $state('');
  let back = $state('');
  let bulk = $state('');
  let bulkMsg = $state('');

  let deck = $derived(decks.find((d) => d.id === deckId));
  let card = $derived.by(() => {
    if (!deck) return null;
    for (const id of queue) {
      const c = deck.cards.find((x) => x.id === id);
      if (c && !c.memorized && (c.stage === 'new' || isAvailable(c, now))) return c;
    }
    return null;
  });
  let nextDue = $derived.by(() => {
    if (deck && !card && queue.length) {
      const due = queue.reduce((min, id) => {
        const c = deck.cards.find((x) => x.id === id);
        const at = c && !c.memorized ? readyAt(c) : Infinity;
        return at < min ? at : min;
      }, Infinity);
      if (Number.isFinite(due)) return due;
    }
    return null;
  });
  let toReviewCount = $derived(deck ? toStudyCards(deck).length : 0);
  let newCount = $derived(deck ? newAllowance(deck) : 0);
  let toStudyCount = $derived(toReviewCount + newCount);
  let completedCount = $derived(deck ? completedCards(deck) : 0);

  const uid = () => globalThis.crypto?.randomUUID?.() ?? Math.random().toString(36).slice(2, 10);

  const num = (v, fallback = 0) => {
    const n = Number(v);
    return Number.isFinite(n) ? n : fallback;
  };

  function blankCard(f = '', b = '') {
    return {
      id: uid(),
      front: f,
      back: b,
      ease: 2.5,
      interval: 0,
      due: 0,
      reps: 0,
      lapses: 0,
      memorized: false,
      stage: 'new', // new | learn | relearn | review
      step: 0
    };
  }

  function normalize(c) {
    const out = { ...blankCard(c.front ?? '', c.back ?? ''), ...c };
    const reps = Math.max(0, Math.floor(num(out.reps)));
    const interval = Math.max(0, num(out.interval));
    const due = num(out.due);
    const lapses = Math.max(0, Math.floor(num(out.lapses)));
    const ease = Math.min(MAX_EASE, Math.max(MIN_EASE, num(out.ease, 2.5)));
    out.front = String(out.front ?? '');
    out.back = String(out.back ?? '');
    out.reps = reps;
    out.interval = interval;
    out.due = due;
    out.lapses = lapses;
    out.ease = ease;
    out.memorized = Boolean(out.memorized);

    const hasStage = ['new', 'learn', 'relearn', 'review'].includes(c.stage);
    const hasProgress = reps > 0 || interval > 0 || due > 0 || lapses > 0;

    if (!hasStage) {
      // Cards saved before learning stages existed keep their review progress.
      if (reps > 0) out.stage = 'review';
      else if (lapses > 0 && due > 0) out.stage = 'relearn';
      else out.stage = 'new';
    } else if (out.stage === 'new' && hasProgress) {
      // The first SRS build mislabeled previously-studied cards as "new".
      if (reps > 0) out.stage = 'review';
      else if (lapses > 0 && due > 0) out.stage = 'relearn';
      else out.stage = 'review';
    }

    out.step = Math.max(0, Math.floor(num(out.step)));
    if (out.stage === 'new') {
      out.step = 0;
      out.interval = 0;
      out.due = 0;
      out.reps = 0;
      out.lapses = 0;
    } else if (out.stage === 'review') {
      out.step = 0;
      // Reviews are scheduled by day, not by the time of day they were answered.
      if (out.due > 0) out.due = dayStart(out.due);
    } else if (out.stage === 'learn') {
      out.step = Math.min(out.step, LEARN_STEPS.length - 1);
    } else if (out.stage === 'relearn') {
      out.step = Math.min(out.step, RELEARN_STEPS.length - 1);
    }
    return out;
  }

  function isNew(c) {
    return !c.memorized && c.stage === 'new';
  }

  function isLearning(c) {
    return c.stage === 'learn' || c.stage === 'relearn';
  }

  // Start of the local calendar day: reviews are due by day and new words/day
  // resets at midnight, so cards learned today come due at the start of tomorrow.
  function dayStart(t = Date.now()) {
    const d = new Date(t);
    d.setHours(0, 0, 0, 0);
    return d.getTime();
  }

  // Due timestamp for a review interval in days, at the start of its due day.
  function dueDay(t, days) {
    const d = new Date(dayStart(t));
    d.setDate(d.getDate() + Math.max(1, Math.round(days)));
    return d.getTime();
  }

  function dayKey(t = Date.now()) {
    const d = new Date(dayStart(t));
    return `${d.getFullYear()}-${d.getMonth() + 1}-${d.getDate()}`;
  }

  // Learning cards due within the learn-ahead window can be studied right away.
  function readyAt(c) {
    if (isLearning(c)) return c.due - LEARN_AHEAD;
    return c.due;
  }

  // Cards in the review queue: due reviews plus learning/relearning cards.
  function isAvailable(c, t = now) {
    if (c.memorized || c.stage === 'new') return false;
    return readyAt(c) <= t;
  }

  function toStudyCards(d, t = now) {
    return d.cards.filter((c) => isAvailable(c, t));
  }

  function newSeenToday() {
    return settings.newDay === dayKey(now) ? Math.max(0, Number(settings.newCount) || 0) : 0;
  }

  // Cards that have finished the learning phase at least once (or are memorized).
  function completedCards(d) {
    return d.cards.filter(
      (c) => c.memorized || c.stage === 'review' || c.stage === 'relearn'
    ).length;
  }

  // Remaining new-word allowance for today, capped by the number of unseen cards.
  function newAllowance(d) {
    const limit = Math.max(0, Math.floor(Number(settings.newPerDay) || 0));
    return Math.max(0, Math.min(limit - newSeenToday(), d.cards.filter(isNew).length));
  }

  function dueLabel(c) {
    if (c.memorized) return 'mem';
    if (c.stage === 'new') return 'new';
    if (isLearning(c)) {
      const m = Math.ceil((c.due - now) / MIN);
      return m > 0 ? m + 'm' : 'now';
    }
    if (c.due <= 0) return 'due';
    const d = Math.round((dayStart(c.due) - dayStart(now)) / DAY);
    return d > 0 ? d + 'd' : 'due';
  }

  function waitLabel(ms) {
    if (ms >= MIN) return Math.ceil(ms / MIN) + 'm';
    return Math.max(1, Math.ceil(ms / 1000)) + 's';
  }

  onMount(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(KEY));
      if (saved) {
        const savedVersion = Number(saved.settings?.srsVersion) || 0;
        decks = (saved.decks ?? []).map((d) => ({ ...d, cards: (d.cards ?? []).map(normalize) }));
        settings = { ...settings, ...(saved.settings ?? {}) };
        if (savedVersion < SRS_VERSION) {
          // The initial SRS build mislabeled cards and consumed today's new-word quota;
          // restore the quota so the recovered cards show up correctly.
          settings.newDay = '';
          settings.newCount = 0;
        }
      }
    } catch {}
    if (settings.newPerDay == null || settings.newPerDay === '' || !Number.isFinite(Number(settings.newPerDay))) {
      settings.newPerDay = Number.isFinite(Number(settings.studyCount)) ? Number(settings.studyCount) : 50;
    }
    settings.newPerDay = Math.max(0, Math.floor(Number(settings.newPerDay) || 0));
    if (typeof settings.newDay !== 'string') settings.newDay = '';
    settings.newCount = Math.max(0, Math.floor(Number(settings.newCount) || 0));
    settings.srsVersion = SRS_VERSION;
    delete settings.studyCount;

    const applied = new Set(settings.seeds ?? []);
    for (const s of seeds.decks) {
      if (!applied.has(s.id) && !decks.some((d) => d.id === s.id)) {
        decks.push({ ...s, cards: s.cards.map(normalize) });
      }
      applied.add(s.id);
    }
    settings.seeds = [...applied];
    hydrated = true;
    const timer = setInterval(() => {
      now = Date.now();
    }, 1000);
    return () => clearInterval(timer);
  });

  $effect(() => {
    if (!hydrated) return;
    const snap = JSON.stringify({ decks, settings });
    try {
      localStorage.setItem(KEY, snap);
    } catch {}
  });

  function openDeck(d) {
    deckId = d.id;
    view = 'deck';
  }

  function removeDeck(d) {
    if (!confirm(`delete "${d.name}"?`)) return;
    decks = decks.filter((x) => x.id !== d.id);
  }

  function addCard() {
    if (!front.trim() && !back.trim()) return;
    deck.cards.push(blankCard(front.trim(), back.trim()));
    front = '';
    back = '';
  }

  function removeCard(c) {
    deck.cards = deck.cards.filter((x) => x.id !== c.id);
  }

  function toggleMem(c) {
    c.memorized = !c.memorized;
  }

  function importCards() {
    let n = 0;
    for (const line of bulk.split('\n')) {
      if (!line.trim()) continue;
      const tab = line.indexOf('\t');
      const bar = tab < 0 ? line.indexOf('|') : -1;
      const i = tab >= 0 ? tab : bar;
      const f = i >= 0 ? line.slice(0, i) : line;
      const b = i >= 0 ? line.slice(i + 1) : '';
      deck.cards.push(blankCard(f.trim(), b.trim()));
      n++;
    }
    bulk = '';
    bulkMsg = `${n} added`;
  }

  function shuffled(a) {
    a = [...a];
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  function start() {
    if (!deck) return;
    const t = Date.now();
    now = t;
    // All due reviews / learning cards, plus today's remaining new-word allowance.
    const due = toStudyCards(deck, t).map((c) => c.id);
    const allowance = newAllowance(deck);
    const fresh = shuffled(deck.cards.filter(isNew))
      .slice(0, allowance)
      .map((c) => c.id);
    queue = shuffled([...due, ...fresh]);
    flipped = false;
    reviewed = 0;
    view = 'study';
  }

  function resetProgress() {
    if (!confirm(`reset progress for "${deck.name}"?`)) return;
    for (const c of deck.cards) {
      c.ease = 2.5;
      c.interval = 0;
      c.due = 0;
      c.reps = 0;
      c.lapses = 0;
      c.memorized = false;
      c.stage = 'new';
      c.step = 0;
    }
    settings.newDay = '';
    settings.newCount = 0;
    queue = [];
  }

  function graduate(c, q, t) {
    c.stage = 'review';
    c.step = 0;
    c.interval = q === 'easy' ? EASY_INTERVAL : GRADUATING_INTERVAL;
    c.due = dueDay(t, c.interval);
  }

  function countNewSeen(t) {
    const day = dayKey(t);
    if (settings.newDay !== day) {
      settings.newDay = day;
      settings.newCount = 0;
    }
    settings.newCount = Math.max(0, Number(settings.newCount) || 0) + 1;
  }

  function rate(q) {
    const c = card;
    if (!c) return;
    const t = Date.now();
    now = t;
    if (c.stage === 'new') countNewSeen(t);
    const steps = c.stage === 'relearn' ? RELEARN_STEPS : LEARN_STEPS;

    if (c.stage !== 'review') {
      // new / learning cards: "ok" and "miss" stay in the learning batch
      if (q === 'miss') {
        c.stage = c.stage === 'relearn' ? 'relearn' : 'learn';
        c.step = 0;
        c.interval = 0;
        c.due = t + steps[0] * MIN;
        queue = [...queue.filter((id) => id !== c.id), c.id];
      } else if (q === 'good' && c.step + 1 < steps.length) {
        c.reps += 1;
        c.step += 1;
        c.stage = c.stage === 'relearn' ? 'relearn' : 'learn';
        c.interval = 0;
        c.due = t + steps[c.step] * MIN;
        queue = [...queue.filter((id) => id !== c.id), c.id];
      } else {
        c.reps += 1;
        graduate(c, q, t);
        queue = queue.filter((id) => id !== c.id);
        reviewed += 1;
      }
    } else if (q === 'miss') {
      // lapsed review card: ease penalty + relearning batch
      c.lapses += 1;
      c.ease = Math.max(MIN_EASE, c.ease - 0.2);
      c.stage = 'relearn';
      c.step = 0;
      c.interval = 0;
      c.due = t + RELEARN_STEPS[0] * MIN;
      queue = [...queue.filter((id) => id !== c.id), c.id];
    } else {
      // SM-2 review interval: previous interval * ease (with easy bonus)
      const mult = q === 'easy' ? c.ease * EASY_BONUS : c.ease;
      c.interval = Math.max(1, Math.round(Math.max(1, c.interval) * mult * 10) / 10);
      if (q === 'easy') c.ease = Math.min(MAX_EASE, c.ease + 0.15);
      c.reps += 1;
      c.due = dueDay(t, c.interval);
      queue = queue.filter((id) => id !== c.id);
      reviewed += 1;
    }
    flipped = false;
  }

  function exitStudy() {
    view = 'deck';
    queue = [];
  }

  function onKey(e) {
    if (view !== 'study' || !flipped || e.repeat) return;
    if (e.key === '1') rate('miss');
    if (e.key === '2') rate('good');
    if (e.key === '3') rate('easy');
  }
</script>

<svelte:window onkeydown={onKey} />

<section class="layout flash">
  {#if view === 'sets' || !deck}
    <h1 class="heading">Flashcards</h1>

    {#if decks.length}
      <ul>
        {#each decks as d (d.id)}
          <li class="row line wrap">
            <button class="plain grow left" onclick={() => openDeck(d)}>{d.name}</button>
            <span class="muted">
              {toStudyCards(d).length + newAllowance(d)} to study | {toStudyCards(d).length} to review | {newAllowance(d)} new | {completedCards(d)} completed
            </span>
            <button class="plain muted" onclick={() => removeDeck(d)} aria-label="delete">×</button>
          </li>
        {/each}
      </ul>
    {:else}
      <p class="muted">no sets</p>
    {/if}

    <Story />
  {:else if view === 'deck'}
    <button class="plain muted back" onclick={() => (view = 'sets')}>←</button>
    <h1 class="heading">{deck.name}</h1>

    <div class="row">
      <label class="muted" for="new-per-day">new words / day</label>
      <input
        id="new-per-day"
        class="field count"
        type="number"
        min="0"
        bind:value={settings.newPerDay}
      />
      <button class="btn" onclick={start} disabled={toStudyCount === 0}>study</button>
      <span class="muted">
        {toStudyCount} to study | {toReviewCount} to review | {newCount} new | {completedCount} completed
      </span>
      <button class="plain muted" onclick={resetProgress}>reset</button>
    </div>

    {#if deck.cards.length}
      <ul>
        {#each deck.cards as c (c.id)}
          <li class="row line">
            <span class="grow">{c.front}</span>
            <span class="muted def">{c.back}</span>
            <span class="tag">{dueLabel(c)}</span>
            <button
              class="plain tag {c.memorized ? 'on' : ''}"
              onclick={() => toggleMem(c)}
              aria-label="memorized"
            >
              {c.memorized ? '✓' : '○'}
            </button>
            <button class="plain tag" onclick={() => removeCard(c)} aria-label="delete">×</button>
          </li>
        {/each}
      </ul>
    {/if}

    <div class="row">
      <input class="field grow" bind:value={front} placeholder="front" />
      <input
        class="field grow"
        bind:value={back}
        placeholder="back"
        onkeydown={(e) => e.key === 'Enter' && addCard()}
      />
      <button class="btn" onclick={addCard}>+</button>
    </div>

    <details>
      <summary class="muted">import</summary>
      <div class="stack">
        <textarea class="field area" bind:value={bulk} placeholder="front | back"></textarea>
        <div class="row">
          <button class="btn" onclick={importCards}>import</button>
          {#if bulkMsg}<span class="muted">{bulkMsg}</span>{/if}
        </div>
      </div>
    </details>
  {:else}
    <button class="plain muted back" onclick={exitStudy}>←</button>
    <div class="row between">
      <span class="muted">{reviewed} completed</span>
      <span class="muted">{queue.length} left</span>
    </div>

    {#if card}
      <button class="face" onclick={() => (flipped = !flipped)}>
        <span class="q">{card.front}</span>
        {#if flipped}
          <span class="a">{card.back}</span>
        {/if}
      </button>
      {#if flipped}
        <div class="row ratings">
          <button class="btn" onclick={() => rate('miss')}>miss</button>
          <button class="btn" onclick={() => rate('good')}>ok</button>
          <button class="btn" onclick={() => rate('easy')}>easy</button>
        </div>
      {:else}
        <div class="muted center">flip</div>
      {/if}
    {:else if nextDue}
      <p class="muted center">next card in {waitLabel(nextDue - now)}</p>
    {:else}
      <p class="muted">done · {reviewed} reviewed</p>
    {/if}
  {/if}
</section>

<style>
  .flash {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    padding-top: 0.5rem;
    padding-bottom: 3rem;
  }
  h1.heading {
    margin: 0;
  }
  .row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    flex-wrap: wrap;
  }
  .between {
    justify-content: space-between;
  }
  .grow {
    flex: 1;
    min-width: 0;
  }
  .count {
    width: 4.5rem;
  }
  .left {
    text-align: left;
  }
  .center {
    text-align: center;
  }
  ul {
    display: flex;
    flex-direction: column;
  }
  .line {
    border-bottom: 1px solid #f0f0f0;
    padding: 0.25rem 0;
    gap: 0.5rem;
    flex-wrap: nowrap;
  }
  .wrap {
    flex-wrap: wrap;
  }
  .plain {
    border: 0;
    background: none;
    font: inherit;
    color: inherit;
    cursor: pointer;
    padding: 0;
  }
  .plain:hover {
    color: #60a5fa;
  }
  .field {
    border: 1px solid #e5e5e5;
    border-radius: 0.25rem;
    padding: 0.375rem 0.5rem;
    font: inherit;
    color: inherit;
    background: transparent;
    min-width: 0;
  }
  .field:focus {
    outline: none;
    border-color: #a3a3a3;
  }
  .area {
    width: 100%;
    min-height: 5rem;
    resize: vertical;
  }
  .btn {
    border: 1px solid #e5e5e5;
    border-radius: 0.25rem;
    background: transparent;
    font: inherit;
    color: inherit;
    padding: 0.375rem 0.75rem;
    cursor: pointer;
  }
  .btn:hover {
    background: #fafafa;
  }
  .btn:disabled {
    opacity: 0.4;
    cursor: default;
  }
  .muted {
    color: #a3a3a3;
    font-size: 0.75rem;
  }
  .def {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    max-width: 45%;
  }
  .tag {
    color: #a3a3a3;
    font-size: 0.75rem;
    min-width: 2rem;
    text-align: right;
  }
  .on {
    color: #000;
  }
  .stack {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    padding-top: 0.5rem;
  }
  summary {
    cursor: pointer;
  }
  .face {
    border: 1px solid #e5e5e5;
    border-radius: 0.5rem;
    padding: 2rem 1rem;
    min-height: 11rem;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    background: transparent;
    font: inherit;
    cursor: pointer;
    text-align: center;
  }
  .face:hover {
    background: #fafafa;
  }
  .q {
    font-size: 1.125rem;
    color: #000;
    white-space: pre-wrap;
  }
  .a {
    border-top: 1px solid #e5e5e5;
    padding-top: 1rem;
    width: 100%;
    color: #404040;
    white-space: pre-wrap;
  }
  .ratings {
    justify-content: center;
  }
  .back {
    align-self: flex-start;
    font-size: 1rem;
  }
</style>
