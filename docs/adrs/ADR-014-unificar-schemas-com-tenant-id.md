---
status: Accepted
date: 2022-05-20
relations:
  - type: supersedes
    target: "[ADR-002](ADR-002-isolar-clinicas-por-schema-postgresql.md)"
  - type: depends on
    target: "[ADR-013](ADR-013-criptografar-cpf-e-notas-clinicas.md)"
---

# Unificar schemas com tenant_id

## Contexto

Em 12 de abril, aplicar uma migration em 380 schemas levou cerca de 5h30. Durante o deploy, o código novo atendia clínicas já migradas e clínicas ainda sem a coluna esperada. Em 20 de maio, a equipe avaliou como resolver tanto o crescimento do tempo de migração quanto o estado misto.

## Opções consideradas

- Manter schema por clínica e paralelizar as migrations. O protótipo reduzia a duração, mas o trabalho continuava crescendo por clínica e a janela de estado misto permanecia.
- Um banco por clínica. A equipe apontou mais trabalho de migração, custo e conexões a administrar.
- Schema único com Row Level Security no PostgreSQL. A equipe apontou o risco de reaproveitamento de contexto entre conexões do pool e a pouca experiência em operar as políticas.
- Schema único com `tenant_id` e escopo global na aplicação. Permite migrar cada tabela clínica uma vez; o isolamento depende de identificar a clínica e aplicar o escopo nas consultas.

## Decisão

Consolidar tabelas clínicas em um schema, adicionar `tenant_id` às tabelas da clínica e filtrar os modelos Eloquent com `BelongsToTenant` e `TenantScope`. O middleware identifica a clínica nas requisições autenticadas. A migração só começa depois da implantação e da conversão dos dados para a criptografia por campo.

A ata previa `tenant_id` no payload dos jobs. Na implementação da base, o comando seleciona os agendamentos por `tenant_id`, e `EnviarLembreteAgendamento` recebe o identificador do agendamento e carrega a clínica pelo relacionamento do modelo.

## Consequências

### Positivas

- A migration deixa de percorrer um schema por clínica, eliminando a janela em que clínicas diferentes têm versões diferentes da mesma tabela.
- O Slack registra a conclusão da janela de migração com as contagens conferidas. Uma mensagem posterior relata redução no custo de infraestrutura.

### Negativas

- A equipe deixou de contar com a separação em schemas. Consultas que escapem do escopo global têm de aplicar isolamento de forma explícita. A ata prevê testes de isolamento e revisão desses acessos.
- A transição exigiu criar tooling de cópia, preencher `tenant_id` e verificar as contagens antes da retirada dos schemas antigos.

## Divergência das fontes

Em 17/10/2023, Helena atribuiu a unificação à economia de RDS no #geral, e Thiago confirmou que a conta caiu depois. A ata contemporânea de 20/05/2022 registra como motivação a duração e o estado misto do deploy, e trata a economia como efeito colateral. A ata tem prioridade para reconstruir o motivo porque registra as opções e os critérios no momento da escolha, e o postmortem confirma o problema de deploy que levou à reunião. O Slack fica como evidência do efeito posterior reportado.

## Relações

- `supersedes` [ADR-002](ADR-002-isolar-clinicas-por-schema-postgresql.md).
- `depends on` [ADR-013](ADR-013-criptografar-cpf-e-notas-clinicas.md).

## Evidências

- [Ata de tenancy de 20/05/2022](../../contexto/atas/2022-05-20-reuniao-tenancy.md), [postmortem de 12/04/2022](../postmortems/2022-04-12-deploy-travado.md), [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 27/06/2022 e [Slack #geral](../../contexto/slack/geral.md) de 17/10/2023.
- `396964c` implementa `app/Tenancy/BelongsToTenant.php` e `app/Tenancy/TenantScope.php`. `e75b0d0` introduz `app/Http/Middleware/IdentificarTenant.php`. `08fab1a` consolida as migrations. `f60eb60` introduz a cópia dos dados. `f61f605` adiciona testes de isolamento. `827b1b7` retira o mecanismo por schema. `9356b12` adapta o fluxo autenticado do app. `app/Console/Commands/EnfileirarLembretes.php` e `app/Jobs/EnviarLembreteAgendamento.php` mostram a passagem dos agendamentos para o worker na base.
