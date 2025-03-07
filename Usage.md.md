## 📖 Uso e Comandos do TermOTP

### 🔐 Aviso Importante
- A **primeira senha informada** será usada para **criptografar os secrets** e proteger os dados.  
- **Todas as operações principais exigem a senha**, incluindo adicionar, listar, copiar e excluir códigos.  
- **Se a senha for perdida, os secrets não poderão ser recuperados.**  

---

### 📌 Visão Geral
Para exibir a lista de comandos disponíveis, utilize:
```sh
totp --help
```
Para mais informações sobre um comando específico, utilize:
```sh
totp <comando> --help
```
Exemplo:
```sh
totp account --help
```
Isso fornecerá detalhes sobre o comando e suas opções.

---

### 📌 Gerenciamento de Contas (`account`)
#### ➤ Adicionar uma nova conta
```sh
totp account add -n <nome>
```
**Observação**: O TermOTP solicitará **o secret da conta** de forma anônima no terminal.  
**Observação**: O usuário deverá **informar a senha mestra** para criptografar o secret.

Exemplo:
```sh
totp account add -n github
```

#### ➤ Listar todas as contas cadastradas
```sh
totp account list
```
**Observação**: A **senha mestra** será solicitada antes de exibir a lista de contas.

#### ➤ Remover uma conta
```sh
totp account delete -n <nome>
```
**Observação**: A **senha mestra** será solicitada antes da remoção da conta.

Exemplo:
```sh
totp account delete -n github
```

#### ➤ Renomear uma conta
```sh
totp account rename -o <nome_atual> -n <novo_nome>
```
**Observação**: A **senha mestra** será solicitada antes da remoção da conta.

Exemplo:
```sh
totp account rename -o gitlab -n github
```

---

### 📌 Geração e Cópia de Códigos (`code`)
#### ➤ Gerar um código TOTP
```sh
totp code generate -n <nome>
```
**Observação**: A **senha mestra** será solicitada antes de gerar o código.

Exemplo:
```sh
totp code generate -n github
```

#### ➤ Copiar um código para a área de transferência
```sh
totp code copy -n <nome>
```
**Observação**: A **senha mestra** será solicitada antes de copiar o código.

Exemplo:
```sh
totp code copy -n github
```

#### ➤ Listar códigos TOTP em tempo real
```sh
totp code list
```
Com opções de ordenação:
```sh
totp code list --sort=name
totp code list --sort=created
```
**Observação**: A **senha mestra** será solicitada antes da exibição dos códigos.

---

### 📌 Outras Opções e Configurações
#### ➤ Exibir a versão do TermOTP
```sh
totp version
```
