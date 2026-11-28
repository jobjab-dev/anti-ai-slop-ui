# Anti-Slop UI Design (Web)

Distilled from `impeccable` (`craft-floor`, `typeset`, `colorize`, `layout`) and `frontend-design`. An explicit user brief always overrides default bans.

## 1. Visual Anti-Patterns vs. Good Patterns

| Category | Anti-Pattern (Refuse) | Good Pattern (Use Instead) |
|---|---|---|
| **Color & Surfaces** | Purple/indigo hero gradients, gradient text, zero-offset neon glow (`0 0 24px #7c3aed`), unrequested `#F4F1EA`+`#D97757` or `#0B0B0B`+acid-green, flat gray text on colored banners | 4–6 intentional OKLCH/hex role tokens (`canvas`, `surface`, `ink`, `muted`, `border`, `accent`). Tint secondary text from the surface hue. Compose dark mode explicitly rather than inverting light mode. |
| **Typography** | ALL-CAPS eyebrow kickers above every H2, highlighting 1 word in italic/color, `→` on every CTA button, system Arial/Impact display headers, `>80ch` wide prose | Clear role scale (`clamp()` display, `1rem` body floor), 1–2 deliberate families, `45–75ch` measure, `text-wrap: balance` on headings, `text-wrap: pretty` on body, `tabular-nums` on numbers. |
| **Layout & Cards** | 3-column icon-in-circle card grids, nested cards, `border-left: 3px solid` accent bars on rounded boxes, `01/02/03` on non-steps, hard block shadows (`4px 4px 0`) outside neobrutalism | Group by proximity (`gap`) before adding boxes. Use a 4px spacing scale with tight internal padding and generous section gaps. Give headings more top margin than bottom margin. |
| **Ornament & Icons** | Decorative `backdrop-filter` glass, emojis (`🚀`, `✨`) replacing icons, monospace labels used as fake "tech" decoration, repeated hero metric cards | Consistent single-stroke SVG icons, monospace strictly for code/IDs/data, and one focal element rather than scattered decoration. |

## 2. Mode Calibration (`impeccable`)

| Surface Mode | Surfaces | Rule of Thumb |
|---|---|---|
| **Persuade** | Landing, pricing, marketing | Clear hierarchy and point of view, real product screenshots or live demo, optional single focal animation (or none). |
| **Operate** | Dashboards, POS, checkout, settings, forms, admin | Predictable native controls, scanability, compact rhythm; familiar standard patterns are a strength, and restraint beats flair. |
| **Read** | Docs, changelogs, legal pages | Narrow `60–72ch` column, clear heading cadence, zero visual noise. |

## 3. Concrete Color & Typography Tokens (DO vs. DON'T)

```css
/* DON'T: generic AI dark-glow + rainbow gradient slop */
.hero-bad {
  background: linear-gradient(135deg, #6366f1, #a855f7);
  box-shadow: 0 0 32px rgba(168, 85, 247, 0.45);
}
.eyebrow-bad { text-transform: uppercase; letter-spacing: 0.14em; font-size: 0.72rem; }
```

```css
/* DO: purposeful role tokens (OKLCH), contrast >= 4.5:1 body / >= 3:1 controls */
:root {
  --bg-canvas: oklch(0.985 0.004 240);
  --bg-surface: oklch(1 0 0);
  --ink-primary: oklch(0.20 0.015 245);
  --ink-muted: oklch(0.46 0.015 245);
  --border-subtle: oklch(0.90 0.008 245);
  --accent: oklch(0.52 0.16 250);
}
body { font-size: 1rem; line-height: 1.6; color: var(--ink-primary); background: var(--bg-canvas); }
main p { max-width: 68ch; text-wrap: pretty; }
h1, h2 { text-wrap: balance; margin-top: 2.25rem; margin-bottom: 0.75rem; }
.metric { font-variant-numeric: tabular-nums; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
::selection { background: oklch(0.88 0.06 250); }
```

*Dark-surface legibility rule*: on dark backgrounds, increase body `line-height` slightly (`1.65`) and add `+0.01em` tracking so light glyphs do not visually bleed.

## 4. Layout, Motion & Complete States (DO vs. DON'T)

```tsx
{/* DON'T: 3 identical icon-in-circle cards with fade-up animation and no real states */}
<div className="grid grid-cols-3 gap-6">
  {items.map((x, i) => (
    <div key={x.id} className="rounded-2xl shadow-lg p-6 animate-fade-up">
      <div className="w-10 h-10 rounded-full bg-purple-100">{x.emoji}</div>
      <span>0{i + 1}</span><h3>{x.title}</h3>
    </div>
  ))}
</div>
```

```tsx
{/* DO: proximity-grouped list, real states, respects reduced motion */}
{isLoading ? <InvoiceSkeleton rows={4} /> : null}
{error ? <ErrorBanner message={error.message} onRetry={refetch} /> : null}
{!isLoading && !error && rows.length === 0 ? <EmptyInvoices onCreate={openCreate} /> : null}
```

- **Motion**: Author at most one entrance/reveal moment, or use zero animations (especially in Operate/Read modes); `prefers-reduced-motion: reduce` disables transforms. Never attach identical scroll fade-up animations to every section, and never animate buttons or controls in ways that hurt click accuracy.
- **States floor**: Verify `hover`, `focus-visible`, `disabled`, `loading`, `empty`, `error`, and mobile `< 390px` width before finishing.
