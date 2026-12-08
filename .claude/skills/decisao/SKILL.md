---
name: decisao
description: Registra uma decisão como ADR (técnica) ou BDR (de negócio) em docs/decisions/, ou muda uma existente, pelo critério de mudança pequena ou mudança de rumo.
argument-hint: "adr|bdr [assunto]"
disable-model-invocation: true
---

# /decisao

Pedido: $ARGUMENTS

O primeiro termo é o tipo (`adr` ou `bdr`); o resto é o assunto. Siga as etapas na ordem. As regras completas estão em `.claude/rules/decisions.md`.

## 1. Classificar

Sem tipo, ou com um tipo que não combina com o assunto: aplique o critério ADR × BDR de `docs/README.md` e confirme comigo.

## 2. Procurar o que já existe

- Leia o `template.md` da pasta e liste os registros existentes.
- Já existe registro sobre o assunto? Decida, pela rule, se é **mudança pequena** (edita o registro) ou **mudança de rumo** (registro novo, e o antigo é substituído). Na dúvida, é mudança de rumo; diga qual das duas antes de escrever.

## 3. Levantar

- Contexto, fatores de decisão e pelo menos duas opções com prós e contras.
- Pesquise o código, os outros registros e o `CLAUDE.md` para embasar as opções.
- Em BDR, objetivo, sinal de sucesso e regras de negócio vêm de mim: pergunte o que faltar em vez de inventar.
- Se a escolha entre as opções não estiver clara na conversa, apresente as opções com a sua recomendação e pergunte antes de escrever.

## 4. Escrever

- **Registro novo:** a partir do template, com o próximo número da pasta, `created` e `updated` de hoje e a primeira linha do "Histórico". Ele vale ao ser escrito: não há status nem aprovação.
- **Mudança pequena:** edite o registro, atualize o `updated` e acrescente a linha no "Histórico" com o que mudou e por quê.
- **Mudança de rumo:** o registro novo, como acima, e no antigo a linha `Substituída por ADR-NNNN.` (ou `BDR-NNNN`) logo abaixo do título, o `updated`, o novo em `related` e a linha no "Histórico".
- Em paralelo, crie ou atualize no `docs/glossary/` os termos novos que o registro usa e transforme a primeira menção de cada um em link.

## 5. Propagar

Liste o que muda por causa da decisão: rules em `.claude/rules/`, `CLAUDE.md` (inclusive a lista das decisões em aberto), testes das regras de negócio e termos do glossário. Faça as mudanças de documentação no mesmo trabalho; as de código, só com a minha aprovação.
