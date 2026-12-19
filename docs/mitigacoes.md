# Guia de Mitigação e Hardening

Este documento complementa o [README principal](../README.md) com medidas práticas de defesa aplicáveis aos cenários simulados no laboratório.

---

## 1. Controles Gerais de Autenticação

- **Política de senhas fortes:** exigir comprimento mínimo (12+ caracteres ou *passphrases*), rejeitar senhas vazadas/comuns e impedir reutilização entre sistemas.
- **Autenticação Multifator (MFA):** principal barreira contra comprometimento de contas mesmo quando uma senha é descoberta ou reutilizada.
- **Rate Limiting e bloqueio progressivo:** limitar tentativas de autenticação por IP e por conta, usando atrasos exponenciais (*backoff*) e alertas antes de bloqueios definitivos (evitando negação de serviço por bloqueio em massa).
- **Monitoramento e resposta:** centralizar logs de autenticação em um SIEM, criar alertas para picos de falhas (inclusive padrões de *password spraying*: várias contas falhando a partir da mesma origem ou no mesmo intervalo) e acionar bloqueio automático.
- **Princípio do menor privilégio:** contas de serviço e usuários comuns não devem possuir privilégios administrativos desnecessários.

---

## 2. Hardening de FTP

- **Desativar FTP em texto claro** sempre que possível e migrar para **SFTP** (sobre SSH) ou **FTPS** (TLS).
- **Desabilitar login anônimo** se não for estritamente necessário.
- **Restringir acesso na rede:** permitir conexão apenas a partir de sub-redes confiáveis ou via VPN.
- **Proteção contra força bruta:** configurar **Fail2ban** ou regras de firewall para banir temporariamente IPs com excesso de tentativas falhas.
- **Exemplo conceitual de jail do Fail2ban (`/etc/fail2ban/jail.local`):**

  ```ini
  [vsftpd]
  enabled  = true
  port     = ftp,ftp-data,ftps,ftps-data
  maxretry = 5
  findtime = 10m
  bantime  = 1h
  ```

---

## 3. Hardening de Formulários Web (referência DVWA)

- **Usar `POST` em vez de `GET`** para envio de credenciais, evitando que senhas fiquem expostas em URLs, histórico do navegador e logs de proxy/servidor.
- **Exigir HTTPS (TLS)** em todas as páginas de login e sessão.
- **Cookies seguros:** configurar atributos `HttpOnly`, `Secure` e `SameSite` nos cookies de sessão (ex.: `PHPSESSID`).
- **Mensagens de erro genéricas:** não revelar se o usuário existe ou não (ex.: usar sempre *"Usuário ou senha inválidos"*).
- **Proteção contra automação:** aplicar *rate limiting* no backend (e/ou WAF), tokens anti-CSRF e desafio CAPTCHA após falhas consecutivas.
- **Atraso controlado na verificação:** adicionar validação com tempo constante e algoritmos de hash resistentes a força bruta (**Argon2id**, **bcrypt** ou **scrypt**).

---

## 4. Hardening de SMB

- **Desativar protocolos legados** (SMBv1) e exigir **SMBv3** com criptografia quando suportado.
- **Bloquear enumeração anônima (*null sessions*):** no Samba (`smb.conf`), restringir `restrict anonymous = 2` e evitar `guest ok = yes` em compartilhamentos sensíveis.
- **Ativar SMB Signing** para mitigar ataques de *relay* e adulteração em trânsito.
- **Segmentação de rede:** nunca expor as portas **139** e **445** para a internet; limitar o acesso entre estações e servidores apenas ao necessário.
- **Detecção de *password spraying*:** correlacionar falhas de logon em múltiplas contas no mesmo intervalo de tempo e monitorar contas privilegiadas.
- **Revisão periódica:** auditar contas inativas, usuários padrão e permissões de compartilhamentos regularmente.
