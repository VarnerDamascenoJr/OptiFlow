# Testes e reprodução

Prepare [Node e Python](../README.md#como-executar-a-primeira-fatia) antes de rodar os testes.
`npm test` compila o NestJS e executa `node --test` com o solver real.
A API usa portas efêmeras nos testes.

| Comando | Cobertura |
| --- | --- |
| `npm run demo:local` | Suíte, cenário pequeno, benchmark, simulação e risco |
| `npm run benchmark:compare:or-tools` | Comparação com CP-SAT |
| `npm run demand:forecast` | Previsão com validação temporal |
| `npm run statistics:golden-datasets` | Resultados conhecidos das fórmulas estatísticas |

O [CI](../.github/workflows/ci.yml) roda os comandos da demonstração, o
benchmark OR-Tools, a previsão e `git diff --check`. O build Docker e
a [bateria integrada](portfolio-e2e.md) são verificações separadas.
A bateria exige uma revisão com o executor de portfólio instalado.

## Verificação do console

Com `npm run api`, abra <http://127.0.0.1:3000>, valide e salve o cenário,
execute a comparação e confira o status, o custo e os pedidos sem atendimento.
Duplique o cenário, altere uma restrição, salve e compare de novo. Confira
também se uma demanda maior que a capacidade de todos os veículos é rejeitada.

## Referências estatísticas

A [fixture](../data/statistics/golden-datasets.v1.json) fixa resultados
para conversão com intervalo de Wilson, sobrevivência Kaplan-Meier, burn
rate de SLO e simulação por semente. O [teste](../test/golden-datasets.test.js)
e o comando de validação detectam divergências. Use `OPTIFLOW_OUTPUT_FORMAT=json`
para inspecionar a saída. Ao alterar uma fórmula, justifique o novo valor esperado
e confira o cálculo de forma independente. Veja os [estudos](../studies/statistics/).

## Pendências

As [decisões de infraestrutura e telemetria](architecture.md#decisões-em-aberto)
ficam junto à arquitetura.

- [ ] Automatizar no navegador o fluxo do console descrito acima.
  [Os testes HTTP](../test/api-server.test.js) cobrem a API e a entrega
  dos arquivos da interface. A bateria do React Dash exercita outro painel.

### Intermitências do OptiFlow na primeira execução com OR-Tools

Na [rodada de 18/12/2026](https://github.com/VarnerDamascenoJr/project-history/blob/main/OptiFlow/2026-12.md), os três casos passaram na repetição. A causa comum ainda precisa ser verificada.
Para investigar, instalar `requirements-solver.txt` em um ambiente virtual novo
com Python 3.12 e comparar o primeiro `npm test` com a repetição imediata. Consulte os registros `portfolio-opti-installed.log` e
`portfolio-opti-warm.log` em `.optiflow/portfolio-kSPAkbSJ/baseline/`.

- [ ] **E2E-04** — Investigar o estado `FAILED` após 8,14 s em
  `test/api-server.test.js:82`. Aceite — a execução pela fila termina em
  `SUCCEEDED` e mantém os dados do solver desde a primeira chamada.
- [ ] **E2E-05** — Investigar o timeout de 8,01 s do processo Python em
  `test/or-tools-solver.test.js:11`. Aceite — os benchmarks determinísticos
  chegam à comparação com enumeração exata dentro do limite configurado.
- [ ] **E2E-06** — Investigar o timeout de 8,01 s na comparação de estratégias em
  `test/or-tools-solver.test.js:26`. Aceite — concluir a comparação com o mesmo
  objetivo e os metadados esperados em ambiente recém-instalado.
