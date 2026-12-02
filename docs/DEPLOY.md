# CNS Newsletter Hub — Deploy & Maintain

*Connecting Nurses Systemwide · Keck Medicine of USC — USC Norris · a small set of self-contained HTML pages, no build step*

## What this is (new 2-part structure)
The hub is now split into a lean **current issue** page and a separate **archive**, so readers land on what's new and explore the back catalog only when they want to.

```
cns-newsletter-hub/
├── index.html      ← CURRENT ISSUE only (V1N3) + on-page Submit + "Explore the archive" link
├── archive.html    ← the shelf: a card per past Vol|No with a summary → opens the full edition
├── v1n2.html       ← full August 2026 edition (rebuilt from Genially → native HTML)
├── v1n1.html       ← full June 2026 inaugural edition (rebuilt from Genially → native HTML)
└── (v1n3.html, v1n4.html … added as issues roll off "current" — see below)
```

Every page is one self-contained file (no dependencies, works inside a Teams Website tab). `index.html`, `archive.html`, and every past edition share the same design system, so they read as one publication.

## Deploy (your existing pattern)
1. New GitHub repo (e.g. `cns-newsletter-hub`) → drop in **all** the HTML files → **Settings ▸ Pages ▸ Deploy from branch (main /root)**.
2. In Teams, the newsletter channel gets three Website tabs (see `TEAMS_SETUP.md`): **Current Issue** → the Pages URL (`index.html`), **Archive** → `…/archive.html`, **Submit** → the Microsoft Form. The archive and editions link to each other with plain relative links, so one deploy wires the whole set.
3. GitHub Pages is **public** — this content is education-only and PHI-free, matching your FP-ICU hub rule. Keep any Keck-specific values behind SharePoint policy links, not on the page.

## Three things to set before it's live (near the bottom of `index.html`, in `CONFIG`)
1. **Content Submission Form (Microsoft Forms)** — the on-page Submit section mirrors your real form's five intake types (topic idea / clinical question / story from the floor / overheard moment / event-resource), with credit-or-anonymous branching.
   - `formEmbedSrc` → Forms ▸ *Collect responses* ▸ **Embed** ▸ copy the `src` (puts the form inline on the page).
   - `formLink` → the normal share URL (`https://forms.cloud.microsoft/r/...`) — the new-tab fallback if your tenant blocks embedded Forms in Teams, and the URL you point the dedicated **Submit** tab at.
2. **Poll endpoint** → `pollEndpoint` turns on one-tap polls / quiz / access metrics (see `METRICS_SETUP_KIT.md`). `enableAccessMetrics: true/false` toggles the visit beacon; `turnstileSiteKey` adds bot protection. Until set, every click records locally only.
3. **Confirm issue numbering/dates** in the `ISSUES` array and in `archive.html`.

## Publishing the next edition (HTML-native, going forward)
Each edition is built as HTML right in `index.html` — the current issue always lives there. When a new issue is ready, the outgoing one moves to the archive as its own frozen file:

1. **Snapshot the outgoing issue.** Copy the live `index.html` → `v1n3.html` (name it for whatever's *currently* featured). That frozen copy **is** the archive entry — open it and it shows that issue exactly as it ran.
   *(Tidy step: in the snapshot, swap the top nav for the archived-edition nav — `← Archive` / `Current Issue →` — like `v1n1.html`/`v1n2.html` already have. Optional but keeps it consistent.)*
2. **Add it to the archive.** In `archive.html`, add one `arch-card` for the outgoing issue (cover Vol|No, date, a one-line summary of what's inside, and `<a class="btn" href="v1n3.html">Open edition →</a>`). Drop the "Current" badge from the card that's no longer current.
3. **Write the new issue** into `index.html`: edit the Featured sections, bump the `issue-head` (Vol/No, title, date), and update the `ISSUES` array's `current` entry (its `code`, e.g. `V1N4`, tags that issue's metrics rows).
4. **Deploy.** The Teams tabs point at the live URLs, so they update the moment Pages redeploys — nothing to re-add in Teams.

No templates, no build step. Each past edition is just a saved HTML file in the repo; the archive is a hand-maintained shelf of cards pointing at them.

## The two founding issues (June & August 2026)
V1N1 and V1N2 were originally built in **Genially**. They've been **rebuilt as native HTML editions** (`v1n1.html`, `v1n2.html`) from the Genially offline exports, so the whole archive is one durable, self-hosted set that survives even if Genially doesn't. The live Genially links still exist if you ever want them, but the archive no longer depends on them.

## Collected interactions — one flow, one list
The **one-tap polls**, the **OCN quiz**, and a **page/tab access beacon** all post to a single HTTP-triggered Power Automate flow → one SharePoint list. The turnkey build (list, flow click-by-click, Power BI dashboard, test checklist) is in **METRICS_SETUP_KIT.md** (deeper reference in **POLL_PIPELINE.md**; list provisioned with **provision-CNS_Poll_Responses.ps1**). Set `CONFIG.pollEndpoint` to the flow URL to turn it on. **Premium Power Automate** (HTTP trigger) is required; data stays in your M365 tenant. *Archived editions (`v1nX.html`) are static — their poll bars are shown for the record and don't collect; only the current `index.html` posts.*

## Studio log (this build)
- **Restructure:** split the single 3-tab hub into `index.html` (current issue only, with on-page Submit + archive link) and a standalone `archive.html` shelf. Removed the in-page hash-router.
- **Archive editions:** decoded both Genially offline exports (`window.dataBase64` JSON) and rebuilt V1N1 + V1N2 as faithful native-HTML editions in the shared design system.
- **Tested:** headless render of all four pages — zero console errors, cross-links verified.
