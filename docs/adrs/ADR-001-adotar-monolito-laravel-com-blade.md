---
status: Accepted
date: 2019-04-02
---

# Adotar um monólito Laravel com Blade

## Contexto

Duas pessoas tinham três meses para entregar o painel de agendamento às três clínicas parceiras. A equipe já dominava PHP e Laravel, e o MVP pedia principalmente formulários e listagens.

## Opções consideradas

- Aplicação única em PHP e Laravel, com renderização no servidor em Blade.
- Backend Node com SPA em React. A ata registra que a equipe não tinha experiência prática nessa combinação e que o prazo não comportava a curva de aprendizagem e a manutenção de dois projetos.

## Decisão

Construir uma aplicação web monolítica em PHP e Laravel, com o painel renderizado em Blade no servidor. A ata formaliza a escolha no kickoff de 2 de abril.

## Consequências

### Positivas

- A equipe pôde aproveitar tecnologias conhecidas, manter um único projeto e atender às telas previstas no MVP. Em 1º de julho, Rafael informou que o MVP estava no ar nas três clínicas.

### Negativas

- O painel ficou com a interatividade prevista para formulários e listagens. No kickoff, Rafael deixou em aberto a revisão da abordagem se um cliente futuro precisasse de uma interface mais rica.

## Evidências

- [Ata do kickoff técnico](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seções 1 e 2, e relato de 01/07/2019 no [Slack #arquitetura](../../contexto/slack/arquitetura.md).
- `c5c258b` inicia a aplicação em Laravel pelo `composer.json`. `92b00f0` remove o frontend do skeleton. `5a498bb` introduz o layout do painel em `resources/views/layouts/painel.blade.php`.
