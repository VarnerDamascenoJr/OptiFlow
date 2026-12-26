# API e console

Execute `npm run api` após a [instalação](../README.md#como-executar-a-primeira-fatia).
Abra <http://127.0.0.1:3000> para editar ou duplicar o JSON, validar e
salvar o cenário. A comparação do console enfileira `nearest-neighbor-capacity`
e `exact-enumeration` e consulta o resultado de ambas. Para outras
[estratégias](optimization-strategies.md), use a API ou a CLI.

## Configuração

| Variável | Padrão | Uso |
| --- | --- | --- |
| `OPTIFLOW_API_HOST` | `127.0.0.1` | Interface onde o servidor escuta. |
| `OPTIFLOW_API_PORT` | `3000` | Porta HTTP. |
| `OPTIFLOW_HISTORY_FILE` | `.optiflow/optimization-history.json` | Arquivo local de histórico. |
| `OPTIFLOW_RUN_CONCURRENCY` | `1` | Limite de jobs locais em andamento, sem isolamento de CPU. |
| `OPTIFLOW_RUN_MAX_ATTEMPTS` | `1` | Tentativas padrão por execução. |
| `OPTIFLOW_RUN_TIMEOUT_MS` | `1000` | Timeout padrão por execução. |

## Rotas

O console fica em `/` e o Prometheus consulta [`/metrics`](observability.md).

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/health` | Healthcheck simples. |
| `POST` | `/scenarios/validate` | Valida um cenário sem persistir. |
| `POST` | `/scenarios` | Valida e persiste um snapshot de cenário. |
| `GET` | `/scenarios/:scenarioRecordId` | Consulta o snapshot persistido. |
| `POST` | `/optimization-runs` | Enfileira uma estratégia e persiste status, plano e métricas. |
| `GET` | `/optimization-runs/:optimizationRunId` | Consulta status e resultado persistidos. |

## Exemplo com curl e Node.js

Com a API em execução, abra outro terminal na raiz do repositório.
A criação responde HTTP 201 com `scenarioRecordId`. Use esse ID para
selecionar a versão exata da entrada.

```bash
base=http://127.0.0.1:3000
input=data/scenarios/small-delivery.json
curl -fsS "$base/scenarios/validate" -H 'Content-Type: application/json' -d @"$input"
record=$(curl -fsS "$base/scenarios" -H 'Content-Type: application/json' -d @"$input" |
  node -p 'JSON.parse(require("fs").readFileSync(0,"utf8")).scenarioRecordId')
run=$(curl -fsS "$base/optimization-runs" -H 'Content-Type: application/json' \
  -d "{\"scenarioRecordId\":\"$record\",\"strategy\":\"exact-enumeration\"}" |
  node -p 'JSON.parse(require("fs").readFileSync(0,"utf8")).optimizationRun.id')
curl -fsS "$base/optimization-runs/$run"
```

Também é possível enviar `scenario` diretamente ou buscar por `scenarioId`.
A estratégia padrão é `nearest-neighbor-capacity`. A criação da execução
responde HTTP 202. Repita o último GET até o estado final. A resposta traz
`optimizationRun`, `scenario`, `routePlan` e `metrics`.

| Estado | Significado |
| --- | --- |
| `QUEUED` | A execução foi aceita e aguarda a fila local. |
| `RUNNING` | A estratégia está executando fora do request HTTP inicial. |
| `SUCCEEDED` | Plano e métricas foram persistidos. |
| `FAILED` | Todas as tentativas falharam ou a execução excedeu o timeout. |

## Erros

O corpo JSON tem limite de 1 MiB. JSON inválido retorna 400, corpo grande
retorna 413, ID desconhecido retorna 404 e falhas de validação retornam 422.
Uma demanda acima da capacidade da frota gera a resposta abaixo.

```json
{
  "error": {
    "code": "validation_failed",
    "message": "orders[0] demand exceeds every vehicle capacity",
    "details": null
  }
}
```

## Opções de execução

`maxAttempts` e `timeoutMs` configuram o job. Para OR-Tools, reserve tempo
para a inicialização do Python além da busca. Exemplo de corpo para
`POST /optimization-runs`, substituindo `scenario_HASH` pelo ID salvo.

```json
{
  "scenarioRecordId": "scenario_HASH",
  "strategy": "or-tools",
  "solver": { "timeoutMs": 3000 },
  "timeoutMs": 15000,
  "maxAttempts": 2,
  "metadata": { "correlationId": "corr-demo", "transactionId": "sale-demo" }
}
```

Veja os [limites da fila](architecture.md) e a [correlação](observability.md#correlação).
