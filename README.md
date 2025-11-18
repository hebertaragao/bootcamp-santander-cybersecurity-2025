# 🛡️ Laboratório de Segurança: Força Bruta com Kali Linux e Medusa

## Desafio DIO: Construindo um Perfil de Destaque em Segurança Ofensiva

Este projeto documenta a implementação de um laboratório de segurança para simular ataques de força bruta em um ambiente controlado, utilizando **Kali Linux**, a ferramenta **Medusa** e ambientes vulneráveis como **Metasploitable 2** e **DVWA (Damn Vulnerable Web Application)**. O objetivo principal é demonstrar a compreensão dos mecanismos de ataque e, mais importante, propor medidas de mitigação eficazes.

---

## 🎯 Objetivos de Aprendizagem

Ao concluir este laboratório, os seguintes objetivos foram alcançados:

1.  **Compreender ataques de força bruta** em diferentes serviços (FTP, Web, SMB).
2.  **Utilizar o Kali Linux e o Medusa** para auditoria de segurança em ambiente controlado.
3.  **Documentar processos técnicos** de forma clara e estruturada.
4.  **Reconhecer vulnerabilidades comuns** e propor medidas de mitigação.
5.  **Utilizar o GitHub** como portfólio técnico para compartilhar documentação e evidências.

---

## ⚙️ Configuração do Ambiente de Simulação

Para garantir um ambiente seguro e isolado, foram utilizadas duas Máquinas Virtuais (VMs) no VirtualBox, conectadas por uma rede **Host-Only**.

| VM | Sistema Operacional | Função | Credenciais Padrão | Endereço IP (Exemplo) |
| :--- | :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Execução dos ataques com Medusa | `kali:kali` | `192.168.56.101` |
| **Alvo** | Metasploitable 2 | Ambiente vulnerável (FTP, SMB, DVWA) | `msfadmin:msfadmin` | `192.168.56.102` |

### Detalhes da Configuração de Rede

A rede **Host-Only** (`vboxnet0`) foi configurada com o range `192.168.56.0/24`, garantindo que o tráfego de ataque ficasse restrito ao laboratório, sem risco de afetar a rede externa.

> 📝 **Para um guia detalhado de configuração do VirtualBox e da rede Host-Only, consulte:**
> [documentation/SETUP_VIRTUALBOX.md](documentation/SETUP_VIRTUALBOX.md)

### Wordlists Utilizadas

Foram criadas wordlists simples para simular um ataque de dicionário, focando em nomes de usuários e senhas comuns.

| Arquivo | Conteúdo | Entradas |
| :--- | :--- | :--- |
| `wordlists/usernames.txt` | Nomes de usuários comuns (admin, root, msfadmin, etc.) | 46 |
| `wordlists/passwords.txt` | Senhas fracas e comuns (password, 123456, toor, etc.) | 37 |

---

## 💥 Execução dos Ataques de Força Bruta

A ferramenta **Medusa** foi utilizada para os ataques em serviços de rede (FTP e SMB), e um script em **Python** foi desenvolvido para o ataque em formulário web (DVWA), demonstrando a flexibilidade na escolha de ferramentas.

### 1. Ataque de Força Bruta em FTP (Porta 21)

O serviço FTP no Metasploitable 2 não possui mecanismos de *rate limiting* ou bloqueio de conta, tornando-o extremamente vulnerável.

| Detalhe | Valor |
| :--- | :--- |
| **Ferramenta** | Medusa |
| **Módulo** | `ftp` |
| **Comando** | `medusa -h 192.168.56.102 -U wordlists/usernames.txt -P wordlists/passwords.txt -M ftp -f` |
| **Resultado** | Credencial encontrada: `msfadmin:msfadmin` |

### 2. Ataque de Força Bruta em SMB (Porta 445)

O serviço SMB (Samba) também é suscetível, especialmente por permitir a enumeração de usuários e não impor restrições de tentativas.

| Detalhe | Valor |
| :--- | :--- |
| **Ferramenta** | Medusa |
| **Módulo** | `smbnt` |
| **Comando** | `medusa -h 192.168.56.102 -U wordlists/usernames.txt -P wordlists/passwords.txt -M smbnt -f` |
| **Resultado** | Credencial encontrada: `msfadmin:msfadmin` |

### 3. Ataque de Força Bruta em Formulário Web (DVWA)

O DVWA, configurado no nível de segurança baixo, não utiliza CAPTCHA ou *rate limiting*, permitindo que o script Python automatize milhares de tentativas de login.

| Detalhe | Valor |
| :--- | :--- |
| **Ferramenta** | Script Python (`brute_force_dvwa.py`) |
| **Alvo** | `http://192.168.56.102/dvwa/login.php` |
| **Comando** | `python3 scripts/brute_force_dvwa.py http://192.168.56.102/dvwa/` |
| **Resultado** | Credencial encontrada: `admin:password` |

> 📄 **Os comandos completos e os logs de sucesso simulados estão detalhados em:**
> [documentation/SIMULATED_ATTACK_LOG.md](documentation/SIMULATED_ATTACK_LOG.md)

---

## 💡 Análise e Recomendações de Mitigação

A causa raiz do sucesso dos ataques é a combinação de **senhas fracas/padrão** e a **ausência de controles de segurança** nos serviços. A mitigação deve ser implementada em camadas.

### Sumário das Vulnerabilidades Encontradas

| Serviço | Vulnerabilidade Principal |
| :--- | :--- |
| **FTP** | Ausência de *Rate Limiting* e uso de credenciais padrão. |
| **SMB** | Ausência de *Rate Limiting* e possibilidade de enumeração de usuários. |
| **DVWA** | Ausência de CAPTCHA, *Rate Limiting* e bloqueio de conta. |

### Recomendações de Mitigação por Serviço

| Serviço | Medida de Mitigação Essencial | Medida de Mitigação Avançada |
| :--- | :--- | :--- |
| **FTP** | Implementar **Fail2Ban** para bloquear IPs maliciosos. | Desabilitar FTP e migrar para **SFTP (SSH)**. |
| **SMB** | Desabilitar o protocolo **SMBv1** e restringir acesso via Firewall. | Implementar autenticação **Kerberos** e monitorar logs de acesso. |
| **Web (DVWA)** | Implementar **CAPTCHA** e **Bloqueio de Conta** após 3-5 tentativas. | Usar **Autenticação Multifator (MFA)** e *Rate Limiting* no *backend*. |

### Boas Práticas Gerais

1.  **Política de Senhas Fortes**: Impor senhas com no mínimo 14 caracteres, complexidade mista e expiração periódica.
2.  **Princípio do Menor Privilégio**: Utilizar contas de serviço com permissões mínimas e remover contas padrão.
3.  **Monitoramento Contínuo**: Utilizar ferramentas de SIEM (Security Information and Event Management) para analisar logs e detectar padrões de ataque.

> 📖 **Para uma análise aprofundada das vulnerabilidades e um guia completo de mitigação, consulte:**
> [documentation/VULNERABILITIES_AND_MITIGATION.md](documentation/VULNERABILITIES_AND_MITIGATION.md)

---

## 📂 Estrutura do Repositório

```
.
├── documentation/
│   ├── MEDUSA_GUIDE.md               # Guia de uso da ferramenta Medusa
│   ├── SETUP_VIRTUALBOX.md           # Passo a passo para configurar VMs e rede Host-Only
│   ├── SIMULATED_ATTACK_LOG.md       # Logs simulados dos ataques (comandos e resultados)
│   └── VULNERABILITIES_AND_MITIGATION.md # Análise de vulnerabilidades e recomendações
├── scripts/
│   ├── brute_force_dvwa.py           # Script Python para ataque em formulário web
│   ├── brute_force_ftp.sh            # Script Shell para ataque FTP com Medusa
│   └── brute_force_smb.sh            # Script Shell para ataque SMB com Medusa
├── wordlists/
│   ├── passwords.txt                 # Wordlist de senhas simples
│   └── usernames.txt                 # Wordlist de usuários comuns
└── README.md                         # Documentação principal do projeto (este arquivo)
```

---

## 🚀 Conclusão

Este projeto demonstrou a facilidade com que ataques de força bruta podem ser executados contra sistemas desprotegidos. A verdadeira lição, no entanto, reside na capacidade de **documentar** o processo e, crucialmente, de **propor soluções** de segurança robustas. A prática em ambientes controlados é fundamental para o desenvolvimento de uma mentalidade de segurança proativa.

---

## 🔗 Referências

- [1] Kali Linux – Site Oficial
- [2] DVWA – Damn Vulnerable Web Application
- [3] Medusa – Documentação Oficial
- [4] Metasploitable 2 Exploitability Guide (Rapid7)
- [5] OWASP Brute Force Attack Prevention Cheat Sheet
