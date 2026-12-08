# Dio-Cybersecurity-Brute-Force
## Laboratório de Testes de Intrusão: Brute Force e Mitigação (DIO)

Documentação do projeto prático desenvolvido para o curso de **Cybersecurity do Zero à Prática** (Santander / DIO), focado em simulação de ataques de força bruta, análise de vulnerabilidades e recomendações de segurança.

---

## Sumário
1. [Sobre o Desafio](#-sobre-o-desafio)
2. [Arquitetura e Configuração do Ambiente](#-arquitetura-e-configuração-do-ambiente)
3. [Simulação de Ataques (Passo a Passo)](#-simulação-de-ataques-passo-a-passo)
   - [1. Força Bruta em FTP](#1-força-bruta-em-ftp)
   - [2. Autenticação e Força Bruta em Aplicação Web (DVWA)](#2-autenticação-e-força-bruta-em-aplicação-web-dvwa)
   - [3. Password Spraying em SMB](#3-password-spraying-em-smb)
4. [Medidas de Prevenção e Mitigação](#-medidas-de-prevenção-e-mitigação)
5. [Conclusão e Aprendizados](#-conclusão-e-aprendizados)

---

##  1. Sobre o Desafio
O objetivo deste laboratório foi aplicar conceitos práticos de testes de intrusão utilizando um ambiente isolado (controlado). Foram simulados cenários de **força bruta** e **password spraying** contra diferentes serviços, utilizando o **Kali Linux** como estação de ataques e o **Metasploitable 2** como alvo vulnerável.

---

## 2. Arquitetura e Configuração do Ambiente
O laboratório foi configurado no VirtualBox utilizando uma rede do tipo Host-Only (somente hospedeiro), permitindo a comunicação entre as máquinas virtuais e o computador hospedeiro, mantendo o ambiente isolado de redes externas.

*   **Atacante:** Kali Linux (IP: `192.168.56.102`)
*   **Alvo:** Metasploitable 2 (IP: `192.168.56.103`)
* **Ferramentas Utilizadas:**
    *   `Medusa` (Automação de testes de autenticação rápida em múltiplos protocolos como FTP e SMB).
    *   `Nmap` (Descoberta de hosts e enumeração de serviços na rede).
    *   `DVWA` (Damn Vulnerable Web Application - ambiente controlado para testes web).
    *   `Hydra` (Automação de força bruta focada em formulários e requisições web, utilizado no cenário do DVWA).
    *   `Enum4linux` (Enumeração de informações de sistemas e serviços SMB.)
    *   `smbclient`  (Cliente de linha de comando para consultar e interagir com compartilhamentos SMB.) 
---

## 3. Simulação de Ataques 

### 3.1 Brute Force em FTP
**Brute Force em FTP:** Consiste na realização de tentativas sistemáticas de autenticação no serviço FTP (File Transfer Protocol), utilizando diferentes combinações de nomes de usuários e senhas. Seu objetivo é identificar credenciais válidas que possibilitem o acesso não autorizado ao servidor e aos arquivos compartilhados, comprometendo a segurança e a confidencialidade das informações.

Inicialmente, foi realizada a verificação da conectividade entre as máquinas virtuais por meio da rede Host-Only, utilizando um comando de teste de comunicação. Essa etapa teve como objetivo confirmar a comunicação entre os dispositivos antes de iniciar os testes de autenticação no serviço FTP.

```ping -c 3 192.168.56.103```

Explicação do comando parâmetro a parâmetro:
 * **ping**: Utilitário de rede utilizado para verificar a conectividade e o tempo de resposta entre máquinas.
 * **-c 3**: Define a contagem (count) exata de pacotes ICMP a serem enviados antes de encerrar o comando automaticamente (neste caso, 3 pacotes).
 * **192.168.56.103**: Endereço IP do host de destino que está sendo testado.

<img width="530" height="170" alt="image" src="https://github.com/user-attachments/assets/f506eedb-024f-45b9-82e3-f2e3cc899490" />

---
O ataque de brute force em FTP (File Transfer Protocol) iniciou-se com um comando de scan com a ferramenta ```Nmap``` para encontrar as portas abertas e analisar se a porta FTP está disponível. 

Foi utilizado o Nmap para realizar a análise, através do seguinte comando:

```nmap -sV -p 21,22,80,445,139 192.168.56.103```

Detalhamento do comando:
 
 * **nmap**: Ferramenta de varredura de rede e auditoria de segurança utilizada para descobrir hosts e serviços ativos.
 * **-sV**: Habilita a detecção de versão (Service Version), indicando ao Nmap que ele deve interagir com as portas abertas para descobrir quais softwares e versões exatas estão rodando em cada uma delas.
 * **-p 21,22,80,445,139**: Especifica uma lista exata de portas a serem escaneadas, economizando tempo ao ignorar as outras milhares de portas padrão:
   * **Porta 21**: FTP (File Transfer Protocol).
   * **Porta 22**: SSH (Secure Shell).
   * **Porta 80**: HTTP (Servidor Web).
   * **Portas 445 e 139**: SMB (Server Message Block / Compartilhamento de arquivos e impressoras do Windows).
   * **192.168.56.103**: Endereço IP do host de destino que será alvo da varredura.

<img width="1100" height="315" alt="image" src="https://github.com/user-attachments/assets/0a37e0ea-c286-487f-9eba-e3f42d31bc0a" />

---
Depois da descoberta de que a porta 21 do FTP está disponível, iremos realizar um ataque de brute force com a ferramenta ```Medusa```.
Iniciamos criando dois arquivos ```.txt``` que serão as wordlists para o exploit. 

Os comandos utilizados para a criação das wordlists foram os seguintes:

<img width="652" height="126" alt="image" src="https://github.com/user-attachments/assets/892b9244-9d7c-4d24-83a4-2f49b6e1a5e5" />


Descrição do comando ```echo -e "user\nmsfadmin\nadmin\nroot" > user.txt``` :
   * **echo**: Utilitário de linha de comando utilizado para exibir uma linha de texto ou string na saída padrão (terminal).
   * **-e**: Habilita a interpretação de caracteres de escape (barras invertidas) dentro da string de texto.
   * **"user\nmsfadmin\nadmin\nroot"**: A sequência de texto que será escrita. O caractere especial \n representa uma quebra de linha (newline), fazendo com que cada palavra fique posicionada em uma linha separada.
   * **>**: Operador de redirecionamento de saída. Em vez de exibir o texto na tela, ele direciona o resultado para um arquivo (criando o arquivo caso ele não exista, ou sobrescrevendo o conteúdo caso já exista).
  * **user.txt**: Nome do arquivo de texto onde a lista de possíveis nomes de usuários será salva.
     
Resultado gerado dentro do arquivo **user.txt**:

<img width="643" height="206" alt="image" src="https://github.com/user-attachments/assets/742ebf12-2070-422f-8d92-41eed88ab64d" />

Descrição do comando ```echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt ```
   * **echo**: Utilitário de linha de comando utilizado para exibir uma linha de texto ou string na saída padrão (terminal).
   * **-e**: Habilita a interpretação de caracteres de escape (barras invertidas) dentro da string de texto.
   * **"123456\npassword\nqwerty\nmsfadmin"**: A sequência de texto que será escrita. O caractere especial \n representa uma quebra de linha (newline), fazendo com que cada palavra fique posicionada em uma linha separada.
   * **>**: Operador de redirecionamento de saída. Em vez de exibir o texto na tela, ele direciona o resultado para um arquivo (criando o arquivo caso ele não exista, ou sobrescrevendo o conteúdo caso já exista).
  * **pass.txt**: Nome do arquivo de texto onde a lista de possíveis senhas de usuários será salva.
    
Resultado gerado dentro do arquivo **pass.txt**:

<img width="648" height="213" alt="image" src="https://github.com/user-attachments/assets/a29759ba-4370-4144-8dfe-1e0de007c1dd" />

---
Agora, com a ferramenta Medusa, será possível descobrir o usuário e sua senha. O comando utilizado foi o seguinte:

```medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -t 5```

Explicação do comando parâmetro por parâmetro:
   * **medusa**: Ferramenta rápida de força bruta paralela para autenticação em rede (network login cracker).
   * **-h**: Define o host de destino (o endereço IP ou domínio que será testado).
   * **-U**: Especifica o arquivo de texto contendo a lista de nomes de usuários (wordlist).
   * **-P**: Especifica o arquivo de texto contendo a lista de senhas (wordlist).
   * **-M**: Define o módulo ou serviço de rede que será alvo do teste (por exemplo: ftp, ssh, http, smb, entre outros).
   * **-t**: Define o número de threads paralelas (tarefas simultâneas) executadas ao mesmo tempo para acelerar o processo.

<img width="1287" height="373" alt="image" src="https://github.com/user-attachments/assets/c1cfb569-3382-4bf6-ae9f-12fac20580ed" />

O retorno ```2026-12-03 18:42:34 ACCOUNT FOUND: [ftp] Host: 192.168.56.103 User: msfadmin Password: msfadmin [SUCCESS]``` demonstra corretamente o usuário e sua respectiva senha. 


Após a descoberta da porta 21 do FTP (`vsftpd 2.3.4`) e a realização do ataque de brute force para encontrar o usuário **msfadmin** e sua senha **msfadmin**, foi executado o comando para iniciar a conexão de rede usando o FTP (File Transfer Protocol). O comando utilizado foi: 

```ftp 192.168.56.103```

Detalhamento do comando:
   * **ftp**: Inicia o cliente interativo de transferência de arquivos (File Transfer Protocol).
   * **192.168.56.103**: O endereço IP do servidor remoto ao qual você deseja se conectar.
Assim que o comando for executado, o servidor normalmente responderá solicitando as credenciais de login anteriormente encontradas.

<img width="430" height="237" alt="image" src="https://github.com/user-attachments/assets/aeaab5e7-1561-46c4-897f-71c1e7f17540" />

---

### 3.2 Autenticação e Força Bruta em Aplicação Web (DVWA)
**Ataque Web:** Consiste na exploração de vulnerabilidades presentes em aplicações web, como falhas de autenticação, configurações inadequadas e validação insuficiente de dados. Seu objetivo pode envolver o acesso não autorizado, comprometimento de informações e exploração de funcionalidades da aplicação, colocando em risco a confidencialidade, a integridade e a disponibilidade dos dados.

O teste de segurança será realizado na aplicação **DVWA** (Damn Vulnerable Web Application), um ambiente web intencionalmente vulnerável, desenvolvido para fins educacionais e de prática em testes de segurança. Inicialmente, foi aberto o navegador web e inserido o seguinte endereço para acessar a aplicação:

   * ```192.168.56.103/dvwa/login.php```

<img width="1274" height="822" alt="image" src="https://github.com/user-attachments/assets/90dc1347-d3cd-4225-b39f-56ada56aff20" />

---
Após entrar no site, com o painel de Ferramentas do Desenvolvedor (**F12**) e a aba **Network** previamente abertos, submeta credenciais inválidas na interface de autenticação. Em seguida, selecione a requisição HTTP correspondente (geralmente do tipo **POST**) para inspecionar os parâmetros esperados pelo *back-end* e verificar o retorno da resposta de erro (`Login failed`) no próprio site.

<img width="1279" height="824" alt="image" src="https://github.com/user-attachments/assets/6e1fa44c-5ca8-4bb2-852f-0f0c282ea281" />

---
Agora, com as informações coletadas, utilizaremos a ferramenta `hydra` para fazer o ataque de brute force.

O comando para o exploit é:

`hydra -L user.txt -P pass.txt 192.168.56.103 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"`

<img width="1541" height="190" alt="image" src="https://github.com/user-attachments/assets/f348a26e-d6a6-4538-8114-48dc22403dc3" />

**Explicação do comando parâmetro por parâmetro:**

   * **hydra**: Ferramenta de auditoria de segurança utilizada para testar mecanismos de autenticação em diferentes serviços e protocolos de rede.
   * **-L**: Especifica o arquivo de texto contendo a lista de nomes de usuários (*usernames*) que serão utilizados na análise.
   * **-P**: Especifica o arquivo de texto contendo a lista de senhas (*passwords*) utilizadas durante os testes de autenticação.
   * **192.168.56.103**: Define o endereço IP do host de destino, ou seja, o equipamento no qual a aplicação está hospedada.
   * **http-post-form**: Define o módulo de autenticação HTTP POST, utilizado para analisar formulários de login em aplicações web.
   * **/dvwa/login.php**: Especifica o caminho do endpoint responsável pelo processamento das requisições de autenticação na aplicação DVWA.
   * **username=^USER^**: Identifica o campo destinado ao nome de usuário. O marcador `^USER^` representa o valor proveniente da lista de usuários.
   * **password=^PASS^**: Identifica o campo destinado à senha. O marcador `^PASS^` representa o valor proveniente da lista de senhas.
   * **Login=Login**: Representa o parâmetro associado ao botão de envio do formulário de autenticação.
   * **Login failed**: Define uma cadeia de caracteres utilizada como indicador de falha na autenticação, permitindo identificar respostas que contenham essa mensagem.

O comando retornou `[80][http-post-form] host: 192.168.56.103   login: admin   password: password`, demonstrando perfeitamente a porta 80 HTTP, o módulo de autentificação, o host e, por fim, o usuário e sua respectiva senha!
Após descobrir as credenciais, conseguimos acessar o website apenas submetendo-as.

---
### 3.3 Password Spraying em SMB
**Ataque SMB (Server Message Block):** Consiste na exploração de vulnerabilidades ou falhas de configuração no protocolo SMB, responsável pelo compartilhamento de arquivos, impressoras e recursos em redes. Seu objetivo pode envolver a obtenção de acesso não autorizado, comprometimento de credenciais e exploração de recursos compartilhados, representando riscos à integridade, à confidencialidade e à disponibilidade das informações.

Como etapa inaugural do procedimento, realiza-se o mapeamento dos usuários presentes no sistema-alvo por meio da execução do comando `enum4linux -a 192.168.56.103 | tee enum4linux_output.txt`.

Considerando a extensão das informações retornadas pela ferramenta, emprega-se o comando `less enum4linux_output.txt`, possibilitando uma visualização mais organizada do conteúdo e facilitando a identificação da seção correspondente aos usuários enumerados.

<img width="335" height="584" alt="image" src="https://github.com/user-attachments/assets/c9968edd-58f9-4683-b44b-d91bba9f9c76" />

Após a identificação dos usuários, foram selecionadas as contas **user**, **msfadmin** e **service**, as quais foram utilizadas como referência para a elaboração de uma **wordlist** de usuários. Para sua criação, emprega-se o comando `echo -e "user\nmsfadmin\nservice"`, responsável por registrar cada identificador em uma linha distinta, estruturando a lista para utilização nas etapas subsequentes.


**Explicação do comando parâmetro por parâmetro:**

   * **echo**: Utilitário de linha de comando utilizado para exibir ou gravar uma sequência de caracteres.
   * **-e**: Habilita a interpretação de caracteres especiais, permitindo utilizar sequências como `\n` para representar quebras de linha.
   * **"user\nmsfadmin\nservice"**: Sequência de nomes de usuários que será armazenada, sendo cada nome separado por uma quebra de linha (`\n`).
   * **user, msfadmin e service**: Representam os nomes de usuários incluídos na lista (*wordlist*).

<img width="441" height="52" alt="image" src="https://github.com/user-attachments/assets/b70a0503-2b98-4472-8aee-9a6bd3209b41" />

---

Na sequência, procedeu-se à elaboração da *wordlist* de senhas destinada à etapa de *Password Spraying*, reunindo as credenciais previamente selecionadas: **password**, **123456**, **Welcome123** e **msfadmin**. Para sua estruturação, foi utilizado o comando `echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt`, responsável por organizar cada entrada individualmente, dispondo-as em linhas distintas.


**Explicação do comando parâmetro por parâmetro:**

   * **echo**: Comando do sistema operacional responsável por exibir o conteúdo textual informado no terminal.
   * **-e**: Habilita a interpretação de sequências de escape presentes na cadeia de caracteres, permitindo a utilização de caracteres especiais.
   * **"password\n123456\nWelcome123\nmsfadmin"**: Define o conjunto de valores que comporão a *wordlist*, delimitando cada entrada por meio de quebras de linha.
   * **\n**: Sequência de escape que representa uma quebra de linha (*newline*), fazendo com que cada senha seja posicionada individualmente.
   * **password, 123456, Welcome123 e msfadmin**: Representam as senhas previamente selecionadas para compor a lista de verificação.
   * **>**: Operador de redirecionamento de saída, responsável por direcionar o conteúdo gerado para um arquivo, criando-o ou sobrescrevendo seu conteúdo caso já exista.
   * **senhas_spray.txt**: Nome do arquivo de texto utilizado para armazenar a lista de senhas (*wordlist*) que será utilizada no cenário de *Password Spraying*.

<img width="609" height="52" alt="image" src="https://github.com/user-attachments/assets/b54e008c-aa05-48be-a8b0-823688c2a314" />

---
Em seguida, foi realizada a etapa de teste de autenticação no serviço SMB (Server Message Block), utilizando a ferramenta Medusa para simular tentativas de acesso por meio de credenciais previamente identificadas. 

O comando utilizado foi:

   `medusa -h 192.168.56.103 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50`


**Explicação do comando parâmetro por parâmetro:**

   * **medusa**: Ferramenta de auditoria de segurança utilizada para realizar testes automatizados de autenticação em diferentes serviços e protocolos de rede.
   * **-h**: Define o host de destino, especificando o endereço IP ou domínio do equipamento que será analisado.
   * **-U**: Especifica o arquivo de texto contendo a lista de nomes de usuários (*usernames*) utilizados nos testes de autenticação.
   * **-P**: Especifica o arquivo de texto contendo a lista de senhas (*passwords*) que serão utilizadas nas tentativas de autenticação.
   * **-M**: Define o módulo de autenticação correspondente ao serviço que será analisado.
   * **smbnt**: Identifica o módulo utilizado pela Medusa para realizar testes de autenticação no serviço SMB/NTLM.
   * **-t**: Define o número de tarefas paralelas executadas simultaneamente por host.
   * **-T**: Define o número máximo de hosts que podem ser testados simultaneamente.

<img width="1293" height="287" alt="image" src="https://github.com/user-attachments/assets/fac3deb0-3388-4a9d-9f92-275803aead1d" />

---
Após a execução do comando, a ferramenta Medusa retornou uma mensagem de sucesso (**ACCOUNT FOUND**), identificando uma combinação válida de credenciais para o serviço SMB. Dessa forma, foi possível identificar o usuário **msfadmin** e sua respectiva senha **msfadmin**, confirmando a autenticação bem-sucedida e a permissão de acesso ao compartilhamento administrativo `ADMIN$`.

`2026-12-07 19:29:17 ACCOUNT FOUND: [smbnt] Host: 192.168.56.103 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`

Após a identificação das credenciais válidas, foi realizada a consulta aos compartilhamentos disponibilizados pelo serviço SMB, utilizando o usuário **msfadmin** e sua respectiva senha. Para isso, foi utilizado o cliente `smbclient` por meio do seguinte comando:
   `smbclient -L //192.168.56.103 -U msfadmin`

**Explicação do comando parâmetro por parâmetro:**

   * **smbclient**: Ferramenta de linha de comando utilizada para estabelecer comunicação com servidores SMB e interagir com compartilhamentos de arquivos em rede.
   * **-L**: Parâmetro responsável por solicitar a listagem dos compartilhamentos disponíveis no servidor SMB.
   * **//192.168.56.103**: Define o endereço IP do servidor de destino que será consultado.
   * **-U**: Especifica o usuário que será utilizado para realizar a autenticação no servidor.
   * **msfadmin**: Nome da conta de usuário utilizada para autenticar a solicitação. A respectiva senha será solicitada durante a execução do comando.

<img width="387" height="67" alt="image" src="https://github.com/user-attachments/assets/4a95991f-2ff6-4c9c-a63a-ef3bd707cca8" />

Resultado encontrado:

<img width="806" height="338" alt="image" src="https://github.com/user-attachments/assets/36d13570-8a9b-415c-a400-999be3e73962" />

Com a execução do comando, foi possível autenticar-se no servidor SMB utilizando as credenciais identificadas e consultar os compartilhamentos disponibilizados pelo sistema, concluindo a etapa de enumeração e verificação de acesso ao serviço.

---

## **4. Medidas de Prevenção e Mitigação**

As simulações realizadas demonstraram como mecanismos de autenticação vulneráveis podem permitir acessos não autorizados a serviços e aplicações. Para reduzir esses riscos, é fundamental implementar medidas de segurança que dificultem ataques de força bruta e *password spraying*, além de fortalecer o controle de acesso aos recursos da rede.

**Principais medidas de prevenção e mitigação:**

   * **Políticas de senhas fortes:** Estabelecer requisitos para a criação de senhas, priorizando combinações complexas, extensas e difíceis de adivinhar, evitando credenciais previsíveis ou padrões comuns.
   * **Autenticação multifator (MFA):** Implementar uma camada adicional de autenticação, exigindo uma segunda forma de verificação além da senha, dificultando acessos indevidos mesmo quando as credenciais são comprometidas.
   * **Limitação de tentativas de login:** Configurar mecanismos de bloqueio temporário ou restrição de tentativas consecutivas de autenticação, reduzindo a eficácia de ataques de força bruta.
   * **Monitoramento e registro de atividades:** Manter logs de autenticação e monitorar tentativas consecutivas de acesso malsucedidas, permitindo identificar comportamentos suspeitos e possíveis ataques.
   * **Restrição de acesso aos serviços:** Limitar o acesso aos serviços FTP e SMB somente aos dispositivos e usuários autorizados, utilizando regras de firewall e segmentação de rede.
   * **Utilização de protocolos seguros:** Priorizar protocolos com criptografia, como SFTP em substituição ao FTP tradicional, protegendo as credenciais e os dados transmitidos durante a comunicação.
   * **Proteção do serviço SMB:** Desabilitar versões inseguras do protocolo SMB, restringir o compartilhamento de arquivos e impressoras e aplicar permissões adequadas aos usuários.
   * **Atualizações e correções de segurança:** Manter sistemas operacionais, aplicações web e serviços de rede atualizados, corrigindo vulnerabilidades conhecidas que possam ser exploradas por invasores.

A aplicação dessas medidas contribui para reduzir a superfície de ataque, dificultar tentativas de autenticação indevidas e proteger os recursos e informações presentes na infraestrutura.

---

## **5. Conclusão e Aprendizados**

O desenvolvimento deste laboratório possibilitou compreender, na prática, como ataques de força bruta e *password spraying* podem comprometer mecanismos de autenticação em diferentes serviços e aplicações. Por meio da utilização de ferramentas como Nmap, Medusa, Hydra e Enum4linux, foi possível explorar conceitos de reconhecimento, enumeração de usuários e análise de mecanismos de autenticação.

As atividades realizadas demonstraram a importância de manter políticas de senhas adequadas, restringir o acesso aos serviços de rede e implementar mecanismos de monitoramento e proteção contra tentativas sucessivas de login. Também foi possível compreender como credenciais fracas ou configurações inadequadas podem representar riscos significativos à segurança de uma infraestrutura.

Conclui-se que a realização de testes de intrusão em ambientes controlados é fundamental para identificar vulnerabilidades, compreender possíveis métodos de exploração e desenvolver estratégias de prevenção e mitigação. Dessa forma, o laboratório contribuiu para consolidar os conhecimentos teóricos e práticos relacionados à segurança da informação, reforçando a importância de uma postura preventiva na proteção de sistemas e redes.
