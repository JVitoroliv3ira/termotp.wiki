# 🔐 Segurança no TermOTP

O **TermOTP** utiliza **criptografia AES-256** para proteger os dados, combinada com a derivação de chave usando o algoritmo **argon2**. A senha mestra fornecida pelo usuário é usada para criptografar e descriptografar os secrets de cada conta de autenticação TOTP.

### 🔑 Como a criptografia funciona?

#### **1. Derivação da chave (argon2)**
Quando o usuário define a senha mestra, ela é usada para derivar uma chave de criptografia utilizando o algoritmo **argon2**. Esse algoritmo é altamente seguro e adequado para proteger senhas de maneira eficiente contra ataques de força bruta.

#### **2. Criptografia (AES-256-GCM)**
O TermOTP utiliza o algoritmo **AES-256-GCM** para criptografar os dados. Esse modo de operação é seguro e fornece tanto **confidencialidade** quanto **integridade dos dados**.

#### **3. Descriptografia**
Durante a operação de **descriptografar**, o TermOTP utiliza a mesma senha mestra fornecida pelo usuário para derivar a chave de criptografia. O **nonce** é extraído do início do dado criptografado e utilizado para verificar a autenticidade do conteúdo.

Se a senha mestra estiver incorreta ou se o arquivo criptografado for corrompido, o processo de descriptografia falhará, garantindo que os dados nunca sejam acessados de forma não autorizada.

### ⚠️ Aviso sobre a senha mestra
- **A senha mestra** usada para criptografar e descriptografar os secrets é **fundamental para acessar os dados**. Se a senha for esquecida, **não será possível recuperar os secrets**.
- O TermOTP não guarda a senha mestra; ela é usada **localmente** para gerar a chave de criptografia e proteger os dados.
- **Nunca compartilhe sua senha mestra**, pois ela garante a segurança do seu armazenamento de códigos TOTP.

### 🔒 Como os dados são armazenados?
- Os **secrets** das contas são criptografados utilizando a **senha mestra** do usuário e armazenados em um arquivo criptografado localmente.
- Durante o processo de **adicionar**, **remover** ou **listar** contas, o TermOTP solicita a senha mestra para garantir a integridade e segurança dos dados.

### 💡 Sugestão de Backup Seguro
Para garantir a segurança dos seus dados criptografados, **não armazene o arquivo `secrets.enc` no GitHub** ou em qualquer repositório online, mesmo privado. Em vez disso, use **backup local** criptografado ou serviços de nuvem com **criptografia de ponta a ponta**. Ferramentas como **VeraCrypt** ou **Cryptomator** podem ser usadas para criptografar seus backups de maneira segura.

### 💡 Benefícios dessa abordagem
- **Segurança local**: Os dados são mantidos localmente no seu dispositivo e protegidos com criptografia de alto nível (AES-256).
- **Privacidade**: Como os secrets são criptografados, apenas o usuário com a senha mestra pode acessá-los.
- **Resistência a ataques de força bruta**: O uso de **argon2** torna a senha mestra mais resistente a tentativas de quebra através de ataques de força bruta.

### 🚨 O que pode acontecer sem a senha mestra?
- **Perda de acesso aos dados**: Se a senha mestra for perdida, **não será possível acessar** ou **recuperar os secrets** criptografados.
- **Falhas de segurança**: Se um atacante tiver acesso à sua senha mestra, ele pode descriptografar os dados e obter os secrets de suas contas.

---

🔗 Para mais detalhes, acesse o [Repositório no GitHub](https://github.com/JVitoroliv3ira/termotp).
