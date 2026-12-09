---
paths:
  - "docs/glossary/**/*"
---

# Glossário

O glossário explica conceitos de forma didática, para quem está aprendendo. Ele não registra decisões: o porquê de uma escolha fica no ADR ou no BDR, e o glossário explica o conceito que a escolha usa.

## Estrutura

- `docs/glossary/README.md`: a lista com todos os termos, um por linha.
- `docs/glossary/<categoria>/<slug>.md`: o termo individual, com a explicação detalhada, criado a partir do `docs/glossary/template.md`. Exemplo: `docs/glossary/banco/migration.md`.
- A pasta da categoria é o nome da categoria em minúsculas, sem acento e com hífen no lugar de espaço (`dominio/`, `seguranca/`, `claude-code/`). Ela só é criada quando a categoria ganha o primeiro arquivo.

## Quando criar um termo

- Um termo técnico ou de domínio novo aparece num ADR, num BDR, num documento de `docs/features/` ou numa explicação de convenção do framework.
- Todo termo ganha uma linha na lista.
- O termo ganha um arquivo próprio quando há mais para ensinar do que uma linha. Para conceitos técnicos (um padrão de código, uma convenção do framework), esse é o padrão.
- Sempre em paralelo: o termo nasce ou é atualizado no mesmo trabalho que o registro ou a feature que o usa, e a primeira menção dele no texto vira link.

## Nomes e categorias

- Arquivo `<slug>.md`: o termo como aparece no projeto, minúsculo, com hífens e sem acento (`migration.md`, `idempotencia.md`).
- Um termo por arquivo, na pasta da categoria dele. Grafias alternativas e traduções vão em `aliases`, não em arquivos separados.
- O campo `category` e a pasta sempre batem. Mudar a categoria de um termo é mover o arquivo de pasta e corrigir, na mesma mudança, todos os links que apontam para ele.
- Frontmatter com chaves em inglês e conteúdo em português, como nos registros de decisão.
- Categorias fixas, nesta ordem: Domínio, Estrutura (pastas e arquivos do projeto), as da stack, Banco, Frontend, Testes, Segurança, Claude Code e Processo.
- As da stack são uma por linguagem ou framework do projeto (ex.: Ruby, Rails), na ordem da stack no `CLAUDE.md`. Cada uma entra quando ganha o primeiro termo. Outra categoria nova é proposta antes de entrar.

## Formato da lista

Um índice das categorias no topo e uma seção `## <Categoria>` para cada uma, na ordem acima. Cada seção tem uma tabela, com os termos em ordem alfabética (sem contar crase, pontuação inicial e acentos):

```markdown
| Termo | Em uma frase | Onde aparece | Detalhar | Prioridade |
| --- | --- | --- | --- | --- |
| [idempotência](processo/idempotencia.md) | Rodar de novo dá o mesmo resultado, sem duplicar nada. | ADR-0001 | feito | — |
| migration | Arquivo que muda a estrutura do banco, aplicado em ordem. | ADR-0001 | sim | 1 |
```

- **Termo:** link quando ele tem arquivo próprio; sem arquivo, fica sem link. Pastas e arquivos vão em código (`app/models/`). Um termo aparece numa seção só.
- **Em uma frase:** a mesma frase da seção de mesmo nome no arquivo do termo. Para pastas e arquivos, o propósito e o que mora ali; "(prevista)" quando a pasta ainda não existe.
- **Onde aparece:** até três referências curtas (`ADR-0001`, `BDR-0001`, uma rule, `CLAUDE.md`), ou `—`.
- **Detalhar**, a triagem de quem merece arquivo próprio:
  - `feito`: já tem arquivo, e o termo é link;
  - `sim`: sugestão de arquivo próprio;
  - `não`: a linha basta;
  - `?`: a decidir com o usuário.
- **Prioridade**, só para `sim` e `?`; nos outros casos, `—`:
  - `1`: necessário para entender os registros e a primeira feature;
  - `2`: entra com as features seguintes;
  - `3`: aprofundamento, que pode esperar.
- Termo que ganha arquivo: o nome vira link e Detalhar passa a `feito`, na mesma mudança.
- Termo criado, renomeado ou com a frase alterada: a lista muda na mesma mudança.

## Escrita

- Português simples, frases curtas, um conceito por parágrafo.
- Termo em inglês sempre com o significado literal ("migration: migração"), na seção "Significado do nome".
- Explique o problema antes da solução: primeiro "que problema resolve", depois "como funciona".
- Exemplo com código real do projeto quando existir. Sem isso, um exemplo curto marcado como ilustrativo.
- Fontes oficiais em "Para aprender mais": a documentação da linguagem, do framework ou do Claude Code.
- Não repita o conteúdo de um ADR ou BDR: cite o registro com link.

## Links

- Caminho relativo, sempre com a pasta da categoria:
  - a partir de `docs/decisions/adr/` ou `docs/decisions/bdr/`: `../../glossary/banco/migration.md`;
  - a partir de `docs/features/`: `../glossary/banco/migration.md`;
  - a partir de outro termo: `../banco/migration.md`; para um registro: `../../decisions/adr/0001-….md`;
  - a partir do `README.md`: `banco/migration.md`.
- No arquivo do termo, a seção "No projeto" lista os registros, rules e arquivos de código em que ele aparece, como link de volta. Ao linkar um termo num documento novo, acrescente o documento a essa seção.
- Transformar em link a primeira menção de um termo num registro, ou corrigir o caminho de um link do glossário, é mudança pequena no registro: atualiza o `updated` e ganha a linha no "Histórico" (ver `.claude/rules/decisions.md`).

## Manutenção

- O termo não tem status nem aprovação. `created` é a data em que foi escrito; `updated`, a da última mudança, e cada mudança ganha uma linha no "Histórico" do fim (`- AAAA-MM-DD: o que mudou e por quê.`).
- Mudou o conceito no código ou numa decisão: atualize o termo, o `updated` e o "Histórico" na mesma mudança.
- Termo que deixou de ser usado no projeto continua no glossário, com uma nota em "No projeto" dizendo desde quando e por quê.
