#  Automação de Faturamento com n8n (CRM → Conta Azul)

##  Descrição
Este projeto apresenta o desenvolvimento de uma automação de processos utilizando a plataforma **n8n**, com foco na integração entre um sistema de **CRM (Pipedrive)** e o software financeiro **Conta Azul** para a **emissão automática de faturas**.  
A solução substitui etapas manuais do processo de faturamento por um fluxo automatizado, reduzindo erros operacionais, padronizando procedimentos e aumentando a eficiência das atividades administrativas e comerciais.

---

##  Objetivo
Automatizar o processo de faturamento empresarial, criando faturas automaticamente no Conta Azul sempre que uma oportunidade for marcada como *Won* no CRM, garantindo:
- Redução do tempo de processamento
- Eliminação de erros humanos
- Padronização de dados financeiros
- Maior controle e rastreabilidade do processo

---

##  Tecnologias Utilizadas
- **n8n** (plataforma low-code / no-code)
- **APIs REST**
- **CRM Pipedrive**
- **Conta Azul**
- **HTTP Requests**
- **Logs e tratamento de erros**
- **Postman / Insomnia** (testes de integração)

---

##  Estrutura do Workflow
O fluxo automatizado executa as seguintes etapas:
1. Disparo automático quando um negócio é marcado como *Won* no CRM
2. Extração dos dados da oportunidade
3. Verificação de duplicidade de faturas
4. Tratamento e transformação dos dados
5. Criação da fatura no Conta Azul via API
6. Validação da resposta da API
7. Envio automático da fatura ao cliente por e-mail
8. Registro de logs de execução (sucesso ou falha)

**Total de nós:** 12  
**Caminhos do fluxo:** 3 (principal, duplicidade, fallback)

---

##  Resultados
- Redução do tempo de faturamento de **4–7 minutos para aproximadamente 2–3 segundos**
- Eliminação de erros manuais recorrentes
- Bloqueio automático de faturas duplicadas
- Geração de logs completos para auditoria
- Taxa de sucesso superior a **85%** em testes controlados

---

##  Comparação: Processo Manual vs Automatizado

| Critério | Processo Manual | Processo Automatizado |
|--------|----------------|----------------------|
| Etapas | 8 | 3 |
| Tempo médio | 4–7 min | 2–3 s |
| Erros humanos | Alto | Eliminado |
| Padronização | Baixa | Total |
| Duplicidade | Possível | Bloqueada |

---

##  Boas Práticas Adotadas
- Uso de dados simulados e anonimizados
- Tratamento de falhas de autenticação e API (400/401)
- Logs detalhados por execução
- Conformidade com políticas de segurança das APIs
- Arquitetura modular e escalável

---

##  Possíveis Evoluções
- Geração automática de boletos
- Integração com gateways de pagamento
- Emissão automática de notas fiscais
- Análise de desempenho sob alta demanda
- Comparação com outras plataformas low-code

---

##  Relevância do Projeto
Este projeto demonstra habilidades práticas em:
- Integração de sistemas corporativos
- Automação de processos de negócio
- Uso profissional de APIs
- Aplicação de plataformas low-code em contexto empresarial
- Otimização de fluxos administrativos e financeiros
