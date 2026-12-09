# Kali + Medusa — Laboratório de Brute Force

Laboratório educacional para prática controlada de testes de força bruta em ambiente isolado (host-only), utilizando Kali Linux e a ferramenta Medusa.

> **Aviso:** Este material é destinado exclusivamente a fins educacionais e de estudo em ambientes autorizados. Não utilize estas técnicas contra sistemas sem permissão explícita.

## Estrutura

```text
kali-medusa-bruteforce-lab/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
├── scripts/
│   └── comandos_medusa.sh
└── images/
    ├── 01-rede-host-only.png
    ├── 02-reconhecimento-nmap.png
    ├── 03-ataque-ftp.png
    ├── 04-ataque-dvwa-web.png
    └── 05-password-spraying-smb.png
```

## Objetivos

- Configurar um ambiente de laboratório isolado (rede host-only).
- Realizar reconhecimento de serviços com Nmap.
- Executar ataques de força bruta controlados com Medusa (FTP, formulário web/DVWA, SMB).
- Documentar evidências e propor medidas de mitigação.

## Pré-requisitos

- VirtualBox (ou similar) com rede host-only configurada.
- VM atacante: Kali Linux.
- VM alvo: Metasploitable 2 / DVWA (ou outro alvo de laboratório).
- Ferramentas: `nmap`, `medusa`.

## Uso

1. Ajuste os alvos e wordlists conforme o seu ambiente.
2. Revise os comandos em `scripts/comandos_medusa.sh`.
3. Execute os testes apenas no ambiente de laboratório autorizado.
4. Salve as evidências (capturas de tela) na pasta `images/`.

## Mitigações recomendadas

- Políticas de senha forte e bloqueio por tentativas (account lockout).
- MFA sempre que possível.
- Desabilitar serviços desnecessários (ex.: FTP) e preferir alternativas seguras (SFTP/FTPS).
- Monitoramento e alertas para tentativas de autenticação falhas.
- Restrições de rede (firewall, segmentação, VPN).
