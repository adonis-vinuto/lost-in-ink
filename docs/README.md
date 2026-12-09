# Documentação

O mapa desta pasta. Cada tipo de documento tem um `template.md` na própria pasta e uma rule em `.claude/rules/`, carregada quando se trabalha nela.

| Pasta ou arquivo | O que guarda | Rule |
| --- | --- | --- |
| `decisions/adr/` | Decisões técnicas e de arquitetura (ADR) | `decisions.md` |
| `decisions/bdr/` | Decisões de negócio e de produto (BDR) | `decisions.md` |
| `features/` | Um documento por feature: objetivo, decisões, plano, o que foi feito e aprendizados | `features.md` |
| `glossary/` | Os termos técnicos e de domínio, explicados para quem está aprendendo | `glossary.md` |
| `commits.md` | O padrão das mensagens de commit | — |
| `status.md` | Notas do ambiente, pré-requisitos e pendências soltas | — |

## ADR ou BDR

- Se muda o que o usuário vê ou pode fazer, é **BDR** (`decisions/bdr/`): o que o produto faz e para quem, regras, prioridades, privacidade dos dados.
- Se muda como o sistema é construído, é **ADR** (`decisions/adr/`): stack, padrões de código, banco, integrações, configuração do Claude Code.
- Uma decisão das duas naturezas vira um BDR e um ADR, ligados por `related`.

## Como os documentos mudam

- Não há status nem aprovação: um documento vale a partir do momento em que é escrito.
- Todo documento tem `created` e `updated` no frontmatter e termina com a seção "Histórico", uma linha por mudança: `AAAA-MM-DD: o que mudou e por quê`.
- Mudança pequena (correção, detalhe, consequência descoberta, link) edita o próprio documento, atualiza o `updated` e ganha uma linha no Histórico.
- Mudança de rumo numa decisão (outra opção escolhida, ou a decisão deixa de valer) cria um registro novo. O antigo ganha, logo abaixo do título, a linha `Substituída por ADR-NNNN.` (ou `BDR-NNNN`), o `updated` e uma linha no Histórico.

## Skills

- `/decisao adr|bdr [assunto]`: registra uma decisão, ou muda uma existente pelo critério acima.
- `/feature [descrição]`: abre ou fecha o documento de uma feature feita fora da fila.
