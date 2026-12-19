
# Fundamentos de Segurança da Informação

## 1. Introdução à Segurança da Informação

A Segurança da Informação consiste no conjunto de práticas, tecnologias e processos utilizados para proteger informações, sistemas e infraestruturas contra acessos não autorizados, alterações indevidas, perdas e interrupções.

Seu objetivo é reduzir riscos e garantir a proteção dos ativos de informação.

### Tríade CIA

A tríade CIA representa três princípios fundamentais:

**Confidencialidade (Confidentiality)**
- Garante que informações sejam acessadas somente por pessoas autorizadas.
- Utiliza mecanismos como criptografia, autenticação e controle de acesso.
- Exemplo de violação: exposição de dados pessoais ou credenciais.

**Integridade (Integrity)**
- Garante que informações permaneçam corretas e não sejam modificadas indevidamente.
- Utiliza hashes, assinaturas digitais, controle de alterações e validação de dados.
- Exemplo de violação: alteração não autorizada de registros financeiros.

**Disponibilidade (Availability)**
- Garante que sistemas e informações estejam acessíveis quando necessário.
- Utiliza backups, redundância, monitoramento e planejamento de recuperação.
- Exemplo de violação: indisponibilidade de um servidor devido a uma falha ou ataque.

## 2. Conceitos Fundamentais

É importante diferenciar os seguintes conceitos:

**Ativo:** recurso que possui valor para uma organização, como dados, aplicações, servidores e credenciais.

**Ameaça:** evento, agente ou circunstância capaz de causar danos a um ativo.

**Vulnerabilidade:** fraqueza em um sistema, processo ou controle que pode ser explorada.

**Exploração:** utilização de uma vulnerabilidade para obter determinado resultado.

**Risco:** possibilidade de um evento causar consequências negativas, considerando sua probabilidade e impacto.

**Mitigação:** conjunto de medidas utilizadas para reduzir a probabilidade ou o impacto de um risco.

**Incidente de segurança:** evento que compromete ou ameaça a confidencialidade, integridade ou disponibilidade de informações.

### Exemplo prático

Uma aplicação utiliza uma consulta SQL construída diretamente com dados fornecidos pelo usuário.

- Ativo: banco de dados.
- Vulnerabilidade: construção insegura da consulta SQL.
- Ameaça: exploração maliciosa da aplicação.
- Exploração: SQL Injection.
- Impacto: possível acesso ou alteração não autorizada de informações.
- Mitigação: utilização de consultas parametrizadas e validação adequada.

## 3. Avaliação de Riscos

A avaliação de riscos permite determinar quais problemas precisam de atenção prioritária.

Dois fatores principais devem ser considerados:

**Probabilidade:** possibilidade de a vulnerabilidade ser explorada nas condições existentes.

**Impacto:** consequências que podem ocorrer caso a exploração seja bem-sucedida.

Uma matriz qualitativa pode auxiliar na classificação:

| Probabilidade | Impacto | Prioridade |
|---|---|---|
| Alta | Alto | Crítica |
| Alta | Médio | Alta |
| Média | Alto | Alta |
| Média | Médio | Média |
| Baixa | Baixo | Baixa |

A classificação deve considerar o contexto do ambiente, a exposição do sistema, os controles existentes e a importância dos ativos.

A severidade de uma vulnerabilidade não deve ser determinada exclusivamente pela existência de uma falha técnica.

## 4. Classificação de Vulnerabilidades

Existem diferentes padrões e bases para identificar e classificar vulnerabilidades.

### CVE - Common Vulnerabilities and Exposures

Sistema de identificação de vulnerabilidades conhecidas publicamente.

Cada registro possui um identificador único, como:

CVE-2021-44228

É utilizado para identificar vulnerabilidades específicas em produtos e componentes.

Site oficial: https://www.cve.org/

### CWE - Common Weakness Enumeration

Catálogo de tipos de fraquezas presentes em softwares e sistemas.

Exemplos:

- CWE-89: SQL Injection.
- CWE-79: Cross-Site Scripting (XSS).
- CWE-287: Improper Authentication.
- CWE-798: Use of Hard-coded Credentials.

Site oficial: https://cwe.mitre.org/

### CVSS - Common Vulnerability Scoring System

Sistema utilizado para avaliar a severidade técnica de vulnerabilidades.

A pontuação varia de 0.0 a 10.0:

| Pontuação | Severidade |
|---|---|
| 0.0 | Nenhuma |
| 0.1–3.9 | Baixa |
| 4.0–6.9 | Média |
| 7.0–8.9 | Alta |
| 9.0–10.0 | Crítica |

O CVSS considera fatores como facilidade de exploração, privilégios necessários, interação do usuário e impacto sobre os ativos.

A pontuação CVSS não representa automaticamente o risco real para uma organização. O contexto do ambiente também precisa ser considerado.

Site oficial: https://www.first.org/cvss/

## 5. Frameworks e Referências de Segurança

### OWASP

A Open Worldwide Application Security Project é uma organização dedicada à melhoria da segurança de aplicações.

Referências importantes:

**OWASP Top 10**
Apresenta categorias de riscos relevantes para aplicações web.

Site: https://owasp.org/www-project-top-ten/

**OWASP WSTG**
Web Security Testing Guide. Guia com metodologias e procedimentos para testes de segurança em aplicações web.

Site: https://owasp.org/www-project-web-security-testing-guide/

**OWASP ASVS**
Application Security Verification Standard. Define requisitos e controles para verificar a segurança de aplicações.

Site: https://owasp.org/www-project-application-security-verification-standard/

### MITRE ATT&CK

Base de conhecimento que documenta táticas, técnicas e procedimentos utilizados por adversários em ambientes digitais.

É utilizada para compreender comportamentos de ameaças e relacionar possíveis atividades maliciosas a técnicas conhecidas.

Exemplo:

- T1190: Exploit Public-Facing Application.

O MITRE ATT&CK não é uma classificação de vulnerabilidades nem uma metodologia de pontuação de riscos.

Site: https://attack.mitre.org/

### NIST Cybersecurity Framework

Framework que auxilia organizações a estruturar sua gestão de riscos de segurança cibernética.

Suas seis funções principais são:

- Govern: estabelecer responsabilidades e direcionamento.
- Identify: identificar ativos e riscos.
- Protect: implementar medidas de proteção.
- Detect: identificar eventos e ameaças.
- Respond: responder a incidentes.
- Recover: recuperar operações e serviços.

Site: https://www.nist.gov/cyberframework

## 6. Tipos de Testes de Segurança

Existem diferentes abordagens para avaliar a segurança de sistemas.

### SAST - Static Application Security Testing

Análise estática de segurança.

Examina o código-fonte sem precisar executar a aplicação.

Pode identificar:
- Credenciais expostas.
- Consultas SQL inseguras.
- Falhas de validação.
- Utilização de funções inseguras.
- Problemas de tratamento de dados.

Ferramentas:
- Bandit.
- Semgrep.
- SonarQube.

### DAST - Dynamic Application Security Testing

Análise dinâmica de segurança.

Avalia uma aplicação durante sua execução, observando seu comportamento diante de diferentes entradas e situações.

Pode identificar:
- Falhas de autenticação.
- Problemas de configuração.
- Vulnerabilidades em endpoints.
- Problemas de validação de entradas.

Ferramenta:
- OWASP ZAP.

### SCA - Software Composition Analysis

Análise dos componentes e dependências utilizados em um projeto.

Pode identificar:
- Bibliotecas desatualizadas.
- Dependências com CVEs conhecidas.
- Componentes com riscos de segurança.
- Problemas relacionados às versões utilizadas.

Ferramentas:
- Trivy.
- Dependabot.
- OWASP Dependency-Check.

### Revisão de Configurações

Verifica se sistemas, aplicações e serviços estão configurados adequadamente.

Exemplos:
- Permissões excessivas.
- Serviços desnecessários habilitados.
- Configurações inseguras de SSH.
- Ausência de atualizações.
- Exposição desnecessária de portas.
- Políticas inadequadas de autenticação.

### Testes de Infraestrutura

Avaliam a segurança de servidores, redes e serviços.

Podem envolver:
- Inventário de ativos.
- Identificação de serviços.
- Revisão de portas expostas.
- Análise de configurações.
- Verificação de controles de acesso.
- Avaliação de mecanismos de monitoramento.

## 7. Ferramentas de Segurança

### Nmap

Ferramenta utilizada para descoberta de hosts e identificação de serviços e portas em redes.

Pode auxiliar na elaboração de inventários e avaliações de exposição.

Site: https://nmap.org/

### OWASP ZAP

Ferramenta de análise de segurança para aplicações web.

Oferece recursos de proxy, análise passiva e testes automatizados.

Site: https://www.zaproxy.org/

### Bandit

Ferramenta de análise estática voltada para código Python.

Identifica padrões potencialmente inseguros e recomenda melhorias.

Site: https://bandit.readthedocs.io/

### Semgrep

Ferramenta de análise estática que utiliza regras para identificar padrões de código e possíveis vulnerabilidades.

Site: https://semgrep.dev/

### Trivy

Ferramenta utilizada para identificar vulnerabilidades e problemas de configuração em componentes, imagens de containers, repositórios e outros artefatos.

Site: https://trivy.dev/

As ferramentas devem ser escolhidas conforme o objetivo, o escopo e as características do ambiente.

## 8. Boas Práticas de Desenvolvimento Seguro

O desenvolvimento seguro deve considerar a segurança desde o planejamento até a manutenção da aplicação.

### Autenticação e autorização

- Utilizar mecanismos seguros de autenticação.
- Aplicar o princípio do menor privilégio.
- Não armazenar senhas em texto puro.
- Utilizar algoritmos apropriados de hash para senhas, como Argon2id ou bcrypt.
- Verificar permissões em operações sensíveis.

### Proteção de dados

- Utilizar HTTPS.
- Proteger credenciais e informações sensíveis.
- Evitar exposição de dados em logs.
- Utilizar variáveis de ambiente ou mecanismos apropriados para gerenciamento de segredos.
- Aplicar criptografia quando necessária.

### Validação de entradas

- Validar dados recebidos do usuário.
- Utilizar consultas parametrizadas.
- Evitar concatenar entradas diretamente em comandos SQL.
- Utilizar mecanismos seguros de codificação e sanitização conforme o contexto.

### Gerenciamento de dependências

- Manter bibliotecas atualizadas.
- Monitorar vulnerabilidades conhecidas.
- Remover dependências desnecessárias.
- Verificar a procedência dos pacotes utilizados.

### Tratamento de erros

- Evitar apresentar detalhes internos do sistema ao usuário.
- Não expor caminhos, credenciais ou informações sensíveis.
- Registrar erros de forma controlada.
- Manter logs protegidos contra acesso e alterações não autorizadas.

## 9. Metodologia de Análise de Segurança

Uma avaliação de segurança deve seguir um processo organizado.

### Etapa 1 - Contextualização

Identificar o ambiente, o objetivo da avaliação, os ativos envolvidos e os limites de autorização.

### Etapa 2 - Identificação

Examinar códigos, configurações, dependências e serviços em busca de problemas.

### Etapa 3 - Análise

Investigar as evidências e determinar as possíveis causas técnicas.

### Etapa 4 - Avaliação

Determinar probabilidade, impacto e severidade, considerando o contexto.

### Etapa 5 - Correção

Recomendar medidas de mitigação e apresentar alternativas seguras.

### Etapa 6 - Validação

Reexaminar o ambiente após as correções e verificar se os problemas foram mitigados.

### Etapa 7 - Documentação

Registrar resultados, evidências, limitações e recomendações.

## 10. Diretrizes para Avaliações Seguras

Toda avaliação deve respeitar os seguintes princípios:

- Testar somente sistemas próprios ou com autorização explícita.
- Definir claramente o escopo antes de iniciar.
- Priorizar métodos não destrutivos.
- Considerar possíveis impactos sobre disponibilidade e integridade.
- Evitar exposição de informações sensíveis.
- Não executar alterações sem autorização.
- Registrar procedimentos e resultados.
- Não afirmar que um teste foi realizado sem evidências.
- Diferenciar vulnerabilidades confirmadas de hipóteses.
- Recomendar correções proporcionais aos riscos identificados.

## 11. Relação entre as Skills

Este conhecimento serve como referência compartilhada para as skills `vulnerability-analysis` e `security-testing`.

**Vulnerability Analysis:**
Utiliza os conceitos de vulnerabilidade, classificação, risco e mitigação para identificar e orientar a correção de falhas.

**Security Testing:**
Utiliza as metodologias, ferramentas e práticas de avaliação para planejar e orientar testes controlados de segurança.

As duas skills podem trabalhar em conjunto:

1. Security Testing planeja e orienta a avaliação.
2. Os testes identificam possíveis problemas.
3. Vulnerability Analysis investiga e classifica as falhas.
4. São propostas correções.
5. Security Testing orienta os retestes.
6. Os resultados são documentados.

O objetivo conjunto é promover a identificação, prevenção e mitigação de riscos de segurança.
