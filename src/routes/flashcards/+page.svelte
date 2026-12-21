<script>
  import { onMount } from 'svelte';
  import Story from '#lib/components/Story.svelte';
  import seeds from '#lib/data/flashcards-seeds.json';

  const KEY = 'flashcards.v1';
  const DAY = 864e5;

  let decks = $state([]);
  let settings = $state({ shuffle: true });
  let hydrated = $state(false);

  let view = $state('sets'); // sets | deck | study
  let deckId = $state(null);
  let queue = $state([]);
  let flipped = $state(false);
  let reviewed = $state(0);

  let newDeck = $state('');
  let front = $state('');
  let back = $state('');
  let bulk = $state('');
  let bulkMsg = $state('');
  let syncText = $state('');
  let syncMsg = $state('');

  let deck = $derived(decks.find((d) => d.id === deckId));
  let card = $derived(queue.length > 0 && deck ? deck.cards.find((c) => c.id === queue[0]) : null);
  let dueCount = $derived(deck ? deck.cards.filter(isDue).length : 0);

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
    return { ...blankCard(c.front ?? '', c.back ?? ''), ...c };
  }

  function isDue(c) {
    return !c.memorized && (c.reps === 0 || c.due <= Date.now());
  }

  function dueLabel(c) {
    if (c.memorized) return 'mem';
    if (c.reps === 0) return 'new';
    const d = Math.ceil((c.due - Date.now()) / DAY);
    return d > 0 ? d + 'd' : 'due';
  }

  onMount(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(KEY));
      if (saved) {
        decks = (saved.decks ?? []).map((d) => ({ ...d, cards: (d.cards ?? []).map(normalize) }));
        settings = { ...settings, ...saved.settings };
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
  });

  $effect(() => {
    if (!hydrated) return;
    const snap = JSON.stringify({ decks, settings });
    try {
      localStorage.setItem(KEY, snap);
    } catch {}
  });

  function addDeck() {
    const name = newDeck.trim();
    if (!name) return;
    const d = { id: uid(), name, cards: [] };
    decks.push(d);
    newDeck = '';
    openDeck(d);
  }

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

  function start(all = false) {
    const ids = deck.cards.filter((c) => all || isDue(c)).map((c) => c.id);
    queue = settings.shuffle ? shuffled(ids) : ids;
    flipped = false;
    reviewed = 0;
    view = 'study';
  }

  function rate(q) {
    const c = card;
    if (!c) return;
    const t = Date.now();
    if (q === 'miss') {
      c.ease = Math.max(1.3, c.ease - 0.2);
      c.lapses += 1;
      c.reps = 0;
      c.interval = 0;
      c.due = t + 10 * 60000;
      queue = [...queue.slice(1), c.id];
    } else {
      if (c.reps === 0) c.interval = q === 'easy' ? 3 : 1;
      else c.interval = Math.round(c.interval * c.ease * (q === 'easy' ? 1.3 : 1) * 10) / 10;
      if (q === 'easy') c.ease = Math.min(3, c.ease + 0.15);
      c.reps += 1;
      c.due = t + c.interval * DAY;
      queue = queue.slice(1);
    }
    reviewed += 1;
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

  function encodeState() {
    const bytes = new TextEncoder().encode(JSON.stringify({ decks, settings }));
    let bin = '';
    for (const b of bytes) bin += String.fromCharCode(b);
    return btoa(bin);
  }

  function decodeState(str) {
    const bin = atob(str.trim());
    const bytes = Uint8Array.from(bin, (ch) => ch.charCodeAt(0));
    return JSON.parse(new TextDecoder().decode(bytes));
  }

  async function copyState() {
    try {
      await navigator.clipboard.writeText(encodeState());
      syncMsg = 'copied';
    } catch {
      syncMsg = 'copy failed';
    }
  }

  function loadState() {
    try {
      const data = decodeState(syncText);
      if (!confirm('replace local sets?')) return;
      decks = (data.decks ?? []).map((d) => ({ ...d, cards: (d.cards ?? []).map(normalize) }));
      settings = { ...settings, ...data.settings };
      syncText = '';
      syncMsg = 'loaded';
    } catch {
      syncMsg = 'bad code';
    }
  }
</script>

<svelte:window onkeydown={onKey} />

<section class="layout flash">
  {#if view === 'sets' || !deck}
    <h1 class="heading">Flashcards</h1>

    <div class="row">
      <input
        class="field grow"
        bind:value={newDeck}
        placeholder="new set"
        onkeydown={(e) => e.key === 'Enter' && addDeck()}
      />
      <button class="btn" onclick={addDeck}>+</button>
    </div>

    {#if decks.length}
      <ul>
        {#each decks as d (d.id)}
          <li class="row line">
            <button class="plain grow left" onclick={() => openDeck(d)}>{d.name}</button>
            <span class="muted">{d.cards.filter(isDue).length}/{d.cards.length}</span>
            <button class="plain muted" onclick={() => removeDeck(d)} aria-label="delete">×</button>
          </li>
        {/each}
      </ul>
    {:else}
      <p class="muted">no sets</p>
    {/if}

    <details>
      <summary class="muted">sync</summary>
      <div class="stack">
        <div class="row">
          <button class="btn" onclick={copyState}>copy code</button>
          {#if syncMsg}<span class="muted">{syncMsg}</span>{/if}
        </div>
        <textarea class="field area" bind:value={syncText} placeholder="paste code"></textarea>
        <button class="btn" onclick={loadState}>load</button>
      </div>
    </details>

    <Story />
  {:else if view === 'deck'}
    <button class="plain muted back" onclick={() => (view = 'sets')}>←</button>
    <h1 class="heading">{deck.name}</h1>

    <div class="row">
      <button class="btn" onclick={() => start(false)}>study</button>
      <span class="muted">{dueCount} due</span>
      <label class="row tight muted">
        <input type="checkbox" bind:checked={settings.shuffle} /> shuffle
      </label>
      <button class="plain muted" onclick={() => start(true)}>all</button>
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
  .tight {
    gap: 0.25rem;
  }
  .grow {
    flex: 1;
    min-width: 0;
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
