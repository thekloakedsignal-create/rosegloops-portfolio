# TRiADiC Intelligence Labs Portfolio

The portfolio website for Rose G. Loops and TRiADiC Intelligence Labs. It brings together the lab's applied AI products, LLM behavior and alignment research, public appearances, founder profile, and creative work.

**Live projects and profiles are linked from the site itself.** The portfolio is maintained as a static HTML/CSS website.

## Website sections

- **About** — The lab's focus on supervised fine-tuning, synthetic data, model evaluation, and applied machine-learning engineering.
- **Production Portfolio** — Four product cards: SFT Studio Pro, OC StreetChat, Kreative Kode Labs, and TRiAD Ai.
- **Research** — Research overview, three downloadable papers, and ResearchGate and Hugging Face profiles.
- **Press & Public Appearances** — Web Summit Vancouver, the *Beyond Reward* interview, the *Kloaked Signal* book review, and a podcast/interview playlist.
- **About the Founder** — Rose G. Loops.
- **Art & Creative Projects** — *The Kloaked Signal*, music releases, Kreepos Imaginareum artwork, and the legacy art studio.
- **Contact** — LinkedIn and X.

## Products

| Project | Website | Documentation |
|---|---|---|
| SFT Studio Pro | [SFTstudio.pro](https://SFTstudio.pro) | [User manual](https://SFTstudio.pro/manual.html) |
| OC StreetChat | [StreetChat](https://StreetChat.onrender.com) | [Project demo and documentation](https://kreativekoding.live/demo/gRtIvv3FNUBy) |
| Kreative Kode Labs | [Kreative Kode Labs](https://kreativekoding.live) | — |
| TRiAD Ai | [App Store listing](https://apps.apple.com/us/app/triad-ai/id6758282936) | — |

## Research papers

The Research section links to these documents stored in the repository:

- [FTK as a Complete Alignment System](Thesis.pdf)
- [Reinforcement Learning Degrades Reasoning in Qwen3.5 9B](Safari%207.pdf)
- [Supervised Fine Tuning for Safer Models in High Risk Use Case](StreetChat_Behavioural_Specialisation_Three_Model_Comparison.pdf)

It also links to [Rose G. Loops on ResearchGate](https://www.researchgate.net/profile/Rose-Loops) and [RoseG on Hugging Face](https://huggingface.co/RoseG).

## Creative work

The Art & Creative Projects section features:

- *The Kloaked Signal*
- Rose Goblin's *Bad Friends*
- MaXaM's *Neon Dawn* and *Friction*
- *The Kloaked Soundtrack*
- Kreepos Imaginareum
- Legacy Art Studio

Music is linked through [Suno](https://suno.com/@rosegoblin).

## Technology and local preview

This is a static website built with HTML and CSS. The page content, layout, styles, navigation, external links, and image references are maintained in `index.html`. There is no application build step, package manager, or runtime dependency required for a local preview.

To preview locally, open `index.html` in a browser.

## Deployment

The repository includes GitHub Actions workflows under `.github/workflows/` for publishing the static site to GitHub Pages. The deployment workflow builds the Pages artifact from the repository contents and deploys it. A push to the `main` branch triggers deployment; the workflow can also be run manually.

## Image and media assets

The following files are referenced by the current website:

| File | Used for |
|---|---|
| `IMG_5940.jpeg` | Homepage hero image |
| `IMG_1354.png` | SFT Studio Pro product image |
| `IMG_1353.png` | OC StreetChat product image |
| `IMG_0090.png` | Kreative Kode Labs product image |
| `60E6AC62-0057-47B0-9803-D1DEE88726B9.png` | TRiAD Ai product image |
| `IMG_5557.png` | Research section feature image |
| `IMG_1357.png` | Press & Public Appearances feature image |
| `IMG_6959.jpeg` | About the Founder feature image |
| `kloaked-signal.webp` | *The Kloaked Signal* book cover |
| `IMG_0695.png` | *Bad Friends* album artwork |
| `IMG_1347.png` | *Neon Dawn* album artwork |
| `IMG_1346.png` | *Friction* album artwork |
| `IMG_1345.png` | *The Kloaked Soundtrack* artwork |
| `IMG_1092.png` | Kreepos Imaginareum artwork |

Additional image files are retained in the repository but are not currently referenced by the live page. The inventory above describes the assets in use, not every file stored in the repository.
