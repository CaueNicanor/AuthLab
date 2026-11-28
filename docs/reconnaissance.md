# Reconhecimento

Etapa inicial do laboratório: validação da conectividade entre as máquinas virtuais e varredura de portas e serviços do alvo.

## 1. Configuração e conectividade

As máquinas virtuais foram configuradas na mesma rede Host-Only.

A conectividade foi validada a partir do Kali Linux:

```bash
ping -c 4 192.168.56.102
```

**Resultado:** os quatro pacotes enviados receberam resposta, confirmando a comunicação entre as máquinas.

## 2. Reconhecimento com Nmap

Foi realizada uma varredura inicial para identificar portas abertas e serviços disponíveis na máquina Metasploitable 2.

Comando utilizado:

```bash
nmap -sV -n 192.168.56.102
```

Parâmetros:

- `-sV`: identifica versões dos serviços encontrados.
- `-n`: desativa a resolução de nomes DNS.

### Resultados encontrados

A varredura identificou 23 portas TCP abertas e 977 portas fechadas entre as 1.000 portas mais comuns verificadas.

| Porta | Serviço | Versão / identificação |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 139 | SMB | Samba |
| 445 | SMB | Samba |
| 1524 | Bind Shell | Shell privilegiado exposto |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | MySQL 5.0.51a |
| 5432 | PostgreSQL | PostgreSQL 8.3 |
| 5900 | VNC | Protocolo 3.3 |
| 8180 | HTTP | Apache Tomcat |

Outros serviços também foram identificados, incluindo RPC, NFS, Java RMI, IRC, X11 e serviços remotos antigos.

### Análise inicial

A quantidade e variedade de serviços identificados demonstram uma superfície de exposição significativa.

Alguns pontos merecem atenção especial:

- Serviços FTP antigos.
- SMB/Samba exposto nas portas 139 e 445.
- Servidor HTTP com versão antiga do Apache.
- Serviços de acesso remoto como Telnet e RSH.
- Bind Shell identificado na porta 1524, representando um risco crítico.

Os serviços FTP, SMB e HTTP foram selecionados para investigação posterior, considerando os objetivos do laboratório.

> **Observação:** a identificação de uma porta aberta não comprova, isoladamente, que exista uma vulnerabilidade explorável. É necessário analisar a configuração e o comportamento de cada serviço.

## Próximos passos

- [Análise do DVWA](dvwa-analysis.md)
- [Análise FTP](ftp-analysis.md)
- [Análise SMB](smb-analysis.md)
