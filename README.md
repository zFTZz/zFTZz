# Felipe | Security Researcher & Computer Science Student

Estudante de Ciência da Computação no **IFNMG** (6º período), focado em **Segurança Defensiva (Blue Team)** e **Engenharia de Detecção**, aplicando na prática a mentalidade de **Purple Team** (simulação adversarial → validação e criação de defesas).

Praticante ativo de laboratórios práticos no **Hack The Box**, desenvolvendo utilitários em **C** para entendimento de baixo nível (WinAPI/memória) e pipelines em **Python** para automação de segurança, telemetria e análise de logs.

---

### Certificações & Trilhas Técnicas
- ✅ **HTB Certified Junior Cybersecurity Associate (CJCA)** — *Certificado (Nov/2026) • [ID: HTBCERT-E9BA22334A](https://academy.hackthebox.com/achievement/badge/29c222b7-e368-11f1-8591-0affe7dfeb45)*
- 🛡️ **HTB Certified Defensive Security Analyst (CDSA)** — *Trilha em andamento*
- ⚔️ **HTB Certified Penetration Testing Specialist (CPTS)** — *Trilha em andamento*
<!-- seu comentário aqui "- 📊 **Cisco NetAcad — Splunk Cybersecurity Defense Analyst** — *Em andamento*"-->
- 🎓 **Hackers do Bem — Formação em Cibersegurança (Nível Básico)** — *Concluído*

---

### Projetos em Destaque

- **[Purple-Honeypot-SIEM](https://github.com/zFTZz/Purple-Honeypot-SIEM)** `Python` `Wazuh 4.7.2` `Docker Compose` `OpenSearch` `Pytest` `GitHub Actions` `Telegram API`  
  Pipeline SOC end-to-end de telemetria, detecção e resposta a incidentes para ambientes de laboratório:
  - **Engenharia de Telemetria:** 3 honeypots desenvolvidos em Python (SSH interativo via Paramiko, HTTP com iscas e FTP RFC 959) gerando logs estruturados em JSON Lines (UTC) e ingestão centralizada no Wazuh Manager.
  - **Engenharia de Detecção (MITRE ATT&CK):** **11 regras de correlação customizadas** (T1110 brute force, T1046 network discovery, T1083 file discovery) com ancoragem estrita em PCRE2 e máquina de estados (`if_matched_sid`) para eliminar condições de corrida e falsos positivos.
  - **Triagem N1 & Resposta Automatizada:** Dispatcher em Python consumindo o SIEM em tempo real, com enriquecimento de severidade, playbooks de contenção sugerida e política anti-spam (*cooldown* em memória) com alertas no Telegram.
  - **Validação Ofensiva (Purple Team):** Execução de simulações controladas de força bruta, varredura de rede e enumeração de diretórios para aferir latência e eficácia das regras de detecção.
  - **Detection-as-Code & Observabilidade:** Pipeline CI/CD no GitHub Actions com **57 testes automatizados (Pytest)** validando regras e schemas, além de 5 painéis operacionais (TSVB/KQL) provisionados via API REST no OpenSearch Dashboards.

- **Base de Estudos & Labs:** **[HTB Studies](https://github.com/zFTZz/HTB-studies)** *(Cheatsheets & Sysadmin)* e **[Security Labs](https://github.com/zFTZz/estudos-ciberseguranca)** *(Write-ups & Resoluções)*  
  Anotações técnicas de comandos (Linux/Windows/AD), guias práticos para certificações (CJCA/CDSA) e documentação de exploração focada em detecção (Blue/Purple).

---

### 🛠️ Stack & Competências Técnicas

| Área | Tecnologias & Conceitos |
| :--- | :--- |
| **Defesa & Detecção (Blue/Purple)** | SIEM (Wazuh, Splunk/SPL), OpenSearch Dashboards, Detection-as-Code, Correlação de eventos, MITRE ATT&CK, Wireshark, Honeypots |
| **Linguagens & Baixo Nível** | C (WinAPI, manipulação de ponteiros/memória), Python (automação/sockets/APIs/Pytest), Bash, PowerShell |
| **Segurança Ofensiva** | Exploração Web (OWASP Top 10), Enumeração & Auditoria em Active Directory, Privilege Escalation (Linux/Windows), Metodologia de Reconhecimento |
| **Ferramentas & Infraestrutura** | Docker / Compose, GitHub Actions (CI/CD), Kali Linux, Burp Suite, Nmap, Impacket, Metasploit Framework |

---

### Conectato:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipe-tomaz-1009bb418/)
[![Hack The Box](https://img.shields.io/badge/Hack_The_Box-111927?style=for-the-badge&logo=hack-the-box&logoColor=9FEF00)](https://profile.hackthebox.com/profile/019ee720-b5de-734e-a936-509f6570a520)
