# Estratégias de otimização

O motor recebe o mesmo [cenário](mathematical-formulation.md) em todas as
estratégias. O plano informa rotas, paradas, pedidos sem atendimento e
métricas. Para comparar dois planos, mantenha a entrada e os pesos fixos.

| Estratégia | Critério | Uso |
| --- | --- | --- |
| `nearest-neighbor-capacity` | Pedido viável mais próximo, por veículo na ordem de entrada | Referência padrão |
| `cost-aware-greedy` | Custo incremental e impacto estimado nos demais pedidos | Prazos apertados |
| `exact-enumeration` | Menor custo arredondado entre planos enumerados | Referência para até 8 pedidos por padrão |
| `or-tools` | Objetivo inteiro escalado, com status e limite inferior | CP-SAT para até 50 pedidos por padrão |

```bash
npm run scenario:small
OPTIFLOW_STRATEGY=cost-aware-greedy npm run scenario:small
OPTIFLOW_STRATEGY=exact-enumeration npm run scenario:small
npm run scenario:small:or-tools
```

## Heurísticas

Ambas verificam capacidade, janelas rígidas e viabilidade do retorno direto
quando há limite de distância. Nenhuma oferece garantia de ótimo global.
A variante por custo pontua cada próximo pedido com a expressão

```text
distancia adicional da rota * distanceUnitCost
+ atraso previsto do pedido * lateMinutePenalty
+ aumento estimado do atraso dos outros pedidos * lateMinutePenalty
```

A distância adicional inclui a mudança no percurso de retorno ao depósito. Se
uma janela de tempo rígida tornaria outro pedido inviável após a escolha, a
estimativa acrescenta `unassignedOrderPenalty`. A estimativa local pode
piorar o resultado em alguns cenários. Empates de custo usam a menor distância e depois
o menor ID do pedido.

## Enumeração

O motor combina rotas por veículo sem repetir pedidos. Empates de custo a
duas casas favorecem menos pedidos sem atendimento e depois menor distância
arredondada. A busca permite deixar um pedido fora se isso compensar a
penalidade. Ao exceder o limite de tempo ou de tamanho, retorna erro.
Consulte as [regras de poda e os desempates](mathematical-formulation.md#garantias-da-enumeração).

```bash
OPTIFLOW_STRATEGY=exact-enumeration OPTIFLOW_SOLVER_MAX_ORDERS=8 \
OPTIFLOW_SOLVER_TIMEOUT_MS=1000 npm run scenario:small
```

## OR-Tools

Após a [instalação](../README.md#como-executar-a-primeira-fatia), a estratégia `or-tools` usa
a [versão fixada](../requirements-solver.txt) do CP-SAT.
Se o Python do sistema for antigo, um ambiente equivalente pode ser criado com
`uv venv --python 3.12 .venv` e
`uv pip install --python .venv/bin/python -r requirements-solver.txt`.
No Windows, o executável do ambiente fica em `.venv/Scripts/python.exe`.
O adaptador usa `OPTIFLOW_PYTHON`, quando definido, depois o Python da `.venv`
do projeto e, por último, `python3`. O caminho do executável vem da configuração local.

Para ampliar o tempo de busca para três segundos, execute

```bash
OPTIFLOW_STRATEGY=or-tools \
OPTIFLOW_SOLVER_MAX_ORDERS=50 \
OPTIFLOW_SOLVER_TIMEOUT_MS=3000 \
npm run scenario:small
```

`solveScenario(scenario, { strategy: "or-tools", solver: { timeoutMs: 3000 } })`
é a chamada equivalente em JavaScript. Na API, envie `strategy: "or-tools"`,
`solver: { timeoutMs: 3000 }` e `timeoutMs: 15000` para o job. O limite do job
inclui inicialização do processo Python, montagem do modelo e busca. O limite
do solver controla apenas a busca. O histórico preserva `routePlan.solverInfo`.

### Modelo

Cada veículo possui um circuito opcional com um depósito e um nó por pedido.
Um laço exclui o pedido do circuito. Um laço no depósito indica rota vazia.
Toda rota com pedidos inclui o depósito. Pedidos no mesmo local têm nós distintos.

- Cada pedido é atribuído a um único veículo ou fica sem atendimento.
- A soma das demandas atribuídas respeita a capacidade do veículo.
- Os arcos impõem a ordem das visitas, o tempo de serviço e o deslocamento.
  A janela rígida limita o início do serviço. Na janela flexível, o atraso
  compõe o custo.
- `maxRouteDistance` limita a distância final, incluindo o retorno e a
  diagonal da matriz em rotas vazias. A matriz pode ser não métrica.
- `requiredOrderIds` apenas identifica prioridades no diagnóstico.

O CP-SAT minimiza a [soma ponderada](mathematical-formulation.md) antes do
arredondamento. Em caso de empate, a sequência pode diferir da enumeração.

O modelo usa escalas inteiras separadas para tempo e distância, demanda e
capacidade e pesos de custo. Após remover zeros finais, aceita até seis casas
decimais. Precisão maior gera erro. Valores escalados e horizonte temporal
têm limite de `10^12`. O CP-SAT também valida os limites das expressões.

### Contrato e garantias

O Node chama [o solver Python](../solver/ortools_solver.py) sem shell, com
JSON em stdin/stdout. O Python devolve sequências de IDs, escalas e dados
da busca. O Node reconstrói as rotas nos horários mais cedo possíveis e
valida capacidade, distância e janelas em inteiros. Só então converte para
as unidades originais e chama `evaluatePlan`. Isso evita que somas como
`1000000000 + 0.1 + 0.1 + 0.1` criem atrasos artificiais na fronteira de uma
restrição.

`solverInfo` inclui motor, versão, status, valor do objetivo sem arredondamento,
limite inferior (`bestObjectiveBound`) e tempo de busca (`wallTimeMs`).

| Status | Significado |
| --- | --- |
| `OPTIMAL` | Ótimo comprovado para o modelo inteiro representado. |
| `FEASIBLE` | Plano válido encontrado sem prova de otimalidade. |
| `UNKNOWN` | A busca terminou sem encontrar um plano. O adaptador retorna erro. |
| `INFEASIBLE` | O modelo não tem plano viável. O adaptador retorna erro. |

Em um plano `FEASIBLE`, a reconstrução pode eliminar esperas e reduzir o
custo. `objectiveValue` informa o custo reconstruído e preserva-se o limite
inferior da busca. As métricas públicas usam duas casas decimais.

Os limites padrão são 50 pedidos e 1000 ms de busca. O processo Python tem
`timeoutMs + 5000` ms para incluir a inicialização e a montagem. Falta de
dependência, entrada inválida ou ausência de solução geram erro sem troca
automática de estratégia. A chamada é síncrona e o tamanho do modelo cresce
com `veículos × pedidos²`. Veja os [limites do servidor](architecture.md).

## Benchmarks

```bash
npm run benchmark:compare
npm run benchmark:compare:cost-aware
npm run benchmark:compare:or-tools
OPTIFLOW_OUTPUT_FORMAT=json npm run benchmark:compare:cost-aware
OPTIFLOW_BASELINE_STRATEGY=cost-aware-greedy OPTIFLOW_CANDIDATE_STRATEGY=or-tools \
node scripts/compare-strategies.js data/scenarios/small-delivery.json
```

Por padrão, o benchmark percorre [os cenários](../data/scenarios/) e compara
vizinho mais próximo com enumeração. A saída mostra custo, distância, atraso,
atendimento e utilização. `cost_gain` é `base − candidata`. Tanto `cost_delta` quanto a
[inferência pareada](statistical-methods.md) usam `candidata − base`.

A tabela resume os casos controlados da heurística de referência.

| Cenário | Propriedade isolada | Resultado esperado |
| --- | --- | --- |
| `benchmark-minimal-obvious-v1` | Caso mínimo com uma demanda e um recurso. | Atende 1 demanda, distância 8, custo 16. |
| `benchmark-capacity-insufficient-v1` | Capacidade insuficiente para atender tudo. | Atende 1 demanda, rejeita 1, distância 6, custo 206. |
| `benchmark-deadline-latency-v1` | Deadline apertado que gera atraso mensurável. | Atende 1 demanda, atraso 3, distância 10, custo 160. |
| `benchmark-cost-aware-deadline-v1` | Escolha entre pedido próximo e pedido urgente. | A estratégia por distância custa 46 e a variante por custo custa 6, com a mesma distância 6. |
| `benchmark-multi-resource-tradeoff-v1` | Uso de múltiplos recursos para evitar demanda não atendida. | Atende 2 demandas, distância 26, custo 52. |

No cenário urgente, visitar primeiro o pedido próximo consome cinco minutos
de serviço. O urgente começa no minuto 8 para um prazo de 4. Inverter as
paradas elimina quatro minutos de atraso a 10 por minuto e preserva a
distância. A economia de 40 depende desse cenário.

Os [testes do adaptador](../test/or-tools-solver.test.js) conferem os custos,
limites e restrições. Veja a [documentação do CP-SAT](https://developers.google.com/optimization/cp/cp_solver).
