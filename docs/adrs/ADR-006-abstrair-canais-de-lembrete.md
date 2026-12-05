---
status: Accepted
date: 2020-03-10
relations:
  - type: depends on
    target: "[ADR-005](ADR-005-processar-lembretes-com-fila-redis.md)"
  - type: amended by
    target: "[ADR-015](ADR-015-priorizar-whatsapp-com-fallback-sms.md)"
---

# Abstrair canais de lembrete

## Contexto

Em 10 de março, Helena relatou que pacientes de seis clínicas abriam poucos e-mails e que havia demanda por SMS e WhatsApp. A equipe precisava acrescentar um canal ao job de lembretes e esperava que outros canais fossem adicionados mais tarde.

## Opções consideradas

- Manter apenas e-mail e variar texto, horário ou frequência. Helena apontou que os pacientes não abriam o canal.
- Adotar WhatsApp já nessa etapa. Juliana considerava burocrática a integração oficial na época.
- Adicionar SMS pelo Twilio por uma interface compartilhada com o e-mail. Rafael citou a API simples e a disponibilidade de número brasileiro. A equipe discutiu escolher o canal por clínica, mas definiu uma configuração global para começar.

## Decisão

Criar `CanalLembrete` como interface do job, com implementações para e-mail e SMS via Twilio. A seleção inicial era feita na configuração do ambiente. Em 2023, a política de seleção mudou para uma cadeia de canais, mantendo a interface.

## Consequências

### Positivas

- O job ficou desacoplado das integrações de envio. Em 2023, a equipe relatou que acrescentou WhatsApp com poucas mudanças no job.

### Negativas

- O SMS passa a depender do Twilio e de credenciais próprias, com cobrança por mensagem. A configuração global inicial oferecia a mesma escolha de canal para todas as clínicas.

## Relações

- `depends on` [ADR-005](ADR-005-processar-lembretes-com-fila-redis.md) para executar o envio no worker.
- `amended by` [ADR-015](ADR-015-priorizar-whatsapp-com-fallback-sms.md) quanto à seleção dos canais.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 10 a 16/03/2020 e [Slack #geral](../../contexto/slack/geral.md) de 12/09/2023.
- `850b301` introduz `app/Lembretes/CanalLembrete.php` no job. `8aad430` implementa `app/Lembretes/Canais/SmsTwilio.php`. `ecca671` complementa `config/lembretes.php` e a configuração de ambiente.
