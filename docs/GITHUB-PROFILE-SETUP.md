# GitHub profile setup checklist

## Profile fields (Settings → Profile)

| Field | Value |
|-------|--------|
| **Name** | Jilu Dileep Kumar |
| **Bio** | IT Manager Assistant Dev @ Day to Day · Platform eng · Cloudflare edge · portfolio.hypernova-prime.in |
| **Company** | Day to Day Discount Center |
| **Location** | Manama, Bahrain |
| **Website** | https://portfolio.hypernova-prime.in |
| **Social** | https://linkedin.com/in/jilu-d-kumar |

## Pin public repos only (max 6)

Private repos **cannot** be pinned for visitors. Use this strategy instead:

1. **Profile README** (this repo) — fleet sneak peeks with `<details>` blocks
2. **Pin `my-portfolio`** — public repo linking to portfolio.hypernova-prime.in
3. Pin any other **public** repos you want highlighted (e.g. open-source tools)

Suggested pins:

1. `my-portfolio`
2. Any public utility repos (Linux Buddy, etc.)
3. Leave remaining slots for future public work

## Badges

The README uses **static shield badges only** — no dynamic stat cards.

GitHub's image proxy blocks many third-party stats URLs (`Cannot proxy the given URL`) and dynamic shields that call `api.github.com` directly.

Optional: enable **Include private contributions** under Settings → Profile so your contribution graph reflects private repo work (graph only — not shown as badges).

## Push profile README

```powershell
cd "C:\Users\Data Entry\Desktop\jiludkumar-therealone"
git add .
git commit -m "Fix banner, stats, title, private fleet showcase"
git push origin main
```