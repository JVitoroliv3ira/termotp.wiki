## **📥 Instalação**
A versão mais recente do **TermOTP** está disponível em **[Releases](https://github.com/JVitoroliv3ira/termotp/releases/latest)**.

### **🔹 Linux**
**⚠️ Importante:** Para instalar corretamente, os seguintes comandos devem ser executados no terminal:

```sh
# Remover versão antiga (se existir)
sudo rm -f /usr/local/bin/totp

# Baixar a nova versão do TermOTP
wget https://github.com/JVitoroliv3ira/termotp/releases/latest/download/totp-linux-amd64 -O totp

# Dar permissão de execução ao binário
chmod +x totp

# Mover o executável para um local acessível globalmente (precisa de sudo)
sudo mv totp /usr/local/bin/
```
**Agora você pode executar `totp` de qualquer lugar no terminal!** 🚀

### **🔹 Windows**
**⚠️ Importante:** Para instalar, execute o PowerShell como **Administrador** antes de rodar os comandos abaixo!

```powershell
# Remover versão antiga, se existir
Remove-Item "C:\Program Files\TermOTP\totp.exe" -ErrorAction SilentlyContinue

# Criar diretório de instalação (caso ainda não exista)
mkdir "C:\Program Files\TermOTP" -ErrorAction SilentlyContinue

# Baixar a nova versão do TermOTP
Invoke-WebRequest -Uri "https://github.com/JVitoroliv3ira/termotp/releases/latest/download/totp-windows-amd64.exe" -OutFile "C:\Program Files\TermOTP\totp.exe"

# Adicionar TOTP ao PATH do sistema
[System.Environment]::SetEnvironmentVariable("Path", $Env:Path + ";C:\Program Files\TermOTP", [System.EnvironmentVariableTarget]::Machine)
```

**Agora reinicie o terminal e rode `totp` de qualquer lugar!** 🎉