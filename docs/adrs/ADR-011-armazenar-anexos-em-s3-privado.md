---
status: Accepted
date: 2021-08-10
relations:
  - type: relates to
    target: "[ADR-009](ADR-009-migrar-operacao-da-vps-para-aws.md)"
  - type: relates to
    target: "[ADR-012](ADR-012-compartilhar-sessoes-com-redis.md)"
---

# Armazenar anexos em S3 privado

## Contexto

Em agosto de 2021, a equipe adicionou uma segunda instância atrás do balanceador. Quando a recepção enviava um anexo para uma instância, o acesso pela outra podia devolver 404 porque cada servidor guardava seus próprios arquivos.

## Opções consideradas

- Voltar temporariamente para uma instância enquanto os arquivos ainda estivessem no disco local. Foi a medida imediata para recuperar o acesso.
- Mover anexos para um bucket S3 compartilhado e privado, com URLs pré-assinadas de curta duração.
- **Needs Input** — quais outras opções de armazenamento compartilhado foram avaliadas para a solução permanente?

## Decisão

Gravar anexos no disco S3 da aplicação e autorizar cada download no Laravel antes de devolver uma URL pré-assinada. As duas instâncias passam a acessar o mesmo bucket. A implementação atual gera a URL com validade de dez minutos.

## Consequências

### Positivas

- A equipe confirmou upload e download alternando entre duas instâncias depois da migração. O bucket mantém acesso público bloqueado segundo o relato de implantação.

### Negativas

- A mudança exigiu criar bucket e permissões, copiar cerca de 41 mil arquivos existentes, atualizar os caminhos e conferir a contagem antes de apagar os arquivos locais. O fluxo de anexos depende da disponibilidade e da configuração do serviço de storage.

## Relações

- `relates to` [ADR-009](ADR-009-migrar-operacao-da-vps-para-aws.md), que fornece o contexto da adoção de serviços gerenciados e do balanceador.
- `relates to` [ADR-012](ADR-012-compartilhar-sessoes-com-redis.md), tomada durante a mesma tentativa de voltar a duas instâncias.

## Evidências

- [Slack #arquitetura](../../contexto/slack/arquitetura.md) de 10 a 19/08/2021 e [arquitetura de 2019](../ARQUITETURA.md), seção Anexos.
- `33e9bfb` implementa anexos locais. `72295a3` configura o disco S3. `1eec607` adiciona `app/Anexos/ArmazenamentoAnexos.php` e adapta `app/Http/Controllers/AnexoController.php`. `220dd2e` introduz a migração dos anexos existentes. `config/filesystems.php` declara o disco.
