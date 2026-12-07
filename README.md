# Shopping — Product Registration

A static product registration page built with HTML: an introductory section, a stock entry form and a table of sample products.

**English** · [Português](#português)

## Overview

This is a single-page exercise set in a shopping/stock scenario. It presents the store, lists the fields needed to register a product and shows how that data would look in a table. The page is intentionally simple and contains only HTML — there is no stylesheet, JavaScript or backend in this repository.

## What the page contains

- Page title **Shopping** and subtitle **Bem Vindo ao Shopping**.
- An introductory paragraph with placeholder (Lorem ipsum) text.
- A **product registration form** with labels and inputs for:
  - product name (`text`)
  - weight (`number`)
  - brand (`text`)
  - price (`number`)
  - quantity (`number`)
  - stock entry date (`date`)
- A **Cadastrar Produto** button.
- A **products table** with six columns (name, weight, brand, price, quantity, stock entry date) and three hard-coded example rows: Cappuccino, Shark cartilage gel and Ketchup.

## Current scope

The form is visual only: the button is not inside a submitting `<form>`, there is no `action`/`method`, no JavaScript and no storage, so nothing is added to the table. The rows shown are fixed examples. There is also no external CSS file — the browser renders the page with its default styling.

## Tech stack

HTML5 only.

## Project structure

```text
shopping-cadastro-produtos/
└── index.html   # Intro, product form and sample products table
```

## Getting started

No build or server is required. Clone the repository and open `index.html` in any browser:

```bash
git clone https://github.com/Wendelljca/shopping-cadastro-produtos.git
```

## Possible next steps

- Wrap the inputs and button in a `<form>` and connect each label to its input with `for`/`id`.
- Use `<thead>`, `<th scope="col">` and `<tbody>` to structure the table header and body.
- Add a stylesheet to improve spacing, alignment and readability.
- Use JavaScript to read the form values and append a new row, or connect the form to a backend.
- Replace the Lorem ipsum copy with real store content.

## Course context

Course exercise (October 2026) about HTML forms and tables, built from a simulated client brief.

---

## Português

### Visão geral

Esta é uma atividade de página única ambientada em um shopping/estoque. A página apresenta a loja, lista os campos necessários para cadastrar um produto e mostra como esses dados ficariam em uma tabela. O projeto é intencionalmente simples e contém apenas HTML — não há folha de estilos, JavaScript nem backend neste repositório.

### O que a página contém

- Título **Shopping** e subtítulo **Bem Vindo ao Shopping**.
- Parágrafo de introdução com texto de exemplo (Lorem ipsum).
- **Formulário de cadastro de produtos** com rótulos e campos para:
  - nome do produto (`text`)
  - peso (`number`)
  - marca (`text`)
  - valor (`number`)
  - quantidade (`number`)
  - data de entrada no estoque (`date`)
- Botão **Cadastrar Produto**.
- **Tabela de produtos** com seis colunas (nome, peso, marca, valor, quantidade, data de entrada) e três linhas de exemplo fixas: Cappuccino, Gel de cartilagem de tubarão e Ketchup.

### Escopo atual

O formulário é apenas visual: o botão não está dentro de um `<form>` com envio, não há `action`/`method`, JavaScript ou armazenamento, então nada é adicionado à tabela. As linhas exibidas são exemplos fixos. Também não existe arquivo CSS externo — o navegador renderiza a página com o estilo padrão.

### Tecnologias

Apenas HTML5.

### Estrutura

```text
shopping-cadastro-produtos/
└── index.html   # Introdução, formulário de produto e tabela de exemplos
```

### Como executar

Não precisa de build nem de servidor. Clone o repositório e abra `index.html` em qualquer navegador:

```bash
git clone https://github.com/Wendelljca/shopping-cadastro-produtos.git
```

### Próximos passos possíveis

- Envolver os campos e o botão em um `<form>` e ligar cada rótulo ao seu campo com `for`/`id`.
- Usar `<thead>`, `<th scope="col">` e `<tbody>` para estruturar o cabeçalho e o corpo da tabela.
- Adicionar uma folha de estilos para melhorar espaçamento, alinhamento e legibilidade.
- Usar JavaScript para ler os valores do formulário e inserir uma nova linha, ou conectar o formulário a um backend.
- Substituir o texto Lorem ipsum por conteúdo real da loja.

### Contexto do projeto

Atividade de curso (outubro de 2026) sobre formulários e tabelas em HTML, com brief de cliente simulado.
