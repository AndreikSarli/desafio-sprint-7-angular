# Ford Vehicle Dashboard

Projeto da Sprint 7 do SENAI CIMATEC, desenvolvido para praticar Angular e consumo de uma API REST. A aplicação apresenta informações de veículos Ford, como Mustang, Ranger, Bronco e Territory.

## Funcionalidades

- Login com formulário reativo e integração com a API do desafio.
- Tela inicial com animação no primeiro acesso após o login.
- Dashboard com seleção de veículos, indicadores de combustível, odômetro e localização.
- Busca de veículos pelo chassi (VIN), utilizando `debounceTime` e `distinctUntilChanged` do RxJS.
- Menu lateral com estado compartilhado e interface responsiva.

Os dados são fornecidos pela API do projeto acadêmico. Não se trata de um sistema conectado à telemetria real dos veículos.

## Tecnologias

Angular 20, TypeScript, RxJS, Bootstrap 5, CSS, Node.js e Express.

## Destaques técnicos

- Integração HTTP com `HttpClient`: autenticação demonstrativa e consulta de veículos pela API Express.
- Busca por VIN com `FormControl`, `debounceTime`, `distinctUntilChanged`, `map` e `filter`.
- Navegação, estado compartilhado do menu e interface responsiva.

Este é um projeto acadêmico do Ford Enter. Os dados e a autenticação são demonstrativos; não representam telemetria real nem segurança de produção. A revisão de portfólio não incluiu uma nova execução dos testes ou da integração.

## Estrutura

- `api_ford/`: API em Node.js e Express.
- `ford-dashboard/`: aplicação Angular, com componentes de login, home e dashboard.
- `AuthService`: integração com a autenticação da API e estado da sessão.
- `MenuService`: controle do menu lateral.

## Como executar

É necessário ter Git, Node.js compatível com Angular 20 e npm instalados.

Clone o repositório:

```bash
git clone https://github.com/AndreikSarli/desafio-sprint-7-angular.git
cd desafio-sprint-7-angular
```

No primeiro terminal, inicie a API:

```bash
cd api_ford
npm install
npm start
```

A API utiliza a porta 3001.

Em outro terminal, a partir da raiz do repositório, inicie o Angular:

```bash
cd ford-dashboard
npm install
npm start
```

Acesse http://localhost:4200 mantendo os dois servidores em execução.

## Sessão e interface

O `localStorage` mantém o estado de login demonstrativo. O `sessionStorage` controla a exibição da animação da tela inicial. A persistência local não substitui autenticação e autorização no servidor em um ambiente de produção.

## Aprendizado

O objetivo desta sprint foi praticar componentes e serviços Angular, formulários, RxJS, integração com API REST e organização de uma aplicação com front-end e back-end separados.

## Autor

Andreik Costa Dos Santos El Sarli
