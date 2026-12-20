# Wordlists de Laboratório

Esta pasta contém listas **simples e didáticas** utilizadas no laboratório controlado com **Metasploitable 2** (`192.168.56.101`) e **DVWA**.

| Arquivo | Conteúdo / Descrição | Uso principal |
| :--- | :--- | :--- |
| `users.txt` | `user`, `msfadmin`, `admin`, `root` | Força bruta em FTP e DVWA |
| `pass.txt` | `123456`, `password`, `qwerty`, `msfadmin` | Força bruta em FTP e DVWA |
| `smb_users.txt` | Contas extraídas da enumeração do `enum4linux` | *Password spraying* em SMB |
| `senhas_spray.txt` | Lista curta de senhas comuns para evitar bloqueio de contas | *Password spraying* em SMB |

### Como os arquivos foram gerados no Kali Linux

Listas de FTP e DVWA:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

Para o cenário de SMB, `smb_users.txt` foi montado com os 35 usuários retornados pelo `enum4linux`, e `senhas_spray.txt` foi criado com uma lista curta de senhas comuns.
