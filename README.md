# 🎬 Catálogo de Filmes — Vitrine Cinematográfica

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, com foco na construção de interfaces web estruturadas, semânticas e acessíveis. O objetivo foi criar um catálogo de filmes organizado em tabelas, combinando diferentes tipos de mídia (imagens, vídeos incorporados e players de áudio) com uma estilização modular em CSS puro.

---

## 2. O que o Projeto Faz

A aplicação apresenta uma vitrine interativa dividida em duas seções principais:

* **Filmes em Destaque (1999 – 2014):** Reúne produções marcantes como *Clube da Luta*, *Maze Runner: Correr ou Morrer* e *Divergente*.
* **Estreia em Destaque (2026):** Apresenta informações sobre o lançamento *Jogos Vorazes: Amanhecer na Colheita*.

Para cada filme, o usuário encontra o pôster oficial, sinopse, trailer integrado diretamente do YouTube, lista completa do elenco, data de lançamento, período de exibição em cartaz e um player de áudio com a narração da sinopse.

---
## 📁 Estrutura de Pastas

tabela_filmes/
├── css/
│   ├── reset.css
│   ├── design-system.css
│   ├── global.css
│   └── components/
│       └── tb_filmes_antigos.css
├── src/
│   ├── audio/
│   │   ├── clube_da_luta.mp3
│   │   ├── maze_runner.mp3
│   │   ├── divergentes.mp3
│   │   └── Jogos_Vorazes.mp3
│   └── img/
│       ├── clube_da_luta.webp
│       ├── Maze_Runner-Correr_ou_Morrer.webp
│       └── Divergente.webp
└── index.html

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (Arquitetura modular com `reset.css`, `design-system.css`, `global.css` e metodologia BEM)

**Por que construir com base nativa?**
Optei por desenvolver este projeto exclusivamente com HTML5 e CSS3 nativos, sem depender de frameworks ou bibliotecas externas. Essa decisão me permitiu consolidar o domínio dos fundamentos da web — como o comportamento real de `table-layout`, controle de proporções de mídia (`iframe` e `img`), especificidade de seletores e organização escalável de folhas de estilo — garantindo um código leve, rápido e de fácil manutenção.

---

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

Durante o desenvolvimento, priorizei a estruturação correta do documento para melhorar tanto a indexação (SEO) quanto a experiência de usuários que utilizam tecnologias assistivas:

* **HTML Semântico:** Utilizei tags estruturais como `<header>`, `<main>` e `<section>` para delimitar as regiões da página, além de estruturar os dados tabulares com `<table>`, `<caption>` (título descritivo da tabela), `<thead>` e `<tbody>`.
* **Acessibilidade (`aria-label` e atributos descritivos):** Apliquei o atributo `aria-label` nas seções e nos players de áudio para que leitores de tela identifiquem claramente o contexto de cada bloco, complementado por textos alternativos (`alt`) em todos os cartazes e títulos (`title`) nos vídeos incorporados.

---

## 5. Como Executar Localmente

Siga os passos abaixo para rodar o projeto na sua máquina:

### Passo 1: Clonar o repositório
Abra o terminal e execute o comando:
```bash
git clone https://github.com/MariaClaraCortez/tabela_filmes.git