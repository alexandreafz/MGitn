# MGitn

**A Git client for Android, translated into Brazilian Portuguese.**
**Um cliente Git para Android, traduzido para o português do Brasil.**

🇺🇸 [English](#english) · 🇧🇷 [Português](#português)

---

## English

MGitn is a Git client for Android.

It is a fork of [MGit](https://github.com/maks/MGit), which in turn continues the [SGit project](https://github.com/sheimi/SGit).

### What's new in this version (compared to MGit)

* **New package ID (`com.manichord.mgitn`)**: the app is called **MGitn** and can be installed side by side with the original MGit, without conflicts.
* **Brazilian Portuguese (pt-BR) translation**: the whole app interface is translated.
* **Repositories are imported as external by default**: when you import an existing repository, the "import as external" option is already checked. MGitn then uses the original folder in place instead of making a copy, so the repository always reflects the current state of the folder on disk.

### Notes

* If you find a problem (bugs, crashes etc.), open an [issue on GitHub](https://github.com/alexandreafz/MGitn/issues/new) describing what happened and how to reproduce it.
* The app requires Android 5.0 or later.

#### Editing files

MGitn has no built-in text editor. To edit files, install an editor app that supports File Providers.

An open-source editor tested with MGit is ["Viper Edit, formerly Turbo Editor"](https://github.com/maks/viper-edit).

### Features

* Create local repositories
* Clone remote repositories
* Pull from origin
* Delete local repositories
* Browse files
* Browse commit messages (short)
* Check out branches and tags
* HTTP/HTTPS/SSH support (including SSH with a password-protected private key)
* Username/password authentication
* Search local repositories
* Private key management
* Manually choose the code language
* `git diff` between commits
* Import existing repositories (as external by default, see above)
* Check out remote branches
* Merge branches
* Push merged content
* Edit files with an external app that handles the file type
* Commit and push changed files
* Commit author information
* Password prompt
* *Option* to save username/password
* `git status`
* Cancel a clone in progress
* Stage modified files
* View the state of staged files (index)
* `git rebase`
* `git cherry-pick`
* `git checkout <file>` (discard changes to a file)

### Quick start

#### Clone a remote repository

1. Tap the `+` icon to add a new repository
2. Enter the remote URL (see the format below)
3. Enter the local repository name. This is **not** the full path: MGitn keeps all repositories in the same local directory (it can be changed in the settings)
4. Tap the `Clone` button
5. If needed, enter the credentials for the remote repository. MGitn will download the repository (all branches) to the device

#### Create a local repository

1. Tap the `+` icon to add a new repository
2. Tap `Init`
3. Enter the repository name
4. An empty local repository will be created

#### URL format

##### SSH URLs

* SSH on the default port (22): `ssh://username@server/path/to/repo`
* SSH on another port: `ssh://username@server:port/path/to/repo`
* The `username` is required; by default the app tries to connect as root.

##### HTTP(S) URLs

* `https://server/path/to/repo`

### Building

Requires JDK 17.

```sh
./gradlew assembleDebug
```

The APK is created in `app/build/outputs/apk/debug/`.

### Contributing

Contributions are welcome, especially fixes and translations.

* All user-visible text must be in the string resource files (`res/values*/strings*.xml`).
* Use the Android Studio formatting settings defined in the project.
* Fork, create a branch, make your commits and open a pull request against the **main** branch. If `main` moves on while you work, rebase your branch instead of merging.

### License

See [GPLv3](./COPYING).

All code written by `maks@manichord.com` may, at your option, also be used under the [MIT license](https://en.wikipedia.org/wiki/MIT_License).

**Fork maintained by:** Alexandre Ferreira, [github.com/alexandreafz/alexandreafz](https://github.com/alexandreafz/alexandreafz). Original authors: [MGit](https://github.com/maks/MGit) and [SGit](https://github.com/sheimi/SGit).

---

## Português

O MGitn é um cliente Git para Android.

É um fork do [MGit](https://github.com/maks/MGit), que por sua vez é a continuação do [projeto SGit](https://github.com/sheimi/SGit).

### Novidades desta versão (em relação ao MGit)

* **Novo identificador de pacote (`com.manichord.mgitn`)**: o app se chama **MGitn** e pode ser instalado lado a lado com o MGit original, sem conflito.
* **Tradução para o português do Brasil (pt-BR)**: toda a interface do app traduzida.
* **Importação de repositório como externo por padrão**: ao importar um repositório existente, a opção "importar como externo" já vem marcada. Assim o MGitn usa a pasta original no lugar, em vez de fazer uma cópia, e o repositório sempre reflete o estado atual da pasta no disco.

### Observações

* Se encontrar algum problema (bugs, travamentos etc.), abra uma [issue no GitHub](https://github.com/alexandreafz/MGitn/issues/new) descrevendo o que aconteceu e como reproduzir.
* O app requer no mínimo Android 5.0.

#### Edição de arquivos

O MGitn não tem editor de texto interno. Para editar arquivos, instale um app editor que suporte File Providers.

Um editor de código aberto testado com o MGit é o ["Viper Edit, antigo Turbo Editor"](https://github.com/maks/viper-edit).

### Funcionalidades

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
* Importar repositórios existentes (por padrão, como externos; veja acima)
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

### Início rápido

#### Clonar um repositório remoto

1. Toque no ícone `+` para adicionar um novo repositório
2. Informe a URL remota (veja o formato abaixo)
3. Informe o nome do repositório local. **Não** é o caminho completo, pois o MGitn guarda todos os repositórios no mesmo diretório local (pode ser alterado nas configurações)
4. Toque no botão `Clonar`
5. Se necessário, informe as credenciais do repositório remoto. O MGitn baixará o repositório (todas as branches) para o aparelho

#### Criar um repositório local

1. Toque no ícone `+` para adicionar um novo repositório
2. Toque em `Iniciar`
3. Informe o nome do repositório
4. Um repositório local vazio será criado

#### Formato de URL

##### URLs SSH

* SSH na porta padrão (22): `ssh://usuario@servidor/caminho/do/repo`
* SSH em outra porta: `ssh://usuario@servidor:porta/caminho/do/repo`
* O `usuario` é obrigatório; por padrão, o app tenta conectar como root.

##### URLs HTTP(S)

* `https://servidor/caminho/do/repo`

### Compilação

Requer JDK 17.

```sh
./gradlew assembleDebug
```

O APK gerado fica em `app/build/outputs/apk/debug/`.

### Contribuindo

Contribuições são bem-vindas, principalmente correções e traduções.

* Todos os textos visíveis ao usuário devem ficar nos arquivos de recursos de strings (`res/values*/strings*.xml`).
* Use as configurações de formatação do Android Studio definidas no projeto.
* Faça um fork, crie uma branch, faça seus commits e abra um pull request contra a branch **main**. Se a `main` avançar enquanto você trabalha, faça rebase da sua branch em vez de merge.

### Licença

Veja [GPLv3](./COPYING).

Todo o código escrito por `maks@manichord.com` pode, a seu critério, também ser usado sob a [licença MIT](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT).

**Fork mantido por:** Alexandre Ferreira, [github.com/alexandreafz/alexandreafz](https://github.com/alexandreafz/alexandreafz). Autores originais: [MGit](https://github.com/maks/MGit) e [SGit](https://github.com/sheimi/SGit).
