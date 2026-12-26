# Teste global do portfólio

> Esta bateria exige uma revisão do OptiFlow com `scripts/portfolio-e2e/run.sh`
> e o comando `test:portfolio` no [package.json](../package.json). Esta versão
> inclui apenas o guia. Para testar o OptiFlow isoladamente, siga as
> [instruções locais](testing.md).

O executor sobe uma instalação local dos
quatro projetos, cria vendas sintéticas e confronta os dados persistidos com a
API, o painel, as rotas e a telemetria. Para consultar os
[resultados de dezembro de 2026](https://github.com/VarnerDamascenoJr/project-history/blob/main/OptiFlow/2026-12.md), veja o histórico.
As correções ficam nas [pendências do Sales](https://github.com/VarnerDamascenoJr/sales-event-project/blob/main/docs/testing.md#pendências-e2e)
e nas [pendências do OptiFlow](testing.md#pendências).

## Executar

Mantenha `OptiFlow`, `sales-event-project`, `react-dash` e
`operational-observability-platform` como diretórios irmãos.
Use a versão de Node do `.nvmrc` do OptiFlow, Bash, curl, Git, Docker e Docker
Compose com suporte a `!override` e `!reset`. O Go roda no contêiner de build
do Sales. A instalação inicial pode precisar de acesso aos registros de pacotes.

No React Dash, use uma revisão que contenha
[`tests/e2e/portfolio.spec.ts`](https://github.com/VarnerDamascenoJr/react-dash/blob/56325abc02288803911681aab5293a85ff506c69/tests/e2e/portfolio.spec.ts).
A rodada de 121/124 usou a branch `test/portfolio-sales-dashboard` no commit
`56325ab`. Sem esse arquivo, o Playwright pode concluir a suíte sem conferir
os indicadores e as exportações do painel contra a venda criada na bateria.

Na pasta que contém os quatro projetos, prepare as dependências de cada aplicação.

```bash
(cd OptiFlow && npm ci)
(cd operational-observability-platform && npm ci)
(cd react-dash && npm ci && npm run test:e2e:install)
```

Entre no diretório `OptiFlow` e execute a bateria.

```bash
npm run test:portfolio
```

Reserve as portas locais 3001, 3100, 3102, 3103, 3200, 3300, 4317, 4318, 5173,
8080, 8889, 9090, 9093, 13133 e 15432. Execute uma bateria por vez.
O script usa projetos Compose com identificadores aleatórios, dois bancos
PostgreSQL descartáveis e RabbitMQ privado. O histórico do OptiFlow fica dentro
do contêiner. A limpeza remove os recursos da execução, inclusive em caso de
falha nos testes. Se a inicialização falhar, confira a saída do Compose e
`cleanup.log` antes de repetir.

Os serviços usam as chaves de desenvolvimento das migrations. O pagamento é
simulado com webhook assinado. O envio de e-mail usa o remetente local sem
SMTP externo. O Collector preserva 100% das traces na configuração temporária
para permitir as verificações por ID. Prometheus e Alertmanager usam nomes de
serviços internos. O limite de rajada do Sales sobe para 50 durante a bateria.
Esta execução não mede capacidade, taxa de amostragem normal ou entrega real
de e-mail.

## O que é verificado

1. **Venda e análise** (`journey.js`). Perfis de acesso,
   filtros, entradas inválidas, reserva assíncrona, preço e estoque, assinatura,
   concorrência de webhooks, emissão e leitura simultânea do QR Code, abertura
   de e-mail, estorno da reserva na recusa e reprocessamento da outbox. A
   ausência da rota local de `SALE_FAILED` é esperada. O evento deve ficar
   disponível para nova tentativa ou chegar a `DEAD_LETTER`.
2. **Planejamento** (`planning.js`). O exportador Go lê
   vendas concluída, recusada e pendente. A importação gera demanda de dois
   ingressos para uma única venda. A API valida, enfileira e recupera planos
   para as duas heurísticas e a enumeração exata. O solver Python é verificado
   separadamente por `npm test` após instalar `requirements-solver.txt`.
3. **Observabilidade** (`telemetry.js`). Verificação dos
   painéis provisionados, targets e contadores do Prometheus, traces da venda
   no Tempo e logs no Loki de uma falha controlada da plataforma com a mesma
   correlação. Os testes Playwright da plataforma cobrem também SLOs, alertas,
   políticas de amostragem e incidentes.
4. No React Dash, `tests/e2e/portfolio.spec.ts` usa a API real pelo proxy Vite.
   Confere uma venda concluída, R$ 200,00, dois ingressos, um check-in,
   identidade da venda nos downloads, evento vazio e recuperação após 403.
   Só é ativado com o identificador da venda da bateria. O comando também
   executa os casos existentes com dados locais e respostas simuladas.
5. Por último, a suíte Go de integração roda na mesma infraestrutura. Ela cria
   dados adicionais, por isso vem depois das verificações de totais no painel.

## Evidências e interpretação

Cada execução cria um diretório ignorado pelo Git em
`.optiflow/portfolio-XXXXXXXX/`. Ele contém `versions.txt`, `journey.xml`
(JUnit), `journey.log`, `dash.log`, `platform.log`, `sales.log` e
`cleanup.log`. O arquivo `sale-id` identifica a venda aprovada sintética.
Os hashes indicam os commits de base e não incluem alterações locais.
Os logs podem conter dados sintéticos e caminhos da máquina.

O comando continua pelas outras suítes após uma asserção falhar. Falhas,
testes pulados ou problemas de limpeza resultam em código de saída diferente
de zero. Registre cada erro no projeto responsável com o caso, o resultado observado
e o critério de aceite. Para uma repetição da mesma falha, atualize a evidência
na atividade existente.
