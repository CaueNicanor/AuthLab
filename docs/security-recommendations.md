# Recomendações Gerais de Segurança — AuthLab

Consolidação dos achados do laboratório, dos riscos associados e das medidas de mitigação recomendadas.

## 1. Gerenciamento de serviços e portas

**Achado:** Foram identificadas 23 portas TCP abertas na máquina analisada, incluindo serviços de FTP, Telnet, SMB, SSH, bancos de dados e outros serviços de rede.

**Risco:** A disponibilização de serviços desnecessários aumenta a superfície de ataque e pode oferecer pontos adicionais de entrada para usuários não autorizados.

**Recomendações:**

- Desabilitar serviços que não sejam necessários para a operação.
- Restringir portas por meio de regras de firewall.
- Atualizar serviços e sistemas operacionais para versões suportadas.
- Monitorar continuamente os serviços expostos.

## 2. Segurança na autenticação e armazenamento de senhas

**Achado:** A análise do código do DVWA identificou utilização de MD5 para processamento de senhas, recebimento de credenciais por parâmetros GET e construção de consultas SQL por concatenação de valores.

**Risco:** Essas práticas podem favorecer exposição de credenciais, armazenamento inseguro de senhas e vulnerabilidades relacionadas à manipulação de consultas SQL.

**Recomendações:**

- Utilizar Argon2id, bcrypt ou PBKDF2 para armazenamento de senhas.
- Utilizar consultas parametrizadas ou prepared statements.
- Enviar credenciais por requisições POST, sempre protegidas por HTTPS.
- Implementar limitação de tentativas de autenticação.
- Adotar políticas de senhas e mecanismos de monitoramento de acesso.

## 3. Proteção de serviços FTP

**Achado:** O serviço vsftpd 2.3.4 informou explicitamente que as conexões de controle e transferência de dados eram realizadas em texto claro. No ProFTPD 1.3.1, não foi observada negociação TLS durante os testes realizados.

**Risco:** Credenciais, comandos e dados transmitidos podem ficar expostos à interceptação em redes compartilhadas.

**Recomendações:**

- Priorizar SFTP ou FTPS, conforme a necessidade da infraestrutura.
- Desabilitar FTP sem criptografia quando não for necessário.
- Restringir o acesso aos serviços de transferência de arquivos.
- Atualizar os serviços para versões suportadas.

## 4. Controle de acesso SMB

**Achado:** O servidor Samba 3.0.20-Debian aceitou uma sessão anônima. O compartilhamento `tmp` permitiu listar conteúdo sem credenciais, enquanto `opt` e `print$` retornaram `NT_STATUS_ACCESS_DENIED`.

**Risco:** A listagem anônima pode expor nomes de arquivos, diretórios e informações sobre o ambiente.

**Recomendações:**

- Desabilitar acesso anônimo quando não houver necessidade operacional.
- Restringir compartilhamentos por usuário e grupo.
- Aplicar o princípio do menor privilégio.
- Revisar permissões de leitura e escrita.
- Atualizar o Samba para uma versão suportada.

## 5. Atualização e manutenção

**Achado:** Foram identificadas versões antigas de serviços como Apache, Samba, OpenSSH, vsftpd, ProFTPD e bancos de dados.

**Risco:** Softwares desatualizados podem conter vulnerabilidades conhecidas e deixar a infraestrutura exposta a ameaças já documentadas.

**Recomendações:**

- Manter inventário de softwares e versões.
- Aplicar atualizações de segurança regularmente.
- Substituir sistemas operacionais sem suporte.
- Realizar avaliações periódicas de vulnerabilidades.
- Acompanhar avisos de segurança dos fornecedores.

## 6. Considerações finais

A auditoria demonstrou a importância do reconhecimento de serviços, da análise de código e da verificação de permissões para identificar configurações que podem comprometer a segurança de uma infraestrutura.

Os resultados apresentados correspondem às evidências efetivamente observadas durante os testes no ambiente isolado do laboratório.

As recomendações propostas buscam reduzir a superfície de ataque, proteger credenciais, restringir acessos e melhorar a manutenção dos serviços.

> **Observação:** a identificação de uma configuração insegura não significa necessariamente que houve exploração bem-sucedida ou comprometimento do sistema.
