---
status: Accepted
date: 2020-02-12
relations:
  - type: supersedes
    target: "[ADR-003](ADR-003-executar-lembretes-no-comando-agendado.md)"
---

# Processar lembretes com fila Redis

## Contexto

Em fevereiro de 2020, um ciclo de envio levou 14 minutos enquanto o agendador disparava a cada dez. As execuções se sobrepunham e selecionavam os mesmos agendamentos. A equipe queria preservar o horário dos lembretes e retirar o SMTP do caminho do agendador.

## Opções consideradas

- Manter o envio síncrono apenas com `withoutOverlapping`. Evitaria sobreposição, mas pularia ciclos enquanto o envio estivesse em andamento.
- Usar fila no PostgreSQL. A equipe apontou polling, locks e a questão de onde colocar a tabela no modelo por schemas.
- Usar SQS. À época a operação estava na VPS e Rafael descartou abrir uma conta AWS apenas para a fila.
- Usar Redis com worker dedicado. A equipe o considerou leve e aceitou operar um serviço adicional.

## Decisão

Separar seleção e envio. `lembretes:enfileirar` seleciona consultas e despacha `EnviarLembreteAgendamento` para a fila `notificacoes`; um worker dedicado no Redis faz o envio. A equipe também manteve a proteção contra sobreposição do agendador e incluiu proteção contra despachos repetidos.

## Consequências

### Positivas

- Depois do deploy de 17/02, Juliana relatou que a seleção e o despacho rodavam em três segundos. Em 18/02, Marcos informou que desde o deploy não tinha recebido novas queixas de duplicação.
- No incidente de abril de 2022, o Redis reteve jobs que puderam ser reprocessados.

### Negativas

- Redis e worker dedicado passam a precisar de operação. O fluxo assíncrono exige proteção contra duplicidade e tratamento de falhas. Em março de 2024, a equipe ajustou tentativas e os timeouts do job e do worker depois de novos envios repetidos durante uma instabilidade do provedor.

## Relações

- `supersedes` [ADR-003](ADR-003-executar-lembretes-no-comando-agendado.md).

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md), discussões de 11 a 18/02/2020 e de 12/03/2024, e [postmortem de abril de 2022](../postmortems/2022-04-12-deploy-travado.md).
- `e4cf1d5` adiciona Redis e worker em `docker-compose.yml`. `2fb26b9` adiciona `app/Jobs/EnviarLembreteAgendamento.php`. `d79772d` adiciona `app/Console/Commands/EnfileirarLembretes.php`. `8142e75` trata duplicidade no despacho. `83763e2` ajusta a política de execução.
