---
name: feature
description: Abre ou fecha o documento de uma feature em docs/features/, para o trabalho feito fora da fila de execução.
argument-hint: "[descrição da feature, ou o documento a fechar]"
disable-model-invocation: true
---

# /feature

Pedido: $ARGUMENTS

As regras completas estão em `.claude/rules/features.md`. Uma feature da fila já tem o documento, escrito antes da primeira user story: use esta skill só para completá-lo ou para uma feature feita fora da fila.

## Abrir

1. Reescreva o pedido em 2 ou 3 frases: o que muda para o usuário e o que fica de fora. Se algo estiver ambíguo ou tocar numa decisão em aberto do `CLAUDE.md`, pergunte antes de seguir.
2. Confira em `docs/decisions/` as decisões já registradas sobre o assunto, e em `docs/features/` se a feature já tem documento.
3. Crie `docs/features/AAAA-MM-DD-<slug>.md` a partir do `template.md`, com `created` e `updated` de hoje: objetivo, decisões (uma decisão que vale além da feature vira também um ADR ou um BDR, pela `/decisao`) e o plano em passos pequenos.
4. Apresente o plano resumido e aguarde a minha aprovação antes de alterar código.

## Fechar

1. Preencha "O que foi feito" (o comportamento final e os arquivos principais) e "Aprendizados" (conceitos e convenções usados, com link para o termo do glossário, criado ou atualizado em paralelo).
2. Acrescente as decisões tomadas no caminho que não estavam no plano.
3. Atualize o `updated` e acrescente a linha no "Histórico".
