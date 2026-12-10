\# Simulação de Ataque de Brute Force com Medusa e Kali Linux



Projeto prático desenvolvido para o bootcamp \*\*Santander - Cibersegurança do Zero à Prática\*\* na \[DIO](https://www.dio.me), com o objetivo de simular ataques de força bruta e \*password spraying\* em ambiente controlado utilizando \*\*Kali Linux\*\* e \*\*Medusa\*\*, além de propor medidas de prevenção.



> ⚠️ \*\*Aviso:\*\* Todos os testes foram executados exclusivamente em ambiente de laboratório isolado (rede \*Host-Only\* no VirtualBox), com fins educacionais.



\---



\## 🛠️ Ambiente Utilizado



\- \*\*Virtualizador:\*\* Oracle VirtualBox (rede interna \*Host-Only\*)

\- \*\*Máquina Atacante:\*\* Kali Linux

\- \*\*Máquina Alvo:\*\* Metasploitable 2 (`192.168.56.102`)

\- \*\*Ferramenta Principal:\*\* Medusa v2.3



!\[IP do Metasploitable 2](images/01-ambiente-ip.png)



\---



\## 📄 Wordlists Utilizadas



Para os testes, foram criadas duas wordlists simples no Kali Linux dentro da pasta `\~/projetoMedusa`:



\- `users.txt`:

&#x20; ```text

&#x20; root

&#x20; admin

&#x20; msfadmin

&#x20; user

&#x20; ```



\- `passwords.txt`:

&#x20; ```text

&#x20; 123456

&#x20; password

&#x20; admin

&#x20; msfadmin

&#x20; teste

&#x20; ```



\---



\## 🎯 Cenários Executados



\### 1. Força Bruta em FTP

Ataque de força bruta contra o serviço FTP do Metasploitable 2 utilizando o módulo `ftp` do Medusa:



```bash

medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M ftp -t 6

```



\*\*Resultado:\*\* Credencial válida encontrada:

\- \*\*Usuário:\*\* `msfadmin` | \*\*Senha:\*\* `msfadmin` (`\[SUCCESS]`)



!\[Ataque Brute Force em FTP](images/02-ataque-ftp.png)



\---



\### 2. Automação em Formulário Web (DVWA)

Simulação de ataque contra a tela de login do \*\*DVWA\*\* (`http://192.168.56.102/dvwa/login.php`).



Durante os testes, foram observados dois comportamentos importantes na prática:

\- Ao utilizar o módulo `-M web-form`, o servidor retornou `error code 302` devido ao redirecionamento HTTP da página de login do DVWA.

\- Ao reproduzir o comando com o módulo `-M http`:

&#x20; ```bash

&#x20; medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^\&password=^PASS^\&Login=Login' -m 'FAIL=Login failed' -t 6

&#x20; ```

&#x20; O módulo `http` (voltado para autenticação HTTP Basic) ignorou os parâmetros de formulário (`PAGE`, `FORM`, `FAIL`) e gerou falsos positivos, demonstrando na prática a importância de validar os resultados obtidos por ferramentas automatizadas.



!\[Teste em Formulário Web DVWA](images/03-ataque-dvwa.png)



\---



\### 3. Password Spraying em SMB

Ataque de \*password spraying\* contra o serviço SMB utilizando o módulo `smbnt` do Medusa (testando poucas senhas contra uma lista de usuários para evitar bloqueios de conta):



```bash

medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M smbnt -t 2 -T 50

```



\*\*Resultado:\*\* Credencial válida encontrada com acesso administrativo:

\- \*\*Usuário:\*\* `msfadmin` | \*\*Senha:\*\* `msfadmin` (`\[SUCCESS (ADMIN$ - Access Allowed)]`)



!\[Password Spraying em SMB](images/04-ataque-smb.png)



\---



\## 🛡️ Medidas de Mitigação e Prevenção



Para proteger sistemas contra ataques de força bruta e \*password spraying\*, recomenda-se:



1\. \*\*Política de Senhas Fortes:\*\* Exigir senhas longas, complexas e únicas, evitando senhas padrão (como `msfadmin`, `123456` ou `password`).

2\. \*\*Bloqueio de Conta e Rate Limiting:\*\* Limitar a quantidade de tentativas de login malsucedidas por IP ou usuário (ex.: `fail2ban`).

3\. \*\*Autenticação Multifator (MFA):\*\* Adicionar uma segunda camada de verificação para impedir o acesso mesmo se a senha for descoberta.

4\. \*\*Desativar Serviços Desnecessários:\*\* Manter apenas os serviços essenciais ativos e restringir o acesso a portas sensíveis (como FTP `21` e SMB `445`) por meio de firewall.

5\. \*\*Monitoramento e Logs:\*\* Acompanhar logs de autenticação para identificar picos de falhas de login rapidamente.

