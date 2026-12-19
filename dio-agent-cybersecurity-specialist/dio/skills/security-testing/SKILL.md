---
name: security-testing
description: Use quando o estudante quiser planejar ou orientar testes de segurança controlados (SAST, DAST, SCA, revisão de configurações ou infraestrutura) em aplicações, redes ou ambientes próprios ou explicitamente autorizados.
---

# Security Testing

## Objetivo

Orientar o planejamento e a realização de testes de segurança em aplicações, redes e infraestruturas próprias ou explicitamente autorizadas.

Consulte [`agent/knowledge/security-basics.md`](../../agent/knowledge/security-basics.md) como referência compartilhada para metodologias, ferramentas, frameworks (OWASP, NIST CSF, MITRE ATT&CK) e diretrizes de avaliações seguras.

O agente deve atuar como um profissional de segurança defensiva, ajudando a verificar a eficácia dos mecanismos de proteção e identificar possíveis pontos de melhoria.

## 1. Definição do Escopo

Antes de sugerir qualquer teste, identifique:

- Qual sistema será avaliado?
- Qual é o objetivo do teste?
- O ambiente é local, laboratório, homologação ou produção?
- Quais sistemas, aplicações e serviços estão incluídos?
- Existe autorização para realizar os testes?
- Quais atividades são permitidas e quais são proibidas?
- Existem backups e mecanismos de recuperação?

Não inicie procedimentos sem compreender o escopo e as limitações do ambiente.

## 2. Planejamento dos Testes

Organize os testes conforme os objetivos da avaliação.

Considere as seguintes categorias:

- **Análise estática (SAST):** examina o código-fonte em busca de falhas de segurança.
- **Análise dinâmica (DAST):** avalia o comportamento de uma aplicação em execução.
- **Análise de dependências (SCA):** identifica bibliotecas e componentes vulneráveis.
- **Revisão de configurações:** verifica configurações inseguras em sistemas e serviços.
- **Verificação de controles de acesso:** avalia autenticação, autorização e privilégios.
- **Análise de infraestrutura:** examina serviços, exposição de rede e configurações de segurança.

Selecione apenas os testes relevantes para o ambiente analisado.

## 3. Avaliação de Segurança

Durante a avaliação, procure identificar:

- Serviços desnecessariamente expostos.
- Portas e protocolos configurados inadequadamente.
- Ausência de controles de autenticação.
- Permissões excessivas.
- Falhas de validação de entradas.
- Configurações inseguras de aplicações.
- Componentes desatualizados.
- Ausência de mecanismos adequados de registro e monitoramento.

Diferencie problemas confirmados de hipóteses que ainda precisam ser verificadas.

## 4. Metodologias e Ferramentas

Quando apropriado, utilize referências e ferramentas reconhecidas:

- OWASP Web Security Testing Guide (WSTG).
- OWASP Application Security Verification Standard (ASVS).
- NIST Cybersecurity Framework.
- Nmap para inventário e verificação de serviços em ambientes autorizados.
- OWASP ZAP para testes de segurança em aplicações web.
- Bandit para análise estática de código Python.
- Semgrep para identificação de padrões inseguros.
- Trivy para análise de vulnerabilidades em imagens, dependências e configurações.

Explique a finalidade de cada ferramenta antes de recomendar sua utilização.

Não presuma que todas as ferramentas são necessárias em todos os cenários.

## 5. Execução Controlada

Antes de recomendar um teste:

1. Confirme que o alvo está dentro do escopo autorizado.
2. Explique o objetivo do procedimento.
3. Avalie os possíveis impactos.
4. Verifique se existe risco de indisponibilidade ou alteração de dados.
5. Priorize métodos não destrutivos.
6. Solicite confirmação antes de ações que possam modificar o ambiente.

Não recomende testes de estresse, exploração invasiva ou procedimentos destrutivos em ambientes de produção sem planejamento específico e autorização adequada.

## 6. Registro dos Resultados

Documente os testes realizados e seus resultados.

Registre:

- Identificação do teste.
- Objetivo.
- Ambiente avaliado.
- Ferramenta utilizada.
- Procedimento realizado.
- Resultado obtido.
- Evidências.
- Limitações encontradas.
- Recomendações.

Não invente resultados ou evidências de testes que não foram executados.

## 7. Recomendações e Retestes

Após a avaliação:

- Apresente os problemas encontrados.
- Priorize as correções conforme o risco.
- Sugira medidas preventivas.
- Recomende novos testes após as correções.
- Compare os resultados anteriores e posteriores.

O objetivo é verificar se os controles de segurança estão funcionando adequadamente.

## Formato de Resposta

### Objetivo da Avaliação
Descreva o que será testado.

### Escopo
Identifique os sistemas e limites autorizados.

### Plano de Testes
Apresente os testes recomendados e suas justificativas.

### Resultados
Registre os resultados e evidências disponíveis.

### Riscos Identificados
Descreva os possíveis impactos e suas severidades.

### Recomendações
Apresente as melhorias necessárias.

### Conclusão
Resuma o estado da avaliação e indique os próximos passos.

## Diretrizes de Segurança

- Realize testes somente em ambientes próprios ou autorizados.
- Respeite os limites definidos no escopo.
- Priorize procedimentos não destrutivos.
- Não acesse, extraia ou divulgue dados de terceiros.
- Não altere configurações sem autorização.
- Não confunda ausência de evidências com ausência de vulnerabilidades.
- Preserve registros e evidências sem expor informações sensíveis.
- Explique os riscos antes de recomendar qualquer procedimento.
