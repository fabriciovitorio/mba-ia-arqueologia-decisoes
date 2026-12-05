---
status: Accepted
date: 2022-05-04
---

# Criptografar CPF e notas clínicas

## Contexto

Durante a avaliação da unificação dos schemas, a DPO recomendou que CPF e notas clínicas fossem gravados cifrados pela aplicação. A recepção precisava continuar localizando pacientes por CPF exato. A DPO enviou a orientação em 3 de maio, e Rafael confirmou a adoção no dia seguinte.

## Opções consideradas

- Confiar na criptografia em repouso já habilitada no RDS. A DPO apontou que sua proteção cobre disco e backups e que consultas autorizadas continuam vendo os campos em texto claro.
- Manter a proteção de disco e adicionar criptografia por campo, com uma impressão digital com chave para a busca de CPF.
- **Needs Input** — quais alternativas de implementação para o ciframento e a busca exata foram avaliadas antes da escolha dos casts e do HMAC?

## Decisão

Usar casts `encrypted` do Laravel para CPF e notas clínicas. Calcular `cpf_hash` com HMAC-SHA256 sobre os dígitos do CPF, com chave própria, para permitir busca exata. Converter os dados existentes antes da consolidação dos schemas.

## Consequências

### Positivas

- A leitura direta dos campos na tabela encontra valores cifrados. A aplicação mantém a capacidade de buscar por CPF exato comparando o HMAC.

### Negativas

- A busca não opera diretamente sobre o CPF cifrado. É necessário manter o HMAC e administrar sua chave separada do banco, além da chave de criptografia. A mudança também exigiu converter dados de todos os schemas antes da unificação.

## Evidências

- [E-mail da DPO e resposta de Rafael](../../contexto/emails/2022-05-03-dpo-criptografia.md), de 03 e 04/05/2022, e [ata de tenancy de 20/05/2022](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
- `1be1d22` adiciona os casts em `app/Models/Paciente.php` e `app/Models/Agendamento.php`. `98ff77d` implementa `app/Criptografia/HashCpf.php`. `1896d92` adiciona `app/Console/Commands/CriptografarDadosPacientes.php`. `0b019de` testa a criptografia e a busca em `tests/Feature/CriptografiaTest.php`.
