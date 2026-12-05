---
status: Superseded
date: 2019-06-03
relations:
  - type: superseded by
    target: "[ADR-005](ADR-005-processar-lembretes-com-fila-redis.md)"
---

# Executar lembretes no comando agendado

## Contexto

As três clínicas do MVP precisavam enviar lembretes de consulta aos pacientes por e-mail. O kickoff registrou SMTP do provedor da VPS e um comando agendado pelo cron. Em 3 de junho, a equipe confirmou a execução síncrona para a escala inicial.

## Opções consideradas

- Enviar os e-mails dentro do comando periódico.
- **Needs Input** — quais outros mecanismos de execução foram avaliados em 2019? As opções de fila aparecem em uma discussão posterior, em fevereiro de 2020.

## Decisão

Executar `lembretes:enviar` a cada dez minutos no agendador do Laravel, acionado pelo cron da VPS. O comando selecionava consultas nas próximas 24 horas, enviava por SMTP e registrava o horário de envio.

## Consequências

### Positivas

- O comando atendia o volume inicial. Em fevereiro de 2020, Juliana relatou que a execução levava cerca de 20 segundos quando havia três clínicas.

### Negativas

- O tempo do ciclo dependia do SMTP. Quando a execução passou de dez minutos, ciclos sobrepostos selecionaram as mesmas consultas e pacientes receberam lembretes repetidos.

## Relações

- `superseded by` [ADR-005](ADR-005-processar-lembretes-com-fila-redis.md).

## Evidências

- [Ata do kickoff](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2, [arquitetura de 2019](../ARQUITETURA.md), seção Lembretes, e [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 03/06/2019 e 11/02/2020.
- `2187466` adiciona `app/Console/Commands/EnviarLembretes.php` e agenda o comando em `app/Console/Kernel.php`. `d79772d` substitui o comando de envio pelo de enfileiramento.
