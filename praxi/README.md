# Praxi

Plataforma para clínica: agenda, pessoas, conversas e atendimento automático no WhatsApp. **Cliente privado. Código disponível sob pedido.**

<p align="center">
  <img src="assets/fluxo-agenda-conversas.gif" alt="Fluxo da agenda e das conversas do Praxi" width="100%" />
</p>

A clínica, a equipe real, pacientes e preços foram omitidos. As telas usam **Ana Souza**, **Marina Alves**, **Bruno Lima** e **Carla Mendes**.

## O problema

A recepção vive entre agenda, WhatsApp e ficha. O Praxi junta o dia da clínica numa tela e deixa o atendimento automático confirmar horário, com a equipe assumindo quando precisa.

## Agenda

<img src="assets/agenda.webp" alt="Agenda do dia no Praxi" width="100%" />

Dia, semana e kanban. A captura mostra três agendamentos fictícios, confirmação pendente e o calendário do mês.

## Pessoas

<img src="assets/pessoas.webp" alt="Lista de pessoas fictícias" width="100%" />

Busca por nome, última visita e status. Telefone não aparece nesta demo.

## Conversas

<img src="assets/conversas.webp" alt="Fila de conversas aguardando" width="100%" />

A fila separa o que espera a equipe, o que o bot atende e o que já encerrou.

<img src="assets/conversa-aberta.webp" alt="Conversa aberta com confirmação de horário" width="100%" />

A equipe assume, responde e encerra. O bot registra a confirmação e avisa a equipe.

## Landing e acesso

<img src="assets/landing-hero.webp" alt="Landing do Praxi" width="100%" />

<img src="assets/login.webp" alt="Login do Praxi" width="100%" />

## Como funciona

```mermaid
flowchart LR
  Painel[Painel Next.js] --> API[API da clínica]
  Painel --> ChatAPI[API de conversas]
  WA[WhatsApp] --> Bot[Assistente Lia]
  Bot --> Claude[Claude com ferramentas]
  Bot --> Agenda[Google Calendar]
  Bot --> Whisper[Transcrição de áudio]
  API --> Painel
  ChatAPI --> Painel
```

O painel não fala com o calendário direto. A agenda passa pela API, e a escrita de horário é encaminhada ao serviço do assistente. Áudio no WhatsApp segue por transcrição e entra no mesmo fluxo da conversa. A equipe vê a janela de 24 horas, assume a conversa e encerra o handoff.

## IA

- Assistente de WhatsApp, chamado Lia, com Claude e ferramentas. O modelo é configurável; o padrão no código é `claude-sonnet-5`. A data do agendamento deve sair da ferramenta de calendário, não de conta feita pelo modelo.
- Transcrição de áudio com Whisper.
- Há um teto diário de gasto com o modelo: acima dele, o bot responde que o orçamento acabou.
- Automações com horário: véspera, dia, pós-atendimento e lembrete, configuráveis no painel.
- A troca de modelo é validada por um canário manual no WhatsApp. O smoke automatizado de custo foi removido do fluxo.

## Stack

Next.js · API da clínica · assistente FastAPI · WhatsApp · Google Calendar · Claude · Whisper

## Código

Cliente privado. Código disponível sob pedido.
