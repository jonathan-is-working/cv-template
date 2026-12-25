<div align="center">

# 📄 Minimalist & ATS-Friendly Typst CV Template

**A sharp one-page CV with the LaTeX look, minus the LaTeX.**

[![CI](https://github.com/jonathan-is-working/cv-template/actions/workflows/ci.yml/badge.svg)](https://github.com/jonathan-is-working/cv-template/actions/workflows/ci.yml)
[![Typst 0.11+](https://img.shields.io/badge/Typst-0.11%2B-239dad)](#install)
[![License: MIT or Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue)](#license)

A Typst resume template for tech professionals, in English and French, with an
optional photo.

<img src="assets/preview-en.png" alt="English CV template with photo, education, experience, projects and skills on one page" width="600">

</div>

## Features

- **Know what to write** - the sample text is advice: "Start with a strong action verb..."
- **Catch page two early** - the check fails as soon as your CV spills over.
- **Made to be parsed** - one column of real text that can be extracted from the PDF.
- **Photo or classic header** - your picture top left, or a clean centered header.

## Install

You need Git, Make and [Typst](https://typst.app) 0.11 or later (`brew install typst`, or [other systems](docs/guide.md#install-typst)).

```sh
git clone https://github.com/jonathan-is-working/cv-template.git
cd cv-template
make
```

Your CVs are `output/cv-en.pdf` and `output/cv-fr.pdf`. No Make? [Build with Typst alone](docs/guide.md#build-without-make).

## Use it for your own CV

Edit [`src/cv-en.typ`](src/cv-en.typ) or [`src/cv-fr.typ`](src/cv-fr.typ). `output/` is gitignored, but these two source files are tracked: do not push your personal details to a public repository by accident.

[Editing guide](docs/guide.md) | [Commands](docs/guide.md#commands) | [Tailor it to a job offer with AI](docs/guide.md#tailor-it-to-a-job-offer)

## Contributing

Contributions and feedback are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

## License

[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
