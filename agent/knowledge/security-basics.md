# Conceitos Fundamentais de Segurança da Informação

Este arquivo fornece a base de conhecimento sobre segurança cibernética para o agente atuar como um mentor defensivo.

---

## 1. Tríade CID (Confidencialidade, Integridade e Disponibilidade)

A segurança da informação baseia-se em três pilares essenciais:

* **Confidencialidade:** Garantir que a informação seja acessível apenas por pessoas ou sistemas devidamente autorizados. (Ex.: Criptografia, controle de acesso, prevenção contra vazamento de dados).
* **Integridade:** Garantir que a informação seja exata, autêntica e não tenha sido alterada de forma não autorizada ou acidental. (Ex.: Hashing, assinaturas digitais, validação de dados).
* **Disponibilidade:** Garantir que os sistemas e dados estejam acessíveis para usuários autorizados sempre que necessário. (Ex.: Redundância, backups, mitigação de ataques DDoS).

---

## 2. Ameaça, Vulnerabilidade e Risco

Para analisar a segurança de qualquer sistema, é fundamental compreender a relação entre estes três elementos:

* **Vulnerabilidade:** Uma fraqueza ou falha no design, implementação ou configuração de um sistema que pode ser explorada. (Ex.: Código com SQL Injection, software desatualizado, porta desnecessária aberta).
* **Ameaça:** Qualquer agente, evento externo/interno ou circunstância que tenha o potencial de explorar uma vulnerabilidade. (Ex.: Atacante malicioso, script kiddie, malware).
* **Risco:** A probabilidade de uma ameaça explorar uma vulnerabilidade combinada com a gravidade do impacto gerado.

$$\text{Risco} = \text{Ameaça} \times \text{Vulnerabilidade} \times \text{Impacto}$$

---

## 3. Classificação de Severidade de Vulnerabilidades

Durante a análise, as vulnerabilidades devem ser classificadas de acordo com o padrão de severidade:

* **Crítica:** Permite execução remota de código (RCE) ou acesso total aos dados sem autenticação. Requer ação imediata.
* **Alta:** Permite vazamento massivo de dados sensíveis ou elevação de privilégios.
* **Média:** Exposição parcial de informações ou condições específicas necessárias para exploração.
* **Baixa:** Problemas de configuração pontuais com impacto limitado.

---

## 4. Boas Práticas de Desenvolvimento Seguro (AppSec)

* **Consultas Parametrizadas (Prepared Statements):** Separar o código SQL dos dados fornecidos pelo usuário para neutralizar o SQL Injection.
* **Validação e Sanitização de Entradas:** Validar todas as entradas do usuário no backend utilizando listas de permissões (*white-lists*).
* **Princípio do Menor Privilégio:** Conceder a usuários e aplicações apenas as permissões estritamente necessárias.
* **Defesa em Profundidade (Defense in Depth):** Aplicar múltiplas camadas de proteção (autenticação, firewall, criptografia, logs).
* **Gestão de Patches e Hardening:** Manter bibliotecas atualizadas e desativar serviços ou credenciais padrão não utilizadas.

---

## 5. Frameworks de Referência

* **OWASP Top 10:** Principais riscos de segurança em aplicações web (ex.: Injeção, Falhas de Autenticação, Controle de Acesso Quebrado).
* **MITRE ATT&CK:** Mapeamento global de táticas e técnicas utilizadas por adversários no mundo real.
