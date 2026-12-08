# Comandos no terminal

As permissões do `.claude/settings.json` só aprovam sozinhas um comando que o Claude Code consegue analisar. Comando encadeado ou com heredoc sempre para e pede aprovação, mesmo quando cada parte está liberada.

## Regras

- Um comando por chamada do Bash. Não encadeie com `&&`, `;` ou `|` quando os comandos podem rodar separados: rode o lint, os testes, o `git status`, o `git add` e o `git commit` em chamadas próprias.
- Nada de heredoc (`<<'MSG'`) nem de `-F -` nos comandos.
- Saída longa: em vez de `| tail` ou `| head`, rode o comando sozinho e leia o fim do resultado.
- Commit: escreva a mensagem em `tmp/commit_msg.txt` com a ferramenta Write e rode `git commit -F tmp/commit_msg.txt`; ou, para mensagem curta, `git commit -m "título" -m "corpo"`.
- O `git add` lista os caminhos do commit, nunca `git add .` nem `git add -A`.
- O que continua pedindo aprovação de propósito (`push`, `reset --hard`, `clean`, `rm` e os demais do `ask`): rode só quando o pedido do usuário cobrir a ação, e diga antes por quê.
