# Análise de Logs SSH

## 1. Objetivo

Observar como o serviço OpenSSH registra eventos de inicialização, autenticação bem-sucedida e tentativas utilizando usuários inexistentes.

## 2. Inicialização do serviço

O serviço SSH foi iniciado manualmente no Kali Linux por meio do systemd.

Foi confirmado o estado `active (running)`, com escuta na porta TCP 22 nas interfaces IPv4 e IPv6.

## 3. Autenticação bem-sucedida

Foi realizada uma conexão SSH local utilizando o usuário `kali`.

Evidência observada:

```text
Accepted password for kali from 127.0.0.1 port 44122 ssh2
```

O registro confirma a autenticação por senha e identifica o usuário, endereço de origem e porta de origem.

Também foi observado o evento `session opened`, indicando a abertura da sessão.

## 4. Tentativa com usuário inexistente

Foi realizada uma tentativa controlada utilizando um nome de usuário inexistente.

Evidências:

```text
Invalid user usuario_inexistente from 127.0.0.1 port 36648
Connection closed by invalid user usuario_inexistente 127.0.0.1 port 36648 [preauth]
```

O servidor identificou o usuário como inexistente e registrou o encerramento da conexão antes da conclusão da autenticação.

## 5. Conclusão

A atividade demonstrou como os registros SSH permitem identificar eventos de autenticação, diferenciar acessos bem-sucedidos de tentativas com usuários inválidos e identificar a origem das conexões.

Esses registros podem auxiliar na investigação de comportamentos suspeitos e na detecção de tentativas de acesso não autorizado.
