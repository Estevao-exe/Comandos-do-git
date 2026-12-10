
# 🔧 Comandos do Git

O **Git** guarda o histórico do seu projeto: cada versão fica salva e você pode voltar atrás se algo der errado. O **GitHub** é o site onde você coloca uma cópia desse histórico na internet.

---

## 🧠 Como o Git "pensa"

Seus arquivos passam por 4 lugares:

```text
Pasta de trabalho  ──git add──►  Área de preparação  ──git commit──►  Repositório local  ──git push──►  GitHub
(onde você edita)               (staging: o que vai          (o histórico salvo               (a cópia na
                                 entrar no commit)             no seu computador)               internet)
```

Pense numa mudança de casa: você coloca as coisas na caixa (`add`), fecha e etiqueta a caixa (`commit`) e manda o caminhão (`push`).

---

## ⚙️ Configuração inicial (só uma vez)

Antes do primeiro commit, diga ao Git quem você é:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
```

Para conferir: `git config --list`

---

## 📋 Resumo dos comandos

| Comando | Para que serve |
| :--- | :--- |
| `git init` | Transforma a pasta atual em um repositório Git |
| `git clone URL` | Baixa uma cópia de um repositório do GitHub |
| `git status` | Mostra o que mudou e o que está pronto para o commit |
| `git add arquivo` | Coloca o arquivo na área de preparação |
| `git add .` | Coloca **todas** as mudanças na área de preparação |
| `git commit -m "mensagem"` | Salva uma versão no histórico local |
| `git push` | Envia seus commits para o GitHub |
| `git pull` | Traz as novidades do GitHub para o seu computador |
| `git log --oneline` | Mostra o histórico de commits, um por linha |
| `git diff` | Mostra exatamente o que mudou, linha por linha |
| `git branch` | Lista as branches (ou cria uma) |
| `git switch nome` | Muda para outra branch |
| `git restore arquivo` | Descarta mudanças que ainda não foram para o commit |

---

## 🔍 Os principais, um por um

### `git status`

**Para que serve:** mostra o estado atual do projeto. Quais arquivos você mudou, quais já estão preparados para o commit e quais o Git ainda nem conhece.

**Como usar:**

```bash
git status
```

**Exemplo de resposta:**

```text
On branch main
Changes not staged for commit:
        modified:   README.md

Untracked files:
        notas.txt
```

- `modified`: arquivo que já existia e foi alterado.
- `Untracked files`: arquivo novo, que o Git ainda não acompanha.
- `Changes to be committed`: arquivos já preparados com `git add`.

Se o seu Git estiver em português, essas mensagens aparecem traduzidas.

**Por que usar:** é o comando mais seguro do Git, porque só lê e nunca muda nada. Rode antes e depois de cada comando para saber exatamente onde você está.

<!-- Adicione aqui um print do seu terminal com o git status:
![Resultado do git status](../imagens/git-status.png)
-->

---

### `git add`

**Para que serve:** escolhe quais mudanças vão entrar no próximo commit.

**Como usar:**

```bash
git add README.md     # só um arquivo
git add .             # tudo que mudou na pasta
```

**Por que usar:** você decide o que entra em cada commit. Assim, o histórico fica organizado, com uma ideia por commit.

---

### `git commit`

**Para que serve:** salva uma versão do projeto no histórico, com uma mensagem explicando o que mudou.

**Como usar:**

```bash
git commit -m "Adiciona tabela de comandos no README"
```

**Por que usar:** cada commit é um ponto de restauração. Se algo quebrar, você sabe quando e por quê.

**Mensagens boas e ruins:**

| ❌ Ruim | ✅ Melhor |
| :--- | :--- |
| `mudanças` | `Corrige link quebrado do LinkedIn` |
| `teste` | `Adiciona prints do jogo no README` |
| `att` | `Atualiza lista de tecnologias` |

O commit fica só no seu computador. Para ir ao GitHub, falta o `push`.

---

### `git push`

**Para que serve:** envia os commits do seu computador para o GitHub.

**Como usar:**

```bash
git push
```

Na primeira vez em um repositório novo, use:

```bash
git push -u origin main
```

O `-u` guarda o destino (`origin main`), e nas próximas vezes basta `git push`.

**Por que usar:** é o que coloca o seu trabalho no ar, faz backup e permite que outras pessoas vejam.

---

### `git pull`

**Para que serve:** traz para o seu computador o que está novo no GitHub.

**Como usar:**

```bash
git pull
```

**Por que usar:** se você mexeu no repositório por outro lugar (o próprio site do GitHub, outro computador), o seu computador fica desatualizado. Dê `git pull` **antes de começar a trabalhar**.

---

### `git log`

**Para que serve:** mostra o histórico de commits.

```bash
git log --oneline
```

```text
a1b2c3d Adiciona tabela de comandos no README
e4f5a6b Corrige link quebrado do LinkedIn
```

**Por que usar:** para ver o que foi feito e quando.

---

### `git diff`

**Para que serve:** mostra linha por linha o que você mudou, antes do commit.

```bash
git diff             # mudanças ainda não preparadas
git diff --staged    # mudanças já preparadas com git add
```

**Por que usar:** revisar o que você vai salvar evita commits com erro ou com coisas esquecidas.

---

### Branches (ramificações)

**Para que servem:** uma branch é uma linha paralela do projeto, onde você testa algo sem mexer na versão principal (`main`).

```bash
git branch                 # lista as branches
git switch -c minha-ideia  # cria e já muda para a nova branch
git switch main            # volta para a main
git merge minha-ideia      # (estando na main) traz a branch para dentro dela
```

**Por que usar:** você experimenta à vontade. Se der errado, a `main` continua intacta.

---

### `git restore`

**Para que serve:** desfaz mudanças.

```bash
git restore arquivo.txt            # descarta mudanças que ainda não foram para o commit
git restore --staged arquivo.txt   # tira o arquivo da área de preparação (mantém a mudança)
```

⚠️ **Cuidado:** o primeiro comando apaga as suas alterações no arquivo e **não dá para recuperar**. Confira com `git status` e `git diff` antes.

---

## 🔁 O fluxo do dia a dia

```bash
git pull                              # 1. atualiza
# ... você edita os arquivos ...
git status                            # 2. vê o que mudou
git add .                             # 3. prepara
git commit -m "Descreve o que mudou"  # 4. salva a versão
git push                              # 5. envia para o GitHub
```

---

## 🚫 `.gitignore`

É um arquivo de texto na raiz do projeto com a lista de coisas que o Git **não deve acompanhar**: pastas temporárias, senhas, arquivos gerados automaticamente.

```text
node_modules/
.venv/
.env
```

Cada linguagem e ferramenta tem o seu modelo. No GitHub, ao criar o arquivo `.gitignore`, aparece a opção de escolher um modelo pronto.

---

## 🆘 Erros comuns

| Mensagem | O que significa | O que fazer |
| :--- | :--- | :--- |
| `fatal: not a git repository` | Você não está numa pasta com Git | Entre na pasta certa com `cd`, ou rode `git init` |
| `rejected ... fetch first` ou `non-fast-forward` | O GitHub tem commits que você não tem | Rode `git pull` e depois `git push` |
| `nothing to commit, working tree clean` | Não há nada novo para salvar | Não é erro: você já commitou tudo |

*Pra ajudar os iniciantes assim como eu* 😁
