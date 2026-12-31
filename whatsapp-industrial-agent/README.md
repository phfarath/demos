# WhatsApp AI para indústria

Atendente no WhatsApp para uma operação industrial, com inbox para a equipe. **Cliente privado. Código disponível sob pedido.**

<p align="center">
  <img src="assets/fluxo-inbox.gif" alt="Fluxo do inbox industrial" width="100%" />
</p>

Nome, marca, telefones, clientes, códigos de produto, preços e planilhas do cliente foram omitidos. As conversas usam pessoas fictícias e o rótulo **Cliente demo**.

## O problema

O WhatsApp da indústria mistura orçamento, prazo, nota e pedido de humano. A equipe precisa ver a fila, assumir a conversa e pausar a IA sem perder o histórico.

## Inbox

<img src="assets/inbox-filas.webp" alt="Inbox com filas de atendimento" width="100%" />

<img src="assets/conversa-handoff.webp" alt="Conversa encaminhada para atendimento humano" width="100%" />

A conversa mostra a triagem, o resumo para a equipe e o momento em que a IA pausa. O atendente pode reativar a IA, transferir de departamento ou resolver.

Filas da captura: aguardando, IA ativa e resolvidas. Departamentos da demo: Comercial e Logística.

## Base de conhecimento

<img src="assets/base-conhecimento.webp" alt="Base de conhecimento do atendimento" width="100%" />

A equipe cadastra respostas ativas: horário, prazo e como pedir orçamento. Cada entrada tem apelidos de busca.

## Entrar

<img src="assets/login-inbox.webp" alt="Login do inbox industrial" width="100%" />

## Como funciona

```mermaid
flowchart TD
  WA[WhatsApp] --> Hook[Webhook]
  Hook --> Turno[Diretor de turno]
  Turno --> Codigo[Regras no código]
  Codigo --> Conhecimento[Base de conhecimento]
  Codigo --> Catalogo[Catálogo com preço congelado]
  Codigo --> Inbox[Inbox da equipe]
  Inbox --> Humano[Atendente assume e a IA pausa]
```

1. A mensagem entra, a duplicata é descartada e, se a IA estiver pausada, o bot não responde.
2. O diretor devolve um plano estruturado numa única chamada: linha, atos e fatos. Não há agente em loop de ferramentas.
3. O código executa o plano: encaminhar para humano, responder com a base, montar orçamento com números do catálogo, pedir o campo que falta, ou cumprimentar.
4. Preço não é inventado nem arredondado pelo modelo. O bloco de valores sai congelado do catálogo.
5. Quando a pessoa pede a equipe, ou a regra de código manda, a conversa vai para o departamento e a IA pausa.

## IA

- Diretor de turno com saída estruturada. A resposta de conhecimento cita a base ativa.
- O modelo de linguagem das respostas é configurável. Sem chave, essa chamada não acontece.
- Há um harness opcional, desligado por padrão e em modo sombra, com Claude Sonnet 5.5 via OpenRouter. Ele não é o atendente ligado nesta captura.
- A especificação do atendente deixa RAG e embeddings fora do escopo daquela etapa.

## Stack

WhatsApp via YCloud · API · Postgres · inbox web · base de conhecimento · catálogo

## Código

Cliente privado. Código disponível sob pedido.
