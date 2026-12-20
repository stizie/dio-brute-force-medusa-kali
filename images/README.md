# Capturas de Tela (`/images`)

## Evidências já adicionadas

| Arquivo | Descrição |
| :--- | :--- |
| `01-ping-conectividade.png` | Teste de conectividade `ping -c 3 192.168.56.101` (3 recebidos, 0% perda) |
| `02-nmap-recon.png` | Varredura `nmap -sV -p 21,22,80,445,139 192.168.56.101` identificando FTP, SSH, HTTP e SMB |
| `03-ftp-medusa.jpg` | Criação de `users.txt` e `pass.txt` + execução do Medusa (`-M ftp -t 6`) encontrando `msfadmin:msfadmin` |
| `04-ftp-login.png` | Validação manual de acesso via `ftp 192.168.56.101` (`230 Login successful.`) |
| `05-dvwa-inspect.png` | Inspeção dos parâmetros da requisição de login no DVWA via DevTools (`Network` → `login.php`) |
| `06-dvwa-login-failed.png` | Mensagem de erro `Login failed` exibida no formulário do DVWA |
| `07-dvwa-medusa.jpg` | Execução do Medusa no módulo HTTP (`-M http -t 6`) contra o login do DVWA |
| `08-dvwa-login.png` | Validação manual de acesso ao painel do DVWA (`You have logged in as 'admin'`) |
| `09-smb-enumeracao.png` | Saída do `enum4linux` listando 35 usuários SMB no formato `user:[nome] rid:[hex]` (incluindo `root`, `msfadmin`, `user` e `service`) |
| `10-smb-spraying.png` | Resultado do Medusa (`smbnt`) retornando `ACCOUNT FOUND` para `msfadmin:msfadmin` (`ADMIN$ - Access Allowed`) |
