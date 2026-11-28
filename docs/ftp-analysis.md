# Análise FTP

Verificação individual dos dois serviços FTP identificados no reconhecimento: vsFTPd 2.3.4 (porta 21) e ProFTPD 1.3.1 (porta 2121).

## 1. Identificação dos serviços

Após identificar dois serviços FTP durante o reconhecimento, foi realizada uma verificação individual das portas 21 e 2121 utilizando Netcat.

**Comandos utilizados:**

```bash
nc -nv 192.168.56.102 21
nc -nv 192.168.56.102 2121
```

**Resultados:**

| Porta | Serviço identificado | Banner |
|---|---|---|
| 21 | vsftpd 2.3.4 | `220 (vsFTPd 2.3.4)` |
| 2121 | ProFTPD 1.3.1 | `220 ProFTPD 1.3.1 Server (Debian)` |

Ambos os serviços aceitaram conexões TCP e apresentaram seus respectivos banners.

**Análise de segurança:**

- Os dois serviços utilizam versões antigas.
- A exposição de banners permite identificar informações sobre a implementação e versão dos servidores.
- O protocolo FTP tradicional não oferece criptografia para credenciais e dados.
- A presença dos serviços exige avaliação de configuração, necessidade operacional e controles de acesso.

A identificação das versões não representa, isoladamente, comprovação de vulnerabilidade explorável.

**Ferramenta:** Netcat (`nc`).

## 2. Verificação de informações e segurança do FTP

Foi utilizado o script `ftp-syst` do Nmap para consultar informações disponibilizadas pelos servidores FTP.

**Comando utilizado:**

```bash
nmap -n -p 21,2121 --script ftp-syst 192.168.56.102
```

**Resultados da porta 21:**

O servidor vsFTPd 2.3.4 informou:

- Sessão identificada como usuário `ftp`.
- Conexão de controle em texto puro.
- Conexões de transferência de dados em texto puro.
- Tempo limite de sessão de 300 segundos.

**Análise de segurança:**

A ausência de criptografia nas conexões de controle e transferência representa um risco para a confidencialidade das informações. Em redes onde o tráfego pode ser observado, comandos, dados e credenciais podem ficar expostos.

O resultado também indicou uma sessão identificada como `ftp`, mas será necessária uma verificação específica para determinar se o acesso anônimo está habilitado.

Na porta 2121, o script não apresentou informações adicionais.

**Conclusão parcial:** a configuração observada na porta 21 apresenta uma deficiência importante de confidencialidade. Recomenda-se substituir FTP sem criptografia por SFTP ou FTPS, conforme a necessidade do ambiente.

## 3. Verificação de suporte a criptografia TLS

Foi realizada uma verificação adicional para identificar possíveis configurações SSL/TLS nos serviços FTP.

**Comando utilizado:**

```bash
nmap -n -p 21,2121 --script ssl-enum-ciphers 192.168.56.102
```

**Resultado:**

O Nmap identificou as duas portas abertas, mas não apresentou informações sobre protocolos ou cifras SSL/TLS.

Também foi realizada uma tentativa de solicitação de TLS por meio do comando `AUTH TLS` na porta 21. O servidor respondeu com o código `530`, informando que exigia autenticação.

**Análise:**

As verificações não identificaram uma negociação TLS bem-sucedida. Entretanto, os resultados não são suficientes para afirmar definitivamente que os serviços não possuem suporte a TLS.

A evidência mais conclusiva até o momento é a informação fornecida pelo próprio vsFTPd por meio do comando `STAT`, indicando que as conexões de controle e transferência de dados são realizadas em texto puro.

**Recomendação:** utilizar protocolos seguros, como SFTP ou FTPS, e desabilitar serviços FTP sem criptografia quando não forem necessários.

## 4. Análise dos recursos do ProFTPD

Foi realizada uma consulta aos recursos disponibilizados pelo servidor ProFTPD 1.3.1, executado na porta 2121.

**Comando utilizado:**

```bash
nc -nv 192.168.56.102 2121
```

Em seguida, foi enviado o comando FTP:

```text
FEAT
```

**Resultado:**

O servidor retornou os seguintes recursos:

- `MDTM`: consulta à data e hora de modificação de arquivos.
- `REST STREAM`: suporte à retomada de transferências.
- `SIZE`: consulta ao tamanho de arquivos.

A resposta `211` confirmou que o servidor disponibilizou sua lista de recursos.

**Análise:** a lista retornada não apresentou o recurso `AUTH TLS`. Será necessária uma verificação adicional para avaliar se o servidor aceita negociação TLS.

## 5. Verificação de TLS no ProFTPD

Foi realizada uma tentativa de negociação TLS diretamente com o servidor ProFTPD 1.3.1, na porta 2121.

**Comando utilizado:**

```bash
nc -nv 192.168.56.102 2121
```

Comando enviado:

```text
AUTH TLS
```

**Resultado:**

```text
500 AUTH not understood
```

O servidor não reconheceu o comando `AUTH TLS`. Além disso, a consulta anterior ao comando `FEAT` não apresentou esse recurso na lista disponibilizada.

**Análise:** não foi possível identificar suporte à negociação TLS no serviço observado. A ausência de criptografia representa um risco potencial à confidencialidade das credenciais e dos dados transferidos.

## 6. Comparação dos serviços FTP

| Característica | vsFTPd (21) | ProFTPD (2121) |
|---|---|---|
| Versão | 2.3.4 | 1.3.1 |
| Banner | Identificado | Identificado |
| Informações FTP | `STAT` disponível | `FEAT` disponível |
| AUTH TLS | Resposta 530 | Resposta 500 |
| Texto puro | Confirmado pelo STAT | Não confirmado diretamente |

**Conclusão parcial:** ambos os serviços apresentam versões antigas e não demonstraram uma negociação TLS bem-sucedida durante os testes realizados. O vsFTPd confirmou explicitamente a transmissão em texto puro. Para o ProFTPD, a ausência de negociação TLS foi observada, mas ainda não houve confirmação direta do formato de transmissão.

## Veja também

- [Reconhecimento](reconnaissance.md)
- [Recomendações de segurança](security-recommendations.md)
