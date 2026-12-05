---
status: Accepted
date: 2019-09-10
---

# Integrar Sentry para captura de erros

## Contexto

Em agosto de 2019, o histórico registra a configuração de logs diários. Em setembro, a aplicação ganhou uma integração externa para reportar exceções. O commit que a introduz é o registro datado disponível para essa decisão.

## Opções consideradas

- Manter os logs da aplicação e adicionar captura de exceções pelo Sentry.
- **Needs Input** — a equipe comparou outros serviços de monitoramento ou a opção de operar apenas com logs locais? Quais critérios usou para escolher Sentry?

## Decisão

Integrar o SDK do Sentry ao Laravel para capturar exceções quando a integração estiver configurada. **Needs Input** — qual problema ou incidente motivou a adoção em setembro de 2019?

## Consequências

### Positivas

- Segundo o postmortem de 2022, o Sentry identificou o incidente do deploy em dois minutos e agrupou os erros, ajudando a identificar a coluna ausente.

### Negativas

- O envio de eventos ao serviço externo depende de configuração própria, incluindo o DSN. **Needs Input** — que custos, limitações ou obrigações operacionais foram registrados na adoção?

## Evidências

- `abd9fdd` configura logs diários. `2bc64ae` integra o Sentry em `composer.json`, `app/Exceptions/Handler.php` e `config/sentry.php`.
- [Postmortem de 12/04/2022](../postmortems/2022-04-12-deploy-travado.md), seções Contexto da infraestrutura e O que funcionou.
