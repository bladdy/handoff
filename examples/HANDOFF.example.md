# Handoff — order confirmation emails via outbox

> **Ancla / Anchor** — 2026-11-28 18:42 CET · `~/code/checkout-service` · VCS: `git`
> branch `feat/outbox-emails` · HEAD `7c41e8a` · tree **dirty** (4 modified, 2 untracked)
> **Transfers to:** `agent` · **Supersedes:** —

## 1. Objetivo / Goal

Order confirmation emails must survive a mail-provider outage. Today `createOrder` sends via Resend and drops the promise result, so a provider 500 loses the email silently. We are moving to a transactional outbox: rows written in the order transaction, delivery by a worker with exponential backoff.

**Definition of done / Definición de done**
- [ ] `outbox` rows are written inside the order transaction and roll back with it
- [ ] The worker retries with backoff and stops after 5 attempts, leaving rows queryable
- [ ] E2E: provider returns 503 twice, then recovers → exactly one email delivered
- [ ] Ops runbook with the "stuck rows" query and a dashboard panel

Reader prerequisites: Node 20, pnpm 9, Docker (local Postgres).

## 2. Dónde me quedé / Where I stopped

Schema, migration and the enqueue path are done, pushed and covered by tests. The worker is written but its backoff math is wrong — milliseconds treated as seconds — so retries fire ~1000× too early. The e2e test exists and fails at attempt 3 for that reason. Ops work has not started. The worker work is uncommitted.

| # | Ítem | Estado | Evidencia | Verificado |
|---|------|--------|-----------|------------|
| 1 | `outbox` table + migration `0042` | done | `migrations/0042_outbox.sql`; applied to `dev` and `staging`; `pnpm db:migrate` is a no-op locally | pending |
| 2 | Enqueue inside the order transaction | done | `src/orders/create.ts:57`; `orders.test.ts > rolls back enqueue with order` passes | pending |
| 3 | Worker with exponential backoff | in progress | `src/workers/outbox.ts:41` compiles; `outbox.test.ts` 4/6 passing | pending |
| 4 | E2E "provider down then up" | in progress | `e2e/outbox.spec.ts` fails at attempt 3: `deliveries` receives 0, expected 1 | pending |
| 5 | Ops runbook + dashboard panel | todo | — | pending |
| 6 | Replace the direct Resend call | dropped | covered by row 2; old call removed from `src/orders/create.ts` | — |

Uncommitted: `src/workers/outbox.ts`, `src/workers/outbox.test.ts`, `e2e/outbox.spec.ts`, `package.json`. Untracked: `e2e/fake-provider.ts`, `docs/notes-outbox.md`.

## 3. Archivos en uso / Files in play

| Ruta | Rol | Estado | sha256 |
|---|---|---|---|
| `migrations/0042_outbox.sql` | outbox table + index on `next_attempt_at` | done — applied to `dev` and `staging` | — |
| `src/orders/create.ts` | order write + enqueue in one transaction | done | — |
| `src/db/schema.ts` | `outbox` type | done | — |
| `src/workers/outbox.ts` | claim, send, schedule retry | **incomplete** — backoff math | — |
| `src/workers/outbox.test.ts` | unit coverage incl. backoff | 4/6 passing | — |
| `e2e/outbox.spec.ts` | outage then recovery scenario | failing at attempt 3 | — |
| `e2e/fake-provider.ts` | stub flip-able to 503 on port 4010 | done, untracked | — |

Untracked and not to be committed: `docs/notes-outbox.md` (scratch, contains a real staging URL).

## 4. Qué cambié / What I changed

- `src/orders/create.ts:57` — removed the fire-and-forget Resend call; inserts an `outbox` row in the same transaction.
- `migrations/0042_outbox.sql` — new table, unique index on `(order_id, kind)`, index on `next_attempt_at`.
- `src/workers/outbox.ts:41` — claim via `FOR UPDATE SKIP LOCKED`, send, then schedule. Scheduling is the broken part.
- `e2e/fake-provider.ts` — HTTP stub that returns 503 for the first N requests.

| Decisión | Por qué | Alternativa rechazada |
|---|---|---|
| Transactional outbox in Postgres | No new infrastructure for ~60 emails/day; atomic with the order write | SQS / BullMQ — a second datastore and a second failure mode for 60 messages/day |
| Retry state in the DB, not process memory | Survives deploys; the worker runs 2 replicas | In-memory retry queue — loses pending mail on every deploy |
| Resend over SES | SES production access stuck in review for two weeks | SES — revisit above ~10k/month, where Resend pricing stops scaling |
| Claim with `SELECT … FOR UPDATE SKIP LOCKED` | Two replicas otherwise pick the same row and double-send | Advisory locks — coarser, shared across the whole worker |

## 5. Qué falló y por qué / What failed and why

| Problema | Síntoma | Causa raíz | Estado |
|---|---|---|---|
| Retries fire immediately | `backoff` shows `nextAttemptAt` ~1000× too small | `computeNextAttempt` treats `attempts` as seconds but the column is `timestamptz` (ms) | open |
| e2e never sees the delivery | `expect(deliveries).toHaveLength(1)` receives 0 | Downstream of the bug above: row is retried before the provider recovers | open |

**Gotchas**
- `pnpm test` without `docker compose up -d postgres` fails with `ECONNREFUSED :5432`, which looks like a worker bug and is not.
- `outbox.test.ts` calls `vi.useFakeTimers()`; missing `vi.useRealTimers()` in `afterEach` makes the *next* spec hang with no output. The e2e file already has it — keep it.
- A killed e2e run leaves the stub on port 4010; the next run hits a stale provider. `lsof -ti:4010 | xargs kill`.
- `.env.test` must contain `RESEND_API_KEY=test_key`, not a real key. The worker refuses to boot without the variable.
- Migration `0042` is already applied to `staging`; editing it means a manual rollback. Add `0043` instead.

**Intentos descartados / Discarded attempts**
- `setTimeout` inside the worker process: lost on deploy, and the healthcheck requires an idle-able process.
- A single `attempts` counter column without `next_attempt_at`: forced a full-table scan on every tick and reordered retries.

## 6. Siguiente paso / Next step

> In `computeNextAttempt`, store `nextAttemptAt` in **milliseconds**: `Date.now() + 2 ** attempts * 1000`, with `attempts` 1-based.

```bash
docker compose up -d postgres
pnpm test src/workers/outbox.test.ts -t "backoff"
```

**Resultado esperado / Expected result:** 6/6 passing. Currently 4/6; both failures report `nextAttemptAt` about 1000× smaller than the asserted value.

After that, `pnpm test:e2e -- outbox` should flip row 4 to done. If it does not, read the Gotchas before debugging the spec.

**Bloqueos / Blockers**
- Who deletes delivered rows, and with what retention? — owner: @plataforma — blocks row 5.
- Should a permanently failed row page anyone, or only surface on the dashboard? — owner: @sre — blocks row 5.

## Reglas duras / Hard rules

- Do not switch the worker to `setInterval` or `while (true)`; the deploy healthcheck requires an idle-able process.
- Do not drop the unique index on `outbox (order_id, kind)`; it is the only protection against duplicate sends.
- Do not commit `.env.test` or `docs/notes-outbox.md`.
- Do not change the public signature of `createOrder`; three call sites outside this repo depend on it.

## Preguntas abiertas / Open questions

- [ ] Do we need a `kind` other than `order_confirmation` before shipping? — owner: product — not blocking
- [ ] Retention policy for delivered rows — owner: @plataforma — blocks row 5

---

## Resume prompt

```text
Continue work in ~/code/checkout-service on branch feat/outbox-emails (HEAD 7c41e8a).
Read HANDOFF.md first, then src/workers/outbox.ts, src/workers/outbox.test.ts and e2e/outbox.spec.ts.
Goal: order confirmation emails survive a provider outage, exactly once.
Start with §6: run the two commands and report the output before editing anything.
Do not redo anything marked confirmed or already done in §2.
Constraints: no setInterval; do not modify migration 0042 (already in staging); keep pnpm.
When the unit test is green, run `pnpm test:e2e -- outbox`, then update §2 and §6.
```
