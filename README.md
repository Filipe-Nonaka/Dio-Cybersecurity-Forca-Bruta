# Dio-Cybersecurity-Brute-Force
## Laboratório de Testes de Intrusão: Força Bruta e Mitigação (DIO)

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

### 3.1 Força Bruta em FTP
Primeiramente foi realizado um comando para verificar a conexão entre as máquinas virtuais no Host-Only por intermédio do comando:

```ping -c 3 192.168.56.103```

Explicação do comando parâmetro a parâmetro:
 * **ping**: Utilitário de rede utilizado para verificar a conectividade e o tempo de resposta entre máquinas.
 * **-c 3**: Define a contagem (count) exata de pacotes ICMP a serem enviados antes de encerrar o comando automaticamente (neste caso, 3 pacotes).
 * **192.168.56.103**: Endereço IP do host de destino que está sendo testado.

<img width="530" height="170" alt="image" src="https://github.com/user-attachments/assets/f506eedb-024f-45b9-82e3-f2e3cc899490" />


O ataque em força bruta em FTP (File Transfer Protocol) começou com um comando de scan com a ferramenta ```Nmap``` para encontrar as portas abertar e analisar se a porta FTP está disponível. Foi utilizado o Nmap para realizar a análise, através do seguinte comando:

```nmap -sV -p 21,22,80,445,139 192.168.56.103```

Detalhamento do comando:
nmap: Ferramenta de varredura de rede e auditoria de segurança utilizada para descobrir hosts e serviços ativos.
 * **-sV**: Habilita a detecção de versão (Service Version), indicando ao Nmap que ele deve interagir com as portas abertas para descobrir quais softwares e versões exatas estão rodando em cada uma delas.
 * **-p 21,22,80,445,139**: Especifica uma lista exata de portas a serem escaneadas, economizando tempo ao ignorar as outras milhares de portas padrão:
   * **Porta 21**: FTP (File Transfer Protocol).
   * **Porta 22**: SSH (Secure Shell).
   * **Porta 80**: HTTP (Servidor Web).
   * **Portas 445 e 139**: SMB (Server Message Block / Compartilhamento de arquivos e impressoras do Windows).
   * **192.168.56.103**: Endereço IP do host de destino que será alvo da varredura.

<img width="1100" height="315" alt="image" src="https://github.com/user-attachments/assets/0a37e0ea-c286-487f-9eba-e3f42d31bc0a" />

Depois da descoberta de que a porta 21 FTP está disponível iremos realizar um ataque de brute force com a ferramenta ```Medusa```.
Iniciamos criando dois arquivos ```.txt``` que serão as worldlists para o exploit. 
O comando utlizado para a criação das wordlists foram os seguintes:

<img width="524" height="149" alt="image" src="https://github.com/user-attachments/assets/bb297271-e0ee-44e9-935a-4dad18b0b975" />

Agora com a ferramenta medusa se descobrirá o usuário e sua senha. O comando utilizado foi o seguinte:

```medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -t 5```

Explicação do comando parâmetro por parâmetro:
 * **-h**: representa o host/IP no qual será o alvo vulnerável na porta 21 FTP. 
 * **-U**: é o arquivo com nomes de usuário possíveis, comumente de worldlis.
 * **-P**: é o arquivo com as possíveis senhas utilizadas. 
 * **-M**: define o módulo (ou protocolo) que será o alvo do ataque de brute force.
 * **-t**: significa a quantidade de threads paralelas, irá fazer o medusa testar 5 combinações de login ao mesmo tempo.




Após a descoberta da porta 21 FTP (`vsftpd 2.3.4`) foi realizado o comando que inicia a conexão de rede usando o FTP (File Transfer Protocol) o comando utilizado foi: 

```ftp 192.168.56.103```

<img width="349" height="187" alt="image" src="https://github.com/user-attachments/assets/f7480f79-571f-4fba-8c8e-bcb5ffaf5d77" />

*   **Comando utilizado:**
```bash
medusa -h 192.168.56.y -u msfadmin -P /usr/share/wordlists/rockyou.txt -M ftp
