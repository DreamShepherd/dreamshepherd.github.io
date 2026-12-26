<script>
  import { onMount } from 'svelte';
  import Story from '#lib/components/Story.svelte';
  import seeds from '#lib/data/flashcards-seeds.json';

  const KEY = 'flashcards.v1';
  const DAY = 864e5;
  const MIN_EASE = 1.3;
  const MAX_EASE = 3;
  const EASY_BONUS = 1.3;

  let decks = $state([]);
  let settings = $state({ studyCount: 50, seeds: [] });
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
  let card = $derived(queue.length > 0 && deck ? deck.cards.find((c) => c.id === queue[0]) : null);
  let dueCount = $derived(deck ? deck.cards.filter((c) => isDue(c, now)).length : 0);

  const uid = () => globalThis.crypto?.randomUUID?.() ?? Math.random().toString(36).slice(2, 10);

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
      memorized: false
    };
  }

  function normalize(c) {
    const out = { ...blankCard(c.front ?? '', c.back ?? ''), ...c };
    // cards saved by the short-lived learning-step build: make them due again right away
    if (out.stage === 'learn') {
      out.stage = 'new';
      out.reps = 0;
      out.interval = 0;
      out.due = 0;
    } else if (out.stage === 'relearn') {
      out.stage = 'review';
      out.interval = 0;
      out.due = 0;
    } else if (out.stage === 'new') {
      out.due = 0;
    }
    return out;
  }

  function isDue(c, t = Date.now()) {
    return !c.memorized && (c.reps === 0 || c.due <= t);
  }

  function dueLabel(c) {
    if (c.memorized) return 'mem';
    if (c.reps === 0) return 'new';
    const d = Math.ceil((c.due - now) / DAY);
    return d > 0 ? d + 'd' : 'due';
  }

  onMount(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(KEY));
      if (saved) {
        decks = (saved.decks ?? []).map((d) => ({ ...d, cards: (d.cards ?? []).map(normalize) }));
        settings = { ...settings, ...saved.settings };
        if (settings.studyCount == null) settings.studyCount = 50;
      }
    } catch {}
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
    const n = Math.max(1, Math.floor(Number(settings.studyCount) || 50));
    const ids = shuffled(deck.cards.filter((c) => isDue(c, Date.now())).map((c) => c.id)).slice(0, n);
    queue = ids;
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
    queue = [];
  }

  function rate(q) {
    const c = card;
    if (!c) return;
    const t = Date.now();
    now = t;
    if (q === 'miss') {
      c.ease = Math.max(MIN_EASE, c.ease - 0.2);
      c.lapses += 1;
      c.interval = 0;
      c.due = 0;
      queue = [...queue.filter((id) => id !== c.id), c.id];
    } else {
      if (c.interval <= 0) c.interval = q === 'easy' ? 4 : 1;
      else c.interval = Math.round(c.interval * c.ease * (q === 'easy' ? EASY_BONUS : 1) * 10) / 10;
      if (q === 'easy') c.ease = Math.min(MAX_EASE, c.ease + 0.15);
      c.reps += 1;
      c.due = t + c.interval * DAY;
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
          <li class="row line">
            <button class="plain grow left" onclick={() => openDeck(d)}>{d.name}</button>
            <span class="muted">{d.cards.filter((c) => isDue(c, now)).length} to study</span>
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
      <input class="field count" type="number" min="1" bind:value={settings.studyCount} aria-label="cards to study" />
      <button class="btn" onclick={start} disabled={dueCount === 0}>study</button>
      <span class="muted">{dueCount} to study</span>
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
      <span class="muted">{reviewed} done</span>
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
