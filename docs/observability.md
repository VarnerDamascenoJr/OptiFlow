# Observabilidade

## Correlação

Use um ID de requisição por tentativa, um ID de correlação para acompanhar
a jornada e um ID de transação para identificar a operação de negócio.

| HTTP no Sales e na plataforma | `metadata` no OptiFlow | Log JSON | Escopo |
| --- | --- | --- | --- |
| `X-Request-ID` | `requestId` | `request_id` | Tentativa HTTP |
| `X-Correlation-ID` | `correlationId` | `correlation_id` | Jornada entre serviços |
| `X-Transaction-ID` | `transactionId` | `transaction_id` | Venda ou outra transação |
| — | `optimizationRunId` | `optimization_run_id` | Execução de uma estratégia |

O Sales propaga os IDs nos headers AMQP e usa `traceparent` para manter o
contexto W3C. O ID de trace vem do contexto de instrumentação. Consulte os
[exemplos do Sales](https://github.com/VarnerDamascenoJr/sales-event-project/blob/main/docs/observability-platform-integration.md)
e as [regras da plataforma](https://github.com/VarnerDamascenoJr/operational-observability-platform/blob/main/docs/correlation.md).

No OptiFlow, envie os campos em `metadata` no corpo de [`POST /optimization-runs`](api.md).
O handler lê o JSON. Para relacionar a execução à venda, informe os IDs
explicitamente. O importador mantém a origem em cada pedido. Quando omitidos,
`requestId`, `correlationId` e `optimizationRunId` são gerados e `transactionId`
assume o ID da execução. Use um ID de execução distinto por estratégia.

Na CLI, use variáveis de ambiente para definir esses IDs.

```bash
OPTIFLOW_REQUEST_ID=req-demo OPTIFLOW_CORRELATION_ID=corr-demo \
OPTIFLOW_TRANSACTION_ID=sale-demo OPTIFLOW_OPTIMIZATION_RUN_ID=run-demo \
npm run scenario:small
```

## Logs da API

Filtre por `correlation_id` para localizar a jornada e por `optimization_run_id`
para acompanhar um plano. O [logger](../src/api/logger.js) informa cenário,
estratégia, status, tentativa, duração e, quando disponíveis, métricas ou erro.

- `optimization_run_queued`
- `optimization_run_started`
- `optimization_run_retry_queued`
- `optimization_run_succeeded`
- `optimization_run_failed`

## Prometheus

Após criar uma execução pela API, consulte `curl http://127.0.0.1:3000/metrics`.
Os padrões de `OPTIFLOW_SERVICE_NAME` e `OPTIFLOW_ENVIRONMENT` são
`optiflow-api` e `local`. O endpoint agrega execuções por serviço, ambiente,
estratégia e status. Duração e métricas do plano incluem `scenario_id`.
Mantenha o conjunto de cenários controlado e reserve IDs de correlação e de
execução para os logs.

- `optiflow_optimization_runs_total`
- `optiflow_optimization_run_duration_seconds`
- `optiflow_optimization_plan_cost`
- `optiflow_optimization_plan_distance`
- `optiflow_optimization_plan_late_minutes`
- `optiflow_optimization_plan_unassigned_orders`
- `optiflow_optimization_queue_depth`
- `optiflow_optimization_active_runs`
- `optiflow_optimization_queue_concurrency`

A duração e as métricas de plano mostram o último valor por conjunto de
labels. `npm run scenario:small:metrics` imprime métricas de uma execução da
CLI com nomes próprios, sem alimentar o histórico da API.

Na demonstração manual, o Prometheus da plataforma consulta
`host.docker.internal:3000`. Em uma rede local confiável, use
`OPTIFLOW_API_HOST=0.0.0.0 npm run api` para aceitar conexões do contêiner.
Confira `up{job="optiflow-api"}` e o
[painel de execução](https://github.com/VarnerDamascenoJr/operational-observability-platform/blob/main/docs/optiflow-execution-metrics.md).
A [bateria integrada](portfolio-e2e.md) configura sua própria rede.
