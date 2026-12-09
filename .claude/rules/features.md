---
paths:
  - "docs/features/**/*"
---

# Documentos de feature

Um documento por feature em `docs/features/`: o que ela entrega, as decisões, o plano, o que foi feito e o que se aprendeu. Ele é o diário do desenvolvimento; as decisões que valem além da feature ficam nos registros de `docs/decisions/`. O mapa da documentação está em `docs/README.md`.

## Arquivos

- Sempre a partir do `docs/features/template.md`.
- Nome `AAAA-MM-DD-<slug>.md`: a data em que o documento foi aberto e o título em português, minúsculo, com hífens e sem acento.
- Um documento por feature. A feature que volta a ser trabalhada continua no mesmo documento.

## Seções

- **Objetivo:** o que a feature entrega e para quem, e o que fica de fora.
- **Decisões:** cada decisão de design, com a pergunta, a escolha e o porquê. A que vale além da feature (arquitetura ou regra de negócio) vira também um ADR ou um BDR, seguindo `.claude/rules/decisions.md`, com link aqui.
- **Plano:** passos pequenos, cada um com o que prova que funcionou.
- **O que foi feito:** preenchido no fim, com o comportamento final e os arquivos principais.
- **Aprendizados:** os conceitos e as convenções usados, em 1 ou 2 frases cada, com link para o termo do glossário (`../glossary/<categoria>/<slug>.md`), criado ou atualizado em paralelo.
- **Histórico:** uma linha por mudança, `- AAAA-MM-DD: o que mudou e por quê.`

## Mudanças

- O documento não tem status nem aprovação. `created` é a data em que foi aberto; `updated`, a da última mudança.
- Toda mudança atualiza o `updated` e acrescenta uma linha no "Histórico".
- O plano que mudou no caminho é editado no lugar, com o motivo no "Histórico".

## Na fila de execução

- Numa feature da fila, o esqueleto (título, objetivo, decisões e plano, com as user stories) é escrito antes da primeira user story, a partir do que foi combinado no refinamento. Não o reescreva: complete-o.
- A última user story preenche "O que foi feito" e "Aprendizados" e acrescenta a linha no "Histórico".
