# 🔐 Auditoria de Autenticação e Resiliência com Medusa em Ambiente Controlado

> **⚠️ Aviso Ético e Educacional:** Todos os testes e comandos documentados neste repositório foram executados exclusivamente em ambiente de laboratório local e isolado (máquina virtual própria no VirtualBox), com finalidade estritamente educacional para o desafio de projeto do **Bootcamp Santander Cibersegurança (DIO)**. Nunca execute testes de varredura ou auditoria de credenciais em redes ou sistemas sem autorização prévia e formal.

---

## 🎯 Objetivo do Projeto

Simular, documentar e analisar testes automatizados de tentativa de autenticação (força bruta controlada) utilizando **Nmap** e **Medusa**, comparando o comportamento de um serviço legado exposto sem proteção contra múltiplas tentativas (**FTP / `vsftpd`**) com um serviço moderno com proteções nativas de mitigação (**`OpenSSH 10.2p1`**), além de realizar a investigação dos rastros sob a ótica de **Blue Team / SOC** nos logs do sistema (`/var/log/auth.log`).

---

## 🖥️ Ambiente de Laboratório

| Componente | Especificação / Versão |
| :--- | :--- |
| **Sistema Operacional Alvo** | Ubuntu Server 26.04.1 LTS (`192.168.1.73`) |
| **Virtualização** | Oracle VirtualBox (Rede em Modo Ponte / *Bridged*) |
| **Serviço FTP Testado** | `vsftpd 3.0.5` (Porta `21/tcp`) |
| **Serviço SSH Testado** | `OpenSSH 10.2p1 Ubuntu 2ubuntu3.8` (Porta `22/tcp`) |
| **Scanner de Rede** | `Nmap 7.98` |
| **Ferramenta de Auditoria** | `Medusa v2.3` |

---

## 📁 Estrutura do Repositório

```text
.
├── README.md
├── wordlists/
│   ├── users.txt        # Lista controlada com 6 usuários de laboratório
│   └── passwords.txt    # Lista controlada com 7 senhas fracas comuns
└── images/
    ├── 01_criando_usuario_labuser.png
    ├── 02_criacao_wordlists_lab.png
    ├── 03_varredura_nmap_ftp_ssh.png
    ├── 04_medusa_ftp_sucesso.jpg
    ├── 05_medusa_ssh_bloqueio_nativo_openssh.jpg
    └── 06_logs_auth_log_penalidade_openssh.jpg
```

---

## 🧪 Passo a Passo da Execução

### 1. Provisionamento do Usuário de Teste e Preparação do Alvo

Para simular um cenário realista de credenciais fracas em laboratório sem comprometer contas administrativas reais, foi criado o usuário temporário `labuser` com a senha fraca `123456`, e instalado o serviço `vsftpd` (FTP):

```bash
sudo useradd -m -s /bin/bash labuser
echo "labuser:123456" | sudo chpasswd
sudo apt update && sudo apt install vsftpd -y
sudo systemctl enable --now vsftpd
```

![Criação do usuário de laboratório labuser](images/01_criando_usuario_labuser.png)

---

### 2. Criação das Wordlists Controladas

Em seguida, no diretório `~/lab-medusa`, foram criadas duas listas pequenas e controladas (`wordlists/users.txt` e `wordlists/passwords.txt`) contendo usuários comuns e senhas fracas conhecidas para validação rápida em laboratório:

```bash
mkdir -p ~/lab-medusa && cd ~/lab-medusa

printf "admin\nroot\nsuporte\nteste\nlabuser\nusuario\n" > users.txt
printf "admin\n1234\npassword\nqwerty\n123456\nsenha123\ntoor\n" > passwords.txt
```

![Criação das wordlists controladas](images/02_criacao_wordlists_lab.png)

---

### 3. Descoberta e Enumeração de Serviços com Nmap

Seguindo a metodologia **PTES** (fase de *Intelligence Gathering*), foi executada uma varredura direcionada com detecção de versões (`-sV`) nas portas `21` e `22` do servidor de testes (`192.168.1.73`):

```bash
nmap -sV -p 21,22 192.168.1.73
```

**Resultado obtido:**
* `21/tcp open ftp vsftpd 3.0.5`
* `22/tcp open ssh OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)`

![Varredura Nmap identificando FTP e SSH](images/03_varredura_nmap_ftp_ssh.png)

---

### 4. Resultados Comparativos: FTP vs. OpenSSH 10.2p1

#### Cenário A — Auditoria no Serviço FTP (`vsftpd 3.0.5`) — **Vulnerável**

```bash
medusa -h 192.168.1.73 -U users.txt -P passwords.txt -M ftp -t 4 -F
```

* **Flags utilizadas:**
  * `-h`: endereço IP do host de laboratório;
  * `-U` / `-P`: arquivos com listas de usuários e senhas;
  * `-M ftp`: módulo do protocolo FTP;
  * `-t 4`: 4 *threads* simultâneas;
  * `-F`: interrompe os testes assim que a primeira credencial válida é encontrada.

**Desfecho:** Sem bloqueio automático por taxa de tentativas no `vsftpd`, o Medusa percorreu as combinações em ~31 segundos e validou o acesso:
```text
ACCOUNT FOUND: [ftp] Host: 192.168.1.73 User: labuser Password: 123456 [SUCCESS]
```

![Medusa encontrando credencial válida no FTP](images/04_medusa_ftp_sucesso.jpg)

---

#### Cenário B — Auditoria no Serviço SSH (`OpenSSH 10.2p1`) — **Bloqueado Nativamente**

```bash
medusa -h 192.168.1.73 -U users.txt -P passwords.txt -M ssh -t 4 -F
```

**Desfecho:** Ao executar o mesmo teste em paralelo (`-t 4`) contra a porta `22/tcp`, o **OpenSSH 10.2p1** do Ubuntu 26.04 identificou o excesso de falhas simultâneas em sequência (`admin`, `root`, `suporte`) e acionou suas proteções nativas de controle de taxa e penalidade por origem (**`PerSourcePenalties`** e **`MaxStartups`**). O servidor passou a derrubar as conexões antes mesmo de o Medusa chegar ao usuário `labuser` (`Failed establishing SSH session`).

![OpenSSH 10.2p1 bloqueando tentativas paralelas do Medusa](images/05_medusa_ssh_bloqueio_nativo_openssh.jpg)

---

### 5. Visão Blue Team (SOC): Análise dos Logs em `/var/log/auth.log`

Sob a perspectiva defensiva, foi analisado o arquivo de auditoria `/var/log/auth.log` para verificar como a tentativa automatizada ficou registrada para uma equipe de monitoramento (SOC / SIEM):

```bash
sudo tail -n 15 /var/log/auth.log
```

**Evidências observadas nos logs:**
* **`error: maximum authentication attempts exceeded for invalid user suporte ... [preauth]`**: registro explícito de tentativas repetidas contra um usuário inexistente.
* **`Disconnecting invalid user suporte ... Too many authentication failures [preauth]`**: encerramento forçado da sessão pela política do servidor SSH.
* **`drop connection #1 ... penalty: failed authentication`** e **`drop connection #0 ... penalty: failed authentication`**: prova direta da ação nativa de penalidade do `sshd` descartando conexões subsequentes do IP de origem após o disparo das falhas.

![Logs de penalidade e falhas de autenticação no auth.log](images/06_logs_auth_log_penalidade_openssh.jpg)

---

## 🛡️ Recomendações de Mitigação e Hardening (Blue Team)

Com base nos comportamentos observados entre os dois serviços, recomendam-se as seguintes medidas práticas de proteção:

1. **Substituir FTP legado por SFTP ou FTPS:**
   * O protocolo FTP tradicional trafega credenciais e dados em texto claro e não oferece proteção nativa contra tentativas repetidas. Sempre que possível, desabilite o FTP e utilize **SFTP** (sobre SSH).
2. **Hardening do OpenSSH (`/etc/ssh/sshd_config`):**
   * Utilizar autenticação exclusiva por **chaves criptográficas assimétricas** (`PasswordAuthentication no`), eliminando o risco de adivinhação de senhas.
   * Bloquear login remoto direto do superusuário (`PermitRootLogin no`), aplicando o **Princípio do Menor Privilégio** com acesso via usuário nominal e elevação por `sudo`.
   * Manter versões atualizadas do OpenSSH para contar com recursos como `PerSourcePenalties` e `MaxStartups`.
3. **Prevenção Ativa com Fail2Ban e Firewall (UFW):**
   * Implementar **Fail2Ban** para monitorar `/var/log/auth.log` e logs do `vsftpd`, banindo temporariamente IPs que ultrapassem o limite de falhas em janela curta.
   * Restringir acesso às portas `21` e `22` no **UFW** apenas para IPs confiáveis ou via **VPN corporativa**.
4. **Política de Senhas, MFA e Monitoramento Contínuo (SIEM):**
   * Exigir senhas longas/complexas e **Autenticação Multifator (MFA)** em acessos externos.
   * Centralizar logs (`/var/log/auth.log`) em um **SIEM** (como Wazuh ou Splunk) com alertas para picos de `Too many authentication failures` e `invalid user`.

---

## 🧹 Limpeza do Ambiente Pós-Laboratório

Após concluir a coleta de evidências, é boa prática remover o usuário de senha fraca e desabilitar o serviço FTP temporário da máquina virtual:

```bash
sudo userdel -r labuser && sudo systemctl disable --now vsftpd
```
