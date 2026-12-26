# Integrações do portfólio

O OptiFlow aceita arquivos JSON do Sales e funciona também com os exemplos
versionados. O React Dash consulta o Sales de forma independente.

```mermaid
flowchart LR
  S[Sales Event] --> DB[(PostgreSQL)]
  S --> D[React Dash]
  DB --> X[optiflow-export]
  DB --> A[analytics-export]
  X --> C[Cenário de entregas]
  A --> M[Simulação com priors]
  C --> O[OptiFlow]
  M --> O
  S --> T[Collector e Tempo]
  O --> P[Prometheus]
  T --> G[Grafana]
  P --> G
```

## Jornada de venda

```mermaid
sequenceDiagram
  participant C as Cliente
  participant A as Sales API
  participant R as RabbitMQ
  participant W as Sales worker
  participant P as PostgreSQL
  participant O as Outbox
  participant E as Email retry worker
  participant T as Observability platform

  C->>A: POST /sales com correlation headers
  A->>P: valida evento e ingressos
  A->>R: publica SALE_CREATED com headers AMQP e trace context
  A-->>T: metricas, logs e traces
  R->>W: entrega SALE_CREATED
  W->>P: persiste a venda e reserva ingressos
  C->>A: cria intenção de pagamento
  C->>A: webhook de pagamento aprovado
  A->>P: conclui venda e grava outbox SALE_COMPLETED
  O->>P: lê evento pendente
  O->>R: publica SALE_COMPLETED
  R->>W: entrega SALE_COMPLETED
  W->>P: emite tickets e registra email
  W-->>T: logs, metricas e traces correlacionados
  E->>P: reprocessa emails com falha
  E-->>T: metricas de retry e dead-letter
```

Para observar a jornada manualmente, siga o [guia do Sales](https://github.com/VarnerDamascenoJr/sales-event-project/blob/main/docs/observability-platform-integration.md)
e configure a [coleta do OptiFlow](observability.md). A plataforma deve
subir primeiro. Use a stack de observabilidade da plataforma para evitar
conflitos de portas. Para testar os quatro projetos em uma rede isolada,
siga o [guia E2E](portfolio-e2e.md).

## Importar vendas concluídas

O [exportador](https://github.com/VarnerDamascenoJr/sales-event-project/blob/main/docs/optiflow-export.md)
usa Go e o banco do Sales. Escolha um evento com ao menos uma venda
`COMPLETED` que possua itens. Execute na raiz do `sales-event-project`.

```bash
go run ./cmd/optiflow-export \
  -sales-event-id 11111111-1111-1111-1111-111111111111 \
  -output /tmp/optiflow-sales-history.json
```

Na raiz do `OptiFlow`, use o export para criar um cenário temporário.

```bash
nvm use
node scripts/import-sales-event-scenario.js \
  /tmp/optiflow-sales-history.json \
  /tmp/optiflow-fulfillment.json
node scripts/run-scenario.js /tmp/optiflow-fulfillment.json
```

Para reproduzir sem banco, use a entrada de exemplo. O primeiro comando
regenera `data/scenarios/sales-event-fulfillment.json`.

```bash
npm run sales-event:import
npm run scenario:sales-event
```

Para calibrar a simulação com o export analítico de exemplo, execute

```bash
OPTIFLOW_SALES_PRIORS_PATH=data/sales-event-exports/sales-analytics-priors.example.json \
  npm run scenario:small:simulate
```

O projeto também fornece um atalho.

```bash
npm run scenario:small:simulate:sales-priors
```

## Mapeamento

| Export do sales | Scenario do OptiFlow |
| --- | --- |
| venda concluída | `orders[]` |
| cliente da venda | `locations[]` |
| quantidade dos itens | `order.demand` |
| `saleId` | `order.source.saleId` e parte do `order.id` |
| `correlationId` e `transactionId` | `order.source` |
| vendas falhas ou pendentes | mantidas no export, ignoradas pelo importador padrão |

Como o sales ainda não persiste endereço, o importador gera coordenadas
sintéticas determinísticas com base no `saleId` e monta a `distanceMatrix`.
Assim, o mesmo export sempre gera o mesmo cenário.

## Parâmetros de simulação

| Formato | Uso |
| --- | --- |
| `optiflow-sales-priors.v1` | Parâmetros fornecidos diretamente |
| `sales-event-optiflow-export.v1` | Parâmetros derivados localmente do histórico |
| `sales-analytics-export.v1` | Parâmetros estimados pelo Sales em `simulationPriors` |

A simulação usa `cancellationProbability`, `demandVariationProbability` e
`demandVariationRate`. Os campos `conversionStages`, `operationalTiming`
e `stockoutRisks` continuam disponíveis para análise.

## Falhas de importação

O importador rejeita entradas inválidas antes de gerar o cenário. Confira a
versão do esquema, a presença de vendas concluídas e os itens de cada venda.

- `salesEventExport.schemaVersion must be sales-event-optiflow-export.v1`
- `salesEventExport.sales must contain at least one completed sale`
- `salesEventExport.sales[0].items must contain at least one item`

Consulte a [metodologia estatística](statistical-methods.md) para avaliar o
plano com os parâmetros importados e o [estudo de confiabilidade](statistical-methods.md#confiabilidade-e-decisão)
para testar como um sinal de burn rate altera a decisão.
