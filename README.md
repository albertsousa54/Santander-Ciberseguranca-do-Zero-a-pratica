# 🔐 Santander Bootcamp 2026 - Cibersegurança do Zero à Prática

## Desafio: Simulação de Ataques de Força Bruta com Kali Linux e Medusa

https://img.shields.io/badge/Cybersecurity-Blue?style=for-the-badge
https://img.shields.io/badge/Kali_Linux-Security-blue?style=for-the-badge
https://img.shields.io/badge/Medusa-Bruteforce-red?style=for-the-badge
https://img.shields.io/badge/DVWA-Vulnerable_Web_App-orange?style=for-the-badge
https://img.shields.io/badge/Metasploitable_2-Lab-green?style=for-the-badge

---

# 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte do primeiro desafio proposto pelo **Bootcamp Santander - Cibersegurança do Zero à Prática**.

Com conhecimento adquirido até o momento desse primeiro desafio foi criado um ambiente controlado para compreender como é o funcionamento de ataques de força bruta em diferentes serviços utilizando o **Kali Linux**, a ferramenta **Medusa** e máquinas vulneráveis de laboratório.

Durante o desenvolvimento foram realizados estudos sobre:

- Reconhecimento de serviços;
- Enumeração de usuários;
- Ataques de força bruta em FTP;
- Testes de autenticação em aplicações web vulneráveis (DVWA);
- Conceitos de Password Spraying em SMB;
- Medidas de mitigação e boas práticas de segurança.

> ⚠️ Todos os testes foram realizados em ambiente controlado e autorizado, destinado exclusivamente para fins educacionais.

---

# 🎯 Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta;
- Utilizar o Kali Linux em auditorias de segurança;
- Conhecer a ferramenta Medusa;
- Identificar vulnerabilidades relacionadas a credenciais fracas;
- Aplicar conceitos básicos de pentest em laboratório;
- Documentar atividades técnicas de maneira profissional.

---

# 🖥️ Ambiente Utilizado

## Máquina Atacante

| Sistema | Versão |
|-----------|-------------|
| Kali Linux | Latest |

## Máquina Alvo

| Sistema | Versão |
|-----------|-------------|
| Metasploitable 2 | Vulnerável para Laboratório |

## Ferramentas

- VMware Workstation
- Kali Linux
- Medusa
- Nmap
- Enum4Linux
- DVWA
- FTP
- SMB

---

# 🌐 Topologia da Rede

```text
+--------------------+
|    Kali Linux      |
|  192.168.254.128   |
+---------+----------+
          |
          |
     Host-Only
          |
          |
+---------+----------+
|  Metasploitable 2  |
|  192.168.254.129   |
+--------------------+
```

---

# ⚙️ Configuração do Ambiente

## 1. VMware Workstation Pro 26H1

As duas máquinas virtuais foram configuradas da seguinte forma:

```text
Rede → Host-Only Adapter
```

Essa configuração permite a comunicação entre as VMs sem exposição à Internet e sem conexão com a rede local, garantindo um ambiente seguro para os testes.

---

## 2. Teste de Conectividade

No Kali Linux foi executado:

```bash
ping 192.168.254.129
```

Resultado esperado:

```text
64 bytes from 192.168.254.129
```

📷 Inserir captura de tela:

```text
/images/IMG_01.png
```

---

# 🔎 Reconhecimento da Máquina Alvo

Antes dos testes foi realizado o reconhecimento inicial dos serviços disponíveis.

## Scan com Nmap

```bash
nmap -sV -p 21,22,80,443,445,139 192.168.254.129
```

Exemplo de serviços abertos:

```text
21/tcp   ftp
22/tcp   ssh
80/tcp   http
139/tcp  netbios
445/tcp  microsoft-ds
```


# 🔓 Cenário 1 - Auditoria de Credenciais FTP

## Serviço Avaliado

FTP

Porta:

```text
21/TCP
```

---

## Wordlist Utilizada

Arquivo:

```text
/home/kali/pass.txt
```

Conteúdo:

```text
123456
password
qwerty
msfadmin
```

---

## Teste Realizado

Foi utilizada a ferramenta Medusa para verificar a resistência do serviço FTP contra credenciais fracas.

Exemplo de execução:

```bash
medusa -h 192.168.254.129 -U users.txt -P pass.txt -M ftp -t 6
```

---

## Resultado

Foi possível compreender o comportamento do serviço em relação às tentativas de autenticação e validar a importância da utilização de senhas fortes.

📷 Evidências:

```text
/images/IMG_02_ftp-login.png
```

---

# 🌍 Cenário 2 - Aplicação Web DVWA

## Objetivo

Analisar vulnerabilidades relacionadas ao processo de autenticação em uma aplicação web vulnerável.

---

## Acesso ao DVWA

```text
http://192.168.254.129/dvwa/login.php
```

## Atividades Realizadas

- Análise da tela de login;
- Estudo do mecanismo de autenticação;
- Testes controlados de validação de credenciais;
- Observação do comportamento da aplicação perante múltiplas tentativas de login.

📷 Evidências:

```text
/images/IMG_03_dwa-login.png
/images/IMG_04_dwa-dashboard.png
```

# 🖧 Cenário 3 - Enumeração SMB e Password Spraying

## Serviço Avaliado

SMB

Portas:

```text
139
445
```

---

## Enumeração

Ferramenta utilizada:

```bash
enum4linux -a 192.168.254.129 | tee enum4_output.txt
```

Objetivo:

- Identificar usuários disponíveis;
- Coletar informações públicas do serviço;
- Entender a exposição de credenciais em ambientes corporativos.

📷 Evidência:

```text
/images/IMG_05-enum4linux.png
```

---

## Conceito de Password Spraying

Password Spraying é uma técnica onde uma mesma senha é testada contra múltiplas contas de usuários.

Exemplo conceitual:

```text
Usuário1 -> SenhaX
Usuário2 -> SenhaX
Usuário3 -> SenhaX
```

O objetivo é evitar bloqueios causados por muitas tentativas em uma única conta.

---

## Aprendizado

Foi possível compreender:

- O risco de senhas padronizadas;
- A importância de políticas de senha;
- A necessidade de monitoramento de autenticações.

---

# 🛡️ Medidas de Mitigação

## FTP

### Riscos

- Senhas fracas;
- Credenciais previsíveis;
- Acesso não autorizado.

### Mitigações

- Utilização de senhas fortes;
- Bloqueio após tentativas inválidas;
- Monitoramento de logs;
- Desativação de contas inativas;
- Substituição por protocolos mais seguros quando possível.

---

## Aplicações Web

### Riscos

- Ataques de força bruta;
- Credential Stuffing;
- Descoberta de usuários válidos.

### Mitigações

- MFA (Autenticação Multifator);
- CAPTCHA;
- Rate Limiting;
- Políticas robustas de senha;
- Monitoramento de acessos.

---

## SMB

### Riscos

- Reutilização de senhas;
- Password Spraying;
- Enumeração de usuários.

### Mitigações

- MFA;
- Políticas de bloqueio de conta;
- Segmentação de rede;
- Auditoria frequente;
- Monitoramento de eventos de autenticação.

---

# 📚 Conceitos Aprendidos

Durante este desafio foram reforçados os seguintes conhecimentos:

✅ Reconhecimento de serviços com Nmap

✅ Configuração de laboratórios de segurança

✅ Utilização do Kali Linux

✅ Funcionamento da ferramenta Medusa

✅ Enumeração de usuários SMB

✅ Conceito de Password Spraying

✅ Autenticação em aplicações web vulneráveis

✅ Importância das medidas de mitigação

✅ Documentação técnica para portfólio

---

# 📂 Estrutura do Repositório

```text
.
├── README.md
│
├── images
    ├── IMG_01.png
    ├── IMG_02_ftp-login.png
    ├── IMG_03_dwa-login.png
    ├── IMG_04_dwa-dashboard.png
    ├── IMG_05-enum4linux.png

```

---

# 🏆 Conclusão

Este laboratório permitiu compreender e testar de forma prática os riscos associados ao uso de credenciais fracas e mecanismos de autenticação inadequados.

A realização dos testes foi realizada em um ambiente controlado o que proporcionou a experiência com ferramentas que são amplamente utilizadas em auditorias de segurança, além de reforçar a importância da implementação de controles defensivos capazes de reduzir a superfície de ataque de sistemas e aplicações.

---

# 👨‍💻 Autor

**Albert Pessoa**

Projeto desenvolvido para o desafio do **Santander Bootcamp - Cibersegurança do Zero à Prática**.

GitHub: https://github.com/albertsousa54
LinkedIn: https://www.linkedin.com/in/albert-pessoa-de-sousa-55130bb9/
