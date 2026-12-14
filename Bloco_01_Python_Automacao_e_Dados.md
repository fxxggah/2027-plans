<div align="center">

# 🐍 BLOCO 01 — Python, Automação e Dados

**Planejamento Estratégico Pessoal e Profissional · 2027**

![Versão](https://img.shields.io/badge/vers%C3%A3o-2.0-8957e5?style=for-the-badge)
![Consolidado](https://img.shields.io/badge/consolidado-10%2F12%2F2026-6e7681?style=for-the-badge)
![Período](https://img.shields.io/badge/per%C3%ADodo-jan%20%E2%86%92%20mar-1f6feb?style=for-the-badge)
![Papel](https://img.shields.io/badge/papel-complementar%20ao%20Java-f0883e?style=for-the-badge)

[⚡ Resumo](#-resumo-em-30-segundos) •
[🗺️ Roadmap](#️-roadmap) •
[📅 Janeiro](#-janeiro--4-semanas) •
[🚀 Projetos](#-projetos-próprios) •
[✅ Checklist](#-checklist-de-competências) •
[🗑️ Descartados](#️-descartado-ou-adiado)

</div>

> 📌 Este arquivo **substitui integralmente** as versões anteriores dos Blocos 01 e 02. Aulas gratuitas em **português** têm prioridade; documentação e livros são só consulta opcional. Acesso gratuito às aulas **não** significa execução gratuita de APIs. Links e disponibilidade em 2027 devem ser verificados.

---

## ⚡ Resumo em 30 segundos

| | |
|---|---|
| 🎯 **Para quê?** | Python **não** substitui o Java. É a competência complementar que abre vagas de estágio ligadas a automação e dados na região |
| 🏢 **Empresa-alvo** | Embraer, sem excluir outras oportunidades |
| 🧭 **Como estudar?** | Sem começar do zero: entender, construir, modificar, validar e explicar. A IA ajuda, mas Gabriel precisa entender o que ela gera |
| 📅 **Quando?** | **Janeiro** = base + laboratórios · **Fevereiro** = bot de promoções · **Depois** = projetos de dados e indústria |
| 🚫 **Não fazer** | Repetir o que já sabe, completar certificados só pelo certificado ou adiar o bot por causa de conteúdo secundário |

### 🔑 Legenda de status

| Selo | Significado |
|:-:|---|
| 🟢 | Obrigatório |
| 🟡 | Parcial (só os módulos indicados) |
| 🔵 | Opcional / consulta |
| ⏳ | Adiado ou transferido |
| 🔴 | Descartado |

---

## 🧑‍🎓 Ponto de partida

<table>
<tr>
<td width="50%" valign="top">

### ✅ O que Gabriel já tem
- Formação técnica pelo SENAI
- Experiência com **Java + Spring Boot**
- Sintaxe básica de Python (2 cursos do SENAI)
- Variáveis, operadores, condicionais e laços
- Funções, métodos e lógica de programação
- POO (via Java) e back-end

</td>
<td width="50%" valign="top">

### 🎯 Objetivos da trilha
- Autonomia técnica em Python
- Automação de tarefas repetitivas
- Manipulação e análise de dados (SQL, Pandas, ETL)
- Consumir APIs e integrar sistemas
- **Entender, testar e validar código gerado por IA**
- Projetos aplicáveis a problemas reais
- Base para Machine Learning e Deep Learning

</td>
</tr>
</table>

### 🧠 Como aprender

O objetivo **não** é decorar sintaxe. É conseguir:

`entender a solução` → `escolher a tecnologia` → `projetar` → `orientar a IA` → `ler o código` → `achar erros` → `modificar` → `validar` → `testar` → `explicar` → `manter sem depender da IA`

| Teoria e cursos | Prática e projetos | Revisão, testes e debug |
|:-:|:-:|:-:|
| **20%** | **60%** | **20%** |

Distribuição flexível, não rígida.

**Ciclo de aprendizagem:**

```mermaid
flowchart LR
    A["1 Entender"] --> B["2 Experimentar em pequena escala"]
    B --> C["3 Construir"]
    C --> D["4 Investigar o código"]
    D --> E["5 Modificar"]
    E --> F["6 Validar"]
    F --> G["7 Explicar"]
    style A fill:#1f6feb,color:#fff
    style G fill:#2da44e,color:#fff
```

---

## 🗺️ Roadmap

```mermaid
gantt
    title Bloco 01 no calendário
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    section Janeiro
    Sem 1 - Revisão de Python        :a1, 2027-01-04, 7d
    Sem 2 - Automação                :a2, after a1, 7d
    Sem 3 - Dados e ETL              :a3, after a2, 7d
    Sem 4 - Consolidação e ML        :a4, after a3, 7d
    section Projetos
    Fev - Bot de promoções           :crit, p1, 2027-02-01, 28d
    Análise de dados da revenda      :p2, 2027-03-01, 30d
    Monitor de produção industrial   :p3, 2027-04-01, 45d
```

> ⚠️ As semanas de janeiro são **referências de organização**, não prazos inflexíveis. O bot de fevereiro **não deve ser adiado** só para terminar certificados.

---

## 📅 Janeiro — 4 semanas

| Semana | Tema | Fonte principal | Resultado esperado |
|:-:|---|---|---|
| **1** | 🔁 Revisão direcionada | Curso em Vídeo + Bootcamp Accenture (DIO) | Ler e modificar scripts simples |
| **2** | ⚙️ Automação de processos | Minicurso Hashtag | Automatizar tarefas reais e integrar serviços |
| **3** | 📊 Dados e ETL | Minicurso Hashtag + DIO | Extrair, transformar, consultar e visualizar dados |
| **4** | 🧩 Consolidação, ML e agentes | Accenture (final) + Projeto DIO | Relatório da revenda + noções de ML e agentes |

---

### 1️⃣ Semana 1 — Revisão direcionada de Python

#### 🟡 Curso 01 — Python 3: Mundo 3 · *Curso em Vídeo*
🔗 [cursoemvideo.com/curso/python-3-mundo-3](https://www.cursoemvideo.com/curso/python-3-mundo-3/) · **Não exigir conclusão integral.**

| Prioridade | Aulas |
|---|---|
| 🔥 **Prioritárias** | <ul><li>[ ] Aula 16: Tuplas</li><li>[ ] Aula 17: Listas, parte 1</li><li>[ ] Aula 18: Listas, parte 2</li><li>[ ] Aula 19: Dicionários</li><li>[ ] Aula 22: Módulos e pacotes</li><li>[ ] Aula 23: Tratamento de erros e exceções</li></ul> |
| ⚡ **Revisão rápida** | <ul><li>[ ] Aula 20: Funções, parte 1</li><li>[ ] Aula 21: Funções, parte 2</li></ul> |
| 🚫 **Ignorar** | Python Mundo 1 e 2 · exercícios repetitivos de lógica · revisão extensa de variáveis, condicionais e laços |

> 💡 Se algum exercício diagnóstico revelar lacuna, consulte só o conteúdo correspondente.

#### 🟢 Bootcamp 01 — Accenture: Python para Análise e Automação de Dados · *DIO*
🔗 [dio.me/bootcamp/accenture-python-analise-automacao-de-dados](https://www.dio.me/bootcamp/accenture-python-analise-automacao-de-dados) · Bootcamp principal, **módulos selecionados**. Não exigir conclusão integral nem repetir o que a Hashtag cobre.

| 🔥 Prioritário | ⚡ Pode acelerar ou ignorar (após validar) |
|---|---|
| <ul><li>[ ] Configuração do ambiente</li><li>[ ] Dependências com pip</li><li>[ ] Ambientes virtuais (venv)</li><li>[ ] Estruturas de dados</li><li>[ ] Particularidades da linguagem</li><li>[ ] Orientação a objetos em Python</li><li>[ ] Modularização</li><li>[ ] Tratamento de exceções</li></ul> | Variáveis · operadores · condicionais · laços · introdução à lógica · Git/GitHub já dominado · conteúdo repetido do Curso em Vídeo |

> 🏁 **Fim da semana:** recuperar a familiaridade com Python, entender suas particularidades e conseguir interpretar e modificar scripts simples.

---

### 2️⃣ Semana 2 — Automação de processos

#### 🟢 Minicurso de Automação em Python · *Hashtag Treinamentos*
🔗 [hashtagtreinamentos.com/hashtag-free](https://www.hashtagtreinamentos.com/hashtag-free) · 📺 [Tutorial complementar de Excel](https://www.youtube.com/watch?v=BUigYkNU3GE)

- [ ] Consumo de APIs com `requests`
- [ ] Automação de Excel com `openpyxl`
- [ ] Arquivos e diretórios
- [ ] CSV e JSON
- [ ] Automação de navegador com Playwright (quando necessária e autorizada)
- [ ] Tratamento de erros, logs e agendamento

> Selecione aulas gratuitas que cubram essas competências. Não presuma que todas estejam no minicurso: preencha lacunas com aulas pontuais ou prática assistida pelo Codex. **Não comprar formação adicional.**

#### 🔵 Consulta opcional: *Automate the Boring Stuff with Python* (Al Sweigart, 3ª ed.)
🔗 [automatetheboringstuff.com/3e](https://automatetheboringstuff.com/3e/) · Sem leitura obrigatória.

| Cap. | Tema |
|:-:|---|
| 5 | Debugging |
| 10–11 | Arquivos |
| 13 | Web scraping |
| 14 | Excel |
| 16 | SQLite |
| 18 | CSV / JSON / XML |
| 19 | Agendamento |
| Apêndice A | Bibliotecas |

#### 🧪 Laboratórios práticos obrigatórios

Não precisam virar projetos de portfólio.

- [ ] Organizar arquivos de uma pasta automaticamente
- [ ] Consumir uma API e salvar em JSON
- [ ] Ler e atualizar uma planilha Excel
- [ ] Importar e exportar CSV
- [ ] Guardar informações em SQLite
- [ ] Executar um script periodicamente
- [ ] Registrar erros com `logging`
- [ ] Usar variáveis de ambiente para configurações e credenciais

#### 🪜 Ordem de preferência ao construir automações

| 1º | 2º | 3º | 4º |
|:-:|:-:|:-:|:-:|
| API oficial | Arquivos, planilhas ou bancos (quando autorizado) | Automação de navegador (se necessária e permitida) | Automação de interface gráfica (**último recurso**) |

> 🏁 **Fim da semana:** saber automatizar tarefas reais, integrar serviços e usar bibliotecas específicas.

---

### 3️⃣ Semana 3 — Análise de dados e ETL

#### 🟢 Minicurso de Análise de Dados com Python · *Hashtag Treinamentos*
🔗 [hashtagtreinamentos.com/hashtag-free](https://www.hashtagtreinamentos.com/hashtag-free) · 📺 [Aula de automação de relatórios](https://www.youtube.com/watch?v=BF1m0znz7Gs)

- [ ] NumPy e Pandas
- [ ] Leitura, limpeza e preparação de dados
- [ ] DataFrames, agrupamentos e cruzamentos
- [ ] Visualização e relatórios

#### 🟡 Continuação do Bootcamp Accenture
Priorize **bancos relacionais, SQL** e dados não cobertos pela Hashtag. **Não repita** Pandas, NumPy ou visualização já dominados. SQL continua prioritário.

#### 🟢 Curso 02 — Fundamentos de ETL com Python · *DIO*
🔗 [dio.me/courses/fundamentos-de-etl-extract-transform-load-com-python](https://www.dio.me/courses/fundamentos-de-etl-extract-transform-load-com-python) · Fazer integralmente, exceto o que for comprovadamente repetido.

```mermaid
flowchart LR
    E["📥 Extract"] --> T["🔧 Transform"] --> V["✔️ Validar"] --> L["📤 Load"]
```

- [ ] Extract (extração)
- [ ] Transform (transformação)
- [ ] Limpeza e padronização
- [ ] Validação
- [ ] Load (carregamento)
- [ ] Pipeline simples

> 🚫 Sem Apache Airflow, Spark ou engenharia de dados avançada nesta etapa.

#### 🧪 Exercício: análise de dados da revenda
- **Substitui** o laboratório de Pandas da DIO como atividade obrigatória.
- Reproduza uma análise das aulas da Hashtag com **amostra dos seus dados** (anonimizados quando preciso), altere os indicadores e interprete.
- Consolide na **semana 4**. Isso **não** é o sistema completo (esse vem depois do bot).
- 🔵 Laboratório da DIO fica opcional: [Análise de dados com Python e Pandas](https://www.dio.me/en/projects/analise-de-dados-com-python-e-pandas)

> 🏁 **Fim da semana:** extrair, transformar, consultar, analisar, visualizar e armazenar dados com Python e SQL.

---

### 4️⃣ Semana 4 — Consolidação, ML e agentes

#### 🧩 Exercício de consolidação (dados da revenda)
- [ ] Importar uma amostra de vendas
- [ ] Limpar e agrupar com Pandas
- [ ] Calcular e conferir indicadores básicos
- [ ] Gerar um relatório simples

#### 🟡 Etapa final do Bootcamp Accenture
- [ ] Introdução ao Machine Learning
- [ ] Detecção de anomalias
- [ ] Fundamentos de IA generativa
- [ ] Projetos finais selecionados (sem repetir atividades)

> O objetivo é só conhecimento **introdutório**. O aprofundamento em ML vem depois (Bloco 02).

#### 🟢 Projeto DIO 02 — Criando um Agente para Automatizar um Fluxo de Trabalho em Python
🔗 [dio.me/projects/criando-um-agente-para-automatizar-um-fluxo-de-trabalho](https://www.dio.me/projects/criando-um-agente-para-automatizar-um-fluxo-de-trabalho)

- [ ] Entender a arquitetura do agente
- [ ] Interpretar o fluxo de execução
- [ ] Entender as integrações externas
- [ ] Analisar o código Python
- [ ] Executar o projeto
- [ ] **Modificar pelo menos uma funcionalidade**
- [ ] Explicar a solução

> 🔁 **Plano B:** se janeiro ficar sobrecarregado, transfira este projeto ou os módulos finais de ML para fevereiro, sem comprometer o início do bot.

---

## 🚀 Projetos próprios

| # | Projeto | Quando | Tipo |
|:-:|---|---|---|
| 1 | 📣 **Bot de Promoções** | Fevereiro | Real + portfólio + renda |
| 2 | 💰 **Análise de dados da revenda** | Depois do bot | Real |
| 3 | 🏭 **Monitoramento de produção industrial** | Depois do projeto 2 | Portfólio (foco em vagas industriais) |

### 📣 Projeto 01 — Bot de Promoções (Fevereiro)

**Objetivo:** bot de Telegram que divulga ofertas e gera receita via programas de afiliados. Serve ao mesmo tempo como prática de Python, projeto real de automação, portfólio, experiência com integrações externas e potencial fonte de renda.

**Stack inicial sugerida** (pode mudar no planejamento específico):

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git%20%2B%20GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

`Requests` · `Logging` · `Variáveis de ambiente`

**Etapas previstas:**

- [ ] Definir requisitos funcionais
- [ ] Definir arquitetura
- [ ] Verificar regras dos programas de afiliados
- [ ] Identificar fontes autorizadas de ofertas
- [ ] Implementar coleta de ofertas
- [ ] Validar preços e disponibilidade
- [ ] Gerar links oficiais de afiliado
- [ ] Criar formatação própria das publicações
- [ ] Prevenir duplicidades
- [ ] Integrar com o Telegram
- [ ] Tratar erros e implementar logs
- [ ] Implementar testes
- [ ] Documentar
- [ ] Publicar na VPS

> 📝 Comece por **um marketplace** e expanda depois. Arquitetura final, regras comerciais (Amazon, Mercado Livre, Shopee) e monetização estão no **Bloco 09**. **Não apresentar estimativas de faturamento como garantidas.**

---

### 💰 Projeto 02 — Análise de dados da revenda

**Objetivo:** solução de análise com o histórico real de compras, vendas e estoque.
**Tecnologias:** Python · Pandas · SQL · ETL · Openpyxl · Matplotlib · Streamlit *(opcional)*

| 📥 Entrada | 🧮 Cálculos | 📊 Análises | 📄 Saída |
|---|---|---|---|
| <ul><li>[ ] Histórico de vendas</li><li>[ ] Estoque</li><li>[ ] Limpeza e padronização</li></ul> | <ul><li>[ ] Faturamento</li><li>[ ] Margem bruta</li><li>[ ] Lucro líquido (se houver dados)</li><li>[ ] ROI</li></ul> | <ul><li>[ ] Produtos mais lucrativos</li><li>[ ] Produtos com maior demanda</li><li>[ ] Giro de estoque</li><li>[ ] Comparação de canais</li></ul> | <ul><li>[ ] Relatórios automáticos</li><li>[ ] Indicadores relevantes</li><li>[ ] Documentação</li></ul> |

> 🔒 Se for publicar, use dados **anonimizados ou sintéticos**.

---

### 🏭 Projeto 03 — Monitoramento de Produção Industrial

**Objetivo:** projeto voltado a vagas em empresas industriais, ligando tecnologia aos processos de produção e à experiência anterior de Gabriel com PPCP.
**Tecnologias:** Python · Pandas · SQL · ETL · visualização · Streamlit *(opcional)* · ML *(evolução posterior)*

- [ ] Usar base industrial **pública ou sintética**
- [ ] Construir pipeline ETL
- [ ] Calcular indicadores de produção
- [ ] Identificar atrasos
- [ ] Identificar gargalos
- [ ] Identificar desvios de produção
- [ ] Gerar relatórios automaticamente
- [ ] Construir um dashboard
- [ ] Documentar decisões técnicas
- [ ] Publicar no GitHub

> 💡 Pode evoluir depois para detecção de anomalias ou previsão com ML, **sem criar projeto novo do zero** para estudar ML.
> 🔒 **Nunca** usar informações industriais confidenciais.

---

## 🔀 Ligações com outros blocos

| Assunto | Onde está |
|---|---|
| 🤖 Machine Learning (DIO, Didática Tech, SENAI) | **Bloco 02**, sem duplicar cursos, competências ou indicadores |
| 🔄 n8n | **Bloco 02** (Hashtag como fonte principal; DIO só para lacunas). Fora das obrigações de janeiro |

---

## 🗑️ Descartado ou adiado

<details>
<summary><b>Ver a lista completa (clique para abrir)</b></summary>

<br>

### 🔴 Descartados da trilha atual

| Conteúdo | Motivo |
|---|---|
| Python Mundo 1 | Fundamentos já conhecidos |
| Python Mundo 2 | Lógica já conhecida |
| Bootcamp Riachuelo: Criando Produtos com IA | Menor alinhamento com a prioridade atual |
| Bootcamp Santander: Automação com n8n | Substituído pela Hashtag + complementos da DIO |
| Formação completa de Python da Hashtag | Usar só os minicursos gratuitos e aulas selecionadas |
| Formação Quality Assurance (QA) | Não é prioridade profissional imediata |
| Django e Flask | A especialização back-end continua sendo Java |
| Automação de testes com Cypress | Fora da prioridade desta trilha |

### 🔵 Alternativa

- **Bootcamp Afya: Automação de Dados com IA**: usar **somente se** o da Accenture estiver indisponível. 🔗 [dio.me/bootcamp/afya-dados-bootcamp](https://www.dio.me/bootcamp/afya-dados-bootcamp)

### ⏳ Transferidos para outra trilha

GitHub Certification · DevOps Fundamentals · GitHub Actions · CI/CD · Automação de testes com Selenium e Java · Agente de deploy com Azure DevOps

Podem ser reavaliados no planejamento de engenharia de software (**Bloco 03**), sem virar obrigação automática.

</details>

---

## ✅ Checklist de competências

<table>
<tr>
<td width="33%" valign="top">

### 🐍 Fundamentos
- [ ] Interpretar scripts
- [ ] Modificar scripts existentes
- [ ] Listas, tuplas e dicionários
- [ ] Funções e módulos
- [ ] Tratar exceções
- [ ] Debugging
- [ ] Ambientes virtuais e dependências

</td>
<td width="33%" valign="top">

### ⚙️ Automação
- [ ] Arquivos e diretórios
- [ ] Planilhas Excel
- [ ] CSV e JSON
- [ ] APIs REST
- [ ] Integrar serviços externos
- [ ] Automatizar tarefas repetitivas
- [ ] Logs
- [ ] Agendar tarefas
- [ ] Configurações e credenciais
- [ ] Testes para automações

</td>
<td width="33%" valign="top">

### 📊 Dados
- [ ] DataFrames
- [ ] Limpar dados
- [ ] Validar informações
- [ ] Agrupar dados
- [ ] Cruzar conjuntos
- [ ] Consultar bancos SQL
- [ ] Pipelines ETL
- [ ] Gerar relatórios
- [ ] Interpretar indicadores

</td>
</tr>
</table>

> 🤖 **Machine Learning:** acompanhar no Bloco 02, sem duplicar a contagem.

---

## 📈 Acompanhamento

### Escala de autoavaliação

| Nível | Significado |
|:-:|---|
| **0** | Nunca estudei |
| **1** | Conheço a teoria |
| **2** | Faço com auxílio |
| **3** | Faço sozinho |
| **4** | Domino e consigo explicar |

Registrar **nível inicial, atual e desejado** de cada competência.

### Painel sugerido

| Indicador | Registro |
|---|---|
| Cursos iniciados / concluídos | |
| Módulos concluídos | |
| Laboratórios realizados | |
| Projetos iniciados / concluídos / publicados | |
| Competências adquiridas | |
| Horas de estudo | |
| Principais dificuldades | |
| Conhecimentos a revisar | |

### 🏁 Uma competência está concluída quando Gabriel consegue:

1. Explicar para que serve
2. Identificar quando usar
3. Entender uma implementação
4. Modificar a solução
5. Identificar possíveis falhas
6. Validar o funcionamento

> ⚠️ Assistir às aulas **não** significa ter aprendido. Usar IA é permitido, desde que haja compreensão técnica e capacidade de verificar.

---

<details>
<summary><b>📄 Instruções de documentação para o PDF mestre (para o Codex)</b></summary>

<br>

Ao incorporar este bloco ao PDF mestre de planejamento de 2027:

- Criar uma seção exclusiva "Python, Automação e Dados"
- Incluir apresentação resumida dos objetivos
- Criar roadmap visual com a ordem de execução
- Diferenciar cursos obrigatórios, parciais, opcionais, adiados e descartados
- Apresentar janeiro dividido em quatro etapas semanais
- Destacar fevereiro como início do bot de promoções
- Incluir todos os links de forma clicável
- Criar tabelas organizadas, checklists, espaços para anotações e datas de início/conclusão
- Criar tabela de autoavaliação de competências e seção de revisão do progresso
- Manter boa legibilidade digital e impressa; evitar excesso decorativo; priorizar clareza e funcionalidade
- Não inventar cursos, módulos, datas ou metas
- Verificar a disponibilidade dos cursos antes da geração definitiva; registrar explicitamente cursos indisponíveis ou com ementa alterada
- Não transformar sugestões opcionais em compromissos obrigatórios
- Evitar duplicar conteúdos aprofundados em outros blocos

</details>

---

<div align="center">

⬅️ [Voltar ao Plano Mensal](Plano_Mensal_2027_Integrado.md) · ➡️ [Próximo: Bloco 02 · IA, Agentes e ML](Bloco_02_Inteligencia_Artificial_Agentes_e_ML.md)

</div>
