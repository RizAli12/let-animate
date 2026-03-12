<script>
  import { fly, fade, scale } from 'svelte/transition';
  import { cubicOut, elasticOut, backOut } from 'svelte/easing';
  import { tweened, spring } from 'svelte/motion';

  // ── Custom animation functions (Svelte animate: API) ──────────────────────
  /** Ripple-float: card lifts and ripples outward on enter */
  const rippleFloat = (node, { delay = 0, duration = 600, y = 40 } = {}) => ({
    delay,
    duration,
    easing: cubicOut,
    css: (t) => {
      const eased = cubicOut(t);
      return `
        opacity: ${eased};
        transform: translateY(${(1 - eased) * y}px) scale(${0.9 + eased * 0.1});
        filter: blur(${(1 - eased) * 6}px);
      `;
    },
  });

  /** Magnetic snap: bouncy elastic entrance */
  const magneticSnap = (node, { delay = 0, duration = 800, x = -60 } = {}) => ({
    delay,
    duration,
    easing: elasticOut,
    css: (t) => `
      opacity: ${Math.min(t * 3, 1)};
      transform: translateX(${(1 - t) * x}px) rotate(${(1 - t) * -8}deg);
    `,
  });

  /** Unfold: card unfolds from a flat sliver */
  const unfold = (node, { delay = 0, duration = 700 } = {}) => ({
    delay,
    duration,
    easing: backOut,
    css: (t) => `
      opacity: ${t};
      transform: scaleY(${t}) translateY(${(1 - t) * 20}px);
      transform-origin: top center;
    `,
  });

  // ── Card data ─────────────────────────────────────────────────────────────
  const cards = [
    {
      id: 1,
      icon: '⚡',
      title: 'Motion Design',
      tag: 'Animation',
      desc: 'Craft fluid micro-interactions and transitions that turn interfaces into experiences.',
      color: '#ff6b35',
      anim: 'ripple',
    },
    {
      id: 2,
      icon: '🧩',
      title: 'UI Components',
      tag: 'Svelte',
      desc: 'Build and sell production-ready component libraries. Ship once, earn forever.',
      color: '#7c3aed',
      anim: 'magnetic',
    },
    {
      id: 3,
      icon: '🎨',
      title: 'Landing Pages',
      tag: 'Templates',
      desc: 'Design striking, conversion-focused templates for SaaS and creator brands.',
      color: '#059669',
      anim: 'unfold',
    },
    {
      id: 4,
      icon: '📹',
      title: 'Code Tutorials',
      tag: 'Content',
      desc: 'Teach animation techniques on YouTube and monetise with Gumroad products.',
      color: '#e11d48',
      anim: 'ripple',
    },
    {
      id: 5,
      icon: '🔮',
      title: 'Framer Templates',
      tag: 'No-Code',
      desc: 'Your animation eye translates directly into premium Framer marketplace listings.',
      color: '#0891b2',
      anim: 'magnetic',
    },
    {
      id: 6,
      icon: '🚀',
      title: 'Micro SaaS',
      tag: 'Product',
      desc: 'Turn a sharp frontend skill into a niche tool. 5–6 focused hours daily is plenty.',
      color: '#d97706',
      anim: 'unfold',
    },
  ];

  // ── State ─────────────────────────────────────────────────────────────────
  let visible = $state(false);
  let hoveredId = $state(null);
  let activeFilter = $state('All');

  const filters = ['All', 'Animation', 'Svelte', 'Templates', 'Content', 'No-Code', 'Product'];

  const filteredCards = $derived(
    activeFilter === 'All' ? cards : cards.filter((c) => c.tag === activeFilter)
  );

  // Spring for cursor-tracking tilt on hovered card
  const tilt = spring({ x: 0, y: 0 }, { stiffness: 0.15, damping: 0.8 });

  const handleMouseMove = (e, cardEl) => {
    const rect = cardEl.getBoundingClientRect();
    const cx = (e.clientX - rect.left) / rect.width - 0.5;
    const cy = (e.clientY - rect.top) / rect.height - 0.5;
    tilt.set({ x: cy * 14, y: cx * -14 });
  };

  const resetTilt = () => tilt.set({ x: 0, y: 0 });

  // Pick the right transition per card
  const getTransition = (anim, delay) => {
    switch (anim) {
      case 'ripple':   return [rippleFloat,   { delay, duration: 650 }];
      case 'magnetic': return [magneticSnap,  { delay, duration: 800, x: -50 }];
      case 'unfold':   return [unfold,        { delay, duration: 700 }];
      default:         return [fade,          { delay }];
    }
  };
</script>

<main>
  <!-- Header -->
  <header>
    <div class="eyebrow">Svelte 5 · ES2025 · Pure CSS</div>
    <h1>
      Freelance<br />
      <span class="accent">Income Ideas</span>
    </h1>
    <p class="subtitle">
      Six paths to flexible, frontend-powered income — pick yours.
    </p>

    <button class="cta" onclick={() => (visible = !visible)}>
      {visible ? '✕ Hide Cards' : '✦ Reveal Cards'}
    </button>
  </header>

  <!-- Filters -->
  {#if visible}
    <nav class="filters" in:fade={{ duration: 300 }}>
      {#each filters as f}
        <button
          class="filter-btn"
          class:active={activeFilter === f}
          onclick={() => (activeFilter = f)}
        >
          {f}
        </button>
      {/each}
    </nav>
  {/if}

  <!-- Cards grid -->
  <div class="grid">
    {#each filteredCards as card, i (card.id)}
      {@const [fn, opts] = getTransition(card.anim, i * 110)}
      <div
        class="card"
        class:hovered={hoveredId === card.id}
        style="--accent: {card.color}; --tilt-x: {hoveredId === card.id ? $tilt.x : 0}deg; --tilt-y: {hoveredId === card.id ? $tilt.y : 0}deg;"
        in:fn={opts}
        out:fade={{ duration: 200 }}
        onmouseenter={(e) => { hoveredId = card.id; }}
        onmousemove={(e) => { if (hoveredId === card.id) handleMouseMove(e, e.currentTarget); }}
        onmouseleave={() => { hoveredId = null; resetTilt(); }}
        role="article"
      >
        <!-- Glow blob -->
        <div class="blob"></div>

        <div class="card-inner">
          <div class="card-top">
            <span class="icon">{card.icon}</span>
            <span class="tag">{card.tag}</span>
          </div>

          <h2 class="card-title">{card.title}</h2>
          <p class="card-desc">{card.desc}</p>

          <div class="card-footer">
            <span class="dot"></span>
            <span class="anim-label">{card.anim} in</span>
          </div>
        </div>
      </div>
    {/each}
  </div>
</main>

<style>
  /* ── Reset & base ── */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :global(body) {
    background: #09090b;
    color: #e4e4e7;
    font-family: 'Georgia', 'Times New Roman', serif;
    min-height: 100vh;
  }

  main {
    max-width: 1100px;
    margin: 0 auto;
    padding: 60px 24px 100px;
  }

  /* ── Header ── */
  header {
    text-align: center;
    margin-bottom: 56px;
  }

  .eyebrow {
    font-family: 'Courier New', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    color: #71717a;
    text-transform: uppercase;
    margin-bottom: 20px;
  }

  h1 {
    font-size: clamp(2.8rem, 7vw, 5.5rem);
    font-weight: 900;
    line-height: 1;
    letter-spacing: -0.03em;
    margin-bottom: 20px;
    color: #fafafa;
  }

  .accent {
    background: linear-gradient(135deg, #ff6b35, #e11d48, #7c3aed);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .subtitle {
    font-size: 1.1rem;
    color: #71717a;
    max-width: 420px;
    margin: 0 auto 36px;
    line-height: 1.6;
  }

  /* ── CTA button ── */
  .cta {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 14px 32px;
    background: #fafafa;
    color: #09090b;
    border: none;
    border-radius: 999px;
    font-size: 0.95rem;
    font-weight: 700;
    font-family: inherit;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    letter-spacing: 0.02em;
  }

  .cta:hover {
    transform: translateY(-2px) scale(1.03);
    box-shadow: 0 12px 40px rgba(255, 255, 255, 0.15);
  }

  /* ── Filters ── */
  .filters {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    justify-content: center;
    margin-bottom: 40px;
  }

  .filter-btn {
    padding: 7px 18px;
    border-radius: 999px;
    border: 1px solid #27272a;
    background: transparent;
    color: #71717a;
    font-size: 0.8rem;
    font-family: 'Courier New', monospace;
    letter-spacing: 0.05em;
    cursor: pointer;
    transition: all 0.2s;
  }

  .filter-btn:hover {
    border-color: #52525b;
    color: #e4e4e7;
  }

  .filter-btn.active {
    background: #fafafa;
    color: #09090b;
    border-color: #fafafa;
  }

  /* ── Grid ── */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 20px;
  }

  /* ── Card ── */
  .card {
    position: relative;
    border-radius: 20px;
    border: 1px solid #1c1c1e;
    background: #111113;
    overflow: hidden;
    cursor: pointer;
    transform: perspective(900px) rotateX(var(--tilt-x)) rotateY(var(--tilt-y));
    transition: border-color 0.3s, box-shadow 0.3s;
    will-change: transform;
  }

  .card.hovered {
    border-color: color-mix(in srgb, var(--accent) 50%, transparent);
    box-shadow:
      0 0 0 2px color-mix(in srgb, var(--accent) 50%, transparent),
      0 20px 60px color-mix(in srgb, var(--accent) 45%, transparent),
      inset 0 1px 0 color-mix(in srgb, var(--accent) 30%, transparent);
  }

  /* Glow blob */
  .blob {
    position: absolute;
    inset: -60px;
    background: radial-gradient(
      circle at 50% 50%,
      color-mix(in srgb, var(--accent) 18%, transparent),
      transparent 70%
    );
    opacity: 0;
    transition: opacity 0.4s;
    pointer-events: none;
  }

  .card.hovered .blob {
    opacity: 1;
  }

  .card-inner {
    position: relative;
    z-index: 1;
    padding: 28px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    min-height: 220px;
  }

  .card-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .icon {
    font-size: 2rem;
    line-height: 1;
  }

  .tag {
    font-family: 'Courier New', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
    background: color-mix(in srgb, var(--accent) 12%, transparent);
    border: 1px solid color-mix(in srgb, var(--accent) 30%, transparent);
    padding: 4px 10px;
    border-radius: 999px;
  }

  .card-title {
    font-size: 1.5rem;
    font-weight: 800;
    letter-spacing: -0.02em;
    color: #fafafa;
    line-height: 1.2;
  }

  .card-desc {
    font-size: 0.9rem;
    line-height: 1.65;
    color: #71717a;
    flex: 1;
  }

  .card.hovered .card-desc {
    color: #a1a1aa;
    transition: color 0.3s;
  }

  .card-footer {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 4px;
  }

  .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: 0 0 8px var(--accent);
  }

  .anim-label {
    font-family: 'Courier New', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    color: #3f3f46;
    text-transform: uppercase;
  }

  .card.hovered .anim-label {
    color: #52525b;
    transition: color 0.3s;
  }

  /* ── Responsive ── */
  @media (max-width: 600px) {
    .grid { grid-template-columns: 1fr; }
    h1 { font-size: 2.6rem; }
  }
</style>