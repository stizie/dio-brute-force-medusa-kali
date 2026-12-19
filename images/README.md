# Capturas de Tela (`/images`)

## Evidências já adicionadas

| Arquivo | Descrição |
| :--- | :--- |
| `01-ping-conectividade.png` | Teste de conectividade `ping -c 3 192.168.56.101` (3 recebidos, 0% perda) |
| `02-nmap-recon.png` | Varredura `nmap -sV -p 21,22,80,445,139 192.168.56.101` identificando FTP, SSH, HTTP e SMB |
| `03-ftp-medusa.jpg` | Criação de `users.txt` e `pass.txt` + execução do Medusa (`-M ftp -t 6`) encontrando `msfadmin:msfadmin` |
| `04-ftp-login.png` | Validação manual de acesso via `ftp 192.168.56.101` (`230 Login successful.`) |

## Evidências opcionais (para completar o portfólio)

| Nome sugerido | O que capturar |
| :--- | :--- |
| `05-dvwa-medusa.png` | Execução do Medusa no módulo `web-form` + login validado no DVWA |
| `06-smb-enumeracao.png` | Saída do `enum4linux -U` ou `smbclient -L` |
| `07-smb-spraying.png` | Execução do Medusa no módulo `smbnt` + validação de acesso |

> **Dica de privacidade:** Antes de publicar, confira se os prints não exibem dados pessoais ou tokens de sessões reais fora do laboratório.
