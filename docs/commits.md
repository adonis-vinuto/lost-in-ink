# Padrão de mensagens de commit

Conventional Commits, em português.

```text
tipo: verbo no presente + o que muda

Corpo opcional: o porquê, em 1 a 3 linhas.

Refs: ADR-0001, BDR-0001
```

## Assunto (obrigatório)

- `tipo` em minúsculas: `feat` (funcionalidade nova), `fix` (correção), `refactor` (muda o código sem mudar o comportamento), `test`, `docs`, `ci` (os passos da integração contínua) e `chore` (configuração, dependências e ferramentas).
- Verbo no presente, completando a frase "este commit…": `adiciona`, `corrige`, `remove`, `configura`.
- Até 72 caracteres, sem ponto final.
- Um assunto por commit. Se a frase precisa de "e" para juntar coisas sem relação, são dois commits.

## Corpo (opcional)

- Só quando o porquê não fica óbvio no diff: o motivo, o contexto ou a alternativa descartada.
- Não liste arquivos nem descreva o diff linha a linha.
- Linha em branco entre o assunto e o corpo; linhas de até 72 caracteres.

## Rodapé (quando houver)

- `Refs:` com os registros ligados: decisões (`ADR-0001`, `BDR-0001`) e o documento da feature (`docs/features/…`).
- Mudança que quebra compatibilidade: `!` depois do tipo (`feat!:`) e um rodapé `BREAKING CHANGE:` explicando.
- Sem rodapé `Co-Authored-By`, mesmo nos commits feitos pelo Claude Code.

## Exemplos

```text
feat: adiciona listagem de projetos
```

```text
fix: impede duas execuções simultâneas no mesmo projeto

O segundo job começava antes de o primeiro gravar o status.
O limite de concorrência agora fica no próprio job.

Refs: ADR-0001
```
