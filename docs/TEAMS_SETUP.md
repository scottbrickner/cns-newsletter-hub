# Ambulatory Oncology Nursing — Microsoft Teams Setup

*The deployment home for the CNS newsletter hub, the submissions form, and (later) Mel's engagement dashboard. One public, self-join team so any nurse in the org can find it and the issue lives where people already work.*

Owners: **Scott** + **Mel** (co-owners). Everything here is click-through — a public team is self-service, no IT ticket for a standard org.

---

## 0. Before you start
- Have ready: the newsletter **team icon** (`team-icon.png`), the three **channel banners** (`banner_announcements.png`, `banner_newsletter.png`, `banner_floortalk.png`), the **General welcome art** (`banner_welcome.png`), and the hub's **GitHub Pages URL** (where the HTML is deployed — see `DEPLOY.md`).
- Team name suggestion: **Ambulatory Oncology Nursing** (clear, searchable). The newsletter brand ("Connecting Nurses Systemwide / CNS") lives *inside* the team as icon, banners, and tab content.
- Theming reality: **Teams can't be recolored per team.** Each member sees Teams in their own light/dark theme. The newsletter "vibe" comes from the three surfaces you *can* control: the **team icon**, the **channel banners / Home tab**, and the **hub content**.

---

## 1. Create the team (public, self-join)
1. Teams → **Teams** → **+ Join or create a team** → **Create team** → **From scratch**.
2. Privacy → **Public** (*"Anyone in your org can join"*). Nurses find it in the team gallery and join themselves — no approval step.
3. Name it **Ambulatory Oncology Nursing**. Description (shows in the gallery, so make it findable):
   > Home of the *Connecting Nurses Systemwide* newsletter for ambulatory & infusion oncology nursing at Keck Medicine of USC. Current issue, archive, and a one-tap way to pitch content. Open to all nursing staff.
4. **Create**. Skip adding members — public means they come to you.

> If "Public" is hidden or self-service team creation is blocked, that's an org policy — ask your M365 admin to enable it or to create the public team and add Scott + Mel as owners.

## 2. Owners and icon
1. Team → **⋯ → Manage team → Members** → add **Mel** as **Owner**. Two owners = no single point of failure.
2. **Manage team → Settings → Team picture →** upload `team-icon.png`.

## 3. Channels (keep it lean)
Add these (*Manage team → + Add channel*, Standard, "Show for everyone"):

| Channel | Purpose | Description (paste into Edit channel) |
|---|---|---|
| **General** | Announcements — issue drops, quick asks, first thing everyone sees. | *Systemwide announcements for ambulatory & infusion oncology nursing. New issue drops, quick asks, and the things everyone should see first. Open to all nursing staff.* |
| **📣 The Newsletter** | The reading room — the hub lives here as tabs. | *The reading room. The current Connecting Nurses Systemwide issue, the full archive, and the one-tap way to pitch content — all in the tabs above.* |
| **💬 Floor Talk** | Open thread — stories, overheard moments, questions. | *The open thread. Stories from the floor, overheard moments, wins, and the questions worth an issue. Low-stakes, nurse-to-nurse — and where a lot of future content starts.* |

**Pinned first post per channel** (the banners): in **General**, post `banner_welcome.png` as a normal image post and **Pin** it (text is baked in — no Announcement needed). In **📣 The Newsletter** and **💬 Floor Talk**, start an **Announcement** post, upload the matching banner as the headline background, and type the short headline/subheading (see the banner handoff notes). Pin each.

## 4. Tabs — wire the hub into "📣 The Newsletter"
Open **📣 The Newsletter**. Add Website tabs left-to-right so reading flows naturally:

1. **Home** — **+ → Website** → `home.html` (the branded landing; leads with the current issue).
2. **Current Issue** — **+ → Website** → the hub Pages URL (`index.html`). The lean current-issue page: the issue plus an on-page **Submit an idea** section and an **Explore the archive →** link.
3. **Archive** — **+ → Website** → `…/archive.html`. The browsable shelf — a card per past Vol|No with a summary; each opens the full edition.
4. *(Later)* **Dashboard** — **+ → Power BI →** Mel's engagement report (see `METRICS_SETUP_KIT.md` Part D).

## 4b. Submit tab on General + Floor Talk
Submit lives in **two** places by design: a button **on the current-issue page itself**, *and* a dedicated **Submit** tab on the channels where people spend time but aren't reading the issue.

- In **General** and in **💬 Floor Talk**: **+ → Website** → name it **Submit an Idea** → URL = your Microsoft Form share link (`CONFIG.formLink`, e.g. `https://forms.cloud.microsoft/r/...`). *(Point it at the Form directly, not the hub — on these channels the goal is a one-click pitch, not the full issue.)*
- If a tenant blocks embedded Forms in a Website tab, the form's own share link still opens fine in-tab, or pin it as a channel **link** instead.

## 5. Pin & announce
- **General:** pin a welcome post (the `banner_welcome.png` image) — one line on what the team is, a link to **Current Issue**, and "tap **Submit an Idea** to pitch content."
- Tell people once (email / huddle / unit board QR): *"Search 'Ambulatory Oncology Nursing' in Teams → Join."* Public = that's the whole onboarding.

## 6. Go-forward: each new issue
The Website tabs point at the live hub URLs, so when a new edition deploys (the `DEPLOY.md` loop), Teams needs **nothing** — just drop a "📣 V1N4 is live" post in General with the Current Issue link.

---

## Recap
- A **public, self-join** team, co-owned by **Scott + Mel**.
- Three channels, each with a pinned branded banner.
- The newsletter lives in **📣 The Newsletter** as tabs: **Home → Current Issue → Archive → Dashboard** (later).
- **Submit** is reachable three ways: on the current-issue page, and as its own tab in **General** and **Floor Talk**.
- Branding carried by the **team icon + channel banners + hub content** — the surfaces Teams lets you actually style.
