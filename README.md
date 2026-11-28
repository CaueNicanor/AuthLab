# AuthLab — Laboratório de Segurança e Auditoria de Autenticação

Laboratório prático de cibersegurança voltado ao estudo de mecanismos de autenticação, análise de vulnerabilidades e práticas de defesa em ambientes controlados.

O projeto utiliza máquinas virtuais vulneráveis para compreender riscos relacionados à autenticação e documentar medidas de prevenção.

> **Projeto desenvolvido para fins educacionais, utilizando exclusivamente ambientes controlados e intencionalmente vulneráveis.**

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
- **Netcat:** verificação manual de banners e comandos FTP.
- **smbclient:** enumeração de compartilhamentos SMB.
- **DVWA:** aplicação web vulnerável para estudos de segurança.
- **Medusa:** ferramenta prevista para os estudos controlados de autenticação.
- **Wireshark:** análise de tráfego de rede.
- **GitHub:** documentação e versionamento do projeto.

## 📁 Estrutura do projeto

```text
AuthLab/
├── README.md
└── docs/
    ├── reconnaissance.md
    ├── dvwa-analysis.md
    ├── ftp-analysis.md
    ├── smb-analysis.md
    └── security-recommendations.md
```

## 📚 Documentação

| Documento | Descrição |
|---|---|
| [Reconhecimento](docs/reconnaissance.md) | Conectividade entre as VMs e varredura com Nmap |
| [Análise do DVWA](docs/dvwa-analysis.md) | Inspeção do módulo Brute Force e riscos de autenticação |
| [Análise FTP](docs/ftp-analysis.md) | vsFTPd 2.3.4 e ProFTPD 1.3.1: banners, texto puro e TLS |
| [Análise SMB](docs/smb-analysis.md) | Samba 3.0.20, sessão anônima e permissões de compartilhamentos |
| [Recomendações de segurança](docs/security-recommendations.md) | Achados, riscos e medidas de mitigação |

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
- [x] Documentação das medidas de prevenção (versão inicial).
- [ ] Documentação detalhada dos mecanismos de autenticação.
- [ ] Estudo de detecção e análise de registros.
- [ ] Organização final e publicação do projeto.

## ⚠️ Aviso legal

Todos os testes foram realizados exclusivamente no ambiente virtual isolado descrito acima. Não utilize estas técnicas contra sistemas sem autorização expressa.
