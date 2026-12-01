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

*   **Atacante:** Kali Linux (IP: `192.168.56.x`)
*   **Alvo:** Metasploitable 2 (IP: `192.168.56.y`)
*   *     **Ferramentas Utilizadas:**
    *   `Medusa` (Automação de testes de autenticação rápida em múltiplos protocolos como FTP e SMB).
    *   `Nmap` (Descoberta de hosts e enumeração de serviços na rede).
    *   `DVWA` (Damn Vulnerable Web Application - ambiente controlado para testes web).
    *   `Hydra` (Automação de força bruta focada em formulários e requisições web, utilizado no cenário do DVWA).


---

## 3. Simulação de Ataques (Passo a Passo)

### 3.1 Força Bruta em FTP
O serviço de FTP (`vsftpd 2.3.4`) foi testado para verificar a robustez das credenciais de acesso padrão.

*   **Comando utilizado:**
```bash
medusa -h 192.168.56.y -u msfadmin -P /usr/share/wordlists/rockyou.txt -M ftp
