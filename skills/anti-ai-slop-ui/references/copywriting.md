# Anti-Slop UX Writing & Microcopy

Distilled from `humanizer`, `impeccable` (`clarify`), and `frontend-design` for interface text, forms, error messages, and landing copy.

## 1. Banned AI Buzzwords & Verb Bloat (`humanizer` §12–§18)

Cut or replace these unless inside a literal quote or strict technical term (`logic gate` is valid; `"gated ecosystem"` is not):

- **Single words**: `actually`, `additionally`, `align with`, `bolstered`, `crucial`, `deep dive`, `delve`, `enduring`, `enhance`, `garner`, `gate/gated/gating` (figurative), `highlight` (verb), `interplay`, `intricate`, `intricacies`, `key` (adj), `landscape` (abstract), `meticulous`, `meticulously`, `pivotal`, `quietly`, `robust` (figurative), `showcase`, `tapestry`, `testament`, `underscore` (verb), `valuable`, `vibrant`, `seamless`, `seamlessly`, `elevate`, `unlock`, `empower`, `game-changer`, `cutting-edge`.
- **Sales & inflation**: `rich` (figurative), `profound`, `exemplifies`, `commitment to`, `nestled`, `in the heart of`, `groundbreaking` (figurative), `renowned`, `diverse array`, `breathtaking`, `stunning`, `must-visit`, `the future looks bright`, `exciting times ahead`.
- **Shallow `-ing` tails**: `highlighting`, `underscoring`, `emphasizing`, `ensuring`, `reflecting`, `symbolizing`, `contributing to`, `cultivating`, `fostering`, `encompassing`, `showcasing`.
- **Weak verb bloat -> Simple verbs**:
  - `serves as` / `stands as` / `functions as` / `operates as` / `represents` -> **`is` / `are`**
  - `boasts` / `features` / `offers` / `maintains` -> **`has`**
  - `Gallery 825 serves as LAAA's space and boasts four rooms.` -> `Gallery 825 is LAAA's space and has four rooms.`

## 2. AI Sentence Patterns (Before -> After)

| Pattern (`humanizer`) | Bad (AI Tell) | Good (Human, Direct) |
|---|---|---|
| **Not X, but Y** (§1) | "It's not just a dashboard, it's a command center. No guessing." | "The dashboard lists open invoices and failed webhooks so you do not have to guess." |
| **Dramatic closer** (§2) | "Caching cuts latency. That is the real win." | "Caching cuts p95 latency from 420ms to 35ms." *(Cut empty restatement.)* |
| **Deep-sounding saying** (§3) | "At its core, security is the currency of trust." | "Users leave checkout tools that drop payment webhooks." |
| **Staged run-up** (§4) | "Let's dive in. Here's what you need to know about keys:" | "Rotate API keys every 90 days in Settings > Keys." |
| **Arguing with no one** (§5) | "To be clear, I'm not saying passwords don't matter, but..." | "Enable 2FA before exporting secret keys." |
| **Forced triads** (§6) | "Fast, reliable, and seamless settlements." | "Settles on-chain in 4 seconds." |
| **Em-dash chains** (§8) | "Invoices — created via API — expire automatically." | "API invoices expire after 15 minutes." *(Use commas, colons, or periods.)* |
| **Bold-label lists** (§19) | "- **Speed:** Fast loading.\n- **Safety:** Encrypted." | "Pages load in under 1s and encrypt tokens at rest." |
| **Emoji clutter** (§20) | "🚀 **Launch Ready!** ✨ Zero setup!" | "Ready to deploy. No extra configuration needed." |

## 3. Concrete UX Microcopy (`impeccable/clarify` & `frontend-design`)

### CTAs, Navigation & Destructive Confirmations
- Use **active voice**, **sentence case**, and **specific verb + object**. Keep the exact verb across button and confirmation toast.
  - *Bad:* Button `"Submit"` -> Toast `"Success!"`
  - *Good:* Button `"Publish invoice"` -> Toast `"Invoice published"`
  - *Bad (destructive):* `"Are you sure? [Yes] [No]"`
  - *Good (destructive):* `"Delete API key prod_live? Existing webhooks using this key will stop immediately. [Delete API key] [Cancel]"`
- Name controls by what the user manages, not internal plumbing: `"Notification preferences"`, not `"SMTP webhook config"`.

### Forms & Validation
- Always render a persistent `<label>`. Use `placeholder` strictly for format examples, never as a replacement label:

```tsx
{/* DON'T: placeholder as label, vague error blaming the user */}
<input placeholder="Phone Number *" />
<span className="error">Invalid input!</span>

{/* DO: persistent label, format hint upfront, actionable fix */}
<label htmlFor="phone">Phone number</label>
<input id="phone" placeholder="+14155550199" aria-describedby="phone-hint" />
<p id="phone-hint">Include country code (E.164 format).</p>
<p role="alert">Enter a country code starting with +, for example +14155550199.</p>
```

### Actionable Errors, Empty States & Loading States
- **Errors** state **(1) what failed, (2) why (when known), and (3) how to recover**—never blame the user, crack jokes on auth/payment/deletion screens, or show raw stack/HTTP codes as the main message:
  - *Bad:* `"Error 500: Oops! Something went wrong 😅"`
  - *Good:* `"Could not save webhook URL because the endpoint returned 403. Allowlist our IP or verify the signing secret, then try again."`
- **Empty states** distinguish first use vs. zero search matches vs. permission blocks:
  - *Bad:* `"No data"`
  - *Good (first run):* `"No invoices yet. Create a test invoice to verify webhook delivery."`
  - *Good (filtered):* `"No invoices match 'paid'. Clear filters to see all 14 invoices."`
- **Loading states** name the real operation instead of fake progress:
  - *Bad:* `"Loading... Almost there!"`
  - *Good:* `"Verifying transaction on Base..."`

## 4. Zero Fake Social Proof

Never invent customer quotes, star ratings, partner logos, `"Trusted by 10,000+ teams"`, or `"experts argue"` authority claims. Use real verifiable product facts or omit proof blocks entirely.
