# Orbhy

Assistente pessoal proativo. A pessoa não monta o dia na mão: o app lê contexto, rotina e prioridade e propõe o que vem a seguir.

<p align="center">
  <img src="assets/fluxo-app.gif" alt="Fluxo do app Orbhy no simulador" width="280" />
</p>

Capturas do app iOS no simulador, com a conta fictícia **Ana Souza** (`ana.souza@example.com`) e compromissos inventados. A landing foi capturada localmente.

## O problema

Agenda, tarefas e lembretes ficam espalhados. O Orbhy junta o dia numa tela, avisa de manhã e deixa a pessoa pedir mudanças em linguagem natural, com confirmação quando a ação grava alguma coisa.

## O que a pessoa vê

### Hoje

<img src="assets/hoje-briefing.jpg" alt="Tela Hoje com briefing do dia" width="280" />

A tela Hoje junta o próximo compromisso, as tarefas e o pedido em linguagem natural. O resumo da manhã é gerado antes; a tela só busca o texto pronto.

### Agenda

<img src="assets/agenda-dia.jpg" alt="Agenda do dia no Orbhy" width="280" />

<img src="assets/calendario-mes.jpg" alt="Calendário mensal do Orbhy" width="280" />

Visão de dia e de mês, com eventos e tarefas. O app sincroniza Google Calendar e o calendário do aparelho.

### Preferências

<img src="assets/perfil-preferencias.jpg" alt="Perfil e preferências do assistente" width="280" />

<img src="assets/jeito-orbhy.jpg" alt="Tom, detalhe e iniciativa do Orbhy" width="280" />

Nome preferido, tom, nível de detalhe e proatividade entram no comportamento do assistente.

### Landing

<img src="assets/landing-hero.webp" alt="Landing do Orbhy" width="100%" />

## Como funciona

```mermaid
flowchart LR
  App[App Expo] -->|HTTPS e SSE| API[API FastAPI]
  API --> DB[(Postgres)]
  API --> Redis[(Redis)]
  Worker[Celery] --> Redis
  Worker --> DB
  API --> LLM[OpenRouter e fallback Anthropic]
  App --> Google[Google Calendar]
  App --> Apple[Calendário do aparelho]
```

1. O app autentica e troca a sessão por tokens do Orbhy.
2. O chat abre um turno durável. Se a conexão cai, o cliente retoma os eventos já gravados.
3. O modelo escolhe ferramentas. Escrita na agenda própria ou em integração pede confirmação, salvo quando a autonomia da pessoa autoriza.
4. Dado vindo do Google ou da Apple não vai para o modelo. O backend só devolve status opaco quando a ferramenta mexe num evento externo.

## IA

- Modelo principal: DeepSeek via OpenRouter. Se o primário falha, o fallback é Claude Haiku.
- Visão de anexo: Claude Haiku. Voz: Gemini 2.5 Flash Lite via OpenRouter.
- Ferramentas de agenda, lembrete, busca na web (quando a chave existe) e conectores.
- MCP: a pessoa pode conectar o próprio Claude ou ChatGPT, com consentimento explícito, para ler uma fatia pequena de tarefas e metas criadas no app e propor tarefas. O modelo não confirma o próprio acesso.
- Há evals de camadas de prompt no repositório do backend.

## Stack

Expo / React Native · FastAPI · Postgres · Redis · Celery · OpenRouter · Anthropic · Google Calendar · RevenueCat · Expo Push
