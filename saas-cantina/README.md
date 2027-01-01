# SaaS Cantina

Plataforma de cantina escolar. A escola opera o dia no painel; o responsável acompanha cardápio, saldo e cuidados no app; o aluno compra no totem ou no balcão.

<p align="center">
  <img src="assets/fluxo-painel-admin.gif" alt="Fluxo do painel da cantina" width="100%" />
</p>

Capturas locais com a escola fictícia **Colégio Vila Nova** e a família **Ribeiro**. O produto aparece na interface como EatPay.

## O problema

Recreio curto, fila, restrição alimentar e saldo pré-pago não cabem numa planilha. A cantina precisa vender, separar o pedido e fechar o dia sem misturar o dinheiro de uma escola com o de outra.

## Painel da escola

### Hoje

<img src="assets/admin-hoje.webp" alt="Painel Hoje da cantina" width="100%" />

Vendas do dia, pedidos por canal, saldo em aberto e atalhos para PDV, cardápio e estoque. Nesta captura local o dia ainda não tinha venda; o saldo em aberto vem da carteira de demonstração.

### Operação

<img src="assets/admin-operacao.webp" alt="Operação do dia e pausa de produtos" width="100%" />

Separação por sessão do recreio e pausa rápida de produto.

### Cardápio

<img src="assets/admin-cardapio.webp" alt="Cardápio com preços e categorias" width="100%" />

Produtos, categorias, preço e situação. A ficha técnica e o estoque ficam ao lado.

<img src="assets/admin-estoque.webp" alt="Estoque de insumos da cantina" width="100%" />

Insumos e fichas técnicas. Nesta captura local a lista de insumos ainda estava vazia.

### Alunos e responsáveis

<img src="assets/admin-alunos.webp" alt="Cadastro de alunos fictícios" width="100%" />

Turma, responsável e status, com a família fictícia Ribeiro.

<img src="assets/admin-responsaveis.webp" alt="Convite da escola com QR coberto" width="100%" />

O convite da escola aparece no painel. O QR e o link foram cobertos na captura.

### Totens e PDV

<img src="assets/admin-totens.webp" alt="Totens aguardando ativação" width="100%" />

Cada totem é um aparelho da escola, ativado por código. O PDV vende no balcão com carteira, dinheiro ou cartão.

<img src="assets/admin-pdv.webp" alt="Venda no balcão" width="100%" />

### Relatórios

<img src="assets/admin-relatorios.webp" alt="Relatórios da cantina" width="100%" />

Resumo, vendas, produtos, crédito e fechamentos, com exportação CSV. A captura local mostra o período sem pedidos confirmados.

## App do responsável

<p align="center">
  <img src="assets/fluxo-app-responsavel.gif" alt="Fluxo do app do responsável" width="420" />
</p>

<img src="assets/responsavel-cardapio.webp" alt="Cardápio do dia no app do responsável" width="100%" />

O responsável vê o cardápio, alérgenos e preço.

<img src="assets/responsavel-carteira.webp" alt="Carteira e extrato" width="100%" />

Carteira com limite diário, recarga e extrato. A recarga do app, no código atual, abre um checkout de demonstração. Não há adapter de provedor de pagamento real para essa recarga. No totem, a recarga e a compra de visitante passam pelo terminal de cartão.

<img src="assets/responsavel-cuidados.webp" alt="Limite diário e alérgenos bloqueados" width="100%" />

Limite diário, alérgenos bloqueados e produtos indisponíveis para aquela criança. O totem recusa a compra acima do limite.

## Totem

<img src="assets/totem-ativacao.webp" alt="Ativação do totem" width="100%" />

O totem entra com o código do painel. Sem rede, ele vende com um pacote local assinado e sincroniza depois. A assinatura do pacote é Ed25519.

## Como funciona

```mermaid
flowchart LR
  Admin[Painel da escola] --> API[API FastAPI]
  Guard[App do responsável] --> API
  Kiosk[Totem] --> API
  API --> PG[(Postgres com RLS por escola)]
  API --> Outbox[Fila outbox]
  Worker[Worker] --> Outbox
  Worker --> PG
  Kiosk --> SQLite[(SQLite no aparelho)]
```

Cada escola é um tenant. A API arma o isolamento na transação. Pedido, estoque e recarga gravam o evento na mesma transação; o worker consome a fila depois.

## Stack

FastAPI · Postgres · Redis · React / Vite · Expo · Next.js · SQLite no totem

## O que ainda não está no produto

A documentação do piloto deixa a nota fiscal eletrônica para uma fase seguinte. Na V1 o totem autentica por PIN; NFC aparece como credencial prevista, sem tela nessa versão. A recarga do app abre o checkout de demonstração. No totem, recarga e compra de visitante passam pelo terminal de cartão.
