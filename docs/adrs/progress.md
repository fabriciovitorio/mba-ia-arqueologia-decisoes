# Progresso do desafio de arqueologia de decisões

## Preparação concluída em 2026-12-05

- Li `prompt.md`, as instruções locais de Git e o guia das fontes `contexto/LEIA-ME.md` da Horalis.
- A `main` local estava limpa no commit `3189eb8`. O remoto `fabriciovitorio/mba-ia-arqueologia-decisoes` é público e independente. O código, os rastros e o histórico da Horalis estão na [base oficial](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes), cuja `main` apontava para `683762ff17c93179b597bb06c703a80d82d82d06`. A consulta à lista de forks da base não encontrou um fork da conta `fabriciovitorio`.
- O usuário definiu [fabriciovitorio/mba-ia-arqueologia-decisoes](https://github.com/fabriciovitorio/mba-ia-arqueologia-decisoes) como destino da entrega. O repositório oficial será a fonte do código, dos rastros e do histórico. O repositório de entrega continuará sem o selo de fork do GitHub.
- A branch `docs/arqueologia-de-decisoes` parte da `main` oficial. A integração `d4a9e5a` preserva a árvore de arquivos da Horalis e registra o commit inicial do remoto de entrega como segundo pai. A integração final deve preservar ambos os históricos. `prompt.md` fica local, e as instruções Git originais podem ser consultadas com `git show main:AGENTS.md` enquanto a `main` local estiver no commit inicial.

## Etapas e critérios de conclusão

| Etapa | Entrega e verificação | Status |
| --- | --- | --- |
| 1. Base e investigação | Importar o histórico oficial, preservar as duas ancestralidades e cruzar commits, código e rastros de 2019 a 2025 no [mapa de evidências](evidence-map.md). | Concluída em 2026-12-05 |
| 2. ADRs e índice | Escrever de 8 a 16 ADRs no formato MADR, numeradas em ordem cronológica, com status, evidências, relações e `Needs Input` onde couber. Montar o índice cronológico, o grafo Mermaid e justificar ao menos quatro exclusões pelos 3 Es. Conferir datas, hashes, caminhos, links e relações. | Aguardando autorização |
| 3. HLD e C4 | Documentar as dez seções do HLD com base no código e na configuração do commit de referência. Vincular ADRs vigentes. Produzir C1, C2 e C3 coerentes com o HLD, indicar a tecnologia de cada relação do C2 e executar `-checkonly` com PlantUML a partir do primeiro diagrama. | Pendente |
| 4. README e auditoria | Documentar ferramentas, método, pelo menos dois prompts usados, dois erros reais de IA com evidência e correção, e a ordem de leitura. Reexecutar as verificações dos artefatos e comparar a entrega com a base para conferir o escopo do diff. | Pendente |
| 5. Publicação | Com autorização, enviar a branch e abrir o PR no repositório indicado. Aguardar a revisão e o merge pelo responsável com preservação da ancestralidade. Conferir a ancestralidade e o escopo do diff na `main` pública e registrar o link de entrega. | Pendente |

## Forma de trabalho

- Cada etapa de produção termina com revisão do diff, verificação dos critérios, atualização deste arquivo e commit Conventional Commit. A etapa seguinte só começa após autorização explícita.
- Usar nomes descritivos em kebab-case, respeitando os nomes exigidos pelo enunciado, como `ADR-NNN-titulo-em-kebab-case.md`, `README.md`, `HLD.md` e `horalis-c1.puml` a `horalis-c3.puml`.
- Usar commits e código para verificar datas e comportamento. Usar rastros para verificar justificativas, alternativas e divergências. Registrar lacunas como `Needs Input` com a pergunta em aberto.
- Registrar os prompts realmente usados e quaisquer erros identificados durante a investigação, junto da evidência que permitiu corrigi-los.
- Java e PlantUML não foram encontrados no `PATH` do host. Docker está instalado. Preparar o ambiente de validação dos diagramas na etapa 3, fora dos arquivos versionados da aplicação.

## Verificações da etapa 1

- Clone não raso, com 163 commits na referência oficial. A `main` de entrega original e a `main` oficial são ancestrais da branch de documentação. A árvore do commit de integração é idêntica à árvore da base oficial.
- O mapa reúne 14 candidatos principais, duas decisões para revisão e oito candidatos a exclusão. Foram conferidos os hashes, os caminhos históricos, os links locais e a ordem das datas propostas.
- O diff em relação à base está restrito a `docs/adrs/`. A aplicação e seus testes permaneceram fora desta etapa de investigação documental.
