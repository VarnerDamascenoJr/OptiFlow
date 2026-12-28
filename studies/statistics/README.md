# Estudos de estatística aplicada

Os estudos conectam vendas, confiabilidade e planejamento usando dados
sintéticos. Cada resultado depende da entrada e dos parâmetros declarados.

| Estudo | Evidência | Como reproduzir na raiz do OptiFlow |
| --- | --- | --- |
| [Contrato compartilhado](2026-09-22-foundation-fixture/study.md) | [Resumo](2026-09-22-foundation-fixture/evidence/summary.json) | Comando Node no estudo |
| [Funil e planejamento](2026-09-29-funnel-planning/study.md) | [Resumo](2026-09-29-funnel-planning/evidence/summary.json) | `npm run study:funnel-planning` |
| [Confiabilidade e decisão](#confiabilidade-e-decisão) | [Entrada](../../data/reliability/reliability-decision-study.example.json) | `npm run study:reliability-decision` |
| [Estoque e risco](2026-10-01-stockout-risk/study.md) | [Resumo](2026-10-01-stockout-risk/evidence/summary.json) | `npm run study:stockout-risk` |
| [Quase-experimento](2026-10-02-quasi-experimental/study.md) | [Resumo](2026-10-02-quasi-experimental/evidence/summary.json) | `npm run study:quasi-experimental` |

Funil, estoque e quase-experimento regravam o respectivo `summary.json`.
Para comparar sem alterar a evidência, informe outro caminho, por exemplo
`npm run study:funnel-planning -- /tmp/funnel.json`.

## Confiabilidade e decisão

A entrada reproduz o formato de burn rate da plataforma. A janela curta
(8,4) e a longa (2,8) levam à severidade `page`. O estudo compara
`steady-state-operations` com `page-reliability-response`. A segunda política
penaliza mais atraso e violação de SLO e passa a recomendar `exact-enumeration`.
O sinal altera a preferência do decisor. Os tempos observados permanecem iguais.

## Método e reprodução

Consulte o [relatório técnico](report.md), as [perguntas e unidades](reference.md)
e a [metodologia de simulação](../../docs/statistical-methods.md).
Para verificar as fórmulas conhecidas, execute `npm run statistics:golden-datasets`.

Copie o [modelo](template.md) para `studies/statistics/AAAA-MM-DD-nome/study.md`.
Registre a pergunta RQ, o estimando, as versões dos repositórios, alterações
locais, período, filtros, método, parâmetros, semente, incerteza e limitações.
Use `none` para filtros vazios e `not_applicable` quando não houver sorteio.
Mantenha resumos pequenos e determinísticos em `evidence/` junto do estudo.
Para dados sensíveis ou volumosos, inclua uma amostra sintética e as instruções
de reprodução.
