[English](README.md) | **Português**

[![Um céu noturno em que cada estrela é um projeto aberto de Sophie Pyxis](assets/hero.pt-BR.svg)](https://sophie-pyxis.github.io/?lang=pt)

# Sophie Pyxis: portfólio

O site de uma Principal Data Architect: trajetória, resultados e onze projetos abertos, em português e inglês.

[![Abrir o site](https://img.shields.io/badge/Abrir%20o%20site-14181b?style=for-the-badge&logo=html5&logoColor=C08F4E)](https://sophie-pyxis.github.io/?lang=pt)
[![In English](https://img.shields.io/badge/In%20English-14181b?style=for-the-badge&logo=googletranslate&logoColor=8fd3ff)](https://sophie-pyxis.github.io/)
[![CV](https://img.shields.io/badge/CV-14181b?style=for-the-badge&logo=readdotcv&logoColor=f6c177)](cv/sophie-pyxis-cv-pt-br.pdf)
[![Perfil no GitHub](https://img.shields.io/badge/Perfil%20no%20GitHub-14181b?style=for-the-badge&logo=github&logoColor=b8f5d0)](https://github.com/sophie-pyxis)

<table><tr>
<td width="50%" valign="top"><a href="https://sophie-pyxis.github.io/?lang=pt"><img src="assets/home.jpg" width="100%" alt="Abertura do site em inglês, com nome, cargo e foto"></a><br><b>A abertura:</b> quem sou e o que lidero</td>
<td width="50%" valign="top"><a href="https://sophie-pyxis.github.io/?lang=pt"><img src="assets/work.jpg" width="100%" alt="Lista de projetos abertos do site, em português"></a><br><b>O trabalho:</b> cada projeto com a página e o código</td>
</tr></table>

## O que tem lá

| Parte | O que mostra |
|---|---|
| Perfil e escopo | O que lidero hoje, e para quem |
| Trajetória | Cada cargo, com os resultados em números |
| Formação e competências | Cursos, certificados e as ferramentas que uso |
| Trabalho aberto | Onze projetos, cada um com página interativa e código |
| Contato | LinkedIn, e-mail e o CV em duas línguas |

## Os projetos trabalham juntos

Os cases e o ADR Hub têm um guia de mentoria que liga a mesma ideia em outros repositórios: uma repetição com um só efeito, uma decisão que foi substituída, uma dúvida que vai para uma pessoa. Dois deles ajudam em qualquer projeto seu:

- O [ADR Hub](https://github.com/sophie-pyxis/adr_hub/blob/main/docs/pt-BR/decision-guide.md) diz que nível uma decisão tem, quem aprova e o que escrever.
- O [SOPA Ontology Graph](https://github.com/sophie-pyxis/sopa-ontology-graph/blob/main/docs/pt/architect-practice.md) dá ao seu assistente o mesmo jeito de trabalhar, e uma memória com fontes e datas.

## Como é feito

Uma página, [`index.html`](index.html), sem framework e sem etapa de build. O GitHub Pages publica a partir do `main`.

```sh
git clone https://github.com/sophie-pyxis/sophie-pyxis.github.io && cd sophie-pyxis.github.io
python3 -m http.server 8000          # depois abra http://localhost:8000
```

| Arquivo | Para |
|---|---|
| [`index.html`](index.html) | O site inteiro, nas duas línguas |
| [`cv/`](cv) | O CV em PDF: [inglês](cv/sophie-pyxis-cv-en-uk.pdf) e [português](cv/sophie-pyxis-cv-pt-br.pdf) |
| [`assets/`](assets) | As imagens desta página |
| [`sitemap.xml`](sitemap.xml), [`robots.txt`](robots.txt) | A lista de páginas públicas, para os buscadores |
| O arquivo `.txt` com 32 caracteres | Um código público do [IndexNow](https://www.indexnow.org/documentation). Não é segredo |

<!-- portfolio:bottom -->
## Mais deste portfólio

<table><tr>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/sopa-ontology-graph/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/sophie-pyxis/sopa-ontology-graph/main/docs/img/pt/hero.svg" width="100%" alt="À noite, à beira de um porto, papéis caem numa panela acesa de sopa de letrinhas, e o vapor vira uma constelação de fatos ligados"></a><br><b><a href="https://github.com/sophie-pyxis/sopa-ontology-graph/blob/main/README.pt-BR.md">SOPA Ontology Graph</a></b></td>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/adr_hub/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/sophie-pyxis/adr_hub/main/docs/img/pt/hero.svg" width="100%" alt="À noite, um observatório ilumina a única ficha em vigor, acima de uma parede de gavetas"></a><br><b><a href="https://github.com/sophie-pyxis/adr_hub/blob/main/README.pt-BR.md">ADR Hub</a></b></td>
<td width="33%" valign="top"><a href="https://github.com/sophie-pyxis/case-ml-scoring-api/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/sophie-pyxis/case-ml-scoring-api/main/docs/img/pt/hero.svg" width="100%" alt="Três cartas iguais voam até um mostrador aceso e sai um único selo"></a><br><b><a href="https://github.com/sophie-pyxis/case-ml-scoring-api/blob/main/README.pt-BR.md">API de escore de crédito</a></b></td>
</tr></table>

[Todos os projetos](https://github.com/sophie-pyxis/sophie-pyxis/blob/main/README.pt-BR.md#projetos-em-destaque) · [Site](https://sophie-pyxis.github.io/?lang=pt) · [LinkedIn](https://www.linkedin.com/in/sophie-pyxis/) · [Artigos](https://dev.to/sophie-pyxis)
<!-- /portfolio:bottom -->

## Direitos

Texto, foto e CV: © 2026 Sophie Pyxis. Os projetos têm licenças próprias.
