**English** | [Português](README.pt-BR.md)

[![A night sky where each star is an open project by Sophie Pyxis](assets/hero.svg)](https://sophie-pyxis.github.io/)

# Sophie Pyxis: portfolio

The website of a Principal Data Architect: career, results and eleven open projects, in English and Portuguese.

[![Open the website](https://img.shields.io/badge/Open%20the%20website-14181b?style=for-the-badge&logo=html5&logoColor=C08F4E)](https://sophie-pyxis.github.io/)
[![Em português](https://img.shields.io/badge/Em%20portugu%C3%AAs-14181b?style=for-the-badge&logo=googletranslate&logoColor=8fd3ff)](https://sophie-pyxis.github.io/?lang=pt)
[![CV](https://img.shields.io/badge/CV-14181b?style=for-the-badge&logo=readdotcv&logoColor=f6c177)](cv/sophie-pyxis-cv-en-uk.pdf)
[![GitHub profile](https://img.shields.io/badge/GitHub%20profile-14181b?style=for-the-badge&logo=github&logoColor=b8f5d0)](https://github.com/sophie-pyxis)

<table><tr>
<td width="50%" valign="top"><a href="https://sophie-pyxis.github.io/"><img src="assets/home.jpg" width="100%" alt="Opening of the website in English, with name, role and photo"></a><br><b>The opening:</b> who I am and what I lead</td>
<td width="50%" valign="top"><a href="https://sophie-pyxis.github.io/?lang=pt"><img src="assets/work.jpg" width="100%" alt="List of open projects of the website, in Portuguese"></a><br><b>The work:</b> each project with its page and its code</td>
</tr></table>

## What you find there

| Part | What it shows |
|---|---|
| Profile and scope | What I lead today, and for whom |
| Record | Each role, with its results in numbers |
| Education and skills | Degrees, certificates and the tools I use |
| Open work | Eleven projects, each with an interactive page and its code |
| Contact | LinkedIn, e-mail and the CV in two languages |

## The projects work together

The cases and ADR Hub have a mentoring guide that links the same idea in other repositories: a retry with one effect, a decision that was replaced, a doubt that goes to a person. Two of them help with any project of yours:

- [ADR Hub](https://github.com/sophie-pyxis/adr_hub/blob/main/docs/decision-guide.md) says which level a decision has, who approves it and what to write.
- [SOPA Ontology Graph](https://github.com/sophie-pyxis/sopa-ontology-graph/blob/main/docs/architect-practice.md) gives your assistant the same way of working, and a memory with sources and dates.

## How it is made

One page, [`index.html`](index.html), with no framework and no build step. GitHub Pages serves it from `main`.

```sh
git clone https://github.com/sophie-pyxis/sophie-pyxis.github.io && cd sophie-pyxis.github.io
python3 -m http.server 8000          # then open http://localhost:8000
```

| File | For |
|---|---|
| [`index.html`](index.html) | The whole website, in both languages |
| [`cv/`](cv) | The CV as PDF: [English](cv/sophie-pyxis-cv-en-uk.pdf) and [Portuguese](cv/sophie-pyxis-cv-pt-br.pdf) |
| [`assets/`](assets) | The pictures of this page |
| [`sitemap.xml`](sitemap.xml), [`robots.txt`](robots.txt) | The list of public pages, for search engines |
| The `.txt` file with 32 characters | A public [IndexNow](https://www.indexnow.org/documentation) code. It is not a secret |

<!-- portfolio:bottom -->
## More from this portfolio

<table><tr>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/sopa-ontology-graph"><img src="https://raw.githubusercontent.com/sophie-pyxis/sopa-ontology-graph/main/docs/img/hero.svg" width="100%" alt="At night by a harbour, papers fall into a glowing pot of letter soup, and the steam becomes a constellation of linked facts"></a><br><b><a href="https://github.com/sophie-pyxis/sopa-ontology-graph">SOPA Ontology Graph</a></b></td>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/adr_hub"><img src="https://raw.githubusercontent.com/sophie-pyxis/adr_hub/main/docs/img/hero.svg" width="100%" alt="At night, an observatory lights the one card that is in force, above a wall of card drawers"></a><br><b><a href="https://github.com/sophie-pyxis/adr_hub">ADR Hub</a></b></td>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/case-ml-scoring-api"><img src="https://raw.githubusercontent.com/sophie-pyxis/case-ml-scoring-api/main/docs/img/hero.svg" width="100%" alt="Three identical letters fly into a glowing dial and a single seal comes out"></a><br><b><a href="https://github.com/sophie-pyxis/case-ml-scoring-api">Credit scoring API</a></b></td>
</tr></table>

[All projects](https://github.com/sophie-pyxis#featured-projects) · [Website](https://sophie-pyxis.github.io/) · [LinkedIn](https://www.linkedin.com/in/sophie-pyxis/) · [Articles](https://dev.to/sophie-pyxis)
<!-- /portfolio:bottom -->

## Rights

Text, photo and CV: © 2026 Sophie Pyxis. The projects have their own licences.
