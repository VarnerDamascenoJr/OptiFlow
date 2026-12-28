# Referência estatística

As perguntas identificam a quantidade a estimar, a unidade de análise e
os projetos que produzem e consomem cada dado. As unidades compartilhadas
valem para a [fixture analítica](../../data/statistics/shared-statistical-fixture.v1.json).
O [modelo de entregas](../../docs/mathematical-formulation.md) usa minutos,
distância na unidade do cenário e admite capacidade fracionária.

## Perguntas Centrais

| ID | Tipo | Pergunta | Estimando | Unidade experimental | Janela temporal | Dados necessarios | Metodo inicial | Projeto que gera | Projeto que calcula | Projeto que consome | Evidencia esperada |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RQ1 | Descritiva | Qual a probabilidade de uma venda aceita virar check-in realizado? | Probabilidade de conversao aceita -> check-in, com intervalo de incerteza | Venda aceita | Coorte por evento e janela de venda | Eventos de venda, pagamento, ticket emitido e check-in | Proporcao binomial com intervalo de confianca e modelo Beta-Binomial simples | `sales-event-project` | `sales-event-project` | `OptiFlow` | Fixture com funil, tabela por coorte e interpretacao do intervalo |
| RQ2 | Descritiva | Quanto tempo uma venda leva para avancar entre etapas operacionais? | Mediana, percentis e hazard por etapa | Venda aceita ou pendente | Tempo desde criacao da venda ate pagamento, email ou check-in | Timestamps de status, pagamento, email e check-in; flag de censura | Analise de sobrevivencia discreta ou Kaplan-Meier simplificado | `sales-event-project` | `sales-event-project` | `OptiFlow` | Relatorio com observacoes completas e censuradas, mediana ou percentis |
| RQ3 | Preditiva | Quanta demanda esperamos na proxima janela por tipo de ticket? | Distribuicao preditiva ou previsao pontual com erro esperado | Tipo de ticket em uma janela | 1 min, 5 min, 1 h e 1 dia, conforme maturidade dos dados | Serie temporal de vendas por ticket, evento e canal | Baseline temporal com media movel ou sazonal simples, avaliado por MAE e RMSE | `sales-event-project` | `sales-event-project` | `OptiFlow` | Split temporal treino/teste, metricas fora da amostra e forecast exportavel |
| RQ4 | Decisoria | Qual a chance de esgotar um tipo de ticket antes do evento e qual decisao reduz essa perda? | Probabilidade de stockout e perda esperada por politica | Tipo de ticket por evento | Horizonte restante ate o evento | Estoque inicial, vendas realizadas, forecast de demanda e regras de capacidade | Simulacao preditiva com funcao de perda para stockout e sobra | `sales-event-project` | `OptiFlow` | `OptiFlow` | Comparacao de politicas com perda esperada, VaR ou CVaR |
| RQ5 | Descritiva | O SLO esta degradado ou a janela observada ainda e compativel com variacao amostral? | Taxa de sucesso, error budget consumido e intervalo de incerteza | Requisicao ou evento observado | Janelas rolantes curtas e longas | Eventos de sucesso/falha, timestamps, servico e endpoint | Estimacao binomial/Beta-Binomial por janela rolante | `operational-observability-platform` | `operational-observability-platform` | `OptiFlow` | Tabela de SLO por janela com classificacao de incerteza e tamanho amostral |
| RQ6 | Preditiva | Qual e o risco operacional nas proximas janelas dado o burn rate recente? | Probabilidade de violar o error budget no horizonte definido | Servico em uma janela | Multi-janela, por exemplo 5 min, 30 min, 1 h e 6 h | Series temporais de erros, volume e latencia | Burn rate multi-janela com extrapolacao conservadora e validacao historica | `operational-observability-platform` | `operational-observability-platform` | `OptiFlow` | Alerta reproduzivel com forecast de risco e explicacao da evidencia |
| RQ7 | Decisoria | Qual estrategia operacional reduz CVaR sem aumentar demais o custo esperado? | Diferenca de custo esperado, CVaR e probabilidade de atraso entre estrategias | Cenario de decisao simulado | Conjunto de simulacoes por seed e periodo importado | Priors de demanda, tempo, conversao, falhas e restricoes de capacidade | Monte Carlo com erro padrao, intervalo de confianca e analise de sensibilidade | `sales-event-project`, `operational-observability-platform` | `OptiFlow` | `OptiFlow` | Comparacao entre estrategias com convergencia, risco de cauda e recomendacao |
| RQ8 | Causal | Uma mudanca operacional melhorou conversao ou confiabilidade alem de ruido temporal? | Efeito medio da intervencao sobre conversao, latencia ou taxa de falha | Coorte antes/depois, evento, endpoint ou segmento | Periodo pre e pos mudanca, com janela de washout documentada | Series antes/depois, exposicao a mudanca, covariaveis e possiveis confundidores | Desenho quase-experimental simples: before/after estratificado ou diferencas-em-diferencas quando houver grupo comparavel | `sales-event-project`, `operational-observability-platform` | Repositorio dono da mudanca | `OptiFlow` | Relatorio com pressupostos, ameacas a validade e estimativa de efeito |

## Unidades Padrao

| Conceito | Unidade canonica | Campo sugerido | Precisao para armazenamento | Precisao para relatorio | Observacao |
| --- | --- | --- | --- | --- | --- |
| Tempo absoluto | ISO 8601 UTC | `occurred_at`, `window_start`, `window_end` | Milissegundos quando disponivel | ISO 8601 UTC | Nao usar horario local em datasets analiticos |
| Duracao | Segundos | `duration_seconds` | 3 casas decimais | 1 a 3 casas decimais | Tempos ate evento, latencia e atraso |
| Dinheiro | Centavos inteiros | `amount_cents`, `cost_cents`, `loss_cents` | Inteiro | Duas casas quando exibido como moeda | Evita erro de ponto flutuante em valores monetarios |
| Distancia | Metros | `distance_meters` | Inteiro | Quilometros com 2 casas quando exibido | `OptiFlow` pode converter para km apenas em relatorios |
| Demanda | Contagem inteira | `demand_count` | Inteiro | Inteiro | Vendas, pedidos, check-ins ou requisicoes |
| Capacidade | Contagem inteira | `capacity_count` | Inteiro | Inteiro | Tickets, veiculos, slots, workers ou limite operacional |
| Probabilidade | Proporcao entre 0 e 1 | `probability`, `conversion_probability` | 6 casas decimais | 3 casas decimais ou percentual com 1 casa | Nunca armazenar como `42%`; armazenar `0.42` |
| Taxa | Eventos por unidade de tempo | `rate_per_minute`, `rate_per_hour` | 6 casas decimais | 3 casas decimais | Declarar sempre o denominador temporal |
| Quantil | Proporcao entre 0 e 1 | `quantile`, `p95_seconds` | 6 casas decimais para o nivel; unidade do valor para o resultado | Nivel como p50, p90, p95 ou p99 | `p95_seconds` e o valor do percentil, nao o nivel 0.95 |
| Custo | Centavos ou unidade de perda | `expected_cost_cents`, `cvar_cost_cents` | Inteiro para dinheiro; 6 casas para scores | Duas casas se moeda | A funcao de perda deve explicar o que o custo representa |

## Termos Padronizados

| Termo | Definicao operacional | Exemplo |
| --- | --- | --- |
| Evento | Registro imutavel de algo que aconteceu em um instante observavel | Venda aceita, pagamento aprovado, email enviado, requisicao falhou |
| Janela | Intervalo fechado-aberto `[start, end)` usado para agregacao | 2026-09-01T10:00:00Z ate 2026-09-01T10:05:00Z |
| Coorte | Grupo definido por um criterio comum no inicio da observacao | Vendas aceitas na mesma hora para o mesmo evento |
| Amostra | Observacoes realmente disponiveis para estimacao | 120 vendas com status conhecido |
| Populacao-alvo | Conjunto sobre o qual a conclusao pretende falar | Todas as vendas aceitas de um evento futuro semelhante |
| Censura | Observacao cujo evento final ainda nao ocorreu ate o fim da janela | Venda aceita que ainda nao virou check-in |
| Funil | Sequencia de etapas condicionais de conversao | aceita -> pendente -> paga -> ticket emitido -> check-in |
| Atraso | Excesso de tempo em relacao a um limite ou expectativa definida | Check-in 90s depois do SLA |
| Falha | Evento que viola uma regra operacional ou tecnica | Pagamento recusado, requisicao 5xx, email em dead-letter |
| SLO | Objetivo mensuravel de nivel de servico | 99.5% de requisicoes bem-sucedidas em 30 dias |
| Burn rate | Velocidade de consumo do error budget em relacao ao permitido | Burn rate 4.0 consome budget 4 vezes mais rapido que o alvo |
| Risco | Probabilidade e impacto de um resultado indesejado | Chance de stockout, atraso grave ou violacao de SLO |
| Perda | Penalidade numerica associada a uma decisao sob incerteza | Custo de sobra, falta, atraso ou incidente |
| Estimando | Quantidade estatistica que se deseja aprender | Probabilidade de conversao, mediana de tempo, CVaR |
| Estimativa | Valor calculado a partir da amostra para aproximar o estimando | Conversao observada de 0.81 |
| Intervalo de incerteza | Faixa plausivel para o estimando sob o metodo escolhido | IC 95%, intervalo posterior ou bootstrap |

## Regras de Arredondamento e Precisao

- Armazenar valores monetarios em centavos inteiros.
- Armazenar probabilidades como proporcoes entre `0` e `1`, com ate 6 casas
  decimais.
- Armazenar duracoes em segundos, com ate 3 casas decimais.
- Armazenar timestamps em UTC, no formato ISO 8601.
- Relatorios podem exibir percentuais, moeda local e quilometros, mas o dataset
  analitico deve preservar a unidade canonica.
- Calculos intermediarios nao devem arredondar antes do resultado final.
- Intervalos devem declarar nivel e metodo, por exemplo `confidence_level:
  0.95` e `method: "wilson"`.
- Comparacoes entre estrategias devem declarar seed, numero de simulacoes e
  erro padrao quando usarem Monte Carlo.

## Labels e Dimensoes Analiticas

Labels de baixa cardinalidade servem para filtros, agrupamentos e dashboards.
Elas devem ter vocabulario controlado e poucos valores possiveis.

Exemplos:

- `project`: `sales-event-project`, `operational-observability-platform`,
  `OptiFlow`.
- `event_type`: `sale.accepted`, `payment.approved`, `checkin.completed`,
  `http.request`.
- `service`: nome estavel do servico.
- `status`: `success`, `failure`, `censored`.
- `ticket_type`: categoria versionada do ticket.
- `strategy`: nome estavel da estrategia de decisao.

Dimensoes analiticas podem ter cardinalidade maior, mas devem ser usadas com
cuidado em agregacoes e exports.

Exemplos:

- `event_id`: identifica o evento de negocio.
- `sale_id`: identifica a venda individual.
- `scenario_id`: identifica um cenario do `OptiFlow`.
- `window_start` e `window_end`: identificam a janela temporal.
- `cohort_id`: identifica a regra de agrupamento de uma coorte.

Campos livres de alta cardinalidade, como mensagem de erro bruta ou payload
inteiro, nao devem entrar como label. Quando forem necessarios para auditoria,
devem ficar em campos separados e fora das chaves de agregacao estatistica.

## Contrato Minimo de Registro Analitico

Todo registro analitico compartilhado deve deixar claro:

- `schema_version`: versao do contrato do registro.
- `project`: repositorio que gerou o dado.
- `unit_of_analysis`: unidade experimental ou observacional.
- `window`: periodo de observacao, quando aplicavel.
- `dimensions`: dimensoes usadas para agrupar ou filtrar.
- `measurements`: medidas numericas com unidades canonicas.
- `uncertainty`: metodo, nivel e limites, quando aplicavel.
- `limitations`: vieses, censura, baixa amostra ou outras restricoes.
