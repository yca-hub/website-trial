# website-trial

Site for [Blueskeye AI](https://www.blueskeye.com/), deployed via GitHub Pages
(see `.github/workflows/static.yml`).

The site files live at the repo root (`index.html`, `assets/css/site.css`, `images/`) so
GitHub Pages can serve `index.html` directly.

## Status

Hand-coded, no template/framework — a single `index.html` plus `assets/css/site.css`.
Copy and structure (hero, capability cards, industry cards, mission, stats, vision) were
transcribed from screenshots of the live homepage, since this environment's network
egress policy blocks direct access to blueskeye.com. Review against the real site before
shipping.

Known gaps to fill in before this replaces the live site:

- **Hero video** — placeholder poster image, no real embed URL wired up yet.
- **Partner logo strip** — real client logos (King's College London, Sorbonne
  Université, Queen's University Belfast, Hanson Robotics, Lightberry, Sp••n, Enchanted
  Tools, Simulation Virtual Testing Lab) shown as text wordmarks; swap for real logo
  files when available.
- **Industry card photography** and the **stats section image** — shown as dashed
  placeholder tiles; need real photos.
- **Consumer Research / Robotics industry card copy** — the source screenshot cut off
  mid-sentence; current text is a plausible completion, not verified against the source.
- **"11 years" stat** — in the source screenshot this figure shares its description
  ("annual cost of poor mental health to the UK economy alone") with the `£300bn` row
  below it, which looks like a mislabeled figure on the live site rather than intentional
  duplication — worth checking the real number/label before shipping.
- `images/demo-landmarks-woman.png`, `demo-landmarks-man.png`, and
  `demo-group-valence-arousal.png` are uploaded but currently unused on the homepage —
  available for a future "Read the science"/technology page.
