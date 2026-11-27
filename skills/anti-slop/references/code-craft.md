# Anti-Slop Code Craft

Distilled from `karpathy-guidelines` (omitting planning/test loops handled by `superpowers`). Every rule below applies to production and script code.

## 1. Surface Assumptions Before Coding

When a requirement admits multiple interpretations, state your assumption and ask or propose the simplest default before writing 100 lines of guesswork:

```text
// GOOD: Surface ambiguity in 2 lines before editing
"Delete account can either (A) hard-delete rows immediately or (B) decouple tax invoices via ON DELETE SET NULL.
Unless specified otherwise, I will implement (B) to preserve accounting records."
```

## 2. Simplicity First (No Speculative Abstractions)

Write the smallest clean implementation that solves today's requirement. Do not build factories, strategy interfaces, or option bags for single-use code.

```ts
// DON'T: Over-engineered single-use strategy factory
interface Notifier { send(to: string, msg: string): Promise<void>; }
class EmailNotifier implements Notifier {
  constructor(private readonly opts: { retries?: number; dryRun?: boolean } = {}) {}
  async send(to: string, msg: string) { await resend.emails.send({ to, subject: 'Alert', text: msg }); }
}
export function createNotifier(kind: 'email', opts?: { retries?: number; dryRun?: boolean }): Notifier {
  if (kind === 'email') return new EmailNotifier(opts);
  throw new Error(`Unsupported kind: ${kind}`);
}
```

```ts
// DO: Direct, readable helper (easy to extract later if a second channel actually arrives)
export async function sendAlertEmail(to: string, text: string): Promise<void> {
  await resend.emails.send({ to, subject: 'Alert', text });
}
```

## 3. Surgical Changes (Touch Only Requested Lines)

Every modified line must trace directly to the task. Match local style and never reformat or rename unrelated code in the same diff.

```diff
// DON'T: Opportunistic reformatting + unrelated helper rename inside a bugfix diff
-function calcFee(amount: number) {
-  return amount * 0.01
+export function calculateGatewayFee(amount: number): number {
+  return Math.round(amount * 100) / 10000;
 }
 function parseExpiry(raw: string) {
-  return Number(raw) * 1000;
+  const ms = Number(raw) * 1000;
+  return Number.isFinite(ms) ? ms : 0;
 }
```

```diff
// DO: Surgical 2-line fix + clean up only orphans YOUR edit created
 function parseExpiry(raw: string) {
-  return Number(raw) * 1000;
+  const ms = Number(raw) * 1000;
+  return Number.isFinite(ms) ? ms : 0;
 }
```

- **Orphan rule**: Delete unused imports/variables created by *your* change. If you spot pre-existing dead code nearby, mention it in your final note instead of silently deleting it.

## 4. Comments ("Why", Never "What") & Zero Dead Code

- **Explain invariants, edge cases, or external constraints**—never narrate syntax or past refactors.

```ts
// DON'T: Syntax narration + document-history comment + leftover dead code
// Loop through items and hash each key (replaces old array lookup that was slow)
// const legacyMap = new Map();
for (const item of items) {
  keys.push(sha256(item.id));
}
```

```ts
// DO: Explains WHY this constraint exists
// Stripe rejects idempotency keys >255 chars; SHA-256 fixes length regardless of payload size.
for (const item of items) {
  keys.push(sha256(item.id));
}
```

- **Zero slop leftovers**: Never ship commented-out code blocks, stray `console.log` statements, `TODO` stubs in requested features, or silent `catch {}` blocks that swallow failures.
