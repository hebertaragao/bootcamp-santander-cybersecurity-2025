# Configuração do Ambiente VirtualBox com Rede Host-Only

## Visão Geral

Este documento descreve o passo a passo para configurar duas máquinas virtuais (Kali Linux e Metasploitable 2) no VirtualBox com uma rede **host-only**, criando um ambiente isolado e seguro para simulação de ataques de força bruta.

## Por que Usar Rede Host-Only?

A rede **host-only** é a configuração mais segura para testes de penetração em ambiente controlado, pois:

- **Isolamento de Rede**: As VMs só podem se comunicar entre si e com a máquina host, sem acesso à rede externa.
- **Segurança**: Evita que ataques acidentais afetem a rede corporativa ou a internet.
- **Controle Total**: Você tem controle completo sobre o tráfego de rede dentro do ambiente de teste.

## Pré-requisitos

- VirtualBox instalado (versão 6.0 ou superior)
- Imagens ISO/OVA do Kali Linux e Metasploitable 2 baixadas
- Mínimo 4 GB de RAM disponível (2 GB por VM)
- Mínimo 20 GB de espaço em disco

## Passo 1: Criar a Rede Host-Only no VirtualBox

### Windows/Linux/macOS

1. Abra o **VirtualBox Manager**.
2. Vá para **File** → **Preferences** (ou **VirtualBox** → **Preferences** no macOS).
3. Selecione **Network** na barra lateral esquerda.
4. Clique no botão **+** (adicionar nova rede host-only).
5. Uma nova rede será criada com o nome padrão (ex: `vboxnet0`).
6. Clique em **Edit** para configurar:
   - **Adapter**: Configure o IPv4 como `192.168.56.1` com máscara `255.255.255.0`
   - **DHCP Server**: Ative e configure o intervalo de `192.168.56.100` a `192.168.56.254`
7. Clique em **OK** para salvar.

## Passo 2: Configurar a Máquina Virtual Kali Linux

1. **Criar Nova VM**:
   - Clique em **New** no VirtualBox Manager
   - Nome: `Kali-Linux`
   - Tipo: `Linux`
   - Versão: `Debian (64-bit)`
   - RAM: `2048 MB` (ou mais, conforme disponível)
   - Disco: `20 GB` (dinâmico)

2. **Configurar Adaptador de Rede**:
   - Clique com botão direito na VM → **Settings**
   - Vá para **Network**
   - **Adapter 1**:
     - Attached to: `Host-only Adapter`
     - Name: `vboxnet0` (ou a rede criada)
   - Clique em **OK**

3. **Instalar Kali Linux**:
   - Inicie a VM e siga o assistente de instalação
   - Após a instalação, verifique a configuração de rede com:
     ```bash
     ip addr show
     ```
   - Anote o endereço IP atribuído (ex: `192.168.56.101`)

## Passo 3: Configurar a Máquina Virtual Metasploitable 2

1. **Importar a VM**:
   - Clique em **File** → **Import Appliance**
   - Selecione o arquivo OVA do Metasploitable 2
   - Configure a RAM como `512 MB` ou `1024 MB`
   - Clique em **Import**

2. **Configurar Adaptador de Rede**:
   - Clique com botão direito na VM → **Settings**
   - Vá para **Network**
   - **Adapter 1**:
     - Attached to: `Host-only Adapter`
     - Name: `vboxnet0` (mesma rede do Kali)
   - Clique em **OK**

3. **Iniciar a VM**:
   - Inicie o Metasploitable 2
   - Faça login com as credenciais padrão:
     - Usuário: `msfadmin`
     - Senha: `msfadmin`
   - Verifique o IP com:
     ```bash
     ifconfig
     ```
   - Anote o endereço IP atribuído (ex: `192.168.56.102`)

## Passo 4: Validar a Conectividade de Rede

### Do Kali Linux para Metasploitable 2

1. Abra um terminal no Kali Linux
2. Teste a conectividade com ping:
   ```bash
   ping 192.168.56.102
   ```
3. Verifique os serviços abertos com nmap:
   ```bash
   nmap -sV 192.168.56.102
   ```

### Esperado

Você deve ver uma resposta positiva do ping e uma lista de serviços abertos no Metasploitable 2, como:

- **FTP** (porta 21)
- **SSH** (porta 22)
- **Telnet** (porta 23)
- **SMTP** (porta 25)
- **HTTP** (porta 80)
- **SMB** (portas 139, 445)
- **MySQL** (porta 3306)

## Passo 5: Configurar DVWA (Damn Vulnerable Web Application)

O Metasploitable 2 já vem com DVWA pré-instalado. Para acessá-lo:

1. No Kali Linux, abra um navegador web
2. Acesse: `http://192.168.56.102/dvwa/`
3. Faça login com as credenciais padrão:
   - Usuário: `admin`
   - Senha: `password`

## Troubleshooting

### Problema: As VMs não conseguem se comunicar

**Solução**:
- Verifique se ambas as VMs estão usando a mesma rede host-only (`vboxnet0`)
- Reinicie o adaptador de rede dentro das VMs com:
  ```bash
  sudo systemctl restart networking
  ```
- Verifique o firewall do Kali Linux:
  ```bash
  sudo ufw status
  ```

### Problema: Não há conectividade com a internet

**Solução**:
- A rede host-only **não fornece** acesso à internet por design
- Se precisar de acesso à internet, adicione um segundo adaptador (NAT) à VM do Kali Linux
- Mantenha o adaptador host-only para comunicação com Metasploitable 2

## Conclusão

Com essa configuração, você terá um ambiente seguro e isolado para praticar testes de penetração com força bruta, sem risco de afetar sistemas externos. Prossiga para a próxima etapa: configurar e executar os ataques com Medusa.
