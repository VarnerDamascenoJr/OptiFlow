# Simulação e decisão sob risco

O OptiFlow calcula o plano uma vez e avalia as mesmas rotas em cenários
amostrados. A simulação mede a exposição do plano à incerteza. A [previsão
de demanda](demand-forecasting.md) usa um histórico temporal separado.

## Monte Carlo

Por padrão, [a simulação](../src/simulation.js) usa 100 iterações e semente
`20260916`. A matriz representa tempo e distância. Os multiplicadores
uniformes variam em torno de 1. Cancelamentos zeram a demanda antes do sorteio
da variação dos demais pedidos. Uma parada já planejada permanece na rota
mesmo se a demanda cair a zero. A simulação não realoca pedidos quando a
carga amostrada ultrapassa a capacidade.

| Variável | Padrão | Significado |
| --- | ---: | --- |
| `travelTimeVariationRate` | 0,15 | Variação de até 15% no deslocamento |
| `demandVariationRate` | 0,10 | Variação de até 10% na demanda selecionada |
| `demandVariationProbability` | 0,25 | Chance de variar a demanda |
| `cancellationProbability` | 0,03 | Chance de cancelar o pedido |

```bash
npm run scenario:small:simulate
npm run scenario:small:simulate:sales-priors
OPTIFLOW_SIMULATION_ITERATIONS=500 OPTIFLOW_SIMULATION_SEED=42 \
OPTIFLOW_TRAVEL_TIME_VARIATION_RATE=0.2 OPTIFLOW_DEMAND_VARIATION_RATE=0.15 \
OPTIFLOW_DEMAND_VARIATION_PROBABILITY=0.4 OPTIFLOW_CANCELLATION_PROBABILITY=0.05 \
npm run scenario:small:simulate
```

`OPTIFLOW_SALES_PRIORS_PATH` aponta para os [parâmetros do Sales](integrations.md).
Valores explícitos no ambiente têm precedência. O bloco `calibration` registra
modo, origem, período e tamanho da amostra. Use
`OPTIFLOW_SIMULATION_INCLUDE_SAMPLES=true` para incluir as amostras.

O resumo informa média, mediana, P90, P95 e pior valor de custo, atraso e
pedidos não atendidos, além da probabilidade de atraso e de não atendimento.
`summary.monteCarlo` apresenta o erro padrão da média (`s/√n`), intervalo
de 95%, avisos de amostra pequena e estabilidade dos quantis em 25%, 50%,
75% e 100% das iterações. Mais iterações reduzem o erro de simulação.
A validade das premissas continua dependendo dos dados.

## Custo e risco de cauda

```bash
OPTIFLOW_RISK_CONFIDENCE_LEVEL=0.95 npm run scenario:small:risk
```

O [VaR](../src/risk-analysis.js) é o custo na posição `ceil(n × nível)`,
contada a partir de 1 em ordem crescente para níveis positivos. O CVaR é
a média dos custos maiores ou iguais ao VaR. Empates podem incluir mais
de 5% da amostra no nível de 95%. Compare a estratégia de menor custo médio
com a de menor CVaR para avaliar o custo de proteger a cauda.

## Inferência pareada

A base e a candidata compartilham semente e iteração. Para custo e perda,
`delta = candidata − base`. Valores negativos favorecem a candidata.

```bash
OPTIFLOW_SIMULATION_ITERATIONS=500 OPTIFLOW_SIMULATION_SEED=42 \
OPTIFLOW_BOOTSTRAP_ITERATIONS=1000 OPTIFLOW_BOOTSTRAP_SEED=42 \
OPTIFLOW_BASELINE_STRATEGY=nearest-neighbor-capacity \
OPTIFLOW_CANDIDATE_STRATEGY=exact-enumeration npm run scenario:compare:inference
```

A [comparação](../src/strategy-inference.js) estima delta médio, erro padrão,
intervalo de 95%, probabilidade de a candidata custar menos, efeito padronizado
quando definido, variação relativa e intervalo bootstrap do delta de CVaR.
O intervalo do **delta médio** determina a conclusão. Inteiramente negativo
indica `candidate_better`, inteiramente positivo indica `baseline_better` e
um intervalo que contém zero indica `inconclusive`.

## Preferências de decisão

```bash
npm run scenario:compare:loss
npm run scenario:decision:backtest
npm run scenario:decision:sensitivity
```

A [função de perda](../src/decision-loss.js) pondera custo observado, atraso,
pedidos sem atendimento, excesso de custo e violação de SLO. O relatório
compara perda esperada, CVaR da perda e probabilidade de violação. Selecione
perfis com `OPTIFLOW_DECISION_PROFILES=balanced,conservative`.

| Perfil | Preferência |
| --- | --- |
| `aggressive` | Prioriza custo e tolera atraso moderado. |
| `balanced` | Pondera custo, nível de serviço e risco. |
| `conservative` | Aumenta as penalidades por atraso, falta e violação de SLO. |

No [exemplo temporal](../data/backtests/sales-decision-backtest.example.json),
`trainingSalesExport` calibra os parâmetros anteriores a `cutoffAt`.
A decisão usa `planningScenario`. Depois do corte, `testSalesExport` e
`realizedScenario` permitem medir erros de demanda e cancelamento.
O arrependimento é a perda realizada da escolha menos a melhor perda
observada entre as alternativas. No exemplo conservador, o atraso supera a
economia de distância.

A sensibilidade varia um fator por vez entre parâmetros importados,
distribuições e penalidades. A tabela ordena a influência no delta de perda.
`changed=true` sinaliza uma inversão. O perfil é `robust` quando a escolha
se mantém em todas as variantes testadas e `fragile` quando muda em alguma.
Essa conclusão vale para os intervalos avaliados. Use
`OPTIFLOW_OUTPUT_FORMAT=json` para comparar os resultados por perfil.

## Confiabilidade e decisão

Execute `npm run study:reliability-decision` para comparar o mesmo par de
planos em operação normal e durante um alerta. No [exemplo de latência](../data/reliability/reliability-decision-study.example.json),
o burn rate de 8,4 na janela curta e 2,8 na longa aciona a severidade `page`.

Em operação normal, o plano mais barato compensa o atraso. Durante o alerta,
as penalidades por atraso e violação de SLO aumentam e o plano sem atraso
passa a ter a menor perda esperada. As métricas dos planos permanecem iguais.
Veja também os [estudos reproduzíveis](../studies/statistics/).
