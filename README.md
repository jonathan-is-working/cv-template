<div align="center">

# 📄 Minimalist & ATS-Friendly Typst CV Template

**A clean, LaTeX-inspired, single-page resume template designed for modern tech professionals.**

[![CI](https://github.com/jonathan-is-working/cv-template/actions/workflows/ci.yml/badge.svg)](https://github.com/jonathan-is-working/cv-template/actions/workflows/ci.yml)
[![Typst 0.11+](https://img.shields.io/badge/Typst-0.11%2B-239dad)](#install)
[![License: MIT or Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#license)

A Typst template for a one-page CV, in English and French, with an optional photo.
The sample text is writing advice, so each line tells you what to put there.

<img src="assets/preview-en.png" alt="English CV template with photo, education, experience, projects and skills on one page" width="600">

</div>

## Features

- **One page, or the build tells you.** `make check` and CI fail as soon as a CV spills onto a second page.
- **Made to be parsed.** Single-column sections and real text, and `make check` confirms that it can be extracted from both PDFs.
- **Photo or classic header.** Put your picture top left, or set `photo: none` for a centered LaTeX-style header.
- **Tag it, ship it.** Push a `v*` tag and GitHub Actions publishes a release with both PDFs attached.

## Install

Get Typst 0.11 or later, with the line for your system:

```sh
brew install typst                       # macOS or Linux (Homebrew)
pacman -S typst                          # Arch Linux
winget install --id Typst.Typst          # Windows
cargo install --locked typst-cli         # Rust
```

Then clone and build:

```sh
git clone https://github.com/jonathan-is-working/cv-template.git
cd cv-template
make
```

Your PDFs are `output/cv-en.pdf` and `output/cv-fr.pdf`. Without Make:

```sh
typst compile src/cv-en.typ output/cv-en.pdf
typst compile src/cv-fr.typ output/cv-fr.pdf
```

## Make it yours

Edit [`src/cv-en.typ`](src/cv-en.typ) or [`src/cv-fr.typ`](src/cv-fr.typ). `output/` is gitignored, but these two source files are tracked: do not push your personal details to a public repository by accident.

### Contact details and photo

```typst
#let info = (
  author: "Alex DUPONT",
  title: "Senior Software Engineer · Distributed Systems · Cloud",
  email: "alex.dupont@example.com",
  phone: "+1 (555) 012-3456",
  location: "San Francisco, CA (or Remote)",
  linkedin: "linkedin.com/in/alex-dupont",
  github: "github.com/alexdupont",
  website: "alexdupont.dev",
  photo: "assets/avatar.svg", // path inside src/, or none
)
```

To use your own picture, put it in `src/assets/` and set `photo: "assets/profile.jpg"`. Add `photo-radius` to `info` to change its shape: `50%` for a circle (default), `4pt` for rounded corners, `0pt` for a square.

### Sections and entries

```typst
#section("WORK EXPERIENCE")

#entry(
  "Acme Corp", "2023 - Present",
  "Senior Backend Engineer", "San Francisco, CA",
)
- Started with a strong action verb: described core achievements using *key technologies and tools*.
- Outlined a secondary responsibility: highlighted team collaboration and *quantifiable results* (e.g., reduced p99 latency by 35%).
```

## Commands

| Command | What it does |
| :--- | :--- |
| `make en`, `make fr` | Build one CV |
| `make` or `make all` | Build both |
| `make watch-en`, `make watch-fr` | Rebuild on every save |
| `make check` | Check the one-page limit and text extraction |
| `make previews` | Regenerate the pictures in `assets/` |
| `make clean` | Remove the PDFs from `output/` |

`make check` and `make previews` need `poppler-utils`. To see what a parser reads from your CV:

```sh
pdftotext -layout output/cv-en.pdf -
pdffonts output/cv-en.pdf
```

## The French version

<img src="assets/preview-fr.png" alt="French CV template with the same one-page layout" width="420">

## Tailor it to a job offer

To adapt your CV with Claude, ChatGPT or Gemini, copy this prompt:

<details>
<summary><b>Show the prompt</b></summary>

```markdown
I have a single-page CV in Typst. Here is my current `src/cv-en.typ` (or `src/cv-fr.typ`):
<PASTE YOUR CV FILE HERE>

Here is the job description I am targeting:
<PASTE JOB DESCRIPTION HERE>

Please adapt the bullet points in my CV to match this job offer by:
1. Highlighting relevant technical keywords (bolding 1-2 distinct skills or metrics per bullet).
2. Starting each bullet with a strong action verb and including quantifiable impact/metrics.
3. Keeping the exact same Typst syntax (#section, #entry, #let info).
4. Ensuring the total content length stays compact enough to strictly fit on a SINGLE A4 page.
```

</details>

## Contributing

Contributions and feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## License

[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
