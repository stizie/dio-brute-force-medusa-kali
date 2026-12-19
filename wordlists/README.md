# Wordlists de Laboratório

Esta pasta contém listas **simples e didáticas** utilizadas no laboratório controlado com **Metasploitable 2** (`192.168.56.101`) e **DVWA**.

| Arquivo | Conteúdo / Descrição | Uso principal |
| :--- | :--- | :--- |
| `users.txt` | `user`, `msfadmin`, `admin`, `root` | Testes em FTP e SMB |
| `pass.txt` | `123456`, `password`, `qwerty`, `msfadmin` | Força bruta em FTP e DVWA |
| `spray_passwords.txt` | Lista curta de senhas comuns para evitar bloqueio de contas | *Password spraying* em SMB |

### Como os arquivos foram gerados no Kali Linux

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

> **Aviso:** Nunca utilize wordlists para testar sistemas sem autorização explícita.
