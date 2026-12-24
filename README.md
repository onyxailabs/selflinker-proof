<div align="center">

# 🔗 SelfLinker V1

### Connect all your apps. Automate locally. No server. No per-task bill.

**Free, local-first workflow automation in a ~0.6 MB download — zero npm dependencies,
no Python, no Docker required, no account. Your data and API keys never leave your machine.**

[![Node](https://img.shields.io/badge/Node-18%2B-339933?logo=node.js&logoColor=white)](#quick-start)
[![Dependencies](https://img.shields.io/badge/npm_dependencies-0-brightgreen)](#why-selflinker)
[![Download size](https://img.shields.io/badge/download-~0.6_MB-blue)](#why-selflinker)
[![Community](https://img.shields.io/badge/Community-free_forever-success)](#pricing)
[![Templates](https://img.shields.io/badge/templates-384-orange)](#384-templates-29-industries)
[![Connectors](https://img.shields.io/badge/connectors-654-purple)](#connectors--verified-honestly)
[![Tests](https://img.shields.io/badge/proof-node_--test-black?logo=node.js&logoColor=white)](#verify-it-yourself)
[![Website](https://img.shields.io/badge/website-onyxailabs.me%2Fselflinker-0ea5e9)](https://onyxailabs.me/selflinker/)

[**🌐 Website**](https://onyxailabs.me/selflinker/) ·
[**⬇️ Download**](https://onyxailabs.gumroad.com/l/selflinker) ·

[**▶️ Quick start**](#quick-start) ·
[**🧪 Verify it yourself**](#verify-it-yourself) ·
[**🧩 Templates**](#384-templates-29-industries) ·
[**🤝 Contribute**](#contributing)

</div>

---

> **The 10-second pitch:** Zapier and Make bill you for every task and hold your
> data on their servers. n8n and Activepieces are great — but heavy to self-host.
> SelfLinker runs **unlimited workflows on your own computer**, free forever,
> with a built-in CRM, AI agents, MCP, WhatsApp templates and 384 ready-made
> business workflows — in one tiny download you can double-click.

|  | SelfLinker | Zapier / Make | n8n / Activepieces (self-hosted) |
|---|---|---|---|
| **Price for local runs** | **$0 forever** (Community core) | Per-task / per-credit billing | $0 license + your server |
| **Where your data lives** | **Your computer only** | Their cloud | Your server |
| **Setup** | **Double-click / one command** | Sign up | Docker + SSL + backups |
| **Download size** | **~0.6 MB, 0 npm deps** | — (cloud) | Hundreds of MB |
| **Built-in CRM + WhatsApp packs** | ✅ Yes | ❌ | ❌ (build it yourself) |
| **AI + MCP built in** | ✅ Any model, your key | Paid add-ons | ✅ |
| **Ecosystem maturity** | 🌱 Young — growing in public | Mature | Mature |

*Honest note: n8n/Activepieces have larger, more mature node ecosystems today.
SelfLinker wins on weight, price, setup time and business-ready packs — and
every claim below is checkable in this repo.*

---

## ✨ Why SelfLinker

|  |  |
|---|---|
| 🪶 **Tiny & instant** | ~0.6 MB zip, **zero npm dependencies**, Node.js built-ins only. No Electron, no Chromium, no Redis, no PostgreSQL to install. |
| 🔒 **Private by design** | Workflows, CRM leads, credentials and logs stay on your machine. Local mode makes **zero contact** with our servers. Secrets are AES-256-GCM encrypted and stripped from every export. |
| ♾️ **Unlimited local runs** | No per-task, per-credit or per-execution bill. Run 10 or 10,000 workflows — the meter doesn't exist. |
| 🧩 **384 templates, 29 industries** | Clinics, restaurants, ecommerce, agencies, real estate, WhatsApp commerce and 23 more — install a whole industry pack in one click. |
| 🔌 **654 connectors, verified honestly** | 61 curated specs **probed live** (evidence you can re-run). The rest are labelled L1 specs — never dressed up as "managed integrations". |
| 🤖 **AI + MCP inside** | OpenAI, Claude, Gemini, Ollama (local, no key), Groq, DeepSeek and any OpenAI-compatible endpoint — your key, your bill, or fully offline with Ollama. Built-in MCP client **and** server. |
| 📱 **WhatsApp-first business packs** | Official Meta WhatsApp Cloud API + Twilio and 25+ messaging providers. Opt-in only, template rules respected — no unofficial scrapers that get numbers banned. |
| 🛡️ **Stress-tested in public** | 87 automated checks: pagination styles, CSRF/DNS-rebinding, sandbox escape, license forgery, SSRF, ReDoS, secret leaks. Run them yourself — see [Verify it yourself](#verify-it-yourself). |

---

## 🚀 Quick start

> **Requirements:** Node.js 18+ (22+ unlocks the built-in SQLite store; older
> versions fall back gracefully). That's it. No Python. No Docker. No account.

**Option 1 — Download (easiest, Windows / Mac / Linux)**

1. Get the zip from [onyxailabs.gumroad.com/l/selflinker](https://onyxailabs.gumroad.com/l/selflinker) — Community core is free forever.
2. Unzip and double-click `SelfLinker-Windows.bat` / `SelfLinker-Mac.command` / `SelfLinker-Linux.sh`.
3. Your browser opens at `http://127.0.0.1:8765` — run the 1-click test workflow and watch a sample lead land in the CRM.

**Option 2 — From this repo**

```bash
git clone https://github.com/onyxailabs/selflinker-proof.git
cd selflinker-proof
node --test            # prove the claims first (no npm install needed)
node cli/selflinker.js # start the local engine → http://127.0.0.1:8765
```

**Option 3 — Always-on (24/7)**

```bash
docker compose up -d   # any $5 VPS — webhooks keep working while your laptop sleeps
```

Or expose your local runner with a free **Cloudflare Tunnel** for a stable
HTTPS webhook URL — no port-forwarding. Optional companions (cloudflared,
restic, age, Ollama, Caddy) are detected and planned, never bundled or
auto-run. See [OPEN-SOURCE.md](OPEN-SOURCE.md).

> 📦 `npx selflinker` is coming — the npm package is built and awaiting
> publish verification. Until then, the zip / repo / Docker routes above are
> the real ones. We don't advertise commands that don't work yet.

---

## 🧪 Verify it yourself

This repo exists so you never have to trust our marketing. Everything runs
with **Node's built-ins only** — no Jest, no Mocha, no `npm install`:

```bash
node --test                    # proof suite: store, entitlement, templates, verified connectors
node tools/stress-test.js      # 63-check security + pagination stress suite
node tools/verify-connectors.js  # re-probe the 61 verified connector specs live
```

**What gets checked:** SQLite store (CRM, execution history, dead-letter
queue) · free-Community entitlement (core never locks) · cron matching ·
secret stripping on export · template search/install · pagination
(next / relative / cursor / offset / page / Link-header / loop detection /
429 / cross-origin auth strip) · CSRF & DNS-rebinding guards · code-node
sandbox escape attempts · license forgery rejection · path traversal · SSRF ·
ReDoS · SMTP injection · concurrency.

CI runs the same suites on Node 20 / 22 / 24 on every push.

---

## 🧩 384 templates, 29 industries

Not toy demos — real node chains (webhook/schedule → dedupe/AI/approval →
CRM → WhatsApp template → log) with sample data, setup steps and honest
`QUEUED` states when a credential is missing. **Every one of the 384 passes
a zero-key sample run.**

<details>
<summary><b>Browse the industries</b> (click to expand)</summary>

| Industry | Templates | Industry | Templates |
|---|---:|---|---:|
| Marketing & Social | 22 | Hotels & Travel | 12 |
| Ecommerce | 21 | Home Services | 12 |
| Clinics & Health | 20 | Retail & Kiryana | 12 |
| Ops / HR / Finance | 20 | Creators & YouTube | 12 |
| Agencies & Freelancers | 18 | SaaS & IT | 12 |
| Education | 16 | Personal Productivity | 12 |
| Restaurants | 15 | WhatsApp Commerce | 12 |
| Support | 15 | Automotive · Legal · Construction | 10 each |
| Real Estate | 14 | Logistics · Wedding · NGOs | 10 each |
| Leads & CRM | 14 | Manufacturing · Finance & Agents | 10 each |
| Salon & Fitness | 14 | Email & Newsletter | 10 |
| AI & MCP | 13 | Agriculture | 8 |

</details>

```bash
selflinker templates search clinic        # find templates
selflinker templates packs                # list industry packs
selflinker templates install-pack "Clinics & Health"   # install a whole industry
```

Highlights: COD order confirmation · clinic no-show rescue · lab-report
delivery · rent reminders · proposal follow-ups · AI support triage ·
cart recovery · review requests · invoice reminders.

---

## 🔌 Connectors — verified, honestly

**654 connectors / 3,276 actions** in the catalog. But a big number is cheap,
so we label every connector with a verification level — and publish the proof:

| Level | Count | Meaning |
|---|---:|---|
| 🟢 **L3_PUBLIC** | 13 | Real unauthenticated call succeeded — works today, no key |
| 🟡 **L2_ENDPOINT_LIVE** | 39 | Endpoint + auth behaviour verified live; your key's test call earns L3 |
| 🔵 **TENANT_SPEC** | 8 | Real spec; probe needs your store/domain (Shopify, WooCommerce, Jira…) |
| ⚪ **LOCAL_ONLY** | 1 | Runs on your machine (Ollama) |
| 🔴 **UNREACHABLE** | 0 | Probe failed — shown honestly, never hidden |

The remaining catalog stays **L1 spec** until a real test call proves it.
Missing a connector? Type its name — SelfLinker auto-builds it from the
provider's public OpenAPI spec and labels the result honestly (L0–L3).
Illegal routes (unofficial WhatsApp mods, bulk spam, fake engagement,
captcha bypass) are refused with a legal alternative.

**Interoperability, no lock-in:** import workflows from **n8n, Activepieces
and Make**; export back to n8n format (secrets always stripped). Your data
is exportable even if you never pay us a cent.

---

## 🏗️ How it works

```mermaid
flowchart LR
    A["⚡ Trigger<br/>webhook · schedule · manual"] --> B["🧩 Workflow canvas<br/>drag & drop nodes"]
    B --> C["🤖 AI / MCP<br/>your key or local Ollama"]
    B --> D["🔌 Connectors<br/>654 apps · official APIs"]
    B --> E["📱 WhatsApp / Email / SMS<br/>opt-in, template-safe"]
    B --> F["🗄️ Built-in CRM<br/>SQLite, on your disk"]
    F --> G["📊 Executions · rerun<br/>dead-letter · audit"]
```

- **Engine:** Node.js standard library only — HTTP server, workflow runner,
  cron scheduler, webhook receiver with idempotency dedupe, retries with
  backoff, dead-letter queue, error workflows, sub-workflows, pin data.
- **Store:** built-in `node:sqlite` (WAL mode) for CRM, run history and
  dead-letter — no native addons to compile, no database server to run.
- **Credentials:** named, AES-256-GCM encrypted vault; own-client OAuth
  (PKCE) for 20 providers; tokens only ever sent to the provider's own hosts.
- **Canvas:** drag-and-drop builder with live node-to-node execution,
  per-node output inspection, undo/redo, minimap.
- **Magic Autopilot:** Leak Hunter (finds money leaks in your real local
  data), What-If Simulator (dry-run proof before you go live), Self-Heal
  (error → diagnosis → patched workflow).

---

## 💰 Pricing

|  | Community | Pro | Agency |
|---|---|---|---|
| **Price** | **$0 forever** | $19/mo | $49/mo |
| Unlimited local runs & workflows | ✅ | ✅ | ✅ |
| 654-connector catalog · AI (own key) · MCP | ✅ | ✅ | ✅ |
| Webhooks · cron · executions · rerun | ✅ | ✅ | ✅ |
| n8n / Activepieces / Make import · n8n export | ✅ | ✅ | ✅ |
| Built-in CRM + Magic Autopilot | — | ✅ | ✅ |
| 384 templates / 29 industry packs | — | ✅ | ✅ |
| Support | Community | Priority | Priority + agency pack |

14-day Pro trial, no card. When it ends, **execution never stops** — you
fall back to the free Community core. Your builder, data and exports are
always yours.

---

## 🗺️ Roadmap

- [x] Free Community core · 384 templates · 61 live-probed connectors
- [x] Built-in SQLite · Cloudflare Tunnel option · public proof repo
- [ ] npm publish → `npx selflinker` for everyone
- [ ] Managed 1-click OAuth (Google/Meta review in progress)
- [ ] Community template gallery + connector verification leaderboard
- [ ] Signed one-click installers (Windows / Mac)

---

## ❓ FAQ

<details>
<summary><b>Is it really free? What's the catch?</b></summary>

The Community core — unlimited local runs, the full catalog, AI with your
own key, MCP, webhooks, cron — is $0 forever with no license lock. Pro
($19/mo) adds the business pack: CRM, Magic Autopilot, templates, support.
That's the whole model.
</details>

<details>
<summary><b>Do I need Python or Docker?</b></summary>

No. Node.js 18+ only. Double-click launchers included. Docker is an
*option* for 24/7 VPS hosting, never a requirement.
</details>

<details>
<summary><b>What happens when my laptop sleeps?</b></summary>

Local workflows pause — that's physics. For always-on webhooks, run the
Docker image on a $5 VPS, or use the Cloudflare Tunnel option for a stable
HTTPS URL to your machine.
</details>

<details>
<summary><b>How is this different from n8n / Activepieces?</b></summary>

They're mature and excellent, with bigger ecosystems today. SelfLinker is
~0.6 MB with zero dependencies (vs hundreds of MB), double-click setup (vs
Docker/SSL/backups), and ships CRM + WhatsApp business packs built in.
Import/export keeps you free to move either way.
</details>

<details>
<summary><b>Are the 654 connectors all "real"?</b></summary>

61 are curated specs probed live with published evidence you can re-run.
The rest are honestly-labelled L1 specs that become verified (L3) after
your own test call. We never claim managed integrations we haven't proven,
and a missing credential always shows `QUEUED` — never a fake "sent".
</details>

<details>
<summary><b>Is my data sent anywhere?</b></summary>

No. Local mode makes zero contact with our servers. The only outbound calls
are the ones your workflows make, to providers you configured, with your
own keys. Optional managed sign-in (in provider review) is opt-in only.
</details>

---

## 🤝 Contributing

The fastest way to make SelfLinker better — and to grow the verified
ecosystem — is in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Verify a connector** — run a real test call with your own key, submit
   the result (never your secret), and it moves to L3 for everyone.
2. **Share a template** — secret-free export + the business outcome it drives.
3. **Report bugs** with `selflinker doctor` output (secrets are never in it).

Security issues: please report privately first — see [SECURITY.md](SECURITY.md).

---

## 📄 License & attribution

Community core: see [LICENSE-COMMUNITY.md](LICENSE-COMMUNITY.md).
Built on open foundations with respect — Node.js built-ins, SQLite (public
domain), and optional companions (cloudflared, restic, age, Ollama, Caddy)
under their own licenses. Full attribution: [NOTICE.md](NOTICE.md) ·
model explained: [OPEN-SOURCE.md](OPEN-SOURCE.md).

<div align="center">

### ⭐ If SelfLinker saves you a per-task bill, a star helps other builders find it.

**[🌐 onyxailabs.me/selflinker](https://onyxailabs.me/selflinker/)** ·
**[⬇️ Download free](https://onyxailabs.gumroad.com/l/selflinker)**

Made with care by **Onyx AI Labs** — Muhammad Mohsin, Pakistan 🇵🇰

</div>

V1 only — source-available proof. Website: https://onyxailabs.me/selflinker/ · Gumroad: https://onyxailabs.gumroad.com/l/selflinker
