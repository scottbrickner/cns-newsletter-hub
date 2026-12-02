# Connecting Nurses Systemwide — Newsletter Hub

The ambulatory oncology nursing newsletter of **Keck Medicine of USC — USC Norris**, deployed as static HTML on GitHub Pages and surfaced inside Microsoft Teams. No build step, no dependencies.

**Live:** https://scottbrickner.github.io/cns-newsletter-hub/

## Files
| File | What it is |
|---|---|
| `index.html` | **Current issue** (V1N3) — the issue, an on-page Submit section, and a link to the archive. |
| `archive.html` | The **archive shelf** — a card per past edition with a summary; opens the full edition. |
| `v1n2.html` | Full **August 2026** edition (rebuilt from Genially → native HTML). |
| `v1n1.html` | Full **June 2026** inaugural edition (rebuilt from Genially → native HTML). |
| `home.html` | Branded **Home / Start Here** landing tab for Teams (leads with the current issue). |
| `docs/DEPLOY.md` | Deploy + maintain guide, including the "publish the next edition" workflow. |
| `docs/TEAMS_SETUP.md` | Stand-up guide for the Ambulatory Oncology Nursing Teams team. |
| `assets/teams/` | Channel announcement banners for Teams (not web-served). |

## Deploy
1. Push these files to the repo root.
2. **Settings ▸ Pages ▸ Deploy from a branch ▸ `main` / `root`** → Save. Pages publishes at the URL above in ~1 min.
3. The Teams Website tabs point at `index.html`, `archive.html`, and the Microsoft Form — one deploy wires the set.

## Config (top of `index.html`, in `CONFIG`)
- **Submission form** — ✅ wired to the Content Submission Form (`forms.cloud.microsoft/r/tUXDeuBCrg`).
- **`pollEndpoint`** — paste the Power Automate HTTP POST URL to turn on one-tap polls, the OCN quiz, and the visit beacon (see the metrics kit in the project: `METRICS_SETUP_KIT.md`). Until set, clicks record locally only.
- **`enableAccessMetrics`** — `true`/`false` for the page/tab visit beacon · **`turnstileSiteKey`** — optional bot protection.

## Next edition
Snapshot the outgoing `index.html` → `v1nX.html`, add a card to `archive.html`, write the new issue into `index.html`, bump the `ISSUES` `current` entry. Full steps in `docs/DEPLOY.md`.

---
*Keck Medicine of USC · USC Norris Comprehensive Cancer Center · Education-only, PHI-free.*
