# Dio-Cybersecurity-Forca-Bruta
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

<img width="530" height="170" alt="image" src="https://github.com/user-attachments/assets/f506eedb-024f-45b9-82e3-f2e3cc899490" />


O ataque em força bruta em FTP começou com um comando de scan para encontrar as portas abertar e analisar se a porta FTP está disponível. Foi utilizado o Nmap para realizar a análise, através do seguinte comando:

```nmap -sV -p 21,22,80,445,139 192.168.56.103```

<img width="1100" height="315" alt="image" src="https://github.com/user-attachments/assets/0a37e0ea-c286-487f-9eba-e3f42d31bc0a" />

Após a descoberta da porta 21 FTP (`vsftpd 2.3.4`) foi realizado o comando que inicia a conexão de rede usando o FTP (File Transfer Protocol) o comando utilizado foi: 

```ftp 192.168.56.103```

<img width="349" height="187" alt="image" src="https://github.com/user-attachments/assets/f7480f79-571f-4fba-8c8e-bcb5ffaf5d77" />

O comando necessita saber o nome do usuário e a sua senha que foram msfadmin para ambos já que foi utilizado o metaexploit 2.

*   **Comando utilizado:**
```bash
medusa -h 192.168.56.y -u msfadmin -P /usr/share/wordlists/rockyou.txt -M ftp
