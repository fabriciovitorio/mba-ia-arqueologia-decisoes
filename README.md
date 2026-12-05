# Horalis · Arqueologia de decisões

A Horalis é um SaaS de agendamento para clínicas. Esta entrega reconstrói suas decisões arquiteturais a partir de código, commits, atas, e-mails, Slack e um postmortem. O retrato atual usa como referência o commit oficial `683762ff17c93179b597bb06c703a80d82d82d06`. [Enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

## Como navegar

1. Comece pelo [índice das ADRs](docs/adrs/README.md). Ele traz a linha do tempo de 15 decisões, as relações entre elas e dez candidatos excluídos pela regra dos 3 Es.
2. Abra as ADRs de interesse e siga suas referências aos commits e rastros. O [mapa de evidências](docs/adrs/evidence-map.md) reúne hipóteses, divergências e lacunas da investigação.
3. Leia o [HLD](docs/HLD.md) para conhecer a arquitetura no commit de referência e as decisões vigentes que a sustentam.
4. Leia os diagramas na ordem [C1 · Contexto](docs/c4/horalis-c1.puml), [C2 · Contêineres](docs/c4/horalis-c2.puml) e [C3 · Componentes da aplicação](docs/c4/horalis-c3.puml). O [progresso](docs/adrs/progress.md) registra as etapas e suas verificações.

## Ferramentas e método

- **OpenAI Codex** cruzou as fontes, levantou hipóteses, redigiu os artefatos e executou as verificações sob checkpoints de aprovação a cada etapa.
- **Git e terminal** forneceram o histórico completo, as datas, os diffs e as árvores de arquivos necessárias para confirmar ou corrigir os rascunhos. Os comandos de validação conferiram referências e o escopo da entrega.
- **Docker Compose, Mermaid CLI e PlantUML** verificaram, respectivamente, o inventário dos serviços, a renderização do grafo e a compilação dos três níveis C4. A documentação oficial orientou o uso do MADR, do Mermaid e do C4-PlantUML. Na etapa de diagramas, o guia da Full Cycle serviu como referência de estrutura, sem instalação do plugin. [MADR](https://adr.github.io/madr/) · [Mermaid](https://mermaid.js.org/syntax/flowchart.html) · [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML) · [Diagrams Generator](https://github.com/devfullcycle/claude-mkt-place/blob/main/plugins/diagrams-generator/USAGE.md).

A investigação começou em [contexto/LEIA-ME.md](contexto/LEIA-ME.md) para entender as lacunas do material exportado. Em seguida, cruzamos atas, e-mails, Slack, o documento de 2019 e o postmortem com o log cronológico e os diffs dos commits. Para cada candidato, registramos quando apareceu, qual mudança existiu no código, qual rastro sustenta sua motivação e o que ficou em aberto. Aplicamos os 3 Es antes da redação e testamos os vínculos de substituição, emenda e dependência contra a cronologia. Onde faltou evidência, a ADR explicita a pergunta como `Needs Input`.

Depois das ADRs e do índice, o HLD e os diagramas foram reconstruídos a partir das rotas, dos modelos, das migrations, dos processos e da configuração do commit de referência. O Compose define a topologia de desenvolvimento; a implantação registrada no postmortem é evidência daquele momento. A auditoria final voltou ao Git para checar as referências, a ancestralidade e os limites do diff.

## Prompts de trabalho

Os blocos abaixo registram os prompts adaptados ao Codex para orientar a investigação e a produção dos diagramas.

### Reconstruir decisões a partir de evidências

```text
Leia contexto/LEIA-ME.md antes dos demais rastros. Cruze atas, e-mails,
Slack, arquitetura de 2019 e postmortem com o git log e os diffs. Para
cada decisão candidata, informe data, commit, caminho e rastro. Use o
código para confirmar o que mudou e o rastro para confirmar o motivo.
Se duas fontes discordarem, registre a divergência e explique qual
evidência contemporânea sustenta a escolha. Use Needs Input para perguntas
que as fontes deixam em aberto. Aplique os 3 Es e guarde os descartes.
```

### Gerar C4 a partir do estado atual

```text
Use o HLD e o código do commit de referência como entrada para o fluxo
do Diagrams Generator. No C1, mostre pessoas e sistemas externos. No C2,
compare os contêineres com docker compose config --services e rotule cada
relação com a tecnologia ou o protocolo. No C3, detalhe os componentes
da aplicação web. Confirme cada integração em rotas, código ou
configuração. Gere um arquivo PlantUML por nível, do C1 ao C3, e rode
-checkonly após escrever cada diagrama.
```

## Erros encontrados e corrigidos

| Erro da IA durante a investigação | Evidência que revelou o erro | Correção aplicada |
| --- | --- | --- |
| O primeiro rascunho atribuiu a troca de MinIO por S3Mock a `40d1dc9`. | O diff de `docker-compose.yml` em `40d1dc9` mantém MinIO e atualiza suas imagens. O diff de `23ac85a` troca a implementação por `adobe/s3mock:4.7.0`, que permanece no [Compose atual](docker-compose.yml). | O mapa passou a registrar `23ac85a` como a troca. O HLD e o C2 mostram S3Mock no ambiente local e API S3 como interface da aplicação. |
| A leitura inicial do Slack tratou `X-Clinica` como requisito da API atual. | `9356b12` remove o middleware de cabeçalho. As [rotas atuais](routes/api.php) aplicam Sanctum nas operações privadas. O [controller de login](app/Http/Controllers/Api/V1/AuthController.php) recebe `clinica` no corpo, e o [middleware](app/Http/Middleware/IdentificarTenant.php) identifica a clínica pelo usuário autenticado. | A documentação registra `clinica` no login e a identidade obtida pelo token nas rotas privadas. O cabeçalho permanece no mapa como evidência histórica. |

## Como conferir a entrega

Num clone com o histórico completo e a revisão da entrega em checkout, os dois primeiros comandos verificam se o commit oficial é ancestral e se o diff está dentro dos caminhos permitidos. O segundo comando deve sair sem alterações. O terceiro compila os diagramas usando o JAR oficial. [PlantUML 1.2026.10](https://github.com/plantuml/plantuml/releases/tag/v1.2026.10).

```bash
base=683762ff17c93179b597bb06c703a80d82d82d06
git merge-base --is-ancestor "$base" HEAD
git diff --exit-code "$base" HEAD -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly 'docs/c4/*.puml'
```

A entrega usa o repositório público escolhido pelo responsável. A história oficial da Horalis foi incorporada à branch de documentação, preservando seus commits e o commit inicial da entrega. O GitHub classifica o repositório como independente. [Repositório de entrega](https://github.com/fabriciovitorio/mba-ia-arqueologia-decisoes).
