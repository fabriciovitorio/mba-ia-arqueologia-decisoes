---
status: Superseded
date: 2019-04-02
relations:
  - type: superseded by
    target: "[ADR-014](ADR-014-unificar-schemas-com-tenant-id.md)"
---

# Isolar clínicas por schema PostgreSQL

## Contexto

O MVP armazenaria dados de saúde. O advogado da empresa recomendou isolamento entre clínicas para reduzir a possibilidade de uma consulta sem filtro expor dados de outra clínica.

## Opções consideradas

- Um schema PostgreSQL para cada clínica, com as tabelas de negócio repetidas por clínica.
- Tabelas compartilhadas com `clinica_id`, filtradas pelas consultas. A ata registra que um filtro esquecido poderia expor registros de outra clínica.

## Decisão

No kickoff de 2 de abril, escolheram um schema `clinica_<slug>` por clínica, com cadastros comuns no schema `public`. O middleware selecionava o schema via `search_path`, e `tenants:migrate` aplicava migrations em cada schema.

## Consequências

### Positivas

- As tabelas clínicas permaneciam separadas. Uma consulta comum, no schema selecionado, acessava os registros daquela clínica.

### Negativas

- Entrou na operação o provisionamento de schemas e a execução de migrations por clínica. O deploy de abril de 2022 levou cerca de 5h30 para migrar 380 schemas e deixou clínicas temporariamente indisponíveis enquanto aguardavam sua vez.

## Relações

- `superseded by` [ADR-014](ADR-014-unificar-schemas-com-tenant-id.md).

## Evidências

- [Ata do kickoff técnico](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 3, e [arquitetura de 2019](../ARQUITETURA.md), seção Banco de dados e clínicas.
- `7a4da6a` introduz `app/Http/Middleware/DefinirSchemaTenant.php`. `797ec44` adiciona `app/Console/Commands/TenantsMigrate.php`. `827b1b7` remove o middleware e o comando.
- [Postmortem do deploy de 12/04/2022](../postmortems/2022-04-12-deploy-travado.md).
