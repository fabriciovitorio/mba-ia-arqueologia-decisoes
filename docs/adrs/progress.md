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
| 2. ADRs e índice | Redigir 15 ADRs no formato MADR e montar o [índice](README.md) com a linha do tempo, o grafo Mermaid e dez exclusões pelos 3 Es. | Concluída em 2026-12-05 |
| 3. HLD e C4 | Redigir o [HLD](../HLD.md) e os níveis [C1](../c4/horalis-c1.puml), [C2](../c4/horalis-c2.puml) e [C3](../c4/horalis-c3.puml) da arquitetura na base oficial. | Concluída em 2026-12-05 |
| 4. README e auditoria | Redigir o [README da entrega](../../README.md) e reexecutar as verificações de evidências, links, relações, diagramas, ancestralidade e escopo. | Concluída em 2026-12-05 |
| 5. Publicação | Com autorização, enviar a branch e abrir o PR no repositório indicado. Aguardar a revisão e o merge pelo responsável com preservação da ancestralidade. Conferir a ancestralidade e o escopo do diff na `main` pública e registrar o link de entrega. | Aguardando autorização |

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

## Verificações da etapa 2

- As 15 ADRs têm numeração contínua, datas cronológicas, metadados YAML e seções MADR. Dois registros têm status `Superseded`. A adoção do Sentry entrou no conjunto com o motivo e as alternativas em `Needs Input`.
- A validação das ADRs e do índice conferiu 63 hashes na ancestralidade oficial, 37 caminhos históricos, links locais, datas em commits ou rastros citados, relações recíprocas de substituição e emenda, e a correspondência entre metadados e as dez ligações do grafo.
- O bloco Mermaid do índice renderizou em SVG no contêiner Mermaid CLI 11.12.0. A validação foi local, e a publicação no GitHub fica para a etapa 5.
- A etapa teve apenas alterações de documentação. A conferência de escopo e `git diff --check` foi aplicada em relação à base oficial.

## Verificações da etapa 3

- O HLD cobre as dez seções do enunciado, contém links para as 13 ADRs vigentes e descreve os sete serviços listados por `docker compose config --services`. O C2 apresenta o mesmo conjunto de serviços e indica a tecnologia das 14 relações.
- Os níveis C1, C2 e C3 passaram individualmente e em conjunto na checagem `java -jar /plantuml.jar -checkonly "docs/c4/*.puml"`, com o JAR oficial do PlantUML 1.2026.10 e Java 21 via Docker, sem rede durante a compilação.
- O guia de diagramas da Full Cycle serviu de referência para separar contexto, contêineres e componentes. O roteiro foi adaptado para usar o commit de referência e o HLD como entrada e gerar os níveis C1 a C3. O plugin não foi instalado. [Guia Diagrams Generator](https://github.com/devfullcycle/claude-mkt-place/blob/main/plugins/diagrams-generator/USAGE.md)
- O código e a configuração permaneceram intactos. As validações foram do Compose, dos documentos e dos diagramas.

## Verificações da etapa 4

- A auditoria dos artefatos conferiu 15 ADRs, 68 hashes válidos, 44 caminhos de evidência no histórico e 72 destinos de links locais. Também conferiu dez pares no grafo, dez exclusões justificadas, sete serviços Compose e 13 ADRs vigentes vinculadas no HLD.
- O grafo Mermaid renderizou novamente em SVG por Mermaid CLI 11.12.0, e os três C4 passaram no comando de aceite do PlantUML 1.2026.10. O README registra dois prompts adaptados, dois erros identificados com evidência e correção, e a ordem de leitura.
- O diff em relação à base contém apenas as áreas autorizadas. As duas ancestralidades foram verificadas na branch local. A verificação da `main` remota e da renderização no GitHub depende da publicação e do merge. A lista interna do avaliador permanece fora das fontes disponíveis.
