# CLAUDE.md

Orientações para o Claude Code neste repositório.

## Visão geral

**lost-in-ink**: Ler EPUB e PDF no celular, organizar a biblioteca, criar destaques, notas e marcadores, e sincronizar tudo via API para integrar com outros projetos no futuro.

Este também é um projeto de **aprendizado**. Quando tomar uma decisão de design ou usar uma convenção da stack que não seja óbvia, explique o porquê em 1–2 frases. Conceito novo vai também para o glossário em `docs/glossary/`.

## Decisões

As decisões do projeto ficam em `docs/decisions/`: técnicas em `adr/`, de negócio em `bdr/`. Antes de decidir algo de arquitetura ou de produto, consulte os registros. Uma decisão nova e relevante: proponha registrá-la com `/decisao`. Os termos que os registros usam são explicados em `docs/glossary/`, criados junto com o registro.

Estas ainda estão em aberto e sem registro. Não decida nem implemente por conta própria; pergunte antes. Quando o registro de uma delas for escrito, tire-a desta lista.

- (nenhuma por enquanto)

## Documentação

O mapa está em `docs/README.md`: decisões, features, glossário, o padrão de commits e o `docs/status.md`, com os pré-requisitos e as pendências soltas. Os documentos não têm status nem aprovação: valem ao ser escritos, com `created`, `updated` e uma linha no "Histórico" a cada mudança. As regras de cada pasta estão em `.claude/rules/`.

## Fluxo de trabalho

1. **Leia antes de criar.** Antes de criar um arquivo numa pasta, leia um arquivo existente dela. Isso carrega as regras daquela pasta e mantém o padrão do projeto.
2. **Planeje o que não é trivial.** Mudança em mais de 2 arquivos ou com decisão de design: investigue o código, apresente um plano curto e aguarde aprovação.
3. **Teste junto.** Toda mudança de comportamento vem com teste. Rode os testes afetados durante o trabalho.
4. **Pronto é verde.** Antes de dizer que terminou, rode os testes e o lint do projeto.
5. **Sem espiral.** Se a mesma abordagem falhar duas vezes, pare, explique o que tentou e volte ao plano.

## Git

- Mensagens de commit seguem o padrão em @docs/commits.md
- Este projeto é acompanhado pelo DevScribe: as features rodam numa fila que cria as branches e faz os commits.
- Só faça commit quando eu pedir.
- Não crie, troque nem apague branches ou worktrees: numa feature, o commit da fila cairia na branch errada.
- Nunca faça push.

## Idioma e fuso

- Código, tabelas, colunas, rotas e nomes de testes: inglês.
- Comentários, mensagens de commit, documentação e respostas: português.
- Interface em português.
- Fuso: `America/Sao_Paulo`. O banco guarda em UTC.

## Exige confirmação

Nunca execute sem confirmação explícita:

- comandos que apagam dados (`rm -rf`, apagar ou recriar um banco, apagar volumes de containers)
- reescrita de histórico do git (`push --force`, `reset --hard`, rebase de branch já publicada)
- criar, trocar ou apagar branch ou worktree (`git branch`, `git switch`, `git checkout -b`, `git worktree`)
- qualquer coisa que leia ou exponha segredos (`.env`, chaves, credenciais)

