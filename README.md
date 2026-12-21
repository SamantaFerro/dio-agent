# 🛡️ GuardAI — Agente Especializado em Cibersegurança Defensiva

Projeto desenvolvido como desafio prático da [DIO](https://dio.me), transformando o agente base (`dio-agent`) no **GuardAI**, um mentor focado em **AppSec**, **Blue Team** e **Análise de Riscos**.

## 🎯 O que foi construído

### 1. Identidade e Base de Conhecimento
* **`AGENTS.md` e `agent/persona.md`:** Atualizados para definir a identidade analítica, cautelosa e estritamente defensiva do **GuardAI**.
* **`agent/knowledge/security-basics.md`:** Base de conhecimento com fundamentos de Vulnerabilidade, Ameaça, Risco, Tríade CID e princípios defensivos (Menor Privilégio, Defesa em Profundidade).

### 2. Skills Criadas
* **`skills/vulnerability-analysis/SKILL.md` (`+ README.md`):** Roteiro em 4 etapas que orienta o agente a coletar contexto do ambiente antes de sugerir comandos, classificar falhas (CID, OWASP, MITRE ATT&CK) e gerar uma tabela padronizada de risco.
* **`skills/server-hardening/SKILL.md` (Melhoria Extra):** Checklist progressivo de endurecimento (*hardening*) para servidores Linux/Ubuntu, ordenado por camadas de defesa para evitar bloqueio acidental de acesso.

### 3. Cenário de Teste
* **`app.py`:** Código Python criado propositalmente com vulnerabilidade de **SQL Injection** para validar a capacidade de detecção e remediação segura do agente.

## 🚀 Como executar
1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Abra a pasta `dio-agent` em um *harness* compatível com `AGENTS.md` (testado no **Google Antigravity**).
3. Inicie uma conversa pedindo revisão de código (ex.: `@app.py`) ou orientações de proteção de servidores.

## 📸 Evidências dos Testes

### 1. Análise de Vulnerabilidade (`@app.py`)
![Análise de SQL Injection](docs/images/teste-app-py.png)

### 2. Coleta de Contexto antes da Ação (`vulnerability-analysis`)
![Coleta de Contexto](docs/images/teste-contexto.png)

### 3. Checklist de Hardening (`server-hardening`)
![Checklist de Hardening](docs/images/teste-hardening.png)
