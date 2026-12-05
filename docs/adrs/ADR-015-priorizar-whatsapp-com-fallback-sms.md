---
status: Accepted
date: 2023-09-12
relations:
  - type: amends
    target: "[ADR-006](ADR-006-abstrair-canais-de-lembrete.md)"
---

# Priorizar WhatsApp com fallback para SMS

## Contexto

Em setembro de 2023, a equipe anunciou o resultado do piloto de julho e agosto. Nas 40 clínicas participantes, a taxa de faltas reportada caiu de 18% para 11% com WhatsApp. O sistema já oferecia SMS e uma interface de canais de lembrete.

## Opções consideradas

- Manter apenas SMS. A equipe relatou custo por mensagem e menor leitura pelos pacientes.
- Integrar WhatsApp por um BSP. Foram avaliados dois provedores, que acrescentariam cobrança por mensagem e outro intermediário com dados de pacientes.
- Usar a Cloud API da Meta diretamente com template aprovado, preservando SMS como fallback.

## Decisão

Enviar por WhatsApp Cloud API primeiro para pacientes com aceite e telefone. Se o canal não for elegível ou falhar, tentar SMS. A política é implementada como uma cadeia sobre a interface de canal existente.

## Consequências

### Positivas

- A seleção aproveita o canal com o melhor resultado reportado no piloto e mantém envio por SMS nos casos cobertos pelo fallback. A equipe relatou poucas mudanças no job graças à interface já existente.

### Negativas

- A integração exige manter o aceite e um template aprovado pela Meta. O sistema passa a operar os dois provedores. A Meta participa do envio e o Twilio permanece necessário para o fallback.

## Relações

- `amends` [ADR-006](ADR-006-abstrair-canais-de-lembrete.md), substituindo a seleção de um canal pela cadeia de envio.

## Evidências

- [Slack #geral](../../contexto/slack/geral.md) de 12/09/2023, anúncio e discussão sobre resultados, fallback e provedores.
- `174d1ba` implementa `app/Lembretes/Canais/WhatsAppCloud.php`. `e1dc55f` registra o aceite. `16d93d2` introduz `app/Lembretes/CanalComFallback.php` e configura a cadeia em `config/lembretes.php`. `0e38e8f` testa o fallback. `5b4aca3` retira a implementação de e-mail dos lembretes.
