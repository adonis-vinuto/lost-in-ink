---
paths:
  - "docs/decisions/**/*"
---

# Registros de decisão (ADR e BDR)

Formato baseado no MADR 4.0, sem status: conteúdo em português e chaves do frontmatter em inglês. O mapa da documentação está em `docs/README.md`.

## Onde vai cada decisão

- `docs/decisions/adr/`: técnica ou de arquitetura (stack, padrões de código, banco, integrações, configuração do Claude Code).
- `docs/decisions/bdr/`: de negócio ou de produto (o que o produto faz e para quem, regras, prioridades, privacidade dos dados).
- Critério: se muda o que o usuário vê ou pode fazer, é BDR; se muda como o sistema é construído, é ADR. Uma decisão das duas naturezas vira um BDR e um ADR, ligados por `related`.

## Arquivos

- Sempre a partir do `template.md` da pasta.
- Nome `NNNN-titulo-curto.md`: número sequencial de 4 dígitos dentro da pasta (o maior existente + 1) e título em português, minúsculo, com hífens. Número não se reaproveita.
- `id` no frontmatter igual ao número: `0001-…` vira `ADR-0001` ou `BDR-0001`.
- Um registro por decisão.

## Vale ao ser escrito

- Não há status nem aprovação: o registro vale a partir do momento em que é escrito. O frontmatter não tem `status` nem `date`.
- `created` é a data em que o registro foi escrito; `updated`, a da última mudança. Os dois em `AAAA-MM-DD`.
- A seção "Histórico", no fim, tem uma linha por mudança, da mais antiga à mais nova: `- AAAA-MM-DD: o que mudou e por quê.` A primeira é a criação.

## Mudança pequena ou mudança de rumo

- **Mudança pequena** edita o próprio registro: uma correção, um detalhe, uma consequência descoberta, um link, uma opção a mais que não muda a escolha. Atualize o `updated` e acrescente a linha no "Histórico".
- **Mudança de rumo** cria um registro novo: outra opção passa a ser a escolhida, ou a decisão deixa de valer. O registro novo explica no contexto o que mudou e cita o antigo em `related`.
- O antigo ganha, logo abaixo do título, a linha `Substituída por ADR-NNNN.` (ou `BDR-NNNN`), com o número do novo, o `updated`, o novo em `related` e uma linha no "Histórico". O resto do texto fica como estava: ele conta a decisão que valia.
- Uma decisão que deixa de valer sem substituta ganha um registro novo que diz isso, e o antigo é substituído por ele.
- Na dúvida entre as duas, é mudança de rumo.

## Conteúdo

- Contexto em 2 a 4 frases, para quem não participou da conversa.
- Pelo menos duas opções reais, cada uma com prós e contras. "Não fazer nada" conta como opção quando for viável.
- A justificativa liga a opção escolhida aos fatores de decisão.
- `related` lista os registros ligados, nos dois arquivos.

## Glossário

- Termo técnico ou de domínio novo no registro: crie ou atualize o termo em `docs/glossary/` em paralelo, no mesmo trabalho, seguindo `.claude/rules/glossary.md`. Leia antes o `docs/glossary/template.md`, para carregar a rule.
- A primeira menção do termo no registro vira link (`../../glossary/<categoria>/<slug>.md`), e o termo lista o registro em "No projeto".
- O glossário explica o conceito; o registro explica a decisão. Não repita um no outro.

## Depois de registrar

- ADR que muda o jeito de trabalhar: atualize a rule em `.claude/rules/` ou o `CLAUDE.md` no mesmo trabalho e cite-a na seção "Confirmação".
- Cada regra de negócio de um BDR ganha um teste quando o código dela existir.
- Decisão que estava na lista das que estão em aberto no `CLAUDE.md`: tire-a de lá quando o registro for escrito.
