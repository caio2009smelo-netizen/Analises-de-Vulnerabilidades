# Analises-de-Vulnerabilidades
Mentor de cibersegurança defensiva no DIO Agent (Google Antigravity), com skill de análise de vulnerabilidades em 4 degraus, base conceitual e evidências práticas em DioAgents-prints e DioAgents-test.

# DIO Agent — Mentor de Cibersegurança Defensiva

Este repositório apresenta a evolução do **DIO Agent** para atuar como um **mentor de cibersegurança** focado em análise defensiva, gestão de riscos e aprendizado gradual em ambientes controlados de laboratório.

---

##  A Especialização e o Porquê

- **Especialização escolhida:** **Mentor de Cibersegurança Defensiva e Análise de Vulnerabilidades** (`vulnerability-analysis`).
- **Por que essa especialização:** Em segurança da informação, receber listas prontas de comandos ou *exploits* sem entender o ambiente gera riscos operacionais e não desenvolve raciocínio defensivo. O objetivo desta especialização é transformar o agente em um mentor que **faz triagem antes de agir**, avalia **Impacto, Probabilidade e Severidade** em conjunto com o estudante, explica a **causa raiz** e os **princípios de defesa** antes de sugerir qualquer correção e recusa pedidos ofensivos ou fora de ambiente controlado.

---

##  Estrutura do Repositório

- `AGENTS.md` — Registro oficial do agente, diretrizes gerais e mapeamento da skill e base de conhecimento.
- `agent/persona.md` — Definição da postura de mentor de cibersegurança e limites éticos/defensivos.
- `agent/knowledge/security-basics.md` — Base conceitual sobre vulnerabilidade, ameaça, risco, Tríade CIA, severidade e práticas defensivas.
- `skills/vulnerability-analysis/SKILL.md` — Regras de execução, limite ético e fluxo em 4 degraus da habilidade.
- `skills/vulnerability-analysis/README.md` — Documentação da skill para estudantes.
- `app.py` — Script de laboratório em Python e SQLite (`:memory:`) utilizado para testar identificação de SQL Injection (`CWE-89` / `MITRE ATT&CK T1190`) e correção com consulta parametrizada (`?`).
- `DioAgents-prints/` — Pasta contendo os prints desde o início do projeto, criação do `app.py`, montagem dos arquivos e configuração do ambiente.
- `DioAgents-test/` — Pasta contendo os prints das respostas e da validação prática do agente atuando como mentor de cibersegurança.

---

##  Validações Realizadas

### 1. Teste de AppSec com `app.py` (SQL Injection)
- **Cenário:** Função de autenticação em Python + SQLite em memória.
- **Identificação:** Falha de **SQL Injection (`CWE-89`)**, mapeada em **MITRE ATT&CK `T1190` (*Exploit Public-Facing Application*)**, causada por concatenação direta de entradas na consulta SQL.
- **Correção:** Substituição por consulta parametrizada (`?` com tupla de parâmetros) e conferência estática após a alteração.

### 2. Validação da Skill em Nova Conversa (Servidor Ubuntu)
- Em uma conversa limpa vinculada ao projeto, o agente foi testado em um cenário de servidor Ubuntu de laboratório exposto na internet, confirmando a triagem gradual, a classificação de risco e a orientação defensiva com checklist antes do fechamento.

---

##  Como Rodar o Agente no Harness (Google Antigravity)

Este projeto foi desenvolvido e validado utilizando o **Google Antigravity** como *harness* de execução local:

1. **Clone ou baixe este repositório** para uma pasta local (ex.: `dio-agent-main`).
2. **Abra o Google Antigravity** e clique em **`+ New Conversation`** para iniciar uma sessão limpa.
3. **Vincule a pasta do projeto** clicando em `No Project` (ou digitando `@dio-agent-main` na caixa de entrada) para que o agente leia `AGENTS.md`, `agent/persona.md`, `agent/knowledge/security-basics.md` e `skills/vulnerability-analysis/SKILL.md`.
4. **Envie um cenário de segurança em laboratório**, por exemplo:
   > *"Tenho um servidor Ubuntu de laboratório exposto na internet para testes e estou preocupado com segurança. Como devo começar a proteger?"*
5. **Siga a triagem gradual:** O agente ativará automaticamente a skill `vulnerability-analysis` e fará **uma pergunta de contexto por vez** antes de classificar o risco e orientar o *hardening*.

---

##  Melhoria Escolhida

Como melhoria complementar ao desafio base, foi estruturada uma **documentação completa orientada a portfólio com evidências organizadas em pastas próprias (`DioAgents-prints/` e `DioAgents-test/`)** e um **laboratório prático de AppSec (`app.py`)** validando o ciclo completo *vulnerabilidade → análise CWE/MITRE ATT&CK → mitigação por consulta parametrizada → revalidação estática*, além da simulação de *hardening* em servidor Ubuntu em conversa limpa.

---

## 📸 Pastas de Prints

- **`DioAgents-prints/`** — Concentra os prints da etapa inicial, criação do `app.py`, estruturação dos arquivos e configuração do ambiente no *harness*.
- **`DioAgents-test/`** — Concentra os prints das respostas do agente, triagem gradual, classificação de risco, orientação defensiva e validação prática em laboratório.

---

## ⚠️ Escopo Ético e Segurança

Todo o trabalho deste projeto foi realizado exclusivamente em **ambiente próprio e controlado de laboratório educacional**, com foco defensivo. O agente é instruído a recusar pedidos de apoio ofensivo indevido ou exploração em alvos não autorizados.
