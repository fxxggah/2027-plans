<div align="center">

# 🤖 BLOCO 02 — IA, Agentes e Machine Learning

**Planejamento Estratégico Pessoal e Profissional · 2027**

![Versão](https://img.shields.io/badge/vers%C3%A3o-3.0-8957e5?style=for-the-badge)
![Consolidado](https://img.shields.io/badge/consolidado-10%2F12%2F2026-6e7681?style=for-the-badge)
![Período](https://img.shields.io/badge/per%C3%ADodo-mar%20%E2%86%92%20dez-1f6feb?style=for-the-badge)
![Foco](https://img.shields.io/badge/foco-75%25%20agentes%20%7C%2025%25%20ML-f0883e?style=for-the-badge)

[⚡ Resumo](#-resumo-em-30-segundos) •
[🗺️ Roadmap](#️-roadmap) •
[🪜 Etapas 01–08](#-etapa-01--fundamentos-de-ia) •
[📈 Trilha de ML](#-trilha-paralela--machine-learning) •
[🧠 Hermes](#-hermes-agent--laboratório-contínuo) •
[🗑️ Descartados](#️-descartado-opcional-ou-adiado) •
[✅ Checklist](#-checklist-de-competências)

</div>

> 📌 **Versão 3.0:** videoaulas e cursos em **português**. Prioridade: Hashtag, DIO, Curso em Vídeo e professores brasileiros no YouTube. **Não** exigir livros, repositórios ou artigos em inglês. Documentação oficial só como consulta técnica. Priorize acesso gratuito e confirme acesso à DIO e custos de APIs antes de executar.

---

## ⚡ Resumo em 30 segundos

| | |
|---|---|
| 🎯 **Interesse central** | Construir **sistemas inteligentes com modelos que já existem** (como Hermes Agent e Codex), não treinar LLMs do zero |
| 🧱 **Objetivo de carreira** | Continua sendo **engenheiro back-end / arquitetura**. IA é competência complementar de aprofundamento |
| 🧠 **ML e Deep Learning** | Estudados para entender os fundamentos e chegar preparado ao **curso de Deep Learning do SENAI** em 2027 |
| 🛠️ **Como** | Entender o mecanismo antes do framework: primeiro um agente simples (Mini Agent Harness), depois MCP, RAG, n8n e orquestração |
| 🚫 **Não fazer** | Antecipar conteúdo secundário de IA e prejudicar janeiro, fevereiro ou a busca de estágio |

### ⚖️ Distribuição do tempo (só o tempo dedicado a IA)

| 🛠️ Engenharia de IA, agentes e automação | 📈 Machine Learning e Deep Learning |
|:-:|:-:|
| **75%** | **25%** |

A proporção pode mudar temporariamente perto do início do curso de Deep Learning do SENAI. Não representa todo o tempo de estudo de Gabriel.

### 🔑 Legenda de status

| Selo | Significado |
|:-:|---|
| 🟢 | Obrigatório / principal |
| 🟡 | Parcial ou só lacunas |
| 🔵 | Opcional / consulta |
| ⏳ | Adiado |
| 🔴 | Descartado |

---

## 🎯 Objetivos da trilha

<table>
<tr>
<td width="50%" valign="top">

**🧩 Entender**
- Fundamentos de LLMs
- Arquitetura de agentes e *agent harness*
- Engenharia de contexto
- Memória, persistência e estado
- Segurança, permissões e supervisão humana
- Avaliação e observabilidade de agentes

</td>
<td width="50%" valign="top">

**🔨 Construir**
- Aplicações com modelos existentes
- Agentes simples **sem framework**
- Tool calling e structured outputs
- MCP e RAG
- Automações com n8n
- Orquestração (LangGraph, CrewAI, LangChain)
- Base prática de Machine Learning

</td>
</tr>
</table>

Também: explorar **modelos locais**, aprimorar o uso do **Hermes Agent**, preparar-se para o **Deep Learning do SENAI** e manter-se atualizado.

---

## 🗺️ Roadmap

```mermaid
gantt
    title Bloco 02 ao longo de 2027
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Agentes e IA
    Etapa 01 - Fundamentos de IA          :a1, 2027-03-01, 20d
    Etapa 02 - Engenharia de agentes      :a2, 2027-03-15, 30d
    Mini Agent Harness                    :a3, 2027-03-20, 30d
    Etapa 03 - Frameworks (CrewAI)        :a4, 2027-04-05, 20d
    Etapa 04 - Engenharia de contexto     :a5, 2027-04-10, 20d
    Etapa 05 - MCP                        :a6, 2027-04-20, 15d
    Etapa 06 - RAG                        :a7, 2027-04-25, 20d
    Etapa 07 - n8n                        :a8, 2027-05-01, 30d
    Etapa 08 - Orquestração avançada      :a9, 2027-06-01, 90d
    section Machine Learning
    Preparação ML (antes do SENAI)        :crit, m1, 2027-07-01, 90d
    Projeto aplicado de ML                :m2, 2027-08-15, 60d
    section Contínuo
    Hermes Agent e radar de IA            :h1, 2027-03-01, 300d
```

> ⚠️ Estes períodos são **referências**, não prazos inflexíveis. Janeiro (Python) e fevereiro (bot) **não** devem ser comprometidos.

| Período | Foco |
|---|---|
| Janeiro | Python, automação e dados (Bloco 01) |
| Fevereiro | Bot de promoções (Bloco 01) |
| Março | Fundamentos de IA e primeiros agentes |
| Março–abril | Construção de agentes + Mini Agent Harness |
| Abril | Engenharia de contexto, MCP e RAG |
| Maio | Automação inteligente com n8n |
| Junho em diante | Engenharia avançada e orquestração |
| Antes do Deep Learning do SENAI | Preparação em Machine Learning |
| O ano todo | Hermes Agent e atualização tecnológica |

---

## 🪜 Etapa 01 — Fundamentos de IA

| Status | Material | Observação |
|:-:|---|---|
| 🟢 | **Bootcamp DXC Technology: IA do Zero ao Primeiro Agente** (DIO)<br>🔗 [dio.me/bootcamp/dxc-ia-do-zero-ao-primeiro-agente](https://www.dio.me/bootcamp/dxc-ia-do-zero-ao-primeiro-agente) | Bootcamp principal de IA |
| 🔵 | **Alternativa:** Bradesco, Agentes de IA do Zero à Prática<br>🔗 [dio.me/bootcamp/bradesco-agentes-de-ia-do-zero-a-pratica](https://www.dio.me/bootcamp/bradesco-agentes-de-ia-do-zero-a-pratica) | Só se o DXC estiver indisponível. Ignorar conteúdo redundante |
| 🟡 | **A Era da IA: Machine Learning, LLMs, IA Generativa e Agentes** (DIO)<br>🔗 [dio.me/courses/era-da-ia-...](https://www.dio.me/courses/era-da-ia-machine-learning-llms-ia-generativa-e-agentes) | Só se o bootcamp não cobrir tudo |

<table>
<tr>
<td width="50%" valign="top">

**🔥 Prioritário no bootcamp**
- [ ] Fundamentos de IA
- [ ] Modelos de linguagem
- [ ] IA generativa
- [ ] Fundamentos de agentes autônomos
- [ ] Arquitetura de agentes
- [ ] Aplicações usando IA

</td>
<td width="50%" valign="top">

**⚡ Revisão rápida**
- Introdução básica à IA
- Prompt engineering introdutório
- Uso básico de ferramentas generativas
- Python já estudado

> ♻️ O projeto de agente em Python já está no Bloco 01. Se foi concluído, **não repetir**.

</td>
</tr>
</table>

### 🧠 Fundamentos técnicos obrigatórios

- [ ] Tokens e tokenização
- [ ] Janela de contexto
- [ ] Embeddings
- [ ] Arquitetura Transformer (fundamentos)
- [ ] Mecanismo de atenção (fundamentos)
- [ ] Inferência
- [ ] Parâmetros de geração
- [ ] Modelos multimodais
- [ ] Modelos de raciocínio
- [ ] Limitações dos modelos
- [ ] Alucinações
- [ ] Quantização (fundamentos)
- [ ] Prompting × RAG × fine-tuning
- [ ] Consumo de APIs de LLMs

> 🏁 **Resultado:** entender tecnicamente como os LLMs funcionam e identificar capacidades, limitações e aplicações na engenharia de software. **Sem** matemática avançada de Transformers nesta etapa.

---

## 🪜 Etapa 02 — Engenharia de Agentes

Continuação dos módulos de agentes do **Bootcamp DXC**, sem repetir atividades. Reforçar fundamentos, ferramentas, ciclos de execução, ações, observações e avaliação com aulas em português e o laboratório Mini Agent Harness. Use o **Codex como tutor em português** para o que as aulas não explicarem.

<table>
<tr>
<td width="50%" valign="top">

- [ ] Tool calling
- [ ] Structured outputs
- [ ] Agent loops
- [ ] Registro e descoberta de ferramentas
- [ ] Validação de argumentos
- [ ] Execução controlada de ferramentas
- [ ] Gerenciamento de contexto

</td>
<td width="50%" valign="top">

- [ ] Persistência de estado
- [ ] Gerenciamento de histórico
- [ ] Limites de execução
- [ ] Tratamento de erros e logs
- [ ] Controle de custos e tokens
- [ ] Permissões
- [ ] Supervisão humana

</td>
</tr>
</table>

> 💡 Priorize entender esses mecanismos **antes** de usar frameworks avançados.

---

## 🧪 Laboratório — Mini Agent Harness

| | |
|---|---|
| 🎯 **Objetivo** | Criar um agente simples em Python com API de LLM para entender os mecanismos dos sistemas agênticos. Inspirado conceitualmente no Hermes Agent |
| 🏷️ **Tipo** | Laboratório **educacional**, escopo limitado |
| ⏱️ **Dedicação** | ~8 a 15 horas de prática (pode variar) |
| 🚫 **Não é** | Concorrente do Hermes, produto comercial ou assistente pessoal completo. **Sem manutenção obrigatória** |

**Stack:** `Python` · `SDK/API de LLM` · `JSON` · `Logging` · `Pytest` · `Variáveis de ambiente` · `Git/GitHub` · `SQLite` *(só se precisar de persistência)*

### 🔄 Arquitetura conceitual

```mermaid
flowchart LR
    A["💻 Interface de terminal"] --> B["📚 Gerenciamento de contexto"]
    B --> C["🧠 Modelo de linguagem"]
    C --> D{"Pediu uma ferramenta?"}
    D -- "Sim" --> E["🛡️ Validação e autorização"]
    E --> F["⚙️ Execução"]
    F --> G["📤 Retorno do resultado"]
    G --> B
    D -- "Não" --> H["✅ Resposta final"]
    style E fill:#f0883e,color:#fff
    style H fill:#2da44e,color:#fff
```

### 🧰 Etapas de implementação

- [ ] Interface simples de terminal
- [ ] Conectar uma API de LLM
- [ ] Enviar mensagens ao modelo
- [ ] Gerenciar histórico
- [ ] Definir ferramentas disponíveis
- [ ] Implementar tool calling
- [ ] Criar 2 ou 3 ferramentas simples
- [ ] Validar argumentos das ferramentas
- [ ] Executar as ferramentas autorizadas
- [ ] Devolver resultados ao modelo
- [ ] Implementar o loop de execução
- [ ] **Limitar o número máximo de iterações**
- [ ] Tratamento de erros e logs
- [ ] Permissões básicas desde a primeira execução
- [ ] Testar o agente
- [ ] Documentar a arquitetura

**Exemplos de ferramentas:** calculadora · leitura de arquivos de um diretório autorizado · consulta a informações locais · consulta a uma API pública · consulta **somente leitura** a um banco de testes.

> 🔒 **Nunca** dar acesso irrestrito ao computador, terminal, arquivos pessoais ou credenciais.

### 🏁 Critérios de conclusão

Gabriel consegue:
1. Explicar a diferença entre **LLM** e **agente**
2. Explicar como funciona o tool calling
3. Entender o loop de execução
4. Explicar como as ferramentas chegam ao modelo
5. Modificar ou adicionar uma ferramenta
6. Identificar falhas de execução
7. Entender os mecanismos básicos de segurança
8. Explicar a arquitetura **sem depender da IA**

<details>
<summary><b>🚫 Fora do escopo (clique para ver)</b></summary>

<br>

Interface gráfica · aplicativo comercial · autenticação multiusuário · infraestrutura distribuída · manutenção contínua · sistemas multiagentes complexos · reprodução completa do Hermes · evolução obrigatória durante 2027.

Ao atingir os objetivos educacionais, o projeto está **concluído**. RAG, MCP e orquestração são estudados em laboratórios independentes.

</details>

---

## 🪜 Etapa 03 — Frameworks de Agentes

### 🟡 Formação CrewAI Fundamentals · *DIO*
🔗 [dio.me/curso-crewai-do-zero](https://www.dio.me/curso-crewai-do-zero) · **Parcialmente obrigatória**

- [ ] Criação de agentes
- [ ] Papéis e objetivos
- [ ] Definição de tarefas
- [ ] Integração de ferramentas
- [ ] Delegação de tarefas
- [ ] Comunicação entre agentes
- [ ] Organização de workflows
- [ ] Execução coordenada

> Sem especialização profunda em CrewAI. Use o framework para ver **como as abstrações simplificam** o que você aprendeu no Mini Agent Harness.

### 🟢 Projeto DIO — Agente de IA para consultas SQL
🔗 [dio.me/projects/agente-de-ia-para-consultas-sql](https://www.dio.me/projects/agente-de-ia-para-consultas-sql)

- [ ] Entender os requisitos
- [ ] Entender a integração LLM + banco de dados
- [ ] Analisar a geração de consultas SQL
- [ ] Executar o projeto
- [ ] Validar os resultados
- [ ] Identificar consultas incorretas
- [ ] Implementar ou verificar restrições de acesso
- [ ] Usar credenciais **somente leitura**
- [ ] Documentar o aprendizado

> 🔒 Use bancos de **teste, públicos ou sintéticos**. **Nunca** permitir alterações autônomas em bancos financeiros ou comerciais. Pode virar base de uma evolução futura da análise da revenda.

---

## 🪜 Etapa 04 — Engenharia de Contexto

**Materiais em português (YouTube):**
- 🔎 [Context Engineering: busca direcionada](https://www.youtube.com/results?search_query=Rafael+Quintanilha+Context+Engineering) *(escolher aula relevante, link direto pendente)*
- 📺 [Harness e Loop Engineering](https://www.youtube.com/watch?v=SZTwdyUmmjs) *(confirmar título, autoria e disponibilidade)*

Aulas pontuais + prática assistida pelo Codex. Não há formação gratuita completa em português sobre harness. Não substituir por leitura obrigatória em inglês.

<table>
<tr>
<td width="50%" valign="top">

- [ ] Gerenciamento de instruções
- [ ] Organização das informações dadas ao modelo
- [ ] Histórico de conversas
- [ ] Janela de contexto
- [ ] Seleção de informações relevantes
- [ ] Compressão e sumarização
- [ ] Memória de curto prazo

</td>
<td width="50%" valign="top">

- [ ] Memória persistente
- [ ] Recuperação de informações
- [ ] Estado da tarefa
- [ ] Informações vindas de ferramentas
- [ ] Qualidade do contexto
- [ ] Detectar informação desatualizada ou contraditória

</td>
</tr>
</table>

**🔬 Prática com o Hermes Agent:** investigar como as instruções chegam ao modelo, como a informação é armazenada, como as memórias são recuperadas, como históricos longos são tratados e como o contexto afeta a qualidade das respostas.

> ⚠️ Não atribua automaticamente falhas do Hermes ao contexto sem investigar outras causas.

---

## 🪜 Etapa 05 — Model Context Protocol (MCP)

| | |
|---|---|
| 🟢 **Material principal** | Conteúdos de MCP da [Formação Avançada em Orquestração de Agentes](https://www.dio.me/formacao-avancada-em-orquestracao-de-agentes-de-ia) (DIO), usados **pontualmente**. Não repetir depois |
| 🔵 **Consulta** | [modelcontextprotocol.io](https://modelcontextprotocol.io/) |
| 🤝 **Apoio** | Codex em português + videoaulas brasileiras |

<table>
<tr>
<td width="50%" valign="top">

- [ ] Objetivo do protocolo
- [ ] Hosts, clientes e servidores
- [ ] Tools
- [ ] Resources
- [ ] Prompts
- [ ] Comunicação entre componentes

</td>
<td width="50%" valign="top">

- [ ] Configuração de servidores MCP
- [ ] Integração com aplicações existentes
- [ ] Servidor MCP simples
- [ ] Autenticação e permissões
- [ ] Segurança
- [ ] Tratamento de falhas

</td>
</tr>
</table>

### 🧪 Laboratório — Servidor MCP

Servidor pequeno que expõe informações ou operações simples (consulta local, dados de teste, documentação, API autorizada).

- [ ] Configurar o ambiente
- [ ] Implementar o servidor
- [ ] Disponibilizar uma ferramenta
- [ ] Conectar um cliente compatível
- [ ] Executar chamadas de teste
- [ ] Validar argumentos e resultados
- [ ] Definir permissões
- [ ] Documentar a integração

> Se compatível, teste o servidor com o Hermes. **Não** é obrigatório integrar ao Mini Agent Harness.

---

## 🪜 Etapa 06 — RAG (Retrieval Augmented Generation)

| Status | Material |
|:-:|---|
| 🟢 | **Aula Completaça de Agentes RAG** · Hashtag Programação (YouTube)<br>📺 [youtube.com/watch?v=XqG3RN6VzDw](https://www.youtube.com/watch?v=XqG3RN6VzDw)<br>*Confirmar o vídeo. Se indisponível, buscar no canal a aula de agentes RAG ou o projeto de agente completo com Python e LangChain. Escolher **uma** aula.* |
| 🟡 | **Otimizando com RAG** · DIO (só lacunas)<br>🔗 [dio.me/courses/otimizar-atraves-retrieval-augmented-generation-rag](https://www.dio.me/courses/otimizar-atraves-retrieval-augmented-generation-rag) |

```mermaid
flowchart LR
    D["📄 Documentos"] --> C["✂️ Chunking"] --> E["🔢 Embeddings"] --> I["🗄️ Índice vetorial"]
    Q["❓ Pergunta"] --> R["🔍 Busca semântica"]
    I --> R --> X["📎 Contexto"] --> L["🧠 LLM"] --> A["💬 Resposta com fontes"]
    style A fill:#2da44e,color:#fff
```

<table>
<tr>
<td width="50%" valign="top">

- [ ] Fundamentos de RAG
- [ ] Embeddings
- [ ] Representações vetoriais
- [ ] Similaridade entre vetores
- [ ] Chunking
- [ ] Indexação de documentos
- [ ] Busca semântica

</td>
<td width="50%" valign="top">

- [ ] Recuperação de informações
- [ ] Bancos e índices vetoriais
- [ ] Contextualização das respostas
- [ ] Citações e rastreabilidade
- [ ] Avaliar a recuperação
- [ ] Avaliar as respostas
- [ ] Proteção contra instruções maliciosas em documentos

</td>
</tr>
</table>

### 🧪 Laboratório — Assistente de documentos

Reaproveitar o projeto da aula da Hashtag, adaptando para responder sobre documentos próprios (documentação técnica, anotações, docs de projetos, documentos públicos, arquivos comerciais autorizados). **Não exigir outro projeto independente.**

- [ ] Selecionar documentos
- [ ] Extrair e organizar conteúdo
- [ ] Dividir em trechos
- [ ] Gerar embeddings
- [ ] Indexar
- [ ] Implementar recuperação
- [ ] Fornecer contexto ao modelo
- [ ] Gerar respostas fundamentadas
- [ ] Mostrar as fontes
- [ ] Testar perguntas **respondíveis e não respondíveis**
- [ ] Avaliar resultados

> 🏁 Concluído quando Gabriel entender o pipeline e souber identificar problemas na qualidade das respostas. Sem produto completo.

---

## 🪜 Etapa 07 — Automação Inteligente com n8n

| Status | Material |
|:-:|---|
| 🟢 | **Curso Básico de Automações com n8n** · Hashtag No Code & IA<br>📺 [youtube.com/watch?v=WjvrjXH0odA](https://www.youtube.com/watch?v=WjvrjXH0odA) *(confirmar vídeo e sequência)* |
| 🟡 | **Curso Básico de Agentes de IA** (Hashtag)<br>🔗 [hashtagtreinamentos.com/curso-basico-de-agentes-de-ia-no-code](https://www.hashtagtreinamentos.com/curso-basico-de-agentes-de-ia-no-code) · catálogo: [hashtag-free](https://www.hashtagtreinamentos.com/hashtag-free) |
| 🟡 | **AI Automation com n8n** · DIO (só lacunas)<br>🔗 [dio.me/curso-ai-automation-com-n8n](https://www.dio.me/curso-ai-automation-com-n8n) · Sem treinamento pago adicional |

<table>
<tr>
<td width="50%" valign="top">

- [ ] Instalação e configuração
- [ ] Interface e funcionamento
- [ ] Nodes e triggers
- [ ] Workflows
- [ ] Integração com APIs
- [ ] Webhooks
- [ ] Agendamento
- [ ] Manipulação de dados

</td>
<td width="50%" valign="top">

- [ ] Condições e decisões
- [ ] Tratamento de falhas
- [ ] Credenciais
- [ ] Integração com modelos de IA
- [ ] Integração com apps externos
- [ ] Execução e monitoramento

</td>
</tr>
</table>

**Projeto da formação:** *Construindo seu primeiro workflow automatizado profissional com n8n*. É **opcional** se a automação da revenda já demonstrar as mesmas competências.

### 💼 Aplicação prática sugerida — Automação da revenda

```mermaid
flowchart LR
    A["⏰ Rotina programada"] --> B["📥 Coletar dados comerciais"] --> C["🐍 Análise ou serviço Python"] --> D["📊 Organizar indicadores"] --> E["🧠 IA interpreta, se preciso"] --> F["📨 Relatório no Telegram"]
```

> ⚠️ Cálculos financeiros devem ser **determinísticos**. **Nunca** usar um LLM como única fonte de lucro, margem ou ROI. Não duplicar o que o Hermes já faz bem.

**🎯 Critério de aprendizagem:** saber quando usar **script Python**, **workflow n8n**, **agente de IA** ou uma **combinação**.

---

## 🪜 Etapa 08 — Engenharia Avançada e Orquestração

### 🟢 Formação Avançada em Orquestração de Agentes de IA · *DIO*
🔗 [dio.me/formacao-avancada-em-orquestracao-de-agentes-de-ia](https://www.dio.me/formacao-avancada-em-orquestracao-de-agentes-de-ia) · Formação avançada prioritária

**Pré-requisitos recomendados:** fundamentos de LLMs · tool calling · agent loops · engenharia de contexto · integração de ferramentas · fundamentos de MCP · agentes simples.

<table>
<tr>
<td width="50%" valign="top">

- [ ] LangGraph
- [ ] Fundamentos de LangChain
- [ ] Grafos de execução
- [ ] Gerenciamento de estado
- [ ] Persistência
- [ ] Orquestração de tarefas
- [ ] Sistemas multiagentes
- [ ] Roteamento de tarefas

</td>
<td width="50%" valign="top">

- [ ] Supervisão humana (human-in-the-loop)
- [ ] Observabilidade
- [ ] Avaliação de agentes
- [ ] Tratamento de falhas
- [ ] Segurança
- [ ] Controle de permissões
- [ ] Limitação de custos e execução
- [ ] Integração com ferramentas externas

</td>
</tr>
</table>

Complementar lacunas com videoaulas em português e prática assistida pelo Codex.

**🏁 Projeto final:** realizar o projeto final da formação, priorizando uma aplicação que resolva um problema real ou demonstre claramente uma competência.

> 💡 **Não use múltiplos agentes** quando um único agente ou workflow determinístico bastar. Não é obrigação transformar o Mini Agent Harness em plataforma avançada.

**📚 Consulta:** [LangChain e LangGraph](https://docs.langchain.com/) · [CrewAI](https://docs.crewai.com/)

---

## 📈 Trilha paralela — Machine Learning

**Objetivo:** base prática e conceitual para entender treinamento e avaliação de modelos e se preparar para Deep Learning no SENAI. **Não** é especialização em ciência de dados nem em treinar grandes LLMs.

### 🟢 Formação Machine Learning Specialist · *DIO*
🔗 [dio.me/curso-machine-learning](https://www.dio.me/curso-machine-learning)

| Módulo | Status |
|---|:-:|
| 1 · Introdução ao Machine Learning | 🟢 |
| 2 · Programação para Machine Learning | 🟢 |
| 3 · Algoritmos de Treinamento | 🟢 |
| 4 · Teoria do Aprendizado Estatístico | 🟢 |
| 5 · Fundamentos e Práticas de Deep Learning | ⏳ |
| 6 · Frameworks de Deep Learning | ⏳ |
| 7 · Processamento de Imagens | ⏳ |
| 8 · Visão Computacional | ⏳ |

Reavaliar os módulos adiados **depois de conhecer a ementa do SENAI**.

<details>
<summary><b>📚 Cursos individuais da DIO e materiais complementares</b></summary>

<br>

Fazer dentro da formação quando disponíveis; usar as versões individuais só se necessário.

- [Introdução ao Machine Learning](https://www.dio.me/courses/introducao-ao-machine-learning)
- [Treinamento Supervisionado para ML](https://www.dio.me/courses/treinamento-supervisionado-para-ml)
- [Treinamento Não Supervisionado em ML](https://www.dio.me/courses/treinamento-nao-supervisionado-em-ml)
- [Modelos de ML: Métricas de Avaliação de Desempenho](https://www.dio.me/courses/modelos-de-ml-metricas-de-avaliacao-de-desempenho)

**🔵 Didática Tech** (videoaulas em português para reforçar matemática, estatística, algoritmos e redes neurais; não repetir o que já aprendeu na DIO):
[Introdução a Machine Learning](https://didatica.tech/curso-introducao-a-machine-learning/) · [Playlists de Redes Neurais e Deep Learning](https://www.youtube.com/@Did%C3%A1ticaTech/playlists)

**⏳ Curso de ML do SENAI**: 🔗 [pasta no Drive](https://drive.google.com/drive/folders/1fN7SyneH080H-HUmEIdQiHlF6mWsu7Kf?usp=sharing) · Status: **aguardando autorização de acesso**. Não presumir o conteúdo.

Depois de receber acesso:
- [ ] Analisar o material
- [ ] Identificar a ementa
- [ ] Comparar com a formação da DIO
- [ ] Eliminar redundâncias
- [ ] Selecionar conteúdos complementares
- [ ] Atualizar o planejamento

</details>

### 🧮 Matemática e estatística aplicadas

*Estude conforme a aplicação em ML. Sem matemática universitária avançada antes de começar a praticar.*

| 📊 Estatística e probabilidade | 📐 Álgebra linear | ∫ Cálculo aplicado |
|---|---|---|
| <ul><li>[ ] Média, mediana, moda</li><li>[ ] Variância e desvio padrão</li><li>[ ] Probabilidade</li><li>[ ] Distribuições</li><li>[ ] Correlação</li><li>[ ] Covariância</li></ul> | <ul><li>[ ] Vetores</li><li>[ ] Matrizes</li><li>[ ] Operações matriciais</li><li>[ ] Produto escalar</li><li>[ ] Representações multidimensionais</li></ul> | <ul><li>[ ] Funções matemáticas</li><li>[ ] Derivadas</li><li>[ ] Gradientes</li><li>[ ] Gradiente descendente</li><li>[ ] Minimização de funções de perda</li></ul> |

### 🌲 Algoritmos

| Prioridade | Algoritmos |
|---|---|
| 🔥🔥 **Muito alta** | <ul><li>[ ] Regressão linear</li><li>[ ] Regressão logística</li></ul> |
| 🔥 **Alta** | <ul><li>[ ] Árvores de decisão</li><li>[ ] Random Forest</li><li>[ ] K-Means</li></ul> |
| ⚖️ **Intermediária** | <ul><li>[ ] K-Nearest Neighbors</li><li>[ ] Naive Bayes</li><li>[ ] Isolation Forest</li></ul> |
| 📖 **Introdutório** | <ul><li>[ ] Support Vector Machines</li><li>[ ] PCA</li></ul> |

**Competências práticas**
- [ ] Aprendizado supervisionado e não supervisionado
- [ ] Identificar problemas de regressão, classificação e clustering
- [ ] Preparar conjuntos de dados e selecionar características
- [ ] Tratar dados ausentes
- [ ] Normalização e padronização
- [ ] Treinar modelos com **scikit-learn**
- [ ] Fazer previsões e comparar algoritmos
- [ ] Identificar limitações dos modelos

> Não é preciso implementar todos os algoritmos do zero. Priorize **compreender, escolher, implementar e avaliar**.

### 📏 Avaliação de modelos (competência central)

<table>
<tr>
<td width="33%" valign="top">

**🧪 Método**
- [ ] Treino / validação / teste
- [ ] Validação cruzada
- [ ] Overfitting
- [ ] Underfitting
- [ ] Vazamento de dados
- [ ] Baselines

</td>
<td width="33%" valign="top">

**📊 Métricas**
- [ ] Matriz de confusão
- [ ] Accuracy
- [ ] Precision
- [ ] Recall
- [ ] F1-score
- [ ] MAE · RMSE · R²

</td>
<td width="33%" valign="top">

**🧠 Julgamento**
- [ ] Escolher a métrica certa
- [ ] Interpretar resultados
- [ ] Identificar modelos inadequados

</td>
</tr>
</table>

> 💡 Gabriel deve entender **por que métricas altas não garantem** que um modelo seja confiável ou útil.

### 🏭 Projeto aplicado de ML — evolução do monitor industrial

Reaproveitar o projeto industrial do Bloco 01. Escolher **uma única** aplicação inicial: detecção de anomalias · previsão de atrasos · classificação de riscos operacionais · identificação de padrões · análise preditiva de indicadores.

- [ ] Definir o problema
- [ ] Escolher base pública ou sintética
- [ ] Preparar os dados
- [ ] Definir métrica de avaliação
- [ ] Construir um modelo de referência (baseline)
- [ ] Treinar um modelo adequado
- [ ] Avaliar resultados
- [ ] Comparar com o baseline
- [ ] Identificar limitações
- [ ] Documentar

> 🔒 Nada de informações industriais confidenciais. **Não** apresentar resultados simulados como se fossem de empresa real. Se o projeto industrial não estiver pronto antes do SENAI, faça um laboratório independente com dados públicos.
> 🔵 *Opcional:* [Prever a evolução da COVID-19 no Brasil](https://www.dio.me/projects/criando-modelos-com-python-e-machine-learning-para-prever-a-evolucao-do-covid-19-no-brasil), só se preencher alguma lacuna.

### 🧠 Preparação para Deep Learning

<table>
<tr>
<td width="50%" valign="top">

**Conteúdos fundamentais**
- [ ] Neurônios artificiais
- [ ] Pesos e bias
- [ ] Funções de ativação
- [ ] Camadas de redes neurais
- [ ] Forward propagation
- [ ] Funções de perda
- [ ] Gradiente descendente
- [ ] Backpropagation
- [ ] Épocas, batches, learning rate
- [ ] Treino e validação de redes neurais

> Sem especialização simultânea em PyTorch e TensorFlow. Descubra primeiro qual framework o SENAI usa.

</td>
<td width="50%" valign="top">

**Curso de Deep Learning do SENAI**
- [ ] Confirmar disponibilidade em 2027
- [ ] Confirmar requisitos de matrícula
- [ ] Confirmar data de início
- [ ] Obter a ementa
- [ ] Identificar o framework
- [ ] Concluir a preparação necessária
- [ ] Realizar o curso
- [ ] Aplicar em exercícios e projetos

> ⚠️ **Não inventar** datas, ementas ou requisitos ainda não confirmados.

</td>
</tr>
</table>

---

## 🧠 Hermes Agent — Laboratório contínuo

Usar o Hermes durante 2027 como **ferramenta pessoal e ambiente de experimentação**. O objetivo é entender e usar melhor, **não** reproduzir seu funcionamento.

<table>
<tr>
<td width="50%" valign="top">

**🔬 O que explorar**
- [ ] Arquitetura geral
- [ ] Modelos e provedores
- [ ] Gerenciamento de contexto
- [ ] Memória
- [ ] Skills
- [ ] Tool calling e ferramentas externas
- [ ] MCP
- [ ] Automações e agendamento

</td>
<td width="50%" valign="top">

- [ ] Logs e observabilidade
- [ ] Controle de permissões
- [ ] Consumo de recursos
- [ ] Limites de execução
- [ ] Configuração em VPS
- [ ] Segurança de credenciais

</td>
</tr>
</table>

**🏠 Aplicações reais:** planejamento pessoal · organização de estudos · acompanhamento de carreira · análise de vendas · gestão comercial · pesquisa tecnológica · organização de tarefas · apoio ao desenvolvimento.

> 🛑 Manter **autorização humana** para ações financeiras, mudanças importantes e operações de risco. Explore conforme a compatibilidade com a versão instalada.

---

## 🖥️ Modelos locais e exploração tecnológica

**Para experimentar:** Ollama · LM Studio · Hugging Face · modelos de pesos abertos · Claude Code · Spring AI · LangChain4j

- [ ] Execução local × nuvem
- [ ] Quantização (fundamentos)
- [ ] Consumo de RAM e VRAM
- [ ] Velocidade de inferência
- [ ] Limitações de hardware
- [ ] Integrar modelos locais a aplicações
- [ ] Comparar qualidade, custo e desempenho

> 🚫 Sem curso completo obrigatório para cada ferramenta. **Não** comprar hardware só para estudar modelos locais.
> ☕ **IA + Java:** avaliar Spring AI e LangChain4j depois, em conjunto com o Bloco 03. Sem estudo aprofundado dos dois ao mesmo tempo.

---

## 📡 Radar semanal de IA

**⏱️ 2 horas por semana**

| 📰 Notícias e lançamentos | 🎓 Videoaulas e mudanças técnicas | 🧪 Experimentação prática |
|:-:|:-:|:-:|
| **30 min** | **30 min** | **60 min** |

**Fontes em português** (sem obrigação de acompanhar todas):

- [Hashtag Programação](https://www.youtube.com/@HashtagProgramacao)
- [Hashtag No Code & IA](https://www.youtube.com/results?search_query=Hashtag+No+Code+IA)
- [Didática Tech](https://www.youtube.com/@Did%C3%A1ticaTech)
- [QuantBrasil](https://www.youtube.com/results?search_query=Rafael+Quintanilha+QuantBrasil)
- [Asimov Academy](https://www.youtube.com/results?search_query=Asimov+Academy)
- [Programação Dinâmica](https://www.youtube.com/@pgdinamica)
- [Curso em Vídeo](https://www.youtube.com/@CursoemVideo)

**Priorizar:** engenharia de software com IA · agentes · agent harness · engenharia de contexto · MCP · RAG · LLMs · automação · ferramentas de desenvolvimento · modelos locais · novas aplicações.

> O Hermes pode resumir notícias e fontes em português, se configurado e autorizado. **Evite** virar consumo excessivo de conteúdo e **não** deixe o radar aumentar a lista de cursos obrigatórios.

---

## 🧭 Estratégia de projetos

| Tipo | Para quê | Exemplos | Manutenção |
|---|---|---|---|
| 🎓 **Educacionais** | Ensinar algo específico, com critério de conclusão | Mini Agent Harness · Servidor MCP · Assistente RAG · Agente SQL · projetos dos cursos | ❌ Nenhuma obrigação |
| 🏭 **Aplicação real** | Finalidade operacional ou comercial | Bot de promoções · análise da revenda · automações com n8n · Hermes | ✅ Enquanto forem úteis |
| 🏆 **Portfólio** | Demonstrar competência profissional | Monitoramento de produção industrial com dados e ML | ✅ Qualidade, documentação e capacidade de explicar |

> 💬 **Princípio:** *projetos educacionais precisam ensinar alguma coisa; projetos de longo prazo precisam resolver algum problema.* Nem todo laboratório vira aplicação comercial.

---

## 🗑️ Descartado, opcional ou adiado

<details>
<summary><b>Ver a lista completa (clique para abrir)</b></summary>

<br>

### 🔴 Bootcamps descartados ou substituídos

| Bootcamp | Decisão |
|---|---|
| [Afya: Agentes de IA para Desenvolvedores](https://www.dio.me/bootcamp/afya-agentes-de-ia-para-desenvolvedores) | 🔴 Menor alinhamento com a profundidade técnica desejada e possíveis redundâncias |
| [BairesDev: Machine Learning Training](https://www.dio.me/bootcamp/bairesdev-machine-learning-training) | 🔴 Redundante com o ML Specialist (reavaliar só como alternativa) |
| [AWS: Agentes de IA em Campo](https://www.dio.me/bootcamp/aws-agentes-de-ia-em-campo) | ⏳ Adiado para a trilha de AWS |

### 🔵 Formações não prioritárias

- [Inteligência Artificial na Prática](https://www.dio.me/curso-inteligencia-artificial): só consulta complementar
- [IA Aplicada a Negócios](https://www.dio.me/formacao-inteligencia-artificial-aplicada-negocios): não realizar nesta trilha

### 🔵 Projetos opcionais
- [Assistente virtual com IA](https://www.dio.me/projects/construa-seu-assistente-virtual-com-inteligencia-artificial)
- [Modelos preditivos de COVID-19](https://www.dio.me/projects/criando-modelos-com-python-e-machine-learning-para-prever-a-evolucao-do-covid-19-no-brasil)
- Agente analista da revenda: possível evolução da análise de dados, **se houver necessidade real**

### ⏳ Projetos adiados
- [Fábrica de agentes com Azure AI Foundry](https://www.dio.me/projects/gerenciando-uma-fabrica-de-agentes-com-azure-ia-foundry)
- [Reconhecimento facial com Deep Learning](https://www.dio.me/projects/criando-uma-aplicacao-para-o-reconhecimento-facial-com-deep-learning)

### 🌐 Materiais removidos (versão internacional)

Microsoft Generative AI for Beginners · Hugging Face AI Agents Course e Context Course · artigos da Anthropic · Claude Academy · LangChain Academy · n8n Academy · Google ML Crash Course · Inria/scikit-learn MOOC. **Não reintroduzir como cursos.** O Hugging Face segue só como tecnologia opcional de experimentação.

### 🚧 Fora da prioridade inicial

Treinamento de LLMs do zero · fine-tuning avançado · Reinforcement Learning avançado · MLOps avançado · visão computacional avançada · especialização em todos os frameworks de agentes · prompt engineering básico extenso · vibe coding introdutório · Lovable · infraestrutura complexa de treinamento · Amazon Bedrock (até a trilha de AWS) · Azure AI Foundry (até haver necessidade).

> Conteúdos descartados **não voltam automaticamente** ao planejamento.

</details>

---

## ✅ Checklist de competências

<table>
<tr>
<td width="33%" valign="top">

### 🧠 Fundamentos de IA
- [ ] LLMs
- [ ] Tokens
- [ ] Janelas de contexto
- [ ] Embeddings
- [ ] Inferência
- [ ] Limitações e alucinações
- [ ] APIs de LLMs

### 🔄 Engenharia de contexto
- [ ] Selecionar informação relevante
- [ ] Gerenciar a janela de contexto
- [ ] Memória persistente
- [ ] Recuperar informações
- [ ] Identificar problemas de contexto

</td>
<td width="33%" valign="top">

### 🤖 Engenharia de agentes
- [ ] Agente simples
- [ ] Tool calling
- [ ] Structured outputs
- [ ] Agent loops
- [ ] Histórico e estado
- [ ] Agent harness
- [ ] Implementar ferramentas
- [ ] Validar argumentos
- [ ] Limitar execução
- [ ] Tratar falhas
- [ ] Permissões
- [ ] Avaliar comportamento

### 🔌 MCP e RAG
- [ ] Configurar servidores MCP
- [ ] Desenvolver um servidor MCP
- [ ] Integrar ferramentas externas
- [ ] Pipeline RAG
- [ ] Embeddings e recuperação
- [ ] Avaliar respostas fundamentadas
- [ ] Riscos das integrações

</td>
<td width="33%" valign="top">

### ⚙️ Automação e orquestração
- [ ] Workflows n8n
- [ ] Integrar APIs
- [ ] Webhooks
- [ ] Agendar tarefas
- [ ] Monitorar workflows
- [ ] CrewAI
- [ ] LangGraph
- [ ] Sistemas multiagentes
- [ ] Supervisão humana
- [ ] Identificar quando **não** usar agentes

### 📈 Machine Learning
- [ ] Supervisionado e não supervisionado
- [ ] Preparar dados
- [ ] Treinar modelos simples
- [ ] scikit-learn
- [ ] Avaliar modelos
- [ ] Overfitting
- [ ] Vazamento de dados
- [ ] Métricas adequadas
- [ ] Fundamentos de redes neurais

</td>
</tr>
</table>

---

## 📈 Acompanhamento

Usar a **mesma escala do Bloco 01**: `0` nunca estudei · `1` conheço a teoria · `2` faço com auxílio · `3` faço sozinho · `4` domino e explico. Registrar nível **inicial, atual e desejado**.

| Indicador | Registro |
|---|---|
| Bootcamps / formações / cursos iniciados e concluídos | |
| Laboratórios realizados | |
| Projetos concluídos | |
| Competências adquiridas | |
| Horas de estudo e de experimentação | |
| Tecnologias exploradas | |
| Aplicações reais desenvolvidas | |
| Principais dificuldades | |
| Conteúdos a revisar | |

### 🏁 Uma competência está concluída quando Gabriel consegue:
1. Explicar o conceito
2. Identificar quando usar
3. Entender uma implementação
4. Modificar a solução
5. Identificar falhas
6. Validar resultados
7. Entender limitações e riscos

> 🎓 Certificados **não** são a única evidência de aprendizado. Usar IA nos estudos é permitido e incentivado, desde que haja compreensão técnica.

---

<details>
<summary><b>📄 Instruções de documentação para o PDF mestre (para o Codex)</b></summary>

<br>

Ao incorporar este bloco ao PDF mestre de planejamento de 2027:

- Criar uma seção exclusiva "Inteligência Artificial, Agentes e Machine Learning"
- Apresentar o objetivo profissional e o direcionamento da trilha
- Representar visualmente a distribuição de 75% (engenharia de IA) e 25% (ML e DL)
- Criar roadmap visual das etapas
- Incluir todos os links de forma clicável
- Diferenciar conteúdos obrigatórios, parciais, opcionais, alternativos, adiados e descartados
- Apresentar checklists de cursos, formações e projetos
- Criar representações visuais simplificadas da arquitetura de um agente, do agent harness e diagramas de MCP e RAG
- Documentar o escopo limitado do Mini Agent Harness
- Diferenciar projetos educacionais de projetos permanentes
- Criar seção exclusiva de Machine Learning e destacar os requisitos de preparação para Deep Learning
- Criar seção de exploração técnica do Hermes Agent e página de acompanhamento do Radar de IA
- Incluir espaços para datas, anotações e revisões, e tabelas de autoavaliação técnica
- Manter consistência visual com o Bloco 01; evitar duplicação de conteúdos e projetos
- Não contabilizar um mesmo curso em dois blocos; não transformar sugestões opcionais em metas obrigatórias
- Verificar links, disponibilidade e ementas antes da geração definitiva; registrar materiais indisponíveis ou dependências pendentes
- Não inventar datas de início, requisitos ou detalhes dos cursos do SENAI
- Manter o documento legível em formato digital e impresso

Este bloco deve ser integrado aos demais blocos do Planejamento Estratégico 2027, preservando as decisões anteriores e evitando sobrecarga de atividades.

</details>

---

<div align="center">

⬅️ [Bloco 01 · Python](Bloco_01_Python_Automacao_e_Dados.md) · 🗓️ [Plano Mensal](Plano_Mensal_2027_Integrado.md) · ➡️ [Bloco 03 · Java](Bloco_03_Java_e_Engenharia_de_Software.md)

</div>
