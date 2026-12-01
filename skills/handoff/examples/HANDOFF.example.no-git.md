# Handoff — booking form on the bakery site

> **Ancla / Anchor** — 2026-11-30 09:15 -03 · `D:\clientes\panaderia-sol` · VCS: `none`
> OS `Windows 11` · fingerprint `214 files · combined sha256 3f9c1ab2…`
> **Transfers to:** `human` · **Supersedes:** `.handoff/archive/HANDOFF-20261124T1730Z.md`

## 1. Objetivo / Goal

The bakery takes cake orders by phone. They want a booking form on the static site that emails the order to the shop and saves a copy locally, so a lost email does not lose the order.

Done when the owner can submit a test order from her phone, the shop receives the email, and the order appears in `pedidos/2026-11.csv`.

**Definition of done / Definición de done**
- [ ] Form validates name, phone, date and cake size
- [ ] Submission reaches `pedidos@panaderiasol.example` (verified with a real send)
- [ ] Each order is appended to `pedidos/2026-11.csv`
- [ ] Owner confirms it works on her phone
- [ ] Site still loads under 400 KB and works with JavaScript disabled

## 2. Dónde me quedé / Where I stopped

The form and client-side validation are finished and tested in the browser. Submission currently fails: the shared host blocks outbound SMTP, so `mail()` returns false and no email leaves. The CSV write works only when the mail step is skipped. Nothing is uploaded to the live site yet — everything runs in the local copy.

| # | Ítem | Estado | Evidencia | Verificado |
|---|------|--------|-----------|------------|
| 1 | Form markup + accessibility | done | `sitio/pedidos.html`; keyboard-only pass, labels present | pending |
| 2 | Client-side validation | done | `sitio/js/pedidos.js:44`; tested in Chrome and Firefox | pending |
| 3 | Server handler + CSV append | done | `sitio/api/pedido.php:31`; writes `pedidos/2026-11.csv` on local XAMPP | pending |
| 4 | Email delivery | blocked | `mail()` returns false; host blocks port 25 | pending |
| 5 | Live upload | todo | — | pending |
| 6 | Owner test on phone | todo | — | pending |

## 3. Archivos en uso / Files in play

| Ruta | Rol | Estado | sha256 |
|---|---|---|---|
| `sitio/pedidos.html` | booking page | done | `9c2e7f41…` |
| `sitio/js/pedidos.js` | validation + fetch to the API | done | `b41d0c88…` |
| `sitio/api/pedido.php` | validate, append CSV, send mail | **incomplete** — mail step | `7ae5530d…` |
| `pedidos/2026-11.csv` | order log, header present | done | `10f9c3aa…` |
| `sitio/css/estilos.css` | form styles, mobile first | done | `d3b8e612…` |

There is no repository: every change is uncommitted. The fingerprint is the only way to tell whether these files changed since the handoff.

## 4. Qué cambié / What I changed

- `sitio/pedidos.html` — new page with the form; linked from `index.html` and the footer of `pasteles.html`.
- `sitio/js/pedidos.js:44` — validation for name, phone (AR format), future date and cake size; shows inline errors.
- `sitio/api/pedido.php:31` — validates server-side, appends to the CSV with a lock, then attempts `mail()`.
- `pedidos/2026-11.csv` — created with the header row.

| Decisión | Por qué | Alternativa rechazada |
|---|---|---|
| PHP on the existing shared host | Already paid for, no new service, owner can keep her current plan | Node on a VPS — another bill and another thing to maintain |
| CSV on disk as the order log | Owner can open it in Excel; survives an email failure | Database — overkill for ~15 orders/month |
| Native form, no framework | Site must stay under 400 KB and work without JS | React/Vue — 10× the payload for one form |

## 5. Qué falló y por qué / What failed and why

| Problema | Síntoma | Causa raíz | Estado |
|---|---|---|---|
| No email arrives | `mail()` returns `false`; nothing in the shop inbox | Shared host blocks outbound SMTP on port 25 | workaround needed |
| Order lost when mail fails | CSV row written only after a successful send | The handler aborts before the append when `mail()` fails | open |
| Accented text garbled in Excel | "José" arrives as "JosÃ©" | CSV written as UTF-8 without BOM; Excel assumes ANSI | workaround needed |

**Gotchas**
- The host only allows mail through its own SMTP relay on port 587, with credentials in the control panel. The credentials are **not** in this file — ask the owner.
- Upload is by FTP to `public_html/`; there is no staging. Back up `sitio/` before replacing files.
- Local testing needs XAMPP with `sendmail` disabled, otherwise the send appears to succeed.
- The CSV must keep Windows line endings and a UTF-8 BOM for the owner's Excel.

**Intentos descartados / Discarded attempts**
- `mail()` with an external SMTP host: blocked, and the host hides the real error.
- Third-party form service (Formspree): adds an external dependency and the owner wants orders on her own disk.
- Writing the CSV after sending: loses the order when the mail fails — invert the order.

## 6. Siguiente paso / Next step

> Reorder the handler: append the order to the CSV first, then send the mail through the host's authenticated SMTP relay; if the send fails, mark the row `pendiente` instead of dropping it.

```powershell
# Local check first (XAMPP running)
Invoke-WebRequest -Uri "http://localhost/panaderia-sol/sitio/api/pedido.php" -Method Post -Body @{nombre="Prueba";telefono="1112345678";fecha="2026-12-10";tamano="mediano"}
Get-Content .\pedidos\2026-11.csv -Tail 2 -Encoding UTF8
```

**Resultado esperado / Expected result:** the new row appears at the end of the CSV with status `pendiente` when mail is unavailable, or `enviado` when the relay accepts it. No order is ever lost.

**Bloqueos / Blockers**
- SMTP relay credentials — owner: the bakery — blocks any real send.
- Confirmation of the shop inbox — owner: the bakery — blocks the final test.

## Reglas duras / Hard rules

- Do not store credentials in the site files; they go in `config.php`, which is excluded from uploads.
- Do not change the CSV header; the owner already has a spreadsheet reading it.
- Do not upload `pedidos/2026-11.csv`; it contains customer phone numbers.
- Do not enable directory listing on `pedidos/`.

## Preguntas abiertas / Open questions

- [ ] Should the owner get a weekly summary, or is the CSV enough? — owner: the bakery — not blocking
- [ ] What is the cutoff for same-day orders? — owner: the bakery — blocks the final copy

---

## Resume prompt

```text
Continue work in D:\clientes\panaderia-sol (no Git repository; fingerprint 214 files).
Read HANDOFF.md first, then sitio/api/pedido.php, sitio/js/pedidos.js and pedidos/2026-11.csv.
Goal: cake orders reach the shop by email and are never lost, even if the mail fails.
Start with §6: reorder the handler (CSV first, mail second) and run the local check shown there.
Do not redo anything marked confirmed or already done in §2.
Constraints: PHP only, no frameworks, no credentials in site files, keep the CSV header and UTF-8 BOM.
When local submission works, ask the owner for the SMTP relay credentials before uploading.
```
