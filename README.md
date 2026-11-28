# AuthLab — Laboratório de Segurança e Auditoria de Autenticação

Laboratório prático de cibersegurança voltado ao estudo de mecanismos de autenticação, análise de vulnerabilidades, reconhecimento de serviços e aplicação de medidas defensivas em ambientes controlados.

O projeto utiliza máquinas virtuais para compreender riscos relacionados à exposição de serviços, mecanismos de autenticação e proteção de credenciais, documentando os resultados e as recomendações de segurança.

> **Projeto desenvolvido para fins educacionais, utilizando exclusivamente ambientes controlados e intencionalmente vulneráveis.**

## 🎯 Objetivos

- Compreender vulnerabilidades relacionadas a mecanismos de autenticação.
- Estudar serviços de rede e suas possíveis exposições.
- Analisar aplicações web vulneráveis.
- Identificar falhas em mecanismos de proteção de credenciais.
- Investigar registros de autenticação e eventos de segurança.
- Aplicar medidas de hardening em serviços.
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

## 🧰 Ferramentas e tecnologias utilizadas

- **VirtualBox:** virtualização do ambiente.
- **Kali Linux:** sistema operacional utilizado para auditoria.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável.
- **Nmap:** reconhecimento de portas e identificação de serviços.
- **Netcat:** verificação manual de banners e comunicação com serviços FTP.
- **smbclient:** enumeração de compartilhamentos SMB.
- **DVWA:** aplicação web vulnerável para estudos de segurança.
- **OpenSSH:** análise e configuração de autenticação SSH.
- **ssh-keygen:** geração de chaves criptográficas Ed25519.
- **ssh-copy-id:** instalação de chaves públicas autorizadas.
- **journalctl:** consulta e análise de registros do serviço SSH.
- **grep e awk:** filtragem, extração e organização de informações dos logs.
- **Git e GitHub:** versionamento e documentação do projeto.

## 📁 Estrutura do projeto

```text
AuthLab/
├── README.md
├── images/
└── docs/
    ├── reconnaissance.md
    ├── dvwa-analysis.md
    ├── ftp-analysis.md
    ├── smb-analysis.md
    ├── security-recommendations.md
    ├── log-analysis.md
    └── ssh-hardening.md
```

## 📚 Documentação

| Documento | Descrição |
|---|---|
| [Reconhecimento](docs/reconnaissance.md) | Conectividade entre as VMs e varredura com Nmap |
| [Análise do DVWA](docs/dvwa-analysis.md) | Inspeção do módulo Brute Force e riscos de autenticação |
| [Análise FTP](docs/ftp-analysis.md) | Análise do vsftpd 2.3.4 e ProFTPD 1.3.1, banners, comunicação em texto puro e TLS |
| [Análise SMB](docs/smb-analysis.md) | Samba 3.0.20, sessão anônima e permissões de compartilhamentos |
| [Recomendações de segurança](docs/security-recommendations.md) | Identificação de riscos e medidas de mitigação |
| [Análise de logs SSH](docs/log-analysis.md) | Investigação de eventos de autenticação, acessos e registros do serviço SSH |
| [Hardening SSH](docs/ssh-hardening.md) | Configuração de autenticação por chave pública e desativação de autenticação por senha |

## 🔍 Atividades realizadas

### 1. Reconhecimento e enumeração

- Verificação de conectividade entre as máquinas virtuais.
- Varredura de portas TCP com Nmap.
- Identificação de serviços e versões.
- Análise inicial da superfície de exposição.

### 2. Análise de aplicações e serviços

- Inspeção do código-fonte do módulo Brute Force da DVWA.
- Análise dos mecanismos de autenticação e proteção de credenciais.
- Investigação dos serviços FTP, incluindo comunicação em texto puro e suporte a TLS.
- Enumeração de compartilhamentos SMB e verificação de acesso anônimo.

### 3. Análise de registros e autenticação SSH

- Inicialização e inspeção do serviço OpenSSH.
- Identificação de eventos de autenticação bem-sucedidos e tentativas com usuário inexistente.
- Consulta e filtragem de registros utilizando `journalctl`, `grep` e `awk`.
- Interpretação de eventos e identificação de possíveis indicadores de atividade suspeita.

### 4. Hardening e medidas defensivas

- Geração de chaves Ed25519.
- Configuração e validação da autenticação por chave pública.
- Desativação da autenticação SSH por senha na máquina Kali.
- Validação da configuração e realização de testes de acesso.
- Verificação de que a autenticação por chave continuou funcionando após o bloqueio de senhas.

> A ferramenta Medusa foi considerada no planejamento inicial, mas não foi executada nesta versão documentada. O laboratório priorizou a análise de autenticação, registros e medidas defensivas, sem realizar ataques sistemáticos de tentativa de credenciais.

## 📌 Status do projeto

- [x] Instalação do Kali Linux.
- [x] Instalação do Metasploitable 2.
- [x] Configuração da rede Host-Only.
- [x] Validação da conectividade entre as VMs.
- [x] Reconhecimento inicial com Nmap.
- [x] Identificação dos serviços expostos.
- [x] Acesso à aplicação DVWA.
- [x] Inspeção do código-fonte do módulo Brute Force.
- [x] Análise dos serviços FTP.
- [x] Análise dos serviços SMB.
- [x] Documentação das recomendações de segurança.
- [x] Análise de registros e eventos SSH.
- [x] Configuração e validação do hardening SSH.
- [ ] Organização final das evidências visuais.
- [ ] Revisão final e publicação da entrega.

## 📖 Aprendizados

O desenvolvimento do AuthLab proporcionou experiência prática em:

- Reconhecimento de redes e identificação de serviços.
- Análise de vulnerabilidades em aplicações web.
- Investigação de configurações inseguras em serviços de rede.
- Interpretação de logs e eventos de autenticação.
- Administração e configuração de serviços Linux.
- Aplicação de medidas de hardening.
- Documentação técnica de auditorias e recomendações de segurança.

## ⚠️ Aviso legal

Todos os testes foram realizados exclusivamente no ambiente virtual isolado descrito acima, para fins educacionais.

Não utilize técnicas ou ferramentas de auditoria contra sistemas sem autorização expressa de seus responsáveis.
