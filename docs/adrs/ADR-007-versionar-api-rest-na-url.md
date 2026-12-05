---
status: Accepted
date: 2021-02-17
relations:
  - type: relates to
    target: "[ADR-001](ADR-001-adotar-monolito-laravel-com-blade.md)"
  - type: relates to
    target: "[ADR-008](ADR-008-autenticar-app-com-sanctum.md)"
---

# Versionar a API REST na URL

## Contexto

O aplicativo do paciente precisava consultar horários, marcar, listar e cancelar consultas. A equipe não podia forçar a atualização dos aplicativos instalados pelas lojas. Uma versão antiga poderia continuar em uso durante meses.

## Opções consideradas

- Versionar a API REST com o prefixo de URL `/api/v1`. A equipe apontou a facilidade de identificar a versão nos logs, rotear no servidor e definir a URL base no aplicativo.
- Informar a versão em um cabeçalho. A equipe discutiu o mecanismo no Slack e preferiu a facilidade operacional da URL.
- **Needs Input** — o plano de GraphQL de julho de 2019 chegou a ser reavaliado para essa versão? O registro de fevereiro de 2021 compara mecanismos de versionamento para REST.

## Decisão

Expor uma API REST dentro do monólito, com a versão no prefixo da URL. Mudanças incompatíveis poderiam ganhar outra versão, mantendo a versão anterior durante a transição dos clientes.

## Consequências

### Positivas

- A versão fica visível no roteamento e nos logs. Em agosto de 2023, a equipe registrou que o app 3.0 continuava usando `/api/v1`.

### Negativas

- Se uma futura mudança exigir outra versão, a política acordada exige sustentar o contrato anterior enquanto os clientes instalados atualizam.

## Relações

- `relates to` [ADR-001](ADR-001-adotar-monolito-laravel-com-blade.md), pois o painel e a API permanecem na mesma aplicação.
- `relates to` [ADR-008](ADR-008-autenticar-app-com-sanctum.md), que define a autenticação das rotas do aplicativo.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 17/02, 24/03/2021 e 01/08/2023. A [arquitetura de 2019](../ARQUITETURA.md) lista GraphQL como próximo passo daquele momento.
- `4381c6b` cria o prefixo em `routes/api.php`. `c1f87bc`, `5d1b376` e `b267361` acrescentam os endpoints da v1 no mesmo arquivo.
