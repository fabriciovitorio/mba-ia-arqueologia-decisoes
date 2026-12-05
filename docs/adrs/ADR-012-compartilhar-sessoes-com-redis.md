---
status: Accepted
date: 2021-08-10
relations:
  - type: depends on
    target: "[ADR-005](ADR-005-processar-lembretes-com-fila-redis.md)"
---

# Compartilhar sessões com Redis

## Contexto

Em agosto de 2021, o balanceador passou a distribuir requisições entre duas instâncias. A sessão em arquivo existia apenas na instância que a criou. Usuários da recepção relataram perda de sessão, e a equipe voltou temporariamente a uma instância.

## Opções consideradas

- Manter sessão em arquivo com uma instância, medida temporária da equipe.
- Compartilhar as sessões no Redis já disponível no ElastiCache.
- **Needs Input** — a equipe chegou a avaliar afinidade de sessão no balanceador, sessões no banco ou outro armazenamento compartilhado?

## Decisão

Configurar o driver de sessão do Laravel para Redis, reutilizando a infraestrutura e a conexão já disponíveis na aplicação.

## Consequências

### Positivas

- As instâncias passaram a consultar o mesmo armazenamento de sessão. Em 18/08, a equipe registrou que as sessões já estavam no Redis e duas instâncias voltaram ao balanceador.

### Negativas

- O painel passa a depender do Redis também para carregar sessões. **Needs Input** — quais procedimentos de recuperação ou limites de disponibilidade a equipe definiu para o armazenamento compartilhado?

## Relações

- `depends on` [ADR-005](ADR-005-processar-lembretes-com-fila-redis.md) pela reutilização da infraestrutura Redis introduzida para a fila. A sessão usa Redis como armazenamento, sem passar pelos jobs.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 10 e 18/08/2021. A [arquitetura de 2019](../ARQUITETURA.md) descreve as sessões em arquivo.
- `4e96d46` configura Redis para sessão em `config/session.php` e `.env.example`. O [postmortem de abril de 2022](../postmortems/2022-04-12-deploy-travado.md) confirma ElastiCache para fila e sessões em produção naquele momento.
