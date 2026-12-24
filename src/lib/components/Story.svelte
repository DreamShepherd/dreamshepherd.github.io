<script>
  import { onMount } from 'svelte';
  import data from '#lib/data/stories.json';

  const KEY = 'flashcards.stories.seen';
  const { words, stories } = data;

  let story = $state(null);
  let tip = $state(null);
  let wrap = $state(null);

  onMount(pick);

  function pick() {
    let seen = [];
    try {
      seen = JSON.parse(localStorage.getItem(KEY)) ?? [];
    } catch {}
    let pool = stories.filter((s) => !seen.includes(s.id));
    if (!pool.length) {
      seen = [];
      pool = stories;
    }
    const next = pool[Math.floor(Math.random() * pool.length)];
    seen.push(next.id);
    try {
      localStorage.setItem(KEY, JSON.stringify(seen));
    } catch {}
    story = next;
    tip = null;
  }

  function show(e) {
    const el = e.currentTarget;
    if (!wrap || !el.dataset.p) return;
    const r = el.getBoundingClientRect();
    const w = wrap.getBoundingClientRect();
    tip = {
      p: el.dataset.p,
      d: el.dataset.d,
      x: Math.min(Math.max(r.left - w.left + r.width / 2, 110), w.width - 110),
      y: r.bottom - w.top + 6
    };
  }

  function hide(e) {
    if (e.pointerType === 'mouse') tip = null;
  }
</script>

{#snippet text(tokens)}
  {#each tokens as tok}
    {#if words[tok]}
      <span
        class="word"
        data-p={words[tok][0]}
        data-d={words[tok][1]}
        role="button"
        tabindex="0"
        onpointerenter={show}
        onfocus={show}
        onclick={show}
        onkeydown={(e) => (e.key === 'Enter' || e.key === ' ') && show(e)}
      >{tok}</span>
    {:else}{tok}{/if}
  {/each}
{/snippet}

{#if story}
  <section class="story" role="group" bind:this={wrap} onpointerleave={hide}>
    <div class="row">
      <h2>{@render text(story.titleTokens)}</h2>
      <button class="plain muted" onclick={pick} aria-label="another story">↻</button>
    </div>
    <div class="body">
      {#each story.paragraphs as para}
        <p>{@render text(para)}</p>
      {/each}
    </div>
    {#if story.titleEn || story.paragraphsEn}
      <div class="translation">
        <div class="label muted">English</div>
        {#if story.titleEn}
          <h3>{story.titleEn}</h3>
        {/if}
        {#each story.paragraphsEn ?? [] as para}
          <p>{para}</p>
        {/each}
      </div>
    {/if}
    {#if tip}
      <div class="tip" style="left:{tip.x}px; top:{tip.y}px">
        <span class="py">{tip.p}</span>
        {tip.d}
      </div>
    {/if}
  </section>
{/if}

<style>
  .story {
    position: relative;
    border-top: 1px solid #f0f0f0;
    padding-top: 1rem;
  }
  .row {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  h2 {
    font-size: 0.875rem;
    font-weight: 500;
    color: #000;
    margin: 0;
  }
  .body {
    padding-top: 0.5rem;
  }
  p {
    line-height: 2;
    margin-bottom: 0.5rem;
    color: #404040;
  }
  .translation {
    border-top: 1px dashed #e5e5e5;
    margin-top: 1rem;
    padding-top: 0.75rem;
  }
  .label {
    text-transform: uppercase;
    letter-spacing: 0.08em;
    font-size: 0.625rem;
    margin-bottom: 0.375rem;
  }
  .translation h3 {
    font-size: 0.875rem;
    font-weight: 500;
    color: #000;
    margin: 0 0 0.375rem;
  }
  .translation p {
    line-height: 1.7;
    font-size: 0.8125rem;
    color: #737373;
    margin-bottom: 0.5rem;
  }
  .word {
    cursor: pointer;
    border-radius: 3px;
  }
  .word:hover,
  .word:focus {
    background: #f5f5f5;
    outline: none;
  }
  .tip {
    position: absolute;
    transform: translateX(-50%);
    background: #fff;
    border: 1px solid #e5e5e5;
    border-radius: 0.25rem;
    padding: 0.25rem 0.5rem;
    font-size: 0.75rem;
    line-height: 1.4;
    max-width: 220px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    pointer-events: none;
    z-index: 10;
  }
  .py {
    color: #737373;
    font-style: italic;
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
  .muted {
    color: #a3a3a3;
    font-size: 0.75rem;
  }
</style>
