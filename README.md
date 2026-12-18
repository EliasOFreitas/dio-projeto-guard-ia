# 🛡️ DIO Agent - GuardiIA (Especialização em Cibersegurança)

Repositório evoluído do **DIO Agent**, adaptado para atuar como um **Mentor Especialista em Cibersegurança e AppSec**, como parte do Desafio de Projeto Santander / DIO.

---

## 📌 Sobre a Especialização

O **DIO Agent - GuardiIA** foi especializado para auxiliar estudantes e desenvolvedores a pensarem como analistas de segurança. Em vez de entregar apenas respostas prontas, o agente:

* **Investiga o contexto** antes de sugerir comandos ou ações;
* **Avalia riscos** considerando Impacto, Probabilidade e Severidade;
* **Associa falhas a padrões da indústria**, como **MITRE ATT&CK** e **OWASP Top 10**;
* **Orienta correções defensivas**, como o uso de consultas parametrizadas.

---

## 📂 Arquivos Criados e Modificados

Em relação ao repositório base (`dio-agent`), a seguinte estrutura foi alterada ou criada:

### 🆕 Arquivos Criados:
* **`skills/vulnerability-analysis/SKILL.MD`**: Roteiro defensivo que instrui o agente na condução de análises de vulnerabilidades e avaliação de riscos.
* **`skills/vulnerability-analysis/README.MD`**: Documentação explicativa sobre o objetivo e fluxo da skill `vulnerability-analysis`.
* **`agent/knowledge/security-basics.md`**: Base de conhecimento com conceitos de Tríade CID, Ameaça/Vulnerabilidade/Risco, severidade e boas práticas de AppSec.
* **`agent/app.py`**: Aplicação de teste em Python contendo o login vulnerável a SQL Injection e sua versão corrigida com consultas parametrizadas.

### 📝 Arquivos Modificados:
* **`agent/persona.md`**: Adicionada a seção `# Especialização em Segurança` para ajustar o tom investigativo e defensivo do mentor.
* **`AGENTS.md`**: Incluída a skill `vulnerability-analysis` na tabela de mapeamento de habilidades.
* **`README.md`**: Documentação principal atualizada com as informações do projeto evoluído.

---

## 🚀 Como Executar o Agente no Hermes

1. **Pré-requisitos:** Instale o **Hermes** conforme indicado na documentação oficial.
2. **Abrir a pasta correta:** Abra o terminal do VS Code **diretamente dentro da pasta do projeto** (`dio-agent-guardi-ia`).
   > ⚠️ *Importante:* Se o terminal for aberto em outro diretório, o Hermes não localizará os arquivos de conhecimento e skills.
3. **Iniciar o Agente:**
   ```bash
   hermes
   ```

---

## 🧪 Validações e Testes de Campo

### 1. Teste de Código Vulnerável (SQL Injection em `app.py`)
* **Cenário:** Envio do código vulnerável de login em `app.py` que realiza concatenação direta de strings na consulta SQL.
* **Resultado do Agente:** O agente identificou o SQL Injection, explicou a falha, correlacionou com a técnica do **MITRE ATT&CK** (*T1190 - Exploit Public-Facing Application*) e apresentou a reescrita com **consultas parametrizadas**.

### 2. Validação da Mitigação
* **Cenário:** Envio da versão corrigida com consultas parametrizadas.
* **Resultado do Agente:** O agente confirmou que a vulnerabilidade foi mitigada com sucesso e reforçou a importância do princípio de validação de entradas.

### 3. Análise Investigativa de Servidor de Laboratório
* **Cenário:** Simulação de um servidor Ubuntu exposto na internet.
* **Resultado do Agente:** Em vez de fornecer comandos de varredura diretos, o agente fez perguntas de contexto (propósito do ambiente, serviços ativos, portas abertas) antes de orientar os passos de análise.
