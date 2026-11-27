# AuthLab — Laboratório de Segurança e Auditoria de Autenticação

Laboratório prático de cibersegurança voltado ao estudo de mecanismos de autenticação, análise de vulnerabilidades e práticas de defesa em ambientes controlados.

O projeto utiliza máquinas virtuais vulneráveis para compreender riscos relacionados à autenticação e documentar medidas de prevenção.

## 🎯 Objetivos

- Compreender vulnerabilidades relacionadas a mecanismos de autenticação.
- Estudar serviços de rede e suas possíveis exposições.
- Analisar aplicações web vulneráveis.
- Identificar falhas em mecanismos de proteção de credenciais.
- Compreender técnicas de detecção e prevenção de ataques.
- Documentar os resultados de forma técnica e reproduzível.

## 🖥️ Ambiente de laboratório

O ambiente foi configurado utilizando o VirtualBox, com duas máquinas virtuais conectadas por uma rede isolada do tipo Host-Only.

| Máquina | Sistema | Endereço IP |
|---|---|---|
| Kali Linux | Kali Linux | `192.168.56.101` |
| Metasploitable 2 | Linux vulnerável | `192.168.56.102` |

**Configuração de rede:** Host-Only Adapter.

A utilização de uma rede isolada permite realizar os estudos sem expor intencionalmente os serviços vulneráveis à rede externa.

> Os endereços IP são os registrados durante a configuração inicial e podem mudar após a reinicialização das máquinas virtuais.

## 🧰 Ferramentas utilizadas

- **VirtualBox:** virtualização do ambiente.
- **Kali Linux:** sistema operacional utilizado para auditoria.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável.
- **Nmap:** reconhecimento de portas e identificação de serviços.
- **DVWA:** aplicação web vulnerável para estudos de segurança.
- **Medusa:** ferramenta prevista para os estudos controlados de autenticação.
- **Wireshark:** análise de tráfego de rede.
- **GitHub:** documentação e versionamento do projeto.

## 🔎 1. Configuração e conectividade

As máquinas virtuais foram configuradas na mesma rede Host-Only.

A conectividade foi validada a partir do Kali Linux:

```bash
ping -c 4 192.168.56.102
```

**Resultado:** os quatro pacotes enviados receberam resposta, confirmando a comunicação entre as máquinas.

## 🔍 2. Reconhecimento com Nmap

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

**Observação:** a identificação de uma porta aberta não comprova, isoladamente, que exista uma vulnerabilidade explorável. É necessário analisar a configuração e o comportamento de cada serviço.

## 🌐 3. Análise inicial do DVWA

Foi identificado e acessado o Damn Vulnerable Web Application (DVWA), aplicação intencionalmente vulnerável disponibilizada no ambiente Metasploitable 2.

Endereço utilizado:

```text
http://192.168.56.102/dvwa/
```

O acesso administrativo inicial foi realizado com as credenciais padrão do ambiente:

```text
Usuário: admin
Senha: password
```

O nível de segurança da aplicação foi configurado como **High**.

### Análise do módulo Brute Force

Foi acessado o módulo Brute Force e realizada uma inspeção do código-fonte PHP disponibilizado pela própria aplicação.

Entre os elementos identificados estão:

- Recebimento de usuário e senha por meio de parâmetros GET.
- Utilização de `stripslashes()` e `mysql_real_escape_string()` no tratamento das entradas.
- Utilização de MD5 para transformar a senha antes da consulta ao banco.
- Construção de uma consulta SQL dinâmica.
- Utilização de `sleep(3)` após uma tentativa de autenticação malsucedida.

### Observações de segurança

**1. Envio de credenciais por GET**

O código utiliza `$_GET` para receber usuário e senha. Esse mecanismo pode expor credenciais em URLs, histórico do navegador e registros de servidores ou intermediários.

**2. Utilização de MD5**

MD5 não é recomendado para armazenamento de senhas. Algoritmos próprios para senhas, como Argon2id e bcrypt, oferecem mecanismos mais adequados para dificultar ataques de recuperação de credenciais.

**3. Consulta SQL dinâmica**

Embora exista tratamento de caracteres especiais, a construção manual de consultas SQL não é a abordagem recomendada atualmente. Consultas preparadas, utilizando PDO ou MySQLi, são preferíveis.

**4. Atraso após falha de autenticação**

O `sleep(3)` adiciona um atraso após uma tentativa malsucedida, mas não representa, por si só, um mecanismo completo de proteção contra tentativas automatizadas.

Medidas adicionais, como limitação de tentativas, monitoramento, bloqueios temporários e autenticação multifator, são importantes.

**5. APIs antigas**

O código utiliza funções da antiga extensão `mysql_*`, removida das versões modernas do PHP.

## 🛡️ 4. Escopo dos próximos estudos

As próximas etapas do laboratório serão:

- Análise dos serviços FTP identificados.
- Investigação da exposição e configuração do SMB.
- Estudo de mecanismos de autenticação e seus riscos.
- Análise de registros e identificação de comportamentos suspeitos.
- Documentação de medidas preventivas e boas práticas de segurança.

Os testes serão realizados exclusivamente no ambiente virtual isolado.

## 📌 Status do projeto

- [x] Instalação do Kali Linux.
- [x] Instalação do Metasploitable 2.
- [x] Configuração da rede Host-Only.
- [x] Validação da conectividade entre as VMs.
- [x] Reconhecimento inicial com Nmap.
- [x] Identificação dos serviços expostos.
- [x] Acesso à aplicação DVWA.
- [x] Inspeção do código-fonte do módulo Brute Force.
- [ ] Documentação detalhada dos mecanismos de autenticação.
- [ ] Análise dos serviços FTP.
- [ ] Análise dos serviços SMB.
- [ ] Estudo de detecção e análise de registros.
- [ ] Documentação das medidas de prevenção.
- [ ] Organização final e publicação do projeto.

---

**Projeto desenvolvido para fins educacionais, utilizando exclusivamente ambientes controlados e intencionalmente vulneráveis.**
