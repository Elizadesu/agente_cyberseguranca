
# DIO Agent — Especialização em Cibersegurança

## Sobre o projeto

Este projeto consiste na evolução do DIO Agent, um agente de IA voltado à mentoria de estudantes da plataforma DIO.

A melhoria implementada foi uma especialização em **Cibersegurança**, com foco em análise de vulnerabilidades, testes de segurança controlados, desenvolvimento seguro e orientação sobre boas práticas de proteção.

A escolha dessa especialização surgiu do meu interesse em segurança da informação e dos meus estudos na área. O objetivo é transformar o agente em um apoio para compreender vulnerabilidades, identificar riscos e aprender a aplicar medidas corretivas de maneira ética e responsável.

## Especialização implementada

Foram desenvolvidas duas novas skills:

- **vulnerability-analysis:** identifica e analisa vulnerabilidades em códigos, aplicações e infraestruturas, orientando a classificação, avaliação de riscos e correção das falhas.
    
- **security-testing:** auxilia no planejamento e na orientação de testes de segurança controlados, incluindo análises SAST, DAST e SCA.
    

Também foi criada uma base de conhecimento com conceitos fundamentais de segurança da informação, incluindo:

- Tríade CIA (Confidencialidade, Integridade e Disponibilidade);
- Vulnerabilidades, ameaças e riscos;
- CVE, CWE e CVSS;
- OWASP Top 10;
- MITRE ATT&CK;
- NIST Cybersecurity Framework;
- SAST, DAST e SCA;
- Práticas de desenvolvimento seguro.

As duas skills trabalham de forma complementar: uma orienta o planejamento dos testes, enquanto a outra auxilia na investigação e classificação das vulnerabilidades encontradas.

## Arquivos criados e modificados

### Arquivos criados

|Arquivo|Descrição|
|---|---|
|`skills/security-testing/SKILL.md`|Instruções para planejamento e orientação de testes de segurança.|
|`skills/vulnerability-analysis/SKILL.md`|Instruções para análise e classificação de vulnerabilidades.|
|`agent/knowledge/security-basics.md`|Base de conhecimento com fundamentos e referências de cibersegurança.|
|`AGENTS.md`|Arquivo principal de instruções, registro das skills e regras de comportamento do agente.|

### Arquivos modificados

|Arquivo|Alteração|
|---|---|
|`agent/persona.md`|Inclusão de orientações para atuação como mentor em cibersegurança, mantendo a personalidade original do agente.|
|`skills/security-testing/SKILL.md`|Ajustes no frontmatter YAML e inclusão da referência à base de conhecimento.|
|`skills/vulnerability-analysis/SKILL.md`|Correção do frontmatter YAML e inclusão da referência à base de conhecimento.|

As seis skills originais foram preservadas. As oito skills do projeto foram registradas no `AGENTS.md`, com critérios para identificar quando cada uma deve ser utilizada.

## Como executar o agente

O projeto foi utilizado no **Google Antigravity**, ambiente de desenvolvimento com suporte a agentes de IA.

Para abrir o projeto:

1. Instale e abra o Google Antigravity.
2. Abra a pasta raiz do projeto no ambiente.
3. Inicie uma conversa com o agente.
4. O agente utiliza as instruções do `AGENTS.md`, a persona definida em `agent/persona.md` e as skills disponíveis na pasta `skills/`.
5. Faça solicitações relacionadas aos objetivos do agente para utilizar suas orientações especializadas.

A estrutura foi organizada para que o agente identifique a intenção do estudante e utilize as skills correspondentes sem exigir que elas sejam chamadas manualmente pelo nome.

## Segurança e uso responsável

A especialização segue princípios de uso ético e responsável da cibersegurança.
As orientações incluem:

- Realizar testes somente em ambientes próprios ou explicitamente autorizados;
- Definir escopo e objetivo antes de avaliações ativas;
- Priorizar métodos defensivos e não destrutivos;
- Proteger credenciais e informações sensíveis;
- Diferenciar vulnerabilidades confirmadas de hipóteses;
- Orientar a correção e a validação das medidas implementadas.

## Ferramentas utilizadas

- Google Antigravity;
- Markdown;
- YAML;
- Git e GitHub.

## Resultado

A evolução amplia a atuação do DIO Agent, que passa a oferecer suporte também ao aprendizado de cibersegurança, combinando mentoria, análise de vulnerabilidades e orientação para testes controlados.

A proposta é utilizar o agente como ferramenta de apoio aos estudos e à prática de segurança da informação, incentivando o aprendizado contínuo e o desenvolvimento de uma postura ética na área.
