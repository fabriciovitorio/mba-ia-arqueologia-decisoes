---
status: Accepted
date: 2021-02-17
---

# Autenticar o app com Sanctum

## Contexto

A API precisava autenticar pacientes e permitir revogação de acesso em situações como perda do celular ou bloqueio do paciente pela clínica.

## Opções consideradas

- JWT com `tymon/jwt-auth`, usando lista de bloqueio em cache ou tokens curtos com refresh para lidar com revogação.
- Tokens opacos persistidos via Laravel Sanctum. A equipe destacou a revogação por remoção do registro e o uso de um pacote oficial do Laravel.

## Decisão

Emitir tokens opacos do Sanctum para o app do paciente e usar o guard do Sanctum nas rotas privadas. A conversa prevê um token por dispositivo. O controller recebe um nome de dispositivo opcional na emissão. **Needs Input** — como o produto pretendia tratar emissões repetidas para o mesmo dispositivo e expor a revogação à clínica? As rotas atuais registram a emissão e o uso do token.

## Consequências

### Positivas

- Remover o registro invalida o token persistido. A equipe pôde delegar a validação ao pacote do Laravel.

### Negativas

- A validação dos tokens depende da persistência no banco. A equipe precisou definir como localizar a clínica antes da autenticação no desenho por schemas, e essa integração mudou quando o banco foi unificado. O desenho atual obtém a clínica do usuário autenticado nas rotas privadas.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 17 e 18/02/2021.
- `4381c6b` instala Sanctum e adiciona `config/sanctum.php`. `e75f608` implementa a emissão em `app/Http/Controllers/Api/V1/AuthController.php`. `9356b12` ajusta `routes/api.php` para identificar a clínica a partir do usuário autenticado.
