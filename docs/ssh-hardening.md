# SSH Hardening — Endurecimento da Autenticação

## 1. Objetivo

Esta etapa teve como objetivo aplicar medidas de endurecimento (hardening) no serviço SSH da máquina Kali Linux, reduzindo a exposição a tentativas de autenticação baseadas em senha.

A atividade envolveu a geração de um par de chaves criptográficas Ed25519, configuração da autenticação por chave pública e desativação da autenticação por senha.

**Importante:** esta configuração foi aplicada à máquina Kali Linux, utilizada como ambiente de administração e auditoria, e não à máquina Metasploitable 2.

## 2. Verificação inicial

Antes das alterações, foram consultadas as configurações efetivas do servidor SSH:

```bash
sudo sshd -T | grep -Ei "permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries"
```

Valores identificados:

```text
MaxAuthTries 6
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication yes
```

A autenticação por senha estava habilitada, enquanto a autenticação por chave pública também estava disponível.

## 3. Geração do par de chaves

Foi gerado um par de chaves utilizando o algoritmo Ed25519:

```bash
ssh-keygen -t ed25519 -C "authlab-kali"
```

Os arquivos gerados foram:

- `~/.ssh/id_ed25519`: chave privada.
- `~/.ssh/id_ed25519.pub`: chave pública.

A chave privada permaneceu armazenada localmente e protegida por permissões restritivas.

Permissões verificadas:

```text
-rw------- id_ed25519
-rw-r--r-- id_ed25519.pub
```

## 4. Instalação da chave pública

A chave pública foi instalada na conta utilizada pelo servidor SSH:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub kali@127.0.0.1
```

A operação foi concluída com sucesso:

```text
Number of key(s) added: 1
```

O arquivo `~/.ssh/authorized_keys` foi criado para armazenar a chave pública autorizada.

Permissão verificada:

```text
-rw------- authorized_keys
```

## 5. Teste inicial de autenticação por chave

Antes de desativar a autenticação por senha no servidor, foi realizado um teste forçando o cliente SSH a utilizar exclusivamente a chave pública:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no kali@127.0.0.1
```

O acesso foi realizado com sucesso, confirmando que o servidor aceitava a chave gerada.

## 6. Desativação da autenticação por senha

O arquivo de configuração do servidor foi editado:

```bash
sudo nano /etc/ssh/sshd_config
```

A diretiva foi definida como:

```text
PasswordAuthentication no
```

Após a alteração, a configuração foi validada:

```bash
sudo sshd -t
```

O comando não apresentou mensagens de erro.

Em seguida, o serviço SSH foi recarregado:

```bash
sudo systemctl reload ssh
```

A configuração efetiva foi conferida:

```bash
sudo sshd -T | grep -i passwordauthentication
```

Resultado:

```text
passwordauthentication no
```

## 7. Testes após o hardening

Foram realizados dois testes para verificar o comportamento do servidor após a alteração.

### 7.1 Autenticação por chave pública

Comando:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no kali@127.0.0.1
```

**Resultado:** acesso realizado com sucesso.

### 7.2 Tentativa de autenticação por senha

Comando:

```bash
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no kali@127.0.0.1
```

**Resultado:** acesso negado pelo servidor.

Os resultados demonstraram que a autenticação por chave pública continuou funcionando, enquanto a autenticação por senha foi bloqueada.

## 8. Resultado e recomendações

O procedimento demonstrou a aplicação prática de medidas de hardening no serviço SSH.

Medidas implementadas:

- Utilização de chaves Ed25519 para autenticação.
- Armazenamento protegido da chave privada.
- Controle das permissões dos arquivos de autenticação.
- Desativação da autenticação por senha.
- Validação da configuração antes de recarregar o serviço.
- Testes de acesso para verificar o comportamento após a alteração.

Como recomendações adicionais, destacam-se:

- Manter o sistema operacional e o OpenSSH atualizados.
- Proteger a chave privada com uma passphrase.
- Restringir o acesso SSH a interfaces e redes confiáveis.
- Monitorar logs de autenticação para identificar atividades suspeitas.
- Manter um procedimento de recuperação de acesso antes de alterações futuras.

**Conclusão:** o hardening foi aplicado e validado com sucesso no ambiente Kali Linux do laboratório AuthLab. A atividade complementa a auditoria inicial, demonstrando não apenas a identificação de riscos, mas também a aplicação e validação de medidas defensivas.
