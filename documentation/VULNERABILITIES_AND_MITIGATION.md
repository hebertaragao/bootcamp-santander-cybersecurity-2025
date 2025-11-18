# Vulnerabilidades de Força Bruta e Medidas de Mitigação

## Visão Geral

Os ataques de força bruta exploram a fraqueza de senhas simples e a falta de proteção contra tentativas repetidas de autenticação. Este documento descreve as vulnerabilidades encontradas nos serviços testados e as medidas de mitigação recomendadas.

## 1. Ataques de Força Bruta em FTP

### Vulnerabilidade

O **FTP (File Transfer Protocol)** é particularmente vulnerável a ataques de força bruta porque:

- **Sem Rate Limiting**: O servidor FTP não limita o número de tentativas de login por unidade de tempo
- **Sem Bloqueio de Conta**: Não há mecanismo para bloquear contas após múltiplas tentativas falhas
- **Sem Criptografia**: As credenciais são transmitidas em texto plano (não criptografado)
- **Sem Logging Adequado**: Muitos servidores FTP não registram adequadamente as tentativas de login falhas

### Exemplos de Vulnerabilidade

```
Servidor FTP padrão do Metasploitable 2:
- Serviço: vsftpd (Very Secure FTP Daemon)
- Usuário padrão: msfadmin
- Senha padrão: msfadmin
- Sem proteção contra força bruta
```

### Medidas de Mitigação

#### 1. Implementar Rate Limiting

Limitar o número de tentativas de login por IP/usuário:

```bash
# Exemplo com iptables (Linux)
iptables -A INPUT -p tcp --dport 21 -m limit --limit 5/minute --limit-burst 10 -j ACCEPT
iptables -A INPUT -p tcp --dport 21 -j DROP
```

#### 2. Usar SSH em vez de FTP

O **SFTP (SSH File Transfer Protocol)** é muito mais seguro:

```bash
# Desabilitar FTP
sudo systemctl disable vsftpd
sudo systemctl stop vsftpd

# Habilitar SSH/SFTP
sudo systemctl enable ssh
sudo systemctl start ssh
```

#### 3. Implementar Fail2Ban

Ferramenta que bloqueia IPs após múltiplas tentativas falhas:

```bash
# Instalação
sudo apt-get install fail2ban

# Configuração para FTP
sudo nano /etc/fail2ban/jail.local
```

Adicione:
```ini
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
findtime = 600
bantime = 3600

[vsftpd-iptables]
enabled = true
port = ftp
filter = vsftpd
logpath = /var/log/vsftpd.log
maxretry = 5
findtime = 600
bantime = 3600
```

#### 4. Usar Senhas Fortes

Implementar políticas de senhas:

```bash
# Instalação do PAM password quality
sudo apt-get install libpam-pwquality

# Configuração
sudo nano /etc/security/pwquality.conf
```

Parâmetros recomendados:
```
minlen = 14              # Mínimo 14 caracteres
dcredit = -1            # Pelo menos 1 dígito
ucredit = -1            # Pelo menos 1 letra maiúscula
lcredit = -1            # Pelo menos 1 letra minúscula
ocredit = -1            # Pelo menos 1 caractere especial
```

#### 5. Monitoramento e Logging

Registrar todas as tentativas de login:

```bash
# Verificar logs de FTP
tail -f /var/log/vsftpd.log

# Analisar tentativas falhas
grep "FAIL" /var/log/vsftpd.log | wc -l
```

## 2. Ataques de Força Bruta em Aplicações Web (DVWA)

### Vulnerabilidade

O **DVWA** é propositalmente vulnerável para fins educacionais:

- **Sem CAPTCHA**: Não há proteção contra bots
- **Sem Rate Limiting**: Sem limite de tentativas por IP
- **Sem Bloqueio de Conta**: Contas não são bloqueadas após falhas
- **Senhas Fracas**: Credenciais padrão são simples

### Exemplos de Vulnerabilidade

```
DVWA padrão:
- Usuário: admin
- Senha: password
- Sem proteção contra força bruta
- Sem HTTPS
```

### Medidas de Mitigação

#### 1. Implementar CAPTCHA

Usar Google reCAPTCHA ou similar:

```html
<!-- Exemplo com reCAPTCHA v3 -->
<script src="https://www.google.com/recaptcha/api.js?render=YOUR_SITE_KEY"></script>
<script>
grecaptcha.ready(function() {
    grecaptcha.execute('YOUR_SITE_KEY', {action: 'login'}).then(function(token) {
        // Enviar token com o formulário
    });
});
</script>
```

#### 2. Implementar Rate Limiting no Backend

```python
# Exemplo com Flask
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app=app,
    key_func=get_remote_address,
    default_limits=["200 per day", "50 per hour"]
)

@app.route('/login', methods=['POST'])
@limiter.limit("5 per minute")
def login():
    # Lógica de login
    pass
```

#### 3. Implementar Bloqueio de Conta

```python
# Exemplo: Bloquear após 5 tentativas falhas
def login_attempt(username, password):
    user = User.query.filter_by(username=username).first()
    
    if user.failed_attempts >= 5:
        user.locked = True
        db.session.commit()
        return "Conta bloqueada. Contate o administrador."
    
    if check_password(user.password, password):
        user.failed_attempts = 0
        db.session.commit()
        return "Login bem-sucedido"
    else:
        user.failed_attempts += 1
        db.session.commit()
        return "Credenciais inválidas"
```

#### 4. Usar HTTPS

Criptografar a transmissão de credenciais:

```bash
# Gerar certificado auto-assinado
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365

# Configurar no servidor web
# Apache
SSLEngine on
SSLCertificateFile /path/to/cert.pem
SSLCertificateKeyFile /path/to/key.pem
```

#### 5. Implementar MFA (Autenticação Multifator)

```python
# Exemplo com TOTP (Time-based One-Time Password)
import pyotp

# Gerar secret para o usuário
secret = pyotp.random_base32()
user.mfa_secret = secret

# Validar código TOTP
totp = pyotp.TOTP(user.mfa_secret)
if totp.verify(user_provided_code):
    # Login bem-sucedido
    pass
```

#### 6. Logging e Monitoramento

```python
# Registrar tentativas de login
import logging

logging.basicConfig(filename='login_attempts.log', level=logging.INFO)

def login_attempt(username, password, success):
    logging.info(f"{datetime.now()} | {username} | {success}")
```

## 3. Ataques de Força Bruta em SMB

### Vulnerabilidade

O **SMB (Server Message Block)** é usado para compartilhamento de arquivos e impressoras:

- **Sem Proteção Padrão**: SMB não tem proteção nativa contra força bruta
- **Enumeração de Usuários**: É possível enumerar usuários sem autenticação
- **Senhas Fracas**: Muitos ambientes usam senhas simples
- **Sem Criptografia**: SMBv1 não criptografa credenciais adequadamente

### Exemplos de Vulnerabilidade

```
Metasploitable 2 SMB:
- Usuários enumeráveis
- Senhas padrão
- SMBv1 habilitado (vulnerável a EternalBlue)
```

### Medidas de Mitigação

#### 1. Desabilitar SMBv1

```bash
# No servidor (Linux/Samba)
sudo nano /etc/samba/smb.conf

# Adicione:
[global]
    min protocol = SMB2
    max protocol = SMB3
```

#### 2. Implementar Autenticação Forte

```bash
# Usar Kerberos em vez de NTLM
# Configurar no Active Directory ou Samba
```

#### 3. Restringir Acesso com Firewall

```bash
# Bloquear SMB de IPs não autorizados
sudo ufw deny from any to any port 139,445
sudo ufw allow from 192.168.56.0/24 to any port 139,445
```

#### 4. Monitorar Tentativas de Acesso

```bash
# Verificar logs de Samba
tail -f /var/log/samba/log.smbd

# Procurar por tentativas falhas
grep "authentication failed" /var/log/samba/log.smbd
```

#### 5. Usar Senhas Fortes e Políticas de Senha

```bash
# Configurar política de senha no Samba
sudo samba-tool domain passwordsettings set --complexity=on
sudo samba-tool domain passwordsettings set --min-pwd-length=14
```

## 4. Boas Práticas Gerais de Segurança

### 1. Princípio do Menor Privilégio

- Criar contas com permissões mínimas necessárias
- Remover contas padrão ou desabilitá-las
- Usar contas de serviço com senhas fortes

### 2. Auditoria e Logging

- Registrar todas as tentativas de autenticação
- Monitorar padrões anormais
- Revisar logs regularmente

### 3. Segurança Física

- Proteger servidores contra acesso físico não autorizado
- Usar criptografia de disco

### 4. Atualizações e Patches

- Manter sistemas operacionais atualizados
- Aplicar patches de segurança regularmente
- Usar versões suportadas de software

### 5. Educação e Conscientização

- Treinar usuários sobre senhas fortes
- Ensinar sobre phishing e engenharia social
- Promover cultura de segurança

## 5. Ferramentas de Defesa

| Ferramenta | Função | Instalação |
|-----------|--------|-----------|
| **Fail2Ban** | Bloqueio automático de IPs | `apt-get install fail2ban` |
| **ModSecurity** | WAF para aplicações web | `apt-get install libapache2-mod-security2` |
| **Snort/Suricata** | IDS/IPS | `apt-get install suricata` |
| **OSSEC** | Monitoramento de integridade | `apt-get install ossec-hids` |
| **Tripwire** | Detecção de alterações | `apt-get install tripwire` |

## Conclusão

A defesa contra ataques de força bruta requer uma abordagem em camadas, combinando:

1. **Proteção Técnica**: Rate limiting, CAPTCHA, MFA
2. **Detecção**: Logging, monitoramento, alertas
3. **Resposta**: Bloqueio de IPs, bloqueio de contas
4. **Prevenção**: Senhas fortes, educação, atualizações

Implementar essas medidas reduz significativamente o risco de ataques bem-sucedidos.
