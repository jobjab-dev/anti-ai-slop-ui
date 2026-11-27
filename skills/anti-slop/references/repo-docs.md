# Anti-Slop Repository Docs & Git Commits

Distilled from `humanizer` (§19–§26) and adapted strictly for engineering READMEs, technical docs, PR summaries, and git commits.

## 1. Human-Grade `README.md` Skeleton

Write for an engineer evaluating the repo in 30 seconds. Omit marketing hype (`revolutionary`, `next-gen`, `game-changing`).

```markdown
# webhook-verify

Lightweight TypeScript helper for verifying HMAC-SHA256 webhook signatures in Edge runtimes.

## Quick start

```bash
npm install webhook-verify
```

```ts
import { verifyWebhook } from 'webhook-verify';
const valid = await verifyWebhook(rawBody, signatureHeader, process.env.WEBHOOK_SECRET!);
```

## Non-goals and limitations

- Supports Web Crypto HMAC-SHA256 only (no RSA or Ed25519 signatures).
- Requires the raw unparsed request body string; JSON-parsed bodies will fail verification.

## License

MIT
```

## 2. Docs Anti-Patterns (Before -> After)

| Tell (`humanizer`) | Bad (AI Tell) | Good (Direct) |
|---|---|---|
| **Emoji / Title-Case headings** (§20) | `## 🚀 Blazing Fast Installation & Setup` | `## Installation` |
| **Heading echoed in line 1** (§24) | `## Performance`<br>`Speed matters. Caching cuts queries.` | `## Performance`<br>`Caching cuts repeated database queries by 80%.` |
| **Writing about the doc** (§25) | `The table below compares adapters. This function was added to replace the old loop.` | `Each adapter maps the rules to its IDE path.` *(Delete refactor narration unless in CHANGELOG.)* |
| **Chatbot residue & hype** (§2, §22) | `Here is an overview of the config. Happy coding! Exciting updates ahead!` | *(Cut opener and closer completely; end on the last concrete detail.)* |
| **Hyphen after noun** (§10) | `The test suite is well-documented and long-term.` | `The test suite is well documented for long-term maintenance.` |
| **Re-explaining known context** (§26) | *(In PR reply)* `As you know, our auth uses JWTs. First I checked X, then Y... So I'll split the PR.` | `Agreed. I'll keep this PR scoped to `/auth/callback` and open a separate ticket for the backfill.` |

- Keep straight quotes (`"`), exact file paths/flags/commands, and minimal bolding (never bold every bullet prefix when plain prose reads cleaner).

## 3. Conventional Commits & PR Summaries

Use `<type>(<scope>): <imperative summary <= 72 chars>` (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`). Add a body **only** if the *why* or breaking change is non-obvious.

```text
# DON'T: Vague AI buzzword commit + redundant diff narration
feat: enhance and streamline auth robustness and security landscape
- Updated route.ts to improve redirect handling
- Added cleaner error messages for better developer experience

# DO: Specific, verifiable, imperative
fix(auth): restrict oauth callback next param to relative paths

Prevents open-redirect phishing via protocol-relative URLs (//evil.com).
```

- **PR Summaries**: 2–4 factual bullets covering (1) what changed, (2) why, and (3) exact test/build commands run and their result.
