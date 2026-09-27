# MGitn

MGitn é um cliente Git para Android.

É um fork do [MGit](https://github.com/maks/MGit), que por sua vez é a continuação do [projeto SGit](https://github.com/sheimi/SGit).

## Novidades desta versão (em relação ao MGit)

* **Novo identificador de pacote (`com.manichord.mgitn`)** – o app se chama **MGitn** e pode ser instalado lado a lado com o MGit original, sem conflito.
* **Tradução para Português do Brasil (pt-BR)** – toda a interface do app traduzida.
* **Importação de repositório como externo por padrão** – ao importar um repositório existente, a opção "importar como externo" já vem marcada. Assim o MGitn usa a pasta original no lugar, em vez de fazer uma cópia, e o repositório sempre reflete o estado atual da pasta no disco.

## Observações

* Se encontrar algum problema (bugs, travamentos etc.), abra uma [issue no GitHub](https://github.com/alexandreafz/MGitn/issues/new) descrevendo o que aconteceu e como reproduzir.
* O app requer no mínimo Android 5.0.

### Edição de arquivos

O MGitn não tem editor de texto interno. Para editar arquivos, instale um app editor que suporte File Providers.

Um editor de código aberto testado com o MGit é o ["Viper Edit, antigo Turbo Editor"](https://github.com/maks/viper-edit).

## Funcionalidades

* Criar repositórios locais
* Clonar repositórios remotos
* Pull do origin
* Excluir repositórios locais
* Navegar pelos arquivos
* Navegar pelas mensagens de commit (resumidas)
* Checkout de branches e tags
* Suporte a HTTP/HTTPS/SSH (incluindo SSH com chave privada protegida por senha)
* Autenticação por usuário/senha
* Buscar repositórios locais
* Gerenciamento de chaves privadas
* Escolha manual da linguagem do código
* `git diff` entre commits
* Importar repositórios existentes (por padrão, como externos – veja acima)
* Checkout de branches remotas
* Merge de branches
* Push do conteúdo mesclado
* Editar arquivos com um app externo compatível com o tipo do arquivo
* Commit e push de arquivos alterados
* Informações do autor do commit
* Solicitação de senha
* *Opção* de salvar usuário/senha
* `git status`
* Cancelar clonagem em andamento
* Adicionar arquivos modificados ao stage
* Ver o estado dos arquivos no stage (index)
* `git rebase`
* `git cherry-pick`
* `git checkout <arquivo>` (desfazer alterações de um arquivo)

## Início rápido

### Clonar um repositório remoto

1. Toque no ícone `+` para adicionar um novo repositório
2. Informe a URL remota (veja o formato abaixo)
3. Informe o nome do repositório local – **não** é o caminho completo, pois o MGitn guarda todos os repositórios no mesmo diretório local (pode ser alterado nas configurações)
4. Toque no botão `Clonar`
5. Se necessário, informe as credenciais do repositório remoto. O MGitn baixará o repositório (todas as branches) para o aparelho

### Criar um repositório local

1. Toque no ícone `+` para adicionar um novo repositório
2. Toque em `Iniciar`
3. Informe o nome do repositório
4. Um repositório local vazio será criado

### Formato de URL

#### URLs SSH

* SSH na porta padrão (22): `ssh://usuario@servidor/caminho/do/repo`
* SSH em outra porta: `ssh://usuario@servidor:porta/caminho/do/repo`
* O `usuario` é obrigatório – por padrão, o app tenta conectar como root.

#### URLs HTTP(S)

* `https://servidor/caminho/do/repo`

## Compilação

Requer JDK 17.

```sh
./gradlew assembleDebug
```

O APK gerado fica em `app/build/outputs/apk/debug/`.

## Licença

Veja [GPLv3](./COPYING).

Todo o código escrito por `maks@manichord.com` pode, a seu critério, também ser usado sob a [licença MIT](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT).

## Contribuindo

Contribuições são bem-vindas, principalmente correções e traduções.

* Todos os textos visíveis ao usuário devem ficar nos arquivos de recursos de strings (`res/values*/strings*.xml`).
* Use as configurações de formatação do Android Studio definidas no projeto.
* Faça um fork, crie uma branch, faça seus commits e abra um pull request contra a branch **main**. Se a `main` avançar enquanto você trabalha, faça rebase da sua branch em vez de merge.
