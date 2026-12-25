# CV guide

## Install Typst

Get Typst 0.11 or later, with the line for your system:

```sh
brew install typst                       # macOS or Linux (Homebrew)
pacman -S typst                          # Arch Linux
winget install --id Typst.Typst          # Windows
cargo install --locked typst-cli         # Rust
```

## Build without Make

From the repository folder:

```sh
typst compile src/cv-en.typ output/cv-en.pdf
typst compile src/cv-fr.typ output/cv-fr.pdf
```

## Edit your CV

Edit [`src/cv-en.typ`](../src/cv-en.typ) or [`src/cv-fr.typ`](../src/cv-fr.typ). `output/` is gitignored, but these two source files are tracked: do not push your personal details to a public repository by accident.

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

CI fails too when a CV runs over one page.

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

## Release on a tag

Push a `v*` tag and GitHub Actions publishes a release with both PDFs attached. On a public repository, anyone can download them.

## The French version

<img src="../assets/preview-fr.png" alt="French CV template with the same one-page layout" width="420">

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
