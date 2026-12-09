# Kali Linux + Medusa — Laboratório de Ataques de Força Bruta

Laboratório prático de **simulação de ataques de força bruta** com **Kali Linux** e **Medusa** contra **Metasploitable 2** e **DVWA**, executado em uma **rede isolada Host-Only `192.168.15.0/24`** com alvo em **`192.168.15.6`**.

> ⚠️ **Aviso ético**
> Todo o conteúdo deste repositório tem **finalidade exclusivamente educacional**, voltado ao estudo de segurança ofensiva e à compreensão de como falhas de autenticação são exploradas — para que possam ser corrigidas.
> Os testes foram realizados **em um ambiente controlado, isolado e de propriedade do autor** (rede Host-Only, sem rota para a Internet ou para redes de terceiros).
> **Nunca** utilize estas técnicas contra sistemas, redes ou contas sem **autorização escrita e explícita** do responsável. O uso indevido é ilegal e pode configurar crime (por exemplo, nos termos da Lei nº 12.737/2012 e do Marco Civil da Internet no Brasil).

---

## 📑 Sumário

- [Objetivo](#-objetivo)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Arquitetura do ambiente](#-arquitetura-do-ambiente)
- [Metodologia passo a passo](#-metodologia-passo-a-passo)
  - [Etapa 1 — Reconhecimento de rede e serviços](#etapa-1--reconhecimento-de-rede-e-serviços)
  - [Etapa 2 — Criação das wordlists](#etapa-2--criação-das-wordlists-simples)
  - [Etapa 3 — Força bruta em FTP](#etapa-3--ataque-de-força-bruta-em-ftp)
  - [Etapa 4 — Formulário web DVWA](#etapa-4--automação-em-formulário-web-dvwa)
  - [Etapa 5 — Enumeração e Password Spraying SMB](#etapa-5--enumeração-de-usuários-e-password-spraying-smb)
- [Recomendações de mitigação](#-recomendações-de-mitigação)
- [Script de automação](#-script-de-automação)

---

## 🎯 Objetivo

Demonstrar, de forma reprodutível e documentada, o ciclo de um ataque de força bruta em ambiente de laboratório:

1. **Reconhecimento** dos serviços expostos pelo alvo.
2. **Construção de wordlists** simples de usuários e senhas.
3. **Ataque de força bruta** em **FTP** com o Medusa.
4. **Automação de login** em **formulário web (DVWA)**.
5. **Enumeração de usuários SMB** e **password spraying**.
6. **Validação das credenciais** obtidas e proposta de **mitigações**.

O foco é entender **como** os ataques funcionam, **quais sinais** deixam nos logs e **como** defender os serviços.

---

## 🗂 Estrutura do repositório

```text
kali-medusa-lab/
├── README.md
├── images/
│   ├── 01-reconhecimento-nmap.png
│   ├── 02-ataque-ftp.png
│   ├── 03-ataque-dvwa-web.png
│   ├── 04-password-spraying-smb.png
│   └── CreateListsUsersAndPasswords.PNG
├── logs/
│   ├── enum4_output.log
│   ├── medusa_ftp.log
│   └── medusa_http.log
├── scripts/
│   └── comandos_medusa.sh
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

---

## 🏗 Arquitetura do ambiente

| Componente | Papel | Endereço / Sistema | Serviços relevantes |
|---|---|---|---|
| **Kali Linux** | Máquina **atacante** | IP na rede `192.168.15.0/24` | `nmap`, `medusa`, `enum4linux`, `smbclient` |
| **Metasploitable 2** | Máquina **alvo** | `192.168.15.6` | FTP (21), SSH (22), HTTP (80), SMB (445) |
| **DVWA** | Aplicação web **alvo** | `http://192.168.15.6/dvwa/` | Login em `/dvwa/login.php` |
| **Rede** | Isolamento | **Host-Only `192.168.15.0/24`** | Sem acesso à Internet / redes externas |

> A rede **Host-Only** garante que o tráfego ofensivo fique contido no hypervisor (VirtualBox/VMware), sem alcançar redes de produção.

---

## 🧪 Metodologia passo a passo

### Etapa 1 — Reconhecimento de rede e serviços

Identificação de versões dos serviços expostos nas portas de interesse (FTP, SSH, HTTP e SMB):

```bash
nmap -sV -p 21,22,80,445 192.168.15.6
```

**Explicação técnica**

- `-sV`: detecção de **versão** dos serviços (banner grabbing + probes).
- `-p 21,22,80,445`: portas de **FTP, SSH, HTTP e SMB** — superfície mínima a ser analisada.
- O resultado confirma os serviços que serão alvo das etapas seguintes (FTP na 21, HTTP na 80, SMB na 445).

![Reconhecimento de serviços com Nmap contra 192.168.15.6](images/01-reconhecimento-nmap.png)

---

### Etapa 2 — Criação das wordlists simples

Foram criadas duas listas enxutas: usuários comuns do Metasploitable 2 e senhas fracas/padrão.

```bash
# wordlists/users.txt
cat > /tmp/users.txt << 'EOF'
msfadmin
admin
user
service
postgres
ftp
gust
EOF

# wordlists/passwords.txt
cat > /tmp/passwords.txt << 'EOF'
123456
password
admin
msfadmin
service
postgres
welcome123
letmein
EOF
```

**Explicação técnica**

- `users.txt`: nomes de conta típicos de instalações Metasploitable/DVWA (`msfadmin`, `admin`, `service`, `postgres`, `ftp`, etc.).
- `passwords.txt`: senhas triviais e **credenciais padrão** conhecidas do laboratório.
- Wordlists pequenas tornam o ataque **rápido e reproduzível**, ideal para demonstrar a fragilidade de credenciais padrão.

![Criação das wordlists de usuários e senhas](images/CreateListsUsersAndPasswords.PNG)

---

### Etapa 3 — Ataque de força bruta em FTP

Execução do Medusa contra o serviço FTP, combinando cada usuário com cada senha:

```bash
medusa -h 192.168.15.6 -U /tmp/users.txt -P /tmp/passwords.txt -M ftp -t 4 -v 0 -O medusa_ftp.log
```

**Explicação técnica**

- `-h`: host alvo (`192.168.15.6`).
- `-U` / `-P`: arquivos de **usuários** e **senhas**.
- `-M ftp`: módulo FTP do Medusa.
- `-t 4`: **4 threads** paralelas (reduzido para não sobrecarregar o alvo).
- `-v 0`: verbosidade mínima no console.
- `-O medusa_ftp.log`: grava o resultado em arquivo.

**Credenciais descobertas**

| Usuário | Senha | Observação |
|---|---|---|
| `msfadmin` | `msfadmin` | Conta administrativa padrão do Metasploitable 2 |
| `service` | `service` | Senha igual ao nome do usuário |
| `postgres` | `postgres` | Credencial padrão do PostgreSQL |
| `ftp` | `123456` | Senha numérica trivial |

📄 Evidência completa: [`logs/medusa_ftp.log`](logs/medusa_ftp.log)

![Ataque de força bruta FTP com Medusa](images/02-ataque-ftp.png)

---

### Etapa 4 — Automação em formulário web (DVWA)

Tentativa de automação do login do DVWA via Medusa, enviando o formulário HTTP por POST:

```bash
medusa -h 192.168.15.6 -U /tmp/users.txt -P /tmp/passwords.txt -M http \
  -m DIR:/dvwa/login.php \
  -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
  -m DENY:"Login failed" -t 6 | tee medusa_http.log
```

**Explicação técnica**

- `-M http`: módulo HTTP do Medusa (requisições a um formulário).
- `-m DIR:/dvwa/login.php`: caminho do formulário de login.
- `-m FORM:"..."`: corpo do POST, com os placeholders `^USER^` e `^PASS^` substituídos a cada tentativa.
- `-m DENY:"Login failed"`: string que indicaria **falha** de autenticação.
- `-t 6`: 6 threads em paralelo.
- `| tee medusa_http.log`: exibe e salva simultaneamente a saída.

> ⚠️ **Nota técnica — falsos positivos**
> O Medusa **não interpreta** os parâmetros `FORM`/`DENY` da forma esperada neste cenário, gerando avisos como **`Invalid method: FORM`** e ignorando a checagem **`FAIL=Login failed`**. Com isso, **praticamente todas as tentativas são reportadas como `SUCCESS`**, o que caracteriza **falsos positivos**.
> Por esse motivo, a validação **precisa ser manual**: a credencial realmente válida no DVWA é **`admin:password`** (demais combinações do log são falso-positivas). Testes em formulários web devem preferir módulos/scripts dedicados (ex.: `hydra` com `http-post-form`, ou ferramentas como Burp Suite Intruder) e validação humana da resposta.

📄 Evidência completa: [`logs/medusa_http.log`](logs/medusa_http.log)

![Ataque automatizado ao formulário de login do DVWA](images/03-ataque-dvwa-web.png)

---

### Etapa 5 — Enumeração de usuários e Password Spraying SMB

Primeiro, enumeração de usuários/contas via SMB com `enum4linux`:

```bash
enum4linux -U 192.168.15.6 | tee enum4_output.log
```

**Explicação técnica**

- `-U`: enumera **usuários** via RPC/SMB (aproveitando *null sessions* quando habilitadas).
- O log revela contas como `msfadmin`, `service`, `postgres`, `ftp`, `user`, entre outras — insumo direto para o *spraying*.

Em seguida, **password spraying**: uma única senha (`msfadmin`) testada contra todos os usuários, evitando bloqueio por múltiplas senhas por conta:

```bash
medusa -h 192.168.15.6 -U /tmp/users.txt -p msfadmin -M smbnt -t 4
```

**Explicação técnica**

- `-p msfadmin`: **uma senha** aplicada a todos os usuários (diferente de `-P`, que é uma lista).
- `-M smbnt`: módulo SMB (NT) do Medusa.
- Estratégia de *spraying* reduz o risco de *lockout* por conta e ainda assim encontra credenciais fracas.
- Resultado: **`msfadmin:msfadmin`** validada com sucesso.

Validação do acesso e listagem dos compartilhamentos com a credencial obtida:

```bash
smbclient -L //192.168.15.6 -U msfadmin%msfadmin
```

**Explicação técnica**

- `-L`: lista os **compartilhamentos** disponíveis no host.
- `-U msfadmin%msfadmin`: autentica com `usuário%senha`, comprovando o acesso obtido pelo spraying.

📄 Evidência da enumeração: [`logs/enum4_output.log`](logs/enum4_output.log)

![Enumeração de usuários e password spraying SMB](images/04-password-spraying-smb.png)

---

## 🛡 Recomendações de mitigação

| Vetor | Problema demonstrado | Mitigação recomendada |
|---|---|---|
| **Credenciais padrão / fracas** | Senhas iguais ao usuário, numéricas triviais e contas padrão ativas (`msfadmin:msfadmin`, `ftp:123456`) | Trocar **todas** as senhas padrão na instalação; política de **senha forte**; **MFA** onde aplicável; remover contas/serviços não utilizados. |
| **FTP (porta 21)** | Autenticação em texto claro e sem proteção contra tentativas repetidas | Migrar para **SFTP/FTPS**; desativar FTP puro; **Fail2ban**/bloqueio após N falhas; restringir por IP/firewall. |
| **Formulário web (DVWA)** | Ausência de limitação de tentativas, permitindo automação | **Rate limiting** e **account lockout**; **CAPTCHA**; token **anti-CSRF**; respostas genéricas; **WAF**; validação server-side. |
| **SMB (porta 445)** | *Null sessions* e enumeração de usuários; credenciais fracas | **Desativar null sessions** (anônimo); exigir **assinatura SMB**; **firewall**/segmentação; senhas fortes; desabilitar SMBv1. |
| **Monitoramento** | Ataques geram muitos eventos de falha de autenticação | Centralizar **logs** (FTP, web, SMB); **alertas** para picos de falhas e *spraying*; correlação via SIEM; revisão periódica de acessos. |

---

## 🤖 Script de automação

Os comandos deste laboratório estão consolidados no script [`scripts/comandos_medusa.sh`](scripts/comandos_medusa.sh), parametrizável pelo IP do alvo:

```bash
cd scripts
chmod +x comandos_medusa.sh
./comandos_medusa.sh 192.168.15.6
```

> Ajuste caminhos de wordlists e o diretório de logs conforme o seu ambiente. Execute **apenas** na rede isolada e autorizada do laboratório.

---

<p align="center"><em>Laboratório educacional — use o conhecimento para defender, não para atacar sem autorização.</em></p>
