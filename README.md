# Proview Eyecare — web

Static site for [Proview Eyecare](https://maps.app.goo.gl/), optometrist in Bandar Sri Permaisuri, Kuala Lumpur.

| Path | What it is |
|---|---|
| `/` | Public eye check — child myopia risk questionnaire, three screen checks, and a chart viewer that reads from the link |
| `/staff/` | Internal tool for filling and printing the growth chart cards |

No build step, no dependencies, no backend. Each page is a single self-contained HTML file — open it locally and it works.

Nothing is stored server-side. The questionnaire keeps answers in the browser only; growth chart data travels inside the URL fragment.

---

**Note:** this repo is public because GitHub Pages requires it on the free plan. Keep it to these files — nothing operational, commercial, or patient-related belongs here.
