# Análise do DVWA

Análise do módulo Brute Force do Damn Vulnerable Web Application (DVWA), aplicação intencionalmente vulnerável disponibilizada no ambiente Metasploitable 2.

## 1. Acesso à aplicação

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

## 2. Análise do módulo Brute Force

Foi acessado o módulo Brute Force e realizada uma inspeção do código-fonte PHP disponibilizado pela própria aplicação.

Entre os elementos identificados estão:

- Recebimento de usuário e senha por meio de parâmetros GET.
- Utilização de `stripslashes()` e `mysql_real_escape_string()` no tratamento das entradas.
- Utilização de MD5 para transformar a senha antes da consulta ao banco.
- Construção de uma consulta SQL dinâmica.
- Utilização de `sleep(3)` após uma tentativa de autenticação malsucedida.

## 3. Observações de segurança

### 3.1 Envio de credenciais por GET

O código utiliza `$_GET` para receber usuário e senha. Esse mecanismo pode expor credenciais em URLs, histórico do navegador e registros de servidores ou intermediários.

### 3.2 Utilização de MD5

MD5 não é recomendado para armazenamento de senhas. Algoritmos próprios para senhas, como Argon2id e bcrypt, oferecem mecanismos mais adequados para dificultar ataques de recuperação de credenciais.

### 3.3 Consulta SQL dinâmica

Embora exista tratamento de caracteres especiais, a construção manual de consultas SQL não é a abordagem recomendada atualmente. Consultas preparadas, utilizando PDO ou MySQLi, são preferíveis.

### 3.4 Atraso após falha de autenticação

O `sleep(3)` adiciona um atraso após uma tentativa malsucedida, mas não representa, por si só, um mecanismo completo de proteção contra tentativas automatizadas.

Medidas adicionais, como limitação de tentativas, monitoramento, bloqueios temporários e autenticação multifator, são importantes.

### 3.5 APIs antigas

O código utiliza funções da antiga extensão `mysql_*`, removida das versões modernas do PHP.

## 4. Exposição de credenciais por parâmetros GET

Durante o teste manual do formulário Brute Force, foi observado que os parâmetros `username` e `password` são enviados pela URL.

O comportamento foi confirmado pela presença dos parâmetros na barra de endereço após o envio do formulário.

Esse mecanismo pode expor informações sensíveis em históricos de navegação e registros de servidores e intermediários.

Como boa prática, credenciais devem ser enviadas por requisições POST, utilizando HTTPS para proteger a comunicação. Também é importante evitar o registro de senhas em logs.

## Veja também

- [Reconhecimento](reconnaissance.md)
- [Recomendações de segurança](security-recommendations.md)
