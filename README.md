# SPA Stimulus Projeto

Aplicação frontend construída com Ruby on Rails e Stimulus para consumir uma API de alunos.
O projeto renderiza uma interface web simples (estilo SPA) para listar, criar, editar e excluir alunos via requisições HTTP.

## Tecnologias utilizadas

- Ruby `3.4.4`
- Rails `8.0.5`
- Stimulus (`stimulus-rails`)
- Turbo (`turbo-rails`)
- Importmap (`importmap-rails`)
- Sprockets
- Bootstrap 5 (via CDN no layout)

## Como o projeto funciona

- A rota principal (`/`) renderiza a página da SPA.
- A interface é controlada pelo controller Stimulus `alunos_controller.js`.
- As ações da interface fazem chamadas `fetch` para a API externa de alunos.
- Endpoint base atualmente configurado no frontend:
  - `http://127.0.0.1:3000`

## Funcionalidades da interface

- Listar alunos
- Criar novo aluno
- Editar aluno existente
- Excluir aluno
- Validações básicas no frontend antes de enviar os dados

## Estrutura principal

- `config/routes.rb`: define `root "spa#index"`
- `app/controllers/spa_controller.rb`: controller da página inicial
- `app/views/spa/index.html.erb`: view base da SPA
- `app/javascript/controllers/alunos_controller.js`: regras de interação e consumo da API
- `config/importmap.rb`: registro de módulos JavaScript

## Requisitos

- Ruby `3.4.4`
- Bundler

## Execução do projeto

> Observação: neste ambiente, a execução deve ser feita no container Docker.

Fluxo recomendado:

1. Subir o container da aplicação `spa_stimulus_projeto`.
2. Dentro do container, instalar as dependências do projeto.
3. Iniciar o servidor Rails.
4. Garantir que a API backend esteja disponível em `http://127.0.0.1:3000`.

## Integração com a API

Este frontend depende da API do projeto `api_stimulus_projeto` para o CRUD de alunos.
Se a API estiver em outra URL/porta, ajuste a constante `base_uri` em:

- `app/javascript/controllers/alunos_controller.js`

## Testes

O projeto já possui gems para testes de sistema (`capybara` e `selenium-webdriver`), mas não inclui suíte de testes customizada documentada até o momento.
