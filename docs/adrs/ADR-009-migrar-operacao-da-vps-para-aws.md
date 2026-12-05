---
status: Accepted
date: 2021-06-07
---

# Migrar a operação da VPS para a AWS

## Contexto

A arquitetura de 2019 descreve uma VPS com aplicação, PostgreSQL e cron. Em fevereiro de 2020, a equipe ainda operava na VPS. Em 7 de junho de 2021, Rafael registrou que a migração tinha terminado na sexta anterior e que a VPS seria desligada no dia 30. Essa mensagem é o registro contemporâneo mais direto localizado.

## Opções consideradas

- A operação anterior reunia os serviços na VPS. A opção implementada transferiu a operação para AWS, com RDS, ElastiCache, aplicação e worker.
- **Needs Input** — quando a migração foi aprovada? Quais razões motivaram a mudança, e a equipe chegou a comparar melhorias na VPS ou outros provedores?

## Decisão

Mover aplicação e worker para AWS, com PostgreSQL no RDS e Redis no ElastiCache, e retirar o deploy antigo da VPS. Os diffs confirmam a adaptação ao balanceador e a retirada do script anterior. O anúncio no Slack confirma onde a operação passou a rodar.

## Consequências

### Positivas

- A operação passou a usar PostgreSQL e Redis gerenciados. Em abril de 2022, o postmortem registra duas instâncias da aplicação atrás de um balanceador e o worker em contêiner.

### Negativas

- Quando a equipe ligou uma segunda instância em agosto de 2021, o estado que estava em arquivos locais causou falhas de acesso a anexos e perda de sessões. A equipe voltou temporariamente a uma instância.
- **Needs Input** — quais custos, ganhos ou restrições operacionais foram medidos na migração de hospedagem?

## Evidências

- [Arquitetura de 2019](../ARQUITETURA.md), seção Infraestrutura, [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 07/06 e 10/08/2021 e [postmortem de abril de 2022](../postmortems/2022-04-12-deploy-travado.md).
- `69b2887` adapta `app/Http/Middleware/TrustProxies.php` ao balanceador. `cad4e26` retira `scripts/deploy.sh` e `scripts/crontab` do deploy da VPS.
