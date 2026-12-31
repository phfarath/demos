# DataSaber

Hub de inteligência para a operação da empresa: a pessoa pergunta sobre o caixa, abre dashboards e organiza páginas.

<p align="center">
  <img src="assets/fluxo-perguntas.gif" alt="Fluxo da home e das páginas do DataSaber" width="100%" />
</p>

Capturas locais com a conta fictícia **Ana Souza**. Os cartões financeiros usam valores de demonstração servidos por uma API local, sem conexão com o Supabase de produção.

## O problema

O dado financeiro mora no ERP e em planilhas. Quem decide precisa de uma resposta curta e de um painel, sem montar consulta toda vez.

## Perguntas

<img src="assets/home-perguntas.webp" alt="Home do DataSaber com perguntas prontas" width="100%" />

A home oferece perguntas prontas, como quanto tenho a receber hoje e o resultado operacional do mês. A pergunta precisa bater com um atalho conhecido; o atalho chama uma função do banco e formata o número. Texto que não casa com um atalho não é enviado. Não há modelo generativo nessa barra.

Os cartões mostram contas a pagar, contas pagas, contas a receber, contas já recebidas e o previsto dos próximos 7 dias.

## Dashboards

<img src="assets/dashboards.webp" alt="Lista de dashboards" width="100%" />

Painéis publicados ou em rascunho: caixa da semana, contas a receber, custos da operação.

## Páginas

<img src="assets/paginas.webp" alt="Páginas personalizáveis" width="100%" />

Páginas agrupam dashboards. Uma página pode ser privada ou publicada.

## Entrar

<img src="assets/login.webp" alt="Login do DataSaber" width="420" />

<img src="assets/landing-hero.webp" alt="Landing do DataSaber" width="100%" />

A captura da landing para antes dos cartões de marketing. Esses cartões trazem percentuais que este repositório não sustenta.

## Como funciona

```mermaid
flowchart LR
  UI[App React] --> SB[Supabase]
  SB --> DB[(Postgres)]
  Omie[ERP Omie] --> STG[Staging]
  STG --> DW[Tabelas do data warehouse]
  DW --> UI
```

O conector Omie traz o financeiro para staging e depois para tabelas de consulta. A documentação do repositório descreve a troca de views que parseavam JSON em tempo de query por tabelas estruturadas e ETL.

## IA

A barra da home, neste código, é um resolvedor de intenções conhecidas, não um chat generativo. Os números vêm das funções do banco.

## Stack

React · Vite · Supabase · Postgres · conector Omie
