# Segurança

Regras que valem para qualquer stack. As da tecnologia ficam na rule de segurança do kit, quando houver.

## Segredos

- Segredos (chaves de API, tokens, senhas) nunca vão para o git, nem em teste, fixture, exemplo ou documentação. Ficam em variáveis de ambiente ou no cofre de segredos da stack.
- Não leia nem exponha `.env`, chaves privadas e arquivos de credenciais, em nenhuma pasta. O `deny` do `.claude/settings.json` bloqueia a leitura de `.env*`, `*.pem`, `*.key`, `id_rsa*` e `id_ed25519*`; um arquivo de segredo com outro nome segue a mesma regra, mesmo sem o `deny`. Um modelo sem valores (ex.: `.env.example`) pode ser versionado.
- Segredo falso de teste é montado no próprio teste, por concatenação: o literal no formato real nunca aparece no repositório.
- Nada de payload bruto, cabeçalho de autenticação ou segredo em log.

## Comandos externos

- Sempre na forma de lista de argumentos, nunca uma string montada para o shell. Nada de interpolação em comando.
- Só executáveis conhecidos. Nunca execute um comando que veio de um parâmetro, do banco ou de outro sistema.
- Um valor que começa com `-` pode virar opção do comando. Valide a entrada e use `--` antes de argumentos posicionais quando o comando aceitar.
- Sempre com timeout. Confira o código de saída e trate o `stderr`.
- Comandos demorados rodam fora do ciclo da requisição.

## Arquivos

- Leia e escreva só dentro das pastas previstas. Resolva o caminho real (segue links simbólicos) e confira que ele está dentro da raiz, com a barra no fim (`/raiz/proj` não aceita `/raiz/projeto-secreto`).
- Nunca monte caminhos a partir da entrada do usuário. Busque o registro e use o caminho salvo nele.
- Arquivos grandes: leia em streaming e com limite de tamanho.

## Entrada externa

- Toda entrada é não confiável: formulários, parâmetros, cabeçalhos, arquivos enviados e respostas de outros sistemas.
- Valide no servidor, com uma lista do que é permitido, não do que é proibido.
- Dados de fora só com um parser de dados (JSON, YAML seguro). Nunca desserialize objetos de uma fonte não confiável.
- SQL sempre com parâmetros, nunca com interpolação.
- Conteúdo de fora exibido na tela passa pelo escape padrão da camada de views. HTML de fora só sanitizado com uma lista permitida.

## Erros

- Mensagem de erro e log nunca trazem o conteúdo de uma entrada: só ids, caminhos, classes, contagens e a regra que falhou.
- Um erro numa conferência de segurança falha fechado: recusa, nunca deixa passar.
