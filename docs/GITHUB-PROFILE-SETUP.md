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

## Stats widgets

The old `github-readme-stats.vercel.app` URLs often show broken images (rate limits).

This README uses:

- **Shield badges** — always work (followers, public repo count)
- **demolab mirrors** — `github-readme-stats.demolab.com` and `streak-stats.demolab.com`

If dynamic cards still break in your browser:

1. **Settings → Profile → Contributions** → enable **Include private contributions**
2. Wait 24h for GitHub API cache to refresh
3. Or remove the two `<img>` stat cards — shield badges remain

## Push profile README

```powershell
cd "C:\Users\Data Entry\Desktop\jiludkumar-therealone"
git add .
git commit -m "Fix banner, stats, title, private fleet showcase"
git push origin main
```