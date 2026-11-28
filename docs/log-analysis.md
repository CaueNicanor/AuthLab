## 5. Análise de eventos de autenticação SSH

### Objetivo

Investigar os registros do serviço SSH no Kali Linux, identificando autenticações bem-sucedidas, usuários inexistentes, encerramentos de conexão e avisos do sistema.

### Coleta e filtragem dos registros

Foi utilizado o `journalctl` em conjunto com `grep` para filtrar eventos relevantes:

```bash
sudo journalctl -u ssh --since today --no-pager | grep -E "Accepted password|Invalid user|Failed password|Connection closed"
```

Foram identificados os seguintes eventos:

- `Accepted password`: autenticação bem-sucedida do usuário `kali`.
- `Invalid user`: tentativa de conexão utilizando o usuário inexistente `usuario_inexistente`.
- `Connection closed`: encerramento da conexão antes da conclusão da autenticação.
- Nenhum registro de `Failed password` foi encontrado.

### Identificação da origem

Os eventos analisados apresentaram o endereço `127.0.0.1`, correspondente ao endereço de loopback da própria máquina Kali.

Também foram utilizados `awk`, `sort` e `uniq -c` para extrair, organizar e contar ocorrências por endereço IP.

### Análise de prioridade

Foi executado:

```bash
sudo journalctl -u ssh -p warning --since today --no-pager
```

O resultado apresentou o aviso:

```text
gkr-pam: unable to locate daemon control file
```

A mensagem está relacionada à integração do GNOME Keyring com o PAM. Não foram encontradas evidências de falha na autenticação SSH associadas a esse aviso.

### Conclusão

A análise demonstrou como os registros do SSH permitem identificar e diferenciar autenticações válidas, usuários inexistentes e encerramentos de conexão.

Os testes foram realizados localmente, na própria máquina Kali, em ambiente controlado. Não foram realizadas tentativas sistemáticas de adivinhação de senhas.

A atividade também demonstrou a utilização de ferramentas nativas do Linux para filtragem, extração e contagem de eventos, contribuindo para práticas de monitoramento e auditoria de segurança.
