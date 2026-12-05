---
status: Accepted
date: 2021-06-15
---

# Executar o scheduler em contêiner próprio

## Contexto

Na VPS, o cron do servidor chamava `php artisan schedule:run`. A retirada dos scripts da VPS e a adição do serviço `scheduler` ao Compose fazem parte da mudança observável no histórico de junho de 2021.

## Opções consideradas

- O mecanismo anterior acionava o scheduler pelo cron do host. A implementação de junho usa um serviço dedicado do Compose com `php artisan schedule:work`.
- **Needs Input** — por que a equipe preferiu um contêiner separado? Quais outras formas de executar o scheduler foram discutidas?

## Decisão

Declarar um serviço `scheduler` dedicado no ambiente Compose, executando `php artisan schedule:work`. O worker segue como serviço próprio para o processamento dos jobs. O commit de 15 de junho é o registro datado da implementação dessa mudança no ambiente versionado.

## Consequências

### Positivas

- O ambiente Compose inicia o agendador como parte da composição, com o comando e as dependências declarados em `docker-compose.yml`.

### Negativas

- O agendamento passa a depender de um processo adicional da composição. **Needs Input** — como o scheduler de produção foi provisionado e monitorado depois da retirada da VPS? Os arquivos versionados descrevem o ambiente Compose.

## Evidências

- [Arquitetura de 2019](../ARQUITETURA.md), seções Lembretes e Infraestrutura.
- `cad4e26` remove `scripts/crontab`. `d93c79b` cria o serviço `scheduler` em `docker-compose.yml`. `app/Console/Kernel.php` contém o agendamento do comando de lembretes.
