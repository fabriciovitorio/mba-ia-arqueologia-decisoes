# Horalis · High Level Design

Este retrato usa o código e a configuração do commit `683762ff17c93179b597bb06c703a80d82d82d06`, a base oficial da entrega. A topologia descrita é a do Compose versionado. As integrações configuráveis aparecem de acordo com os adaptadores disponíveis no código. [Contexto C1](c4/horalis-c1.puml) · [Contêineres C2](c4/horalis-c2.puml) · [Componentes C3](c4/horalis-c3.puml) · [Índice das decisões](adrs/README.md).

## Objetivo técnico

A Horalis permite às clínicas organizar a agenda, registrar atendimentos e armazenar anexos. A equipe da clínica opera o painel no navegador. Os pacientes usam o app para consultar horários e gerenciar suas consultas; a API v1 é a interface desse cliente com a Horalis. O agendamento também alimenta o envio assíncrono de lembretes, com isolamento de dados por clínica. [Rotas do painel](../routes/web.php) · [Rotas da API](../routes/api.php) · [Seleção de lembretes](../app/Console/Commands/EnfileirarLembretes.php).

## Arquitetura geral

O monólito Laravel 10 em PHP 8.2 entrega Blade e REST/JSON pelo mesmo processo HTTP. A imagem da aplicação também executa o scheduler e o worker como processos em contêineres separados. O Compose publica o Nginx na porta `8080` do host e o S3Mock na `9090`. [ADR-001](adrs/ADR-001-adotar-monolito-laravel-com-blade.md) · [ADR-007](adrs/ADR-007-versionar-api-rest-na-url.md) · [Compose](../docker-compose.yml) · [Imagem PHP](../docker/Dockerfile) · [Dependências](../composer.json).

| Serviço | Responsabilidade e conexões |
| --- | --- |
| `nginx` | Serve arquivos públicos e recebe acessos HTTP do navegador e do app. Encaminha as requisições dinâmicas ao `app` por FastCGI na porta `9000`. |
| `app` | Laravel em PHP-FPM. Entrega o painel e a API. Usa PostgreSQL para dados e tokens, Redis para sessão e cache e a API S3 para anexos. Pode reportar erros ao Sentry por HTTPS. |
| `scheduler` | `php artisan schedule:work`. Lê os agendamentos no PostgreSQL e usa Redis para controle de sobreposição, deduplicação de despacho e publicação de jobs. [ADR-010](adrs/ADR-010-executar-scheduler-em-container-proprio.md) |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. Consome Redis, lê e grava no PostgreSQL e pode acionar WhatsApp Cloud API e Twilio por HTTPS. [ADR-005](adrs/ADR-005-processar-lembretes-com-fila-redis.md) · [ADR-015](adrs/ADR-015-priorizar-whatsapp-com-fallback-sms.md) |
| `postgres` | PostgreSQL 16 com volume `postgres-data`. Persiste o domínio, tokens do app e registros de jobs falhos. [ADR-014](adrs/ADR-014-unificar-schemas-com-tenant-id.md) |
| `redis` | Redis 7 para filas, cache e sessões do painel. O cliente configurado no exemplo é Predis, pelo protocolo Redis. [ADR-005](adrs/ADR-005-processar-lembretes-com-fila-redis.md) · [ADR-012](adrs/ADR-012-compartilhar-sessoes-com-redis.md) |
| `s3` | S3Mock 4.7.0 no ambiente de desenvolvimento, com bucket inicial `horalis-anexos`. O exemplo usa `http://s3:9090` entre serviços e `http://localhost:9090` no navegador. O Laravel redireciona o download para a URL assinada nesse endpoint público. [ADR-011](adrs/ADR-011-armazenar-anexos-em-s3-privado.md) |

No Compose, o `app` aguarda o PostgreSQL, executa `migrate --force` e `db:seed --force` no início do PHP-FPM e grava um marcador de prontidão. `worker` e `scheduler` aguardam o `app` saudável. RDS, ElastiCache, balanceador e duas instâncias foram documentados em produção em abril de 2022. A topologia gerenciada atual e os detalhes do deploy de produção precisam de confirmação operacional. [Entrypoint](../docker/entrypoint.sh) · [ADR-009](adrs/ADR-009-migrar-operacao-da-vps-para-aws.md) · [Postmortem histórico](postmortems/2022-04-12-deploy-travado.md).

## Componentes

| Componente | Responsabilidade |
| --- | --- |
| Rotas HTTP, autenticação e tenancy | O kernel separa os grupos `web` e `api`. A equipe usa sessão Laravel. O app usa Sanctum, e `IdentificarTenant` resolve a clínica nas rotas privadas. [Kernel HTTP](../app/Http/Kernel.php) · [Middleware de clínica](../app/Http/Middleware/IdentificarTenant.php) · [ADR-008](adrs/ADR-008-autenticar-app-com-sanctum.md) |
| Painel e API do paciente | Controllers e views Blade implementam a agenda web, listagens, ficha do paciente e anexos. Controllers da API e `AgendamentoResource` expõem o contrato dos agendamentos do paciente. [Controllers](../app/Http/Controllers) · [Resource](../app/Http/Resources/AgendamentoResource.php) |
| Disponibilidade e persistência | `App\Agenda\Disponibilidade` verifica sobreposição de horários, faixas de atendimento, bloqueios e feriados. Modelos Eloquent persistem os registros e aplicam as regras de escopo e de campos sensíveis. [Serviço de disponibilidade](../app/Agenda/Disponibilidade.php) · [Tenancy](../app/Tenancy/BelongsToTenant.php) |
| Anexos | `AnexoController` valida o arquivo e delega ao armazenamento. `ArmazenamentoAnexos` grava o objeto, associa os metadados ao agendamento e assina a URL de acesso. [Controller](../app/Http/Controllers/AnexoController.php) · [Armazenamento](../app/Anexos/ArmazenamentoAnexos.php) |
| Eventos de agendamento | `AgendamentoStatusAlterado` aciona listeners síncronos. Um registra a transição no log; em cancelamentos, o outro marca as entradas elegíveis da lista de espera e registra o aviso em log. [Mapeamento](../app/Providers/EventServiceProvider.php) · [Listener da lista de espera](../app/Listeners/AvisarListaEspera.php) |
| Lembretes | No scheduler, `EnfileirarLembretes` seleciona consultas e despacha o job. No worker, `EnviarLembreteAgendamento` executa `CanalLembrete`, ligado à cadeia criada por `FabricaDeCanais`. Os drivers de exemplo registram o envio em log. [Comando](../app/Console/Commands/EnfileirarLembretes.php) · [Job](../app/Jobs/EnviarLembreteAgendamento.php) · [Fábrica](../app/Lembretes/FabricaDeCanais.php) · [ADR-006](adrs/ADR-006-abstrair-canais-de-lembrete.md) |

## Fluxos de requisição e processamento

1. **Painel.** O navegador chama o Nginx, que encaminha ao Laravel. No login, o guard valida as credenciais da equipe e regenera a sessão no Redis. Nas rotas da clínica, o middleware lê `tenant_id` do usuário autenticado. Controllers consultam o PostgreSQL em contexto de clínica e retornam HTML Blade ou redirecionamentos. [Login web](../app/Http/Controllers/Auth/LoginController.php) · [Sessão](../config/session.php) · [ADR-012](adrs/ADR-012-compartilhar-sessoes-com-redis.md).
2. **App do paciente.** `POST /api/v1/auth/token` recebe o slug no campo `clinica`, consulta o paciente no contexto da clínica e emite um token Sanctum. Nas rotas privadas, o cliente manda `Authorization: Bearer <token>`; Sanctum autentica o paciente e o middleware usa a clínica desse paciente. Para marcar ou reagendar, o controller valida a disponibilidade dentro de uma transação com lock na linha do profissional, cria o novo horário e, quando informado `reagendar_de`, cancela o anterior. [Login da API](../app/Http/Controllers/Api/V1/AuthController.php) · [Agenda da API](../app/Http/Controllers/Api/V1/AgendamentoController.php) · [ADR-008](adrs/ADR-008-autenticar-app-com-sanctum.md).
3. **Anexos.** O painel envia o arquivo ao Laravel, que o valida, grava o objeto no disco S3 e mantém os metadados no PostgreSQL. Na leitura, o controller busca o anexo sob o contexto autenticado e redireciona o navegador para uma URL S3 pré-assinada com validade de dez minutos. [Rotas web](../routes/web.php) · [Controller](../app/Http/Controllers/AnexoController.php) · [Armazenamento](../app/Anexos/ArmazenamentoAnexos.php) · [ADR-011](adrs/ADR-011-armazenar-anexos-em-s3-privado.md).
4. **Lembretes.** A cada dez minutos o scheduler seleciona consultas agendadas ou confirmadas na janela das próximas 24 horas, no fuso da clínica. Um registro no cache evita novo despacho por uma hora. O job recebe o ID do agendamento, carrega o contexto do registro e verifica se ainda está ativo e sem envio registrado. A cadeia tenta WhatsApp com aceite e telefone; se houver falha ou o canal for inelegível, tenta SMS quando houver telefone. Um envio bem-sucedido grava `lembrete_enviado_em`. [Agendador](../app/Console/Kernel.php) · [Comando](../app/Console/Commands/EnfileirarLembretes.php) · [Job](../app/Jobs/EnviarLembreteAgendamento.php) · [Fallback](../app/Lembretes/CanalComFallback.php) · [ADR-015](adrs/ADR-015-priorizar-whatsapp-com-fallback-sms.md).

## Modelo de dados

O PostgreSQL usa um schema compartilhado. `tenants` identifica clínicas por slug, com fuso próprio, e `tenant_id` particiona logicamente os registros de negócio. O Eloquent injeta o filtro nos modelos com `BelongsToTenant` quando há um contexto ativo. Há chave estrangeira e índice de `tenant_id` nas tabelas incluídas na migração de unificação e unicidade de e-mail de paciente por clínica. [Migração de unificação](../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php) · [Escopo Eloquent](../app/Tenancy/TenantScope.php) · [ADR-014](adrs/ADR-014-unificar-schemas-com-tenant-id.md).

| Entidades principais | Relações e dados |
| --- | --- |
| `tenants`, `users` | Uma clínica tem usuários da equipe. `users.tenant_id` vincula o usuário à clínica usada na sessão. |
| `pacientes`, `personal_access_tokens` | Pacientes pertencem à clínica e podem receber tokens Sanctum. CPF é cifrado e pesquisável por `cpf_hash`. A ficha guarda o aceite para WhatsApp. |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | Profissionais e serviços pertencem à clínica, com duração no serviço e faixas semanais no profissional. Um bloqueio pode valer para um profissional ou para a clínica inteira. |
| `agendamentos`, `anexos` | Cada agendamento relaciona paciente, profissional e serviço, com intervalo, status, notas clínicas cifradas e estado do lembrete. Pode ter vários anexos; o banco mantém caminho e metadados, e o S3 mantém o conteúdo. |
| `lista_espera` | Uma entrada vincula clínica e paciente, com data desejada, profissional e serviço opcionais e marcação de aviso. |
| `failed_jobs` | Registra falhas de execução da fila pelo driver de jobs falhos do Laravel. |

[Migrations](../database/migrations) · [Modelo Paciente](../app/Models/Paciente.php) · [Modelo Agendamento](../app/Models/Agendamento.php) · [ADR-013](adrs/ADR-013-criptografar-cpf-e-notas-clinicas.md).

## Interfaces públicas

| Interface | Contrato observado |
| --- | --- |
| Health | `GET /health` retorna JSON com `status` igual a `ok`. |
| Sessão web | `GET /login`, `POST /login` e `POST /logout`. As operações da clínica exigem autenticação e contexto de clínica. |
| Painel de agenda | `/` redireciona para `/agenda` após autenticação. A agenda usa `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos` e `PATCH /agendamentos/{id}/status`. |
| Cadastro e listagens web | `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais` e `GET /lista-espera`. |
| Anexos web | `POST /agendamentos/{id}/anexos` recebe o arquivo. `GET /anexos/{id}` devolve redirecionamento para o download assinado. |
| Token do app | `POST /api/v1/auth/token` emite token Bearer e retorna `201` para credenciais válidas. |
| Agenda do app | `GET /api/v1/horarios` recebe `profissional_id`, `servico_id` e `data`. `GET /api/v1/agendamentos` lista os agendamentos do paciente. `POST /api/v1/agendamentos` também aceita `reagendar_de` e devolve `409` se o horário foi ocupado durante a marcação. `DELETE /api/v1/agendamentos/{id}` cancela por mudança de status e responde `204`. |

[Rotas web](../routes/web.php) · [Rotas da API](../routes/api.php) · [Controller de agendamentos da API](../app/Http/Controllers/Api/V1/AgendamentoController.php) · [ADR-007](adrs/ADR-007-versionar-api-rest-na-url.md).

## Escalabilidade

- **Camada web.** Sessão e anexos ficam em serviços compartilhados, permitindo que sucessivas requisições usem instâncias diferentes. O download segue direto do navegador ao S3 após a assinatura. O Compose declara uma instância por serviço. [ADR-011](adrs/ADR-011-armazenar-anexos-em-s3-privado.md) · [ADR-012](adrs/ADR-012-compartilhar-sessoes-com-redis.md).
- **Trabalho assíncrono.** O scheduler e o worker são processos separados do HTTP. O Redis retém a fila enquanto a execução compete por capacidade de worker e provedor. O job configura três tentativas, timeout de 30 segundos e backoff de 30, 120 e 300 segundos; o worker tem timeout de 60 segundos e a conexão Redis configura `retry_after` de 90. [Job](../app/Jobs/EnviarLembreteAgendamento.php) · [Fila](../config/queue.php) · [ADR-005](adrs/ADR-005-processar-lembretes-com-fila-redis.md).
- **Dados.** As migrations usam o schema compartilhado, com execução uma vez por tabela em vez de percorrer as clínicas. Há índices por tenant e também índices específicos de consultas, como profissional e início em `agendamentos`. [Migrations](../database/migrations) · [ADR-014](adrs/ADR-014-unificar-schemas-com-tenant-id.md).

## Segurança

- O middleware web cifra cookies, usa sessão e aplica CSRF. O login regenera a sessão; o logout a invalida. O limite configurado para o grupo da API é de 60 requisições por minuto por ID de usuário quando disponível, ou por IP. [Kernel](../app/Http/Kernel.php) · [Login](../app/Http/Controllers/Auth/LoginController.php) · [Rate limiter](../app/Providers/RouteServiceProvider.php).
- O Sanctum protege as operações do paciente e o controller restringe as consultas de seus agendamentos à relação do próprio paciente. A clínica do paciente autenticado é usada no middleware; o `clinica` informado diretamente pelo cliente serve para encontrar o paciente durante a emissão do token. [Middleware](../app/Http/Middleware/IdentificarTenant.php) · [Login da API](../app/Http/Controllers/Api/V1/AuthController.php) · [Agendamentos da API](../app/Http/Controllers/Api/V1/AgendamentoController.php) · [ADR-008](adrs/ADR-008-autenticar-app-com-sanctum.md).
- CPF e notas clínicas usam casts `encrypted`. A busca de CPF usa HMAC-SHA256 dos dígitos, com a chave da configuração `CPF_HASH_KEY`, distinta da chave de cifragem. Anexos são validados por tipo e tamanho de até 10.240 KiB, com URLs assinadas de curta duração. [HashCpf](../app/Criptografia/HashCpf.php) · [AnexoController](../app/Http/Controllers/AnexoController.php) · [ADR-013](adrs/ADR-013-criptografar-cpf-e-notas-clinicas.md) · [ADR-011](adrs/ADR-011-armazenar-anexos-em-s3-privado.md).

## Observabilidade

- `GET /health` prova que a aplicação respondeu. O Compose usa uma verificação separada por arquivo de prontidão para o `app`, `pg_isready` para PostgreSQL e `redis-cli ping` para Redis. [Rotas web](../routes/web.php) · [Entrypoint](../docker/entrypoint.sh) · [Compose](../docker-compose.yml).
- O ambiente de exemplo orienta logs Laravel para `stderr`. Eventos registram transições de agendamento e o aviso da lista de espera. A cadeia registra falhas por canal e o Laravel mantém registros de jobs falhos no PostgreSQL. [Logging](../config/logging.php) · [Listener de status](../app/Listeners/RegistrarMudancaDeStatus.php) · [Fallback](../app/Lembretes/CanalComFallback.php) · [Fila](../config/queue.php).
- O handler Laravel integra o SDK do Sentry para exceções. A configuração de exemplo tem DSN vazio e taxa de traces igual a zero, então o envio depende do ambiente. [Handler](../app/Exceptions/Handler.php) · [Configuração Sentry](../config/sentry.php) · [ADR-004](adrs/ADR-004-integrar-sentry-para-captura-de-erros.md).

## Riscos e lacunas

| Risco ou lacuna | Evidência e impacto |
| --- | --- |
| Isolamento depende do contexto ativo | O escopo adiciona `tenant_id` somente com contexto ativo. Consultas fora dos modelos com `BelongsToTenant` precisam aplicar o filtro de forma explícita. [Escopo](../app/Tenancy/TenantScope.php) · [ADR-014](adrs/ADR-014-unificar-schemas-com-tenant-id.md) |
| Concorrência de marcação | A API verifica e grava dentro de transação com lock no profissional. O painel verifica conflito e depois grava em operações separadas, o que pode permitir que marcações concorrentes se sobreponham. [Controller da API](../app/Http/Controllers/Api/V1/AgendamentoController.php) · [Controller web](../app/Http/Controllers/AgendamentoController.php) |
| Entrega e registro podem divergir | O job persiste `lembrete_enviado_em` após a chamada ao provedor. Uma falha entre envio e persistência pode levar a repetição em nova tentativa. O modo `log` usado no exemplo registra telefone e conteúdo da mensagem. [Job](../app/Jobs/EnviarLembreteAgendamento.php) · [Canal de log](../app/Lembretes/Canais/LogCanal.php) |
| Dependência compartilhada de Redis | O Compose concentra sessões, cache e filas num único serviço Redis, sem volume declarado para ele. Problemas nesse contêiner podem afetar os três fluxos no ambiente de desenvolvimento. [Compose](../docker-compose.yml) · [Configuração de exemplo](../.env.example) |
| Ciclo de vida de tokens do app | A configuração do Sanctum deixa a expiração global em `null`, o login não informa duração por token e as rotas publicadas não expõem revogação. A expiração ou revogação efetiva de tokens antigos depende de operação adicional. [Sanctum](../config/sanctum.php) · [Emissão de token](../app/Http/Controllers/Api/V1/AuthController.php) · [Rotas](../routes/api.php) |
| Saúde e topologia fora do ambiente versionado | A rota de saúde retorna um valor fixo e o marcador do Compose representa a inicialização. A configuração atual de TLS de borda, redundância, backups e monitoramento de produção não está demonstrada no repositório. [Rota de saúde](../routes/web.php) · [Compose](../docker-compose.yml) · [Postmortem histórico](postmortems/2022-04-12-deploy-travado.md) |
