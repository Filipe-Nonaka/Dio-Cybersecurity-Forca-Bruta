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
O laboratório foi configurado no **VirtualBox** utilizando uma rede interna (*Host-Only*), garantindo total isolamento e segurança.

*   **Atacante:** Kali Linux (IP: `192.168.56.102`)
*   **Alvo:** Metasploitable 2 (IP: `192.168.56.103`)
* **Ferramentas Utilizadas:**
    *   `Medusa` (Automação de testes de autenticação rápida em múltiplos protocolos como FTP e SMB).
    *   `Nmap` (Descoberta de hosts e enumeração de serviços na rede).
    *   `DVWA` (Damn Vulnerable Web Application - ambiente controlado para testes web).
    *   `Hydra` (Automação de força bruta focada em formulários e requisições web, utilizado no cenário do DVWA).


---

## 3. Simulação de Ataques 

### 3.1 Brute Force em FTP
Primeiramente foi realizado um comando para verificar a conexão entre as máquinas virtuais no Host-Only por intermédio do comando:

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
Depois da descoberta de que a porta 21 FTP está disponível iremos realizar um ataque de brute force com a ferramenta ```Medusa```.
Iniciamos criando dois arquivos ```.txt``` que serão as wordlists para o exploit. 

O comando utlizado para a criação das wordlists foram os seguintes:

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
Agora com a ferramenta medusa se descobrirá o usuário e sua senha. O comando utilizado foi o seguinte:

```medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -t 5```

Explicação do comando parâmetro por parâmetro:
   * **medusa**: Ferramenta rápida de força bruta paralela para autenticação em rede (network login cracker).
   * **-h**: Define o host de destino (o endereço IP ou domínio que será testado).
   * **-U**: Especifica o arquivo de texto contendo a lista de nomes de usuários (wordlist).
   * **-P**: Especifica o arquivo de texto contendo a lista de senhas (wordlist).
   * **-M**: Define o módulo ou serviço de rede que será alvo do teste (por exemplo: ftp, ssh, http, smb, entre outros).
   * **-t**: Define o número de threads paralelas (tarefas simultâneas) executadas ao mesmo tempo para acelerar o processo.

<img width="1287" height="373" alt="image" src="https://github.com/user-attachments/assets/c1cfb569-3382-4bf6-ae9f-12fac20580ed" />

O retorno ```2026-12-03 18:42:34 ACCOUNT FOUND: [ftp] Host: 192.168.56.103 User: msfadmin Password: msfadmin [SUCCESS]``` demonstra o usuário e a sua respectiva senha corretamente. 


Após a descoberta da porta 21 FTP (`vsftpd 2.3.4`) e o ataque de brute force para encotrar o usuário **msfadmin** e sua senha **msfadmin** foi realizado o comando que inicia a conexão de rede usando o FTP (File Transfer Protocol) o comando utilizado foi: 

```ftp 192.168.56.103```

Detalhamento do comando:
   * **ftp**: Inicia o cliente interativo de transferência de arquivos (File Transfer Protocol).
   * **192.168.56.103**: O endereço IP do servidor remoto ao qual você deseja se conectar.
Assim que o comando for executado, o servidor normalmente responderá solicitando as credenciais de login anteriormente encontradas.

<img width="430" height="237" alt="image" src="https://github.com/user-attachments/assets/aeaab5e7-1561-46c4-897f-71c1e7f17540" />

---

### 3.2 Ataque Web
O ataque web será ao **DVWA** (Damn Vulnerable Web Application) para iniciar foi aberto o navegador web e digitado o seguinte endereço:

   * ```192.168.56.103/dvwa/login.php```

<img width="1274" height="822" alt="image" src="https://github.com/user-attachments/assets/90dc1347-d3cd-4225-b39f-56ada56aff20" />

---
Após a entrada ao site. Com o painel de Ferramentas do Desenvolvedor (**F12**) e a aba **Network** previamente abertos, submeta credenciais inválidas na interface de autenticação. Em seguida, selecione a requisição HTTP correspondente (geralmente do tipo **POST**) para inspecionar os parâmetros esperados pelo *back-end* e verificar o retorno da resposta de erro (`Login failed`) no própio site.

<img width="1279" height="824" alt="image" src="https://github.com/user-attachments/assets/6e1fa44c-5ca8-4bb2-852f-0f0c282ea281" />

---

