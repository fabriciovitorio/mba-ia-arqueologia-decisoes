# Decisões arquiteturais da Horalis

As decisões estão em ordem cronológica. As datas indicam quando a escolha foi registrada nas fontes ou, quando só há registro da implementação, a data do commit indicado na ADR. Use o [mapa de evidências](evidence-map.md) para consultar a investigação e o [progresso](progress.md) para acompanhar a entrega.

## Linha do tempo

| Número | Decisão | Status | Data |
| --- | --- | --- | --- |
| 001 | [Adotar um monólito Laravel com Blade](ADR-001-adotar-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [Isolar clínicas por schema PostgreSQL](ADR-002-isolar-clinicas-por-schema-postgresql.md) | Superseded | 2019-04-02 |
| 003 | [Executar lembretes no comando agendado](ADR-003-executar-lembretes-no-comando-agendado.md) | Superseded | 2019-06-03 |
| 004 | [Integrar Sentry para captura de erros](ADR-004-integrar-sentry-para-captura-de-erros.md) | Accepted | 2019-09-10 |
| 005 | [Processar lembretes com fila Redis](ADR-005-processar-lembretes-com-fila-redis.md) | Accepted | 2020-02-12 |
| 006 | [Abstrair canais de lembrete](ADR-006-abstrair-canais-de-lembrete.md) | Accepted | 2020-03-10 |
| 007 | [Versionar a API REST na URL](ADR-007-versionar-api-rest-na-url.md) | Accepted | 2021-02-17 |
| 008 | [Autenticar o app com Sanctum](ADR-008-autenticar-app-com-sanctum.md) | Accepted | 2021-02-17 |
| 009 | [Migrar a operação da VPS para a AWS](ADR-009-migrar-operacao-da-vps-para-aws.md) | Accepted | 2021-06-07 |
| 010 | [Executar o scheduler em contêiner próprio](ADR-010-executar-scheduler-em-container-proprio.md) | Accepted | 2021-06-15 |
| 011 | [Armazenar anexos em S3 privado](ADR-011-armazenar-anexos-em-s3-privado.md) | Accepted | 2021-08-10 |
| 012 | [Compartilhar sessões com Redis](ADR-012-compartilhar-sessoes-com-redis.md) | Accepted | 2021-08-10 |
| 013 | [Criptografar CPF e notas clínicas](ADR-013-criptografar-cpf-e-notas-clinicas.md) | Accepted | 2022-05-04 |
| 014 | [Unificar schemas com tenant_id](ADR-014-unificar-schemas-com-tenant-id.md) | Accepted | 2022-05-20 |
| 015 | [Priorizar WhatsApp com fallback para SMS](ADR-015-priorizar-whatsapp-com-fallback-sms.md) | Accepted | 2023-09-12 |

## Relações

O grafo mostra cada par relacionado uma vez. As relações inversas de substituição e emenda constam nas duas ADRs de cada par.

```mermaid
flowchart TB
    A001["001 Monólito Laravel e Blade"]
    A002["002 Schema por clínica"]
    A003["003 Envio síncrono agendado"]
    A004["004 Captura de erros com Sentry"]
    A005["005 Fila Redis e worker"]
    A006["006 Interface de canais"]
    A007["007 API REST versionada"]
    A008["008 Tokens Sanctum"]
    A009["009 Migração para AWS"]
    A010["010 Scheduler dedicado"]
    A011["011 Anexos no S3"]
    A012["012 Sessões no Redis"]
    A013["013 Criptografia por campo"]
    A014["014 Schema único com tenant_id"]
    A015["015 WhatsApp com fallback SMS"]

    A005 -->|supersedes| A003
    A006 -->|depends on| A005
    A007 -->|relates to| A001
    A007 -->|relates to| A008
    A011 -->|relates to| A009
    A011 -->|relates to| A012
    A012 -->|depends on| A005
    A014 -->|supersedes| A002
    A014 -->|depends on| A013
    A015 -->|amends| A006
```

## Candidatos avaliados pelos 3 Es

Uma decisão precisa ser estrutural, evidente nas fontes e estável o bastante para manter um registro arquitetural. Os candidatos abaixo ficaram fora do conjunto de ADRs.

| Candidato | Evidência | Justificativa |
| --- | --- | --- |
| Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57` e reverts `a9de541`, `307e564`, `c99efbb`. [Slack #geral](../../contexto/slack/geral.md), 09/05 a 07/06/2023. | O experimento foi estrutural e evidente. Faltou estabilidade. A equipe fixou um prazo para avaliar a busca, concluiu que o ganho era pequeno para a manutenção de outro serviço e reverteu a PoC. |
| Trocar PHP CS Fixer por Pint | `d179407`, `97ab0bf`. [Slack #geral](../../contexto/slack/geral.md), 10/01/2023. | A mudança foi evidente e durável na ferramenta de formatação. Faltou efeito estrutural sobre os componentes, contratos ou processos em execução. |
| Corrigir o fuso do enfileiramento | `81c9949`. [Slack #geral](../../contexto/slack/geral.md), 08/11/2022. | A correção foi evidente e teve teste. Faltou efeito estrutural. O comando existente passou a calcular a janela de envio no fuso da clínica. |
| Registrar a duração da migration por schema | `d2bbdab`, `827b1b7`. [Postmortem](../postmortems/2022-04-12-deploy-travado.md) e [Slack #arquitetura](../../contexto/slack/arquitetura.md), 20/04/2022. | A instrumentação foi evidente. Faltou efeito estrutural e continuidade, pois a mudança apenas acrescentou logs a um comando retirado na unificação. |
| Ajustar timeout, tentativas e backoff | `83763e2`. [Slack #arquitetura](../../contexto/slack/arquitetura.md), 12/03/2024. | O ajuste foi evidente e permanece no job. Faltou efeito estrutural. Alterou parâmetros de execução dentro da mesma topologia de fila e worker. |
| Fixar versões de imagens do Compose | `989d7cc`, `docker-compose.yml`. | A mudança é evidente e permanece na base. Faltou efeito estrutural. As tags tornaram explícitas as versões dos serviços existentes. |
| Reagendar pelo app | `09c6423`, `6cffc93`, `routes/api.php`. | O comportamento é evidente e estável. Faltou efeito estrutural. Reagendar foi acrescentado à operação de criação da API REST v1. |
| Adotar GraphQL para o app e separar a agenda em microsserviço | [Arquitetura de 2019](../ARQUITETURA.md), seção Próximos passos. `4381c6b` e `routes/api.php`. | Eram planos estruturais e evidentes como intenção. Faltou adoção estável. As fontes posteriores mostram a API REST e a agenda dentro da aplicação. |
| Extrair o serviço de disponibilidade | `e3b2252`, `8cd4f7d`, `app/Agenda/Disponibilidade.php`. | A extração é evidente e usada pelo painel e pela API. Faltou efeito estrutural no nível das decisões registradas. É compartilhamento de lógica dentro do monólito, com o mesmo contrato publicado e sem serviço de rede adicional. |
| Publicar evento interno de status do agendamento | `8aad4ed`, `9c5c3ab`, `3f24942`, `app/Providers/EventServiceProvider.php`. | A mudança é evidente e seus listeners permanecem no monólito. O alcance observado é interno ao agendamento, com consumidores de log e lista de espera. Faltou evidência de uma decisão estrutural sobre o mecanismo de eventos da aplicação. |
