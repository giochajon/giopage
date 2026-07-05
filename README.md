# Giovanni Chajon — Personal Website

Static HTML site for [chajon.ca](https://chajon.ca).

## Pages

| File | Page | Description |
|------|------|-------------|
| `index.html` | Home | Profile photo, intro, and navigation buttons |
| `resume.html` | Skills Portfolio | Full résumé: experience, technical skills, certifications |
| `projects.html` | Past Projects | Professional project history across all employers |
| `portfolio.htm` | Dev Portfolio | Personal dev projects with descriptions, screenshots, and links |
| `hobbies.htm` | Hobbies | Personal hobby and maker projects |
| `hamradio.htm` | Ham Radio | Amateur radio info (VE6GIO) |
| `contact.html` | Contact | Contact form and social links |
| `aws-certs.html` | AWS Certifications | AWS certification detail page |
| `comptia-certs.html` | CompTIA Certifications | CompTIA certification detail page |

## Portfolio Projects (`portfolio.htm`)

| Project | Tech | Links |
|---------|------|-------|
| **CGyHood** — Calgary Community Comparator | React · Python/Flask · Node/Express/Knex · PostgreSQL · AWS RDS · Google Maps API | [Live](https://cgyhood.onrender.com) · [GitHub](https://github.com/giochajon/CalgaryCommunities) |
| **GioKaraoke** — Self-hosted karaoke & music platform | Node.js/Express · Python/FastAPI · Meilisearch · FFmpeg · yt-dlp · Docker Compose · Whisper AI | [GitHub](https://github.com/giochajon/gioKaraoke) |
| **Home Network Monitor** — Nagios · Prometheus · Grafana stack | Nagios · Prometheus · Grafana · Docker Compose · node_exporter · NRPE · windows_exporter | [GitHub](https://github.com/giochajon/nagiosGraphana) |

## Assets

| File | Used by | Notes |
|------|---------|-------|
| `assets/gioprochica.jpg` | `index.html` | Profile photo (optimised JPEG, 448×597 px, ~35 KB) |
| `assets/style.css` | All pages | Shared stylesheet — colours, fonts, layout |
| `assets/techskills.jpg` | `resume.html` | Technical skills icon (220×220 px JPEG) |
| `assets/transkills.jpg` | `resume.html` | Transferable skills icon (220×220 px JPEG) |
| `assets/FT-710.jpg` | `hamradio.htm` | Yaesu FT-710 radio photo (local copy, optimised) |
| `assets/KaraScreen.jpg` | `portfolio.htm` | GioKaraoke — karaoke player screenshot |
| `assets/KaraMusic.jpg` | `portfolio.htm` | GioKaraoke — music library screenshot |
| `assets/KaraYoutube.jpg` | `portfolio.htm` | GioKaraoke — YouTube converter screenshot |
| `assets/KaraCreate.jpg` | `portfolio.htm` | GioKaraoke — karaoke creator screenshot |
| `assets/nagios.jpg` | `portfolio.htm` | Home Network Monitor — Nagios dashboard screenshot |
| `assets/grafana.jpg` | `portfolio.htm` | Home Network Monitor — Grafana dashboard screenshot |
| `assets/ngarch.jpg` | `portfolio.htm` | Home Network Monitor — architecture diagram screenshot |

## Fonts

Loaded via Google Fonts (Noticia Text + Open Sans). No external Wix/parastorage dependencies.

## Colour Palette

Defined as CSS custom properties in `assets/style.css`:

| Token | Value | Used for |
|-------|-------|----------|
| `--clr-accent-red` | `#e83556` | Primary buttons, footer bar |
| `--clr-accent-teal` | `#61d0d4` | Secondary buttons, icons |
| `--clr-accent-gold` | `#d1c926` | Hobby projects button |
| `--clr-accent-green` | `#4caf82` | Ham Radio button |
| `--clr-accent-purple` | `#a78bfa` | Dev Portfolio button |

## Getting Started

```bash
# Serve locally
npx serve .
# or
python3 -m http.server 8080
```

## Deployment

Deployed via FTP to [chajon.ca](https://chajon.ca) using the GitHub Actions workflow in `.github/workflows/`. Drop the files on any static host (Netlify, GitHub Pages, Vercel, Cloudflare Pages, etc.).

## Notes

This site was originally built on Wix. The HTML was exported and cleaned:
- All Wix platform scripts and parastorage CDN references removed
- Fonts switched from Wix-hosted to Google Fonts
- Internal links corrected for static hosting
- Images optimised from PNG to JPEG where transparency was unused (up to 99% file-size reduction)
