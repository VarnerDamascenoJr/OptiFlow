# Arquitetura

A [API NestJS](api.md) e os comandos em `scripts/` chamam o mesmo motor em
`src/`. Só o backend TypeScript depende do NestJS. A CLI pode calcular um
plano sem servidor, banco ou outros projetos.

```mermaid
flowchart TD
  UI[Console ou cliente HTTP] --> API[NestJS / Express]
  API --> S[ScenariosModule]
  API --> R[OptimizationRunsModule]
  API --> O[OperationsModule]
  S --> H[Histórico JSON]
  R --> Q[Fila em memória]
  O --> M[Health, métricas e console]
  Q --> Core[Motor JavaScript]
  CLI[CLI] --> Core
  Core --> G[Heurísticas]
  Core --> E[Enumeração]
  Core --> P[CP-SAT em Python]
  Q --> H
```

`AppModule` compõe os módulos. Os controllers em `backend/` delegam aos
handlers em `src/api/`. `RuntimeModule` fornece `HISTORY_REPOSITORY` e
`OPTIMIZATION_QUEUE` com uma instância de cada por aplicação. A validação,
o cálculo de rotas, a simulação e a previsão são independentes do framework.

## Execução

1. O cliente salva um cenário ou envia a entrada ao criar uma execução.
2. A fila registra `QUEUED`. A API responde com HTTP 202.
3. O job passa para `RUNNING` e chama a [estratégia](optimization-strategies.md).
4. A fila registra o resultado ou tenta novamente até o limite configurado.
   O cliente consulta `SUCCEEDED` ou `FAILED` pelo ID da execução.

`OPTIFLOW_RUN_CONCURRENCY` limita trabalhos em andamento. O solver síncrono
pode bloquear outras requisições, inclusive durante a chamada ao Python.
A fila verifica a duração ao fim da execução. A ponte Python também aplica
um limite próprio ao subprocesso. Ao receber `SIGINT` ou `SIGTERM`, o NestJS
aguarda `runQueue.onIdle()`. Uma queda perde os trabalhos em memória.

## Persistência

O arquivo local `.optiflow/optimization-history.json` é ignorado pelo Git.
Em Docker, o volume fica em `/data`. A gravação usa um arquivo temporário
e renomeação atômica. Use apenas um processo escritor por arquivo.

| Coleção | Conteúdo |
| --- | --- |
| `scenarios` | Snapshot completo da entrada, `scenarioId`, nome, origem e hash do conteúdo. |
| `optimizationRuns` | Status, início, fim, estratégia, erro, duração e metadata de correlação. |
| `routePlans` | Rotas, demandas não atendidas e motivos preservados para execuções concluídas. |
| `metrics` | Métricas calculadas da execução, como custo, distância, atraso e utilização. |

Para testar gravação e leitura sem compartilhar o arquivo da API, rode em
um terminal separado na raiz do projeto.

```bash
OPTIFLOW_HISTORY_FILE="$(mktemp -d)/history.json" \
OPTIFLOW_STRATEGY=exact-enumeration npm run scenario:small:history
```

## Build e extensão

`npm run build` compila `backend/**/*.ts` em `dist/`. Os hooks `pretest` e
`preapi` fazem isso automaticamente. A [imagem](../Dockerfile) compila o
backend em um estágio separado e inicia `node scripts/start-api.js`.

Após o build, `await createOptiFlowApplication()` de `src/api-server.js`
retorna a aplicação inicializada. Use `await app.listen(port, host)` e
`await app.close()`. A factory aceita `repository`, `runQueue`, `solve`,
`logger` e opções de runtime. Uma fila injetada precisa de `enqueue()`,
`getStats()` e `onIdle()`. Veja os [testes de integração](../test/api-server.test.js).

## Decisões em aberto

- Avaliar armazenamento transacional, fila durável com recuperação de jobs
  e workers isolados antes de operar com múltiplas réplicas.
- Avaliar traces entre API, fila e solver. Comparar OpenTelemetry e NestJS
  Observe quanto a correlação, exportação, retenção, privacidade e custo.
