# Análise SMB

Investigação das portas 139 e 445 da máquina Metasploitable 2, identificadas durante o reconhecimento com Nmap.

## 1. Identificação do serviço

**Comando utilizado:**

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

**Resultados:**

| Informação | Resultado |
|---|---|
| Sistema operacional | Unix |
| Implementação SMB | Samba |
| Versão | 3.0.20-Debian |
| Nome da máquina | metasploitable |
| Domínio | localdomain |
| FQDN | metasploitable.localdomain |

**Análise de segurança:**

A identificação da versão 3.0.20 demonstra que o ambiente utiliza uma implementação antiga do Samba.

A exposição do serviço SMB nas portas 139 e 445 permite que dispositivos da rede tentem estabelecer comunicação com o servidor. Por isso, é importante avaliar quais compartilhamentos estão disponíveis, quais permissões são aplicadas e como a autenticação é configurada.

A identificação da versão, isoladamente, não comprova que uma vulnerabilidade específica esteja explorável.

**Ferramenta:** Nmap, script `smb-os-discovery`.

## 2. Enumeração de compartilhamentos

Foi utilizada a ferramenta `smbclient` para identificar os compartilhamentos disponibilizados pelo servidor Samba sem fornecer credenciais.

**Comando utilizado:**

```bash
smbclient -L //192.168.56.102 -N
```

**Resultado:**

O servidor aceitou a conexão anônima e apresentou os seguintes compartilhamentos:

| Compartilhamento | Tipo | Comentário |
|---|---|---|
| print$ | Disk | Printer Drivers |
| tmp | Disk | oh noes! |
| opt | Disk | - |
| IPC$ | IPC | IPC Service |
| ADMIN$ | IPC | IPC Service |

**Análise de segurança:**

A mensagem `Anonymous login successful` confirma que o servidor permite estabelecer uma sessão SMB sem o fornecimento explícito de usuário e senha.

A disponibilização de compartilhamentos durante uma sessão anônima pode representar um risco caso permissões inadequadas permitam acesso a informações ou operações não autorizadas.

A listagem não comprova que todos os compartilhamentos estejam acessíveis para leitura ou escrita. Essas permissões precisam ser avaliadas separadamente.

**Ferramenta:** smbclient.

## 3. Verificação de permissões

Foram realizados testes de listagem, sem alteração de arquivos:

| Compartilhamento | Resultado |
|---|---|
| tmp | Listagem anônima permitida |
| opt | Acesso negado |
| print$ | Acesso negado |

No compartilhamento `tmp`, foram identificados diretórios e arquivos temporários, incluindo `.ICE-unix`, `.X11-unix` e `.X0-lock`.

Nos compartilhamentos `opt` e `print$`, o servidor retornou `NT_STATUS_ACCESS_DENIED`.

## 4. Observações de segurança

A aceitação de sessões anônimas representa uma configuração que merece avaliação, especialmente quando permite enumerar conteúdo de compartilhamentos.

A exposição de informações pode facilitar o reconhecimento do ambiente por usuários não autorizados.

A enumeração não comprova, por si só, permissão de escrita, execução de arquivos ou comprometimento do sistema.

## 5. Recomendações

- Desabilitar acesso anônimo quando não for necessário.
- Restringir compartilhamentos por usuário e grupo.
- Aplicar o princípio do menor privilégio.
- Revisar periodicamente as permissões dos diretórios compartilhados.
- Atualizar o Samba para uma versão mantida e suportada.

## Veja também

- [Reconhecimento](reconnaissance.md)
- [Recomendações de segurança](security-recommendations.md)
