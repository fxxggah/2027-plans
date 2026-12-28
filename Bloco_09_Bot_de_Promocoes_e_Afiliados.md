<div align="center">

# 📣 BLOCO 09 — Bot de Promoções e Afiliados

**Planejamento Estratégico Pessoal e Profissional · 2027**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.1-8957e5?style=for-the-badge)
![Status](https://img.shields.io/badge/escopo-aprovado-2da44e?style=for-the-badge)
![Quando](https://img.shields.io/badge/implementa%C3%A7%C3%A3o-fevereiro%2F2027-1f6feb?style=for-the-badge)
![Arquitetura](https://img.shields.io/badge/arquitetura-revisada-2da44e?style=for-the-badge)

[⚡ Resumo](#-resumo-em-30-segundos) •
[✅ Decisões](#-decisões-aprovadas) •
[🔄 Fluxo](#-fluxo-operacional) •
[🔗 Links](#-estratégia-de-links-por-marketplace) •
[♻️ Duplicidade](#️-duplicidade-e-republicação) •
[🏗️ Arquitetura](#️-arquitetura-preliminar) • [⚙️ Confiabilidade](#️-desenho-técnico-de-confiabilidade) •
[🧪 Testes](#-testes-e-critérios-de-aceite) •
[❓ Pendências](#-pendências)

</div>

> 🟢 **Versão 1.1 — revisão técnica:** escopo e decisões de negócio aprovados; arquitetura técnica detalhada, ainda condicionada às provas de conceito. Implementação prevista para **fevereiro de 2027**.

---

## ⚡ Resumo em 30 segundos

| | |
|---|---|
| 🎯 **O que é** | Agregador **automatizado** de promoções no **Telegram**, focado em tecnologia, informática e games |
| ⚙️ **Como funciona** | Descobre ofertas em **fontes autorizadas** → elimina duplicidades → usa **links próprios de afiliado** → publica automaticamente |
| 🎓 **Por que fazer** | (1) consolidar **Python e automação** · (2) operar uma **aplicação real em produção** · (3) criar uma **possível renda complementar** |
| 🛒 **Marketplaces** | Mercado Livre · Shopee · Amazon |
| 💸 **Orçamento** | Até **R$ 50/mês** adicionais |
| ⚠️ **Realidade** | **Nenhuma receita é garantida.** Não somar projeções às metas financeiras pessoais antes de validar o negócio |

> 🔀 **Não confundir** com o **radar de compras para revenda**: aqui a ideia é **divulgar ofertas ao público e ganhar comissão**; o radar busca mercadoria para **compra própria**.

---

## ✅ Decisões aprovadas

| Item | Definição |
|---|---|
| 🎮 **Nicho** | Tecnologia, informática e games (expansão depois) |
| 📥 **Origem** | Grupos e canais de promoções **autorizados** |
| 🛒 **Marketplaces** | Mercado Livre, Shopee e Amazon |
| 🪪 **Contas** | Gabriel **já tem** conta de afiliado nos três |
| 📢 **Destino** | Canal Telegram onde **só o bot e administradores publicam** |
| 🖼️ **Formato** | Imagem autorizada do produto + texto + **link próprio** |
| 🤖 **Operação** | Monitoramento contínuo e publicação automática **após testes** |
| 🎯 **Curadoria** | Todas as ofertas elegíveis do nicho, **sem preço, desconto ou comissão mínimos** |
| ♻️ **Duplicidade** | Bloqueio de **12 horas** desde a última publicação bem-sucedida, **salvo redução de preço** |
| 📈 **Volume** | Sem limite comercial; só limites técnicos e proteção contra falhas |
| 🔗 **Links ausentes** | Fila persistente de cadastramento e expansão progressiva |
| 🛠️ **Administração** | Bot privado, notificações e relatórios automáticos |
| 📣 **Divulgação** | Amigos, indicações, grupos com permissão e, no futuro, YouTube |
| 💰 **Orçamento** | Até **R$ 50/mês** adicionais; VPS compartilhada planejada |
| 📅 **Desenvolvimento** | **Fevereiro de 2027** |

> ℹ️ O **canal público de entrada livre** é uma *recomendação*, não decisão. **Nome, identidade visual, fontes específicas e horários de relatórios ainda serão definidos.** Não use o planejamento pessoal de 2027 como estratégia de marketing.

---

## 💼 Modelo de negócio

- O agregador **centraliza** oportunidades descobertas em várias fontes
- **Não há ranking** por desconto, comissão ou popularidade para decidir o que publicar
- 🔒 **Filtros obrigatórios:** elegibilidade · nicho · integridade das informações · validade · link próprio · autorização de uso · duplicidade
- ⚡ **Velocidade e variedade** são diferenciais desejados, **sem sacrificar a confiabilidade**
- 💵 Receita vem de **compras qualificadas** atribuídas aos links de afiliado, conforme as regras de cada programa

---

## 🔄 Fluxo operacional

```mermaid
flowchart TD
    A["📥 Fontes autorizadas"] --> B["🔄 Coletor contínuo"]
    B --> C["🧹 Parser e normalização"]
    C --> D["🔎 Identificar anúncio e condições"]
    D --> E["✔️ Validar elegibilidade e dados"]
    E --> F["♻️ Controle de duplicidade"]
    F --> G{"🔗 Resolver link próprio"}
    G -->|"Disponível"| H["🖼️ Template e imagem autorizada"]
    H --> I["📬 Fila persistente de publicação"]
    I --> J["📢 Canal Telegram"]
    G -->|"Ausente"| K["⏳ Fila de links pendentes"]
    K --> L["🛠️ Bot administrativo"]
    L --> M["🔗 Cadastro de link oficial"]
    M --> E
    J --> N["📊 Histórico e relatórios"]
    style J fill:#2da44e,color:#fff
    style K fill:#f0883e,color:#fff
```

> 🛡️ Mensagens inválidas, incompletas, fora do nicho ou sem autorização **ficam retidas ou são descartadas com o motivo registrado**. Oferta pendente é **revalidada antes de publicar**, inclusive depois de cadastrar o link. **Nunca copie textos ou imagens de terceiros sem autorização**: produza um template próprio a partir de informações legítimas.

---

## 🔗 Estratégia de links por marketplace

| Marketplace | Situação | Estratégia |
|---|---|---|
| 🟡 **Mercado Livre** | Gabriel já tentou automatizar o gerador de links e **encontrou bloqueio de bots** | **Não repetir.** Não presumir API pública de conversão. Gerar o link **manualmente pelo portal oficial**, guardar a associação ao anúncio correto e reutilizar **só se continuar válido, elegível e compatível com a oferta** |
| 🟠 **Shopee** | Tem conta de afiliado, **sem acesso à API** | Mesmo modelo de **banco de links gerados oficialmente**. Se a API for liberada, troque o provedor **sem reescrever o núcleo** |
| 🔵 **Amazon** | A investigar | Testar geração dinâmica por **ASIN + tag de associado**. *Exemplo conceitual:* `https://www.amazon.com.br/dp/ASIN_EXEMPLO?tag=TAG_EXEMPLO`. **Não considere validado** antes de testar atribuição, regras do programa, canal de divulgação e formato permitido. Se falhar: links oficiais cadastrados à mão **ou desabilitar** a integração |

### 🔖 Referências oficiais para validação
- [Mercado Livre Afiliados](https://www.mercadolivre.com.br/l/afiliados-home)
- [Shopee Afiliados](https://affiliate.shopee.com.br/)
- [Amazon Associados](https://associados.amazon.com.br/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Telethon](https://docs.telethon.dev/)

> 🚫 Revise APIs, permissões e condições de uso **antes** de implementar. **Não contorne CAPTCHAs, bloqueios de bots ou restrições de acesso.**

---

## 🗃️ Banco de links e expansão progressiva

**Não exigir cadastro prévio de 100 anúncios.** Comece em **modo observação** por alguns dias, identifique os anúncios que mais se repetem e cadastre **por frequência real**. O administrador recebe **relatório diário de pendências** e notificações seletivas, sem alerta individual em excesso.

**🆔 Como identificar um anúncio**

| Marketplace | Identificador |
|---|---|
| Amazon | **ASIN** |
| Mercado Livre | Identificador de anúncio/produto aplicável |
| Shopee | Combinação **loja + item** |

> ⚠️ **Não associe pelo nome comercial**: produtos parecidos podem ser anúncios diferentes. Valide vendedor, variante e condições quando precisar.

### 📋 Fluxo de cadastro

```mermaid
flowchart LR
    A["1 O bot avisa a pendência<br/>com dados e URL original"] --> B["2 Gabriel gera o link<br/>pelo meio oficial"] --> C["3 Envia ao bot admin<br/>ou importa lote CSV"] --> D["4 O sistema confere se o link<br/>bate com o anúncio"] --> E["5 Ofertas pendentes<br/>são reavaliadas"] --> F["6 Próximas ocorrências<br/>reutilizam o link válido"]
    style F fill:#2da44e,color:#fff
```

**Registrar:** data de cadastro · última validação · estado do link · identificador do anúncio. Permitir **desativar, substituir e auditar**. **Não presuma validade indefinida.**

---

## 📡 Coleta e extração de dados

- 🔌 Avalie **Bot API** para fontes que autorizem acesso direto e **Telethon** (ou outro mecanismo permitido) quando fizer sentido
- ⚠️ **Participar de um grupo não garante** acesso pelo bot **nem autorização** para reutilizar o conteúdo. **Valide cada fonte antes de ativar**
- 🧩 Use **parsers específicos por fonte**, regex, identificação de URLs e dados estruturados
- 📋 **Extrair:** marketplace · nome do produto · identificador externo · variação · preço · cupom · forma de pagamento · URL · condições · origem · horário
- 🔗 Resolva links encurtados **só por meios permitidos**
- 🚫 **Não invente** informação ausente
- 🤖 IA é opcional, em versão posterior, para mensagens difíceis, **sempre com validação determinística**

---

## ♻️ Duplicidade e republicação

**Identidade da oferta** = marketplace + anúncio + variante + preço + cupom + condições de pagamento. Link de afiliado diferente ou texto diferente **não** torna a oferta nova.

| Ocorrência | Ação |
|---|---|
| 🟢 Primeira oferta válida | **Publicar** |
| 🔴 Mesma oferta dentro de 12 h | **Ignorar** |
| 🟢 Mesmo anúncio com **redução de preço confirmada** | **Publicar imediatamente** |
| 🟡 Mesma oferta após 12 h | Publicar **só se redescoberta ou validada de novo** |
| 🟢 Mesmo produto em **outro anúncio ou marketplace** | Tratar como **oferta distinta** |
| 🔴 **Aumento** de preço dentro da janela | **Não republicar** só pelo aumento |

### 🕐 Exemplo

```mermaid
timeline
    title Janela de 12 horas
    08h00 : R$ 299 publicado
    08h05 : Repetição bloqueada
    13h00 : R$ 279 publicado (redução) : janela reinicia
    18h00 : Repetição bloqueada
    01h00 do dia seguinte : Pode publicar de novo se a oferta for confirmada
```

- 🔄 **A janela reinicia a cada publicação bem-sucedida**
- 🎟️ Um **novo cupom que efetivamente reduza o preço** pode contar como redução. Outras mudanças materiais de condição serão definidas **durante os testes**
- 🔒 Use **restrições de unicidade, processamento transacional e fila persistente** para reduzir condições de corrida
- ⚠️ Em falha ambígua de envio, **reconcilie antes de repetir**. Não prometa entrega "exatamente uma vez" em chamadas externas

---

## 🎨 Identidade das publicações

*Exemplo **fictício**:*

> 🔥 **Controle DualSense PS5 — Branco**
>
> De: R$ 449,90
>
> Por: **R$ 279,90**
>
> Cupom: GAMER20
>
> Loja: Mercado Livre
>
> Comprar agora: [link próprio]
>
> *Publicidade / link de afiliado: podemos receber comissão. Preço e disponibilidade sujeitos a alterações.*

- 🖼️ Anexe **imagem autorizada** do produto
- ✂️ **Omita** preço anterior, cupom e condições **não confirmados**
- ⏸️ Se a imagem não puder ser usada legitimamente, **retenha a publicação** até haver alternativa permitida
- 📜 Cumpra os **avisos exigidos por cada programa**, especialmente a **Amazon**
- 🚫 Não use identidade visual de terceiros de forma enganosa

---

## 🏗️ Arquitetura preliminar

**Monólito modular em Python**, com **dois bots** de responsabilidades distintas na mesma aplicação e **adaptadores de marketplace independentes**.

> 🚫 **Sem** frontend, API REST própria, Kafka, Redis, RabbitMQ, Kubernetes ou microsserviços no início.

| Componente | Tecnologia sugerida |
|---|---|
| 🐍 Linguagem | Python |
| 📥 Coleta | Telethon ou integração autorizada |
| 🌐 HTTP | Requests ou HTTPX |
| 📢 Publicação e administração | Telegram Bot API |
| ✅ Validação | Pydantic |
| 🧩 Extração | Regex e parsers |
| 🗄️ Banco | SQLite |
| 🔧 Persistência e migrações | SQLAlchemy e Alembic *(se adequados)* |
| 📬 Fila | Persistente **no banco** |
| ⏰ Agendamento | APScheduler ou alternativa simples |
| 🧪 Testes | Pytest |
| 📝 Logs | `logging` |
| 🐳 Deploy | Docker em VPS compartilhada |
| 🐙 Versionamento | GitHub |

*As bibliotecas são **sugestões**, não exigências. O Codex deve confirmar as escolhas **depois das provas de conceito**.*

**📦 Módulos:** `collector` · `parser` · `validator` · `deduplicator` · `affiliate_link_resolver` · `publisher` · `admin_bot` · `reports` · `persistence` · `configuration`
**🔌 Provedores:** `AmazonAffiliateProvider` · `MercadoLivreAffiliateProvider` · `ShopeeAffiliateProvider` (com **interface comum** para resolver links)

### 🗂️ Modelo de dados preliminar

| Entidade | Responsabilidade |
|---|---|
| `products` | Identidade comercial e categoria |
| `marketplace_listings` | Anúncio específico, marketplace, identificador e variante |
| `affiliate_links` | Links próprios, estado e validade |
| `sources` | Fontes autorizadas e estado |
| `offers` | Dados da oferta, origem, condições e processamento |
| `publications` | Histórico de envios, identificador Telegram e horário |
| `pending_links` | Pendências e frequência observada |
| `settings` | Regras e limites operacionais |
| `price_history` | Histórico **opcional**, só quando permitido |

```mermaid
erDiagram
    products ||--o{ marketplace_listings : "1 para N"
    marketplace_listings ||--o{ offers : "1 para N"
    marketplace_listings ||--o{ affiliate_links : "1 para N"
    offers ||--o{ publications : "tentativas de publicação"
    sources ||--o{ raw_messages : recebe\n    raw_messages ||--o{ offers : origina\n    sources ||--o{ offers : origem
    marketplace_listings ||--o{ pending_links : pendências
```

> 💰 **Valores monetários** em **centavos inteiros** ou `Decimal`, **nunca float**. **Identificadores externos** únicos no escopo adequado. Defina a **retenção** conforme as regras das fontes e dos programas.

---


---

## ⚙️ Desenho técnico de confiabilidade

Esta seção detalha **como** implementar as decisões já aprovadas. Continua sendo um monólito modular: os componentes podem ser workers/tarefas separados dentro do mesmo processo e da mesma aplicação. A fila no SQLite é suficiente para o volume inicial esperado; não adicionar um broker externo no MVP.

### 1. Coleta desacoplada do processamento

A coleta deve fazer o mínimo necessário: receber a mensagem autorizada, registrar os metadados e o conteúdo bruto permitido, criar um trabalho persistente e confirmar o recebimento. **Parser, resolução de links, validações e deduplicação não devem bloquear o coletor.**

Fluxo recomendado:

1. O adaptador da fonte recebe uma mensagem.
2. Persiste uma entrada em `raw_messages` e um trabalho em `processing_jobs`, na mesma transação curta.
3. O coletor confirma o recebimento somente depois do commit.
4. Um worker busca trabalhos disponíveis, assume um trabalho por tempo limitado (*lease*) e processa fora da transação de leitura.
5. O worker grava o resultado e conclui ou agenda nova tentativa em uma transação curta.
6. Falha definitiva vai para estado de revisão/erro; não deve ser repetida indefinidamente.

**Fila SQLite (`processing_jobs`) — campos mínimos sugeridos:**

| Campo | Finalidade |
|---|---|
| `id` | Chave primária |
| `job_type` | Tipo de tarefa: processar mensagem, validar oferta, publicar etc. |
| `payload_ref` | Referência ao registro de origem; evitar duplicar conteúdo grande |
| `status` | `PENDING`, `PROCESSING`, `RETRY`, `DONE`, `DEAD` |
| `attempts` / `max_attempts` | Controle de tentativas |
| `available_at` | Próximo horário permitido para execução |
| `locked_until` / `locked_by` | Lease para recuperar trabalho abandonado |
| `last_error` | Erro sanitizado, sem tokens ou dados sensíveis |
| `created_at` / `updated_at` | Auditoria temporal |

- Criar índice para busca por `status` e `available_at`.
- Assumir trabalho por transação curta: selecionar e marcar como `PROCESSING` com lease; não manter transação aberta durante chamadas HTTP ou Telegram.
- Se o processo morrer, o lease expira e o trabalho pode voltar a ser tentado.
- Usar backoff exponencial limitado, com jitter quando apropriado, respeitando `Retry-After` e limites das plataformas.
- Após o limite de tentativas, marcar `DEAD` e alertar; permitir reprocessamento administrativo auditado.
- Começar com um worker de escrita/publicação por vez. Aumentar concorrência somente após medir gargalos.

### 2. SQLite: concorrência e transações

Configurar e verificar na inicialização:

- `PRAGMA journal_mode=WAL` para permitir leitores concorrentes durante uma escrita.
- `PRAGMA busy_timeout=5000` (valor inicial ajustável por teste) para aguardar brevemente locks concorrentes.
- `PRAGMA foreign_keys=ON` em cada conexão.
- Definir `synchronous` conscientemente; manter a configuração segura padrão ou avaliar `NORMAL` em WAL após compreender o compromisso de durabilidade.
- Fazer checkpoint/backup de forma compatível com WAL; não copiar somente o arquivo principal enquanto houver operações ativas.

Regras de acesso:

- Uma sessão SQLAlchemy por unidade de trabalho/operação; não compartilhar sessão entre threads ou tarefas.
- Transações curtas, com commit/rollback explícito.
- Nunca manter transação aberta durante HTTP, espera, parsing pesado ou chamada à Telegram Bot API.
- Serializar inicialmente as operações críticas de escrita (fila, dedup e publicação). SQLite continua tendo **um escritor por vez**, mesmo com WAL.
- Tratar `database is locked` com espera limitada e retry controlado; não esconder contenção com retries infinitos.
- Usar constraints e índices únicos no banco como última barreira contra duplicidade; não depender apenas de verificações em memória.
- Monitorar tamanho do banco, WAL, duração de transações e ocorrências de lock.

Se medições demonstrarem que a escrita serializada ou o volume excedem a capacidade do SQLite, reavaliar o banco em uma etapa futura. **Não migrar para MySQL apenas por antecipação.**

### 3. Identidade do anúncio, identidade da oferta e idempotência

Manter conceitos separados:

- **Identidade do anúncio (`listing_identity`):** marketplace + identificador externo estável + variante/atributos que distinguem o item anunciado. Identifica o anúncio ao longo do tempo.
- **Identidade/versão da oferta (`offer_fingerprint`):** anúncio + preço efetivo confirmado + cupom aplicável + condições materiais (pagamento, quantidade, frete quando relevante). Representa as condições encontradas em determinado momento.
- **Produto comercial:** entidade opcional para agrupar anúncios diferentes do mesmo produto. Não usar o nome comercial como chave de deduplicação.

O fingerprint deve ser calculado a partir de campos normalizados e confirmados. Campos desconhecidos não podem ser preenchidos com suposições. Alterações de condição que não sejam redução de preço continuam sujeitas às regras pendentes e aos testes já previstos.

**Idempotência em cada fronteira:**

- Entrada: chave única da mensagem, como `source_id + external_message_id`, quando a fonte fornecer identificador estável.
- Trabalho: chave idempotente por tipo e referência de origem, impedindo criar o mesmo job repetidamente.
- Oferta: restrição única adequada ao anúncio e à versão/condições normalizadas.
- Publicação: chave idempotente por oferta/versão e destino, para impedir que reprocessamento gere novo envio.
- Cadastro de link: associação única ao anúncio e validação explícita de variante/vendedor quando aplicável.

A janela de 12 horas continua sendo medida desde a **última publicação confirmada com sucesso**. Uma redução só dispara nova publicação depois de validada e persistida. Repetições recebidas por fontes diferentes devem convergir para a mesma identidade do anúncio quando os identificadores forem realmente equivalentes.

### 4. Validade e associação dos links de afiliado

Um link não é válido apenas porque foi cadastrado ou abriu uma página. Cada registro deve apontar inequivocamente para o anúncio correto e guardar, no mínimo:

- marketplace e identificador do anúncio;
- variante, vendedor/loja ou outros atributos necessários para desambiguar;
- URL original e URL de afiliado;
- origem do cadastro (portal oficial, API autorizada ou cadastro administrativo);
- estado: `ACTIVE`, `EXPIRED`, `INVALID`, `REVIEW` ou `DISABLED`;
- `created_at`, `last_validated_at`, `next_validation_at`;
- método e resultado da última validação;
- histórico de validações, motivo de falha e responsável por alteração manual.

**Validação em camadas, sem contornar proteções:**

1. Conferir formato, domínio permitido e associação ao identificador do anúncio.
2. Quando permitido, verificar redirecionamento/destino final com timeout e limite de redirecionamentos.
3. Confirmar que o destino corresponde ao anúncio, variante e condições relevantes.
4. Respeitar regras e meios oficiais de cada programa. Se não houver método permitido de confirmação, marcar como não confirmado e exigir revisão humana.
5. Invalidar ou suspender o link se houver divergência, erro persistente ou evidência de expiração.

Revalidar antes da publicação conforme a idade do último teste e as regras do programa. Não fazer verificações agressivas nem tratar resposta HTTP isolada como prova de atribuição. Links ML/Shopee continuam cadastrados manualmente enquanto não houver integração oficial validada; Amazon continua condicional à prova de conceito.

### 5. Estados explícitos e publicação incerta

Separar o ciclo de vida da oferta do ciclo de vida do trabalho e da tentativa de publicação. Sugestão inicial:

| Domínio | Estados |
|---|---|
| Oferta | `RECEIVED`, `PROCESSING`, `VALIDATED`, `PENDING_LINK`, `READY`, `EXPIRED`, `REJECTED`, `REVIEW` |
| Trabalho da fila | `PENDING`, `PROCESSING`, `RETRY`, `DONE`, `DEAD` |
| Publicação | `QUEUED`, `SENDING`, `PUBLISHED`, `UNCERTAIN`, `FAILED`, `CANCELLED` |
| Link de afiliado | `ACTIVE`, `EXPIRED`, `INVALID`, `REVIEW`, `DISABLED` |

Transições devem ser explícitas e validadas pelo serviço de domínio. Exemplo: `PENDING_LINK → READY` somente após cadastrar e validar o link correto e revalidar a oferta; `READY → QUEUED` somente após passar novamente pelos filtros e pela deduplicação.

**Resultado incerto no envio ao Telegram:** se a requisição for enviada e a conexão cair antes de receber a resposta, não se sabe com segurança se o Telegram publicou. Marcar `UNCERTAIN`; não reenviar automaticamente. Tentar reconciliar por dados disponíveis (por exemplo, identificador retornado quando houver, histórico local e consulta permitida ao destino). Se não for possível confirmar, encaminhar para revisão ou aplicar procedimento conservador definido nos testes. Não prometer *exactly-once* em uma API externa.

A publicação só atualiza `last_successful_publication_at` e reinicia a janela de 12 horas quando houver confirmação de sucesso. Guardar o identificador da mensagem Telegram, chat/destino, versão da oferta, link utilizado, horário e resultado.

### 6. Expiração e revalidação antes do envio

Uma oferta pode ficar obsoleta enquanto aguarda link, fila ou recuperação de falha. Portanto, **validar novamente imediatamente antes de publicar**:

- preço e cupom, se houver fonte permitida para confirmar;
- disponibilidade e condições relevantes;
- validade e associação do link de afiliado;
- autorização/condições da fonte e da imagem;
- janela de duplicidade e existência de publicação recente;
- idade máxima dos dados, configurada por marketplace/fonte conforme a confiabilidade disponível.

Se não for possível confirmar uma condição obrigatória, não publicar: marcar `EXPIRED` ou `REVIEW`, registrar o motivo e notificar de forma agrupada. A oferta pendente de link também expira e precisa passar pela mesma validação depois do cadastro. Não atualizar publicações antigas automaticamente sem suporte permitido e sem preservar o histórico.

### 7. Adaptadores independentes

Separar dois tipos de integração, com contratos próprios:

- **Adaptadores de coleta (`SourceAdapter`):** recebem mensagens/dados de uma fonte autorizada e entregam um objeto normalizado de entrada, com origem, identificador externo e proveniência.
- **Adaptadores de marketplace (`MarketplaceAdapter`):** interpretam/normalizam identificadores e dados de anúncios de um marketplace; podem oferecer validação de destino/preço quando existir método permitido.
- **Provedores de afiliados (`AffiliateProvider`):** resolvem ou validam links de afiliado. Não confundir com o adaptador que identifica o anúncio.

Cada integração deve poder ser ativada/desativada isoladamente por configuração. Falha ou indisponibilidade de uma fonte/marketplace não deve derrubar os demais. Interfaces comuns não devem obrigar uma integração a implementar uma operação que não oferece: declarar capacidade não suportada e manter fluxo manual quando aprovado. Não criar automação para contornar bloqueios.

### 8. Monitoramento, health checks e alertas

O bot administrativo não é monitor suficiente para detectar a própria queda. Implementar:

- **Liveness:** processo responde e loop principal está ativo.
- **Readiness:** banco acessível, migrações compatíveis e componentes essenciais inicializados.
- **Heartbeat externo:** tarefa envia sinal periódico a serviço independente de monitoramento; ausência de sinal gera alerta fora da VPS.
- **Métricas operacionais:** última coleta por fonte, mensagens recebidas, trabalhos pendentes/mais antigos, jobs em retry/dead, tempo de processamento, ofertas validadas/expiradas, links pendentes/inválidos, publicações confirmadas/incertas/falhas, locks SQLite, erros por integração e tempo desde a última publicação.
- **Alertas:** processo sem heartbeat, fila parada/crescendo, fonte indisponível, falhas repetidas, publicação incerta, banco sem espaço/backup falho e integração pausada.

Começar com logs estruturados, contadores simples e heartbeat para monitor externo com plano gratuito ou custo dentro do teto. Não instalar stack pesada de observabilidade no MVP. Não criar endpoint HTTP próprio apenas para monitoramento: preferir heartbeat de saída ou mecanismo simples compatível com a VPS. Sanitizar logs e nunca registrar tokens, URLs privadas com credenciais ou dados sensíveis.

### 9. Organização de módulos sugerida

Manter o monólito modular e a estrutura enxuta; nomes podem ser ajustados durante a implementação:

```text
src/
├── collectors/       # SourceAdapter e recebimento
├── marketplace/      # adaptadores de anúncio por marketplace
├── affiliate/        # AffiliateProvider, links e validações
├── processing/       # parser, normalização e validação
├── offers/           # identidade, fingerprint e regras de oferta
├── deduplication/    # janela de 12h e idempotência
├── queue/            # jobs persistentes, leases e retries
├── publishing/       # fila, envio e reconciliação UNCERTAIN
├── bots/             # publicador e administração
├── persistence/      # SQLAlchemy, modelos, repositórios e migrações
├── monitoring/       # health, métricas e heartbeat
├── reports/
└── configuration/
```

A estrutura é lógica, não exige um pacote por arquivo. Evitar abstrações genéricas sem segundo caso de uso real.

### 10. Testes adicionais obrigatórios

Além dos critérios de aceite existentes, incluir:

- Duas mensagens idênticas recebidas simultaneamente geram um único trabalho lógico.
- Duas fontes com o mesmo anúncio e condições convergem para a mesma oferta.
- Duas tentativas concorrentes de publicar não geram dois envios confirmados.
- Worker encerrado durante processamento recupera o trabalho após expirar o lease.
- Erro temporário de rede agenda retry com backoff; erro permanente vai para `DEAD`/revisão.
- Banco sob escrita concorrente respeita timeout, não perde registros e não mantém transações abertas durante chamadas externas.
- Link expirado, inválido ou associado a outra variante bloqueia publicação.
- Oferta que envelhece na fila é revalidada e expira quando não puder ser confirmada.
- Falha ambígua após envio gera `UNCERTAIN` e não provoca reenvio cego.
- Reinício preserva fila, estados, histórico, janela de 12 horas e pendências.
- Heartbeat ausente gera alerta externo; health check diferencia processo vivo de serviço pronto.
- Backup com WAL é restaurado em ambiente isolado e os dados são conferidos.

---

## 🛠️ Bot administrativo privado

| 📤 **Bot publicador** | 🎛️ **Bot administrativo** |
|---|---|
| Envia ofertas e, quando possível e apropriado, **atualiza as expiradas** | Controla a operação, **cadastra links**, notifica falhas, dá relatórios e permite **intervenção humana** |

🔐 **Restringir o acesso por IDs autorizados** e **separar credenciais**.

| Comando | Função |
|---|---|
| `/status` | Estado da operação |
| `/relatorio` | Resumo operacional |
| `/pendentes` | Links pendentes |
| `/cadastrar` | Cadastrar link próprio |
| `/buscar` | Consultar o banco |
| `/fontes` | Listar fontes |
| `/adicionar_fonte` | Adicionar fonte autorizada |
| `/remover_fonte` | Desativar fonte |
| `/marketplaces` | Consultar/gerenciar integrações |
| `/pausar` | Suspender publicações |
| `/retomar` | Retomar publicações |
| `/erros` | Consultar falhas |
| `/configuracoes` | Ajustar regras e limites |
| `/publicar` | Inserir oferta manualmente (**passa por validação**) |

*Botões interativos são desejáveis para uso no celular. Importação **CSV em lote** é complementar. **Ações críticas** pedem confirmação e ficam registradas.*

---

## 🔔 Notificações e relatórios

| Evento | Tratamento |
|---|---|
| ✅ Publicação normal ou duplicidade | **Sem** notificação individual |
| 🔗 Link ausente | Fila + relatório **agrupado** |
| 🔁 Anúncio muito recorrente sem link | **Alerta seletivo** |
| 🚨 Fonte indisponível, bloqueio ou falha crítica | **Alerta imediato** (agrupando falhas repetidas) |
| ⛔ Processo fora do ar | **Monitor independente**, se configurado |
| 📅 Resumo operacional | **Diário** |
| 📈 Desempenho comercial e fontes | **Semanal** |
| 💵 Custos e resultado líquido | **Mensal** |

**📋 Relatório diário:** mensagens recebidas · ofertas únicas elegíveis · duplicidades · publicações · descartes por motivo · pendências · cobertura de links · divisão por marketplace · anúncios prioritários.
**📈 Semanal:** contribuição das fontes (primeiras descobertas) · crescimento do canal · desempenho operacional · comissões confirmadas (quando houver).
**💵 Mensal:** custos · receita confirmada · estornos · resultado líquido.

> 📐 **Cobertura de links** = ofertas únicas elegíveis **com link próprio válido** ÷ total de ofertas únicas elegíveis. Se o denominador for zero, informe **"indisponível"**. **Separe cobertura de taxa de publicação** e **não confunda mensagens recebidas com ofertas únicas.**
> 🧾 Dados comerciais vêm de **relatórios oficiais, importações autorizadas ou lançamento manual**. **Não invente conversões** nem atribua vendas sem evidência. Horário diário sugerido antes: **22h** (configurável).

---

## 🧠 Hermes Agent

| 🐍 **Bot Python** | 🧠 **Hermes** |
|---|---|
| Executa as operações **contínuas** | Analisa relatórios, identifica gargalos, recomenda cadastro de links e ajuda em decisões estratégicas |

- ✅ O canal **funciona sem** Hermes, LLMs ou APIs de IA
- 🚫 O Hermes **não** altera configurações críticas, não movimenta valores e não publica fora das regras **sem autorização**
- 👀 Prefira **acesso somente leitura** aos indicadores

---

## 🔐 Segurança e confiabilidade

<table>
<tr>
<td width="50%" valign="top">

**🔑 Acesso e dados**
- Segredos e tokens em **variáveis de ambiente**. **Nunca** no Git ou em logs
- Restringir o bot administrativo
- Validar URLs e entradas; limitar redirecionamentos e destinos permitidos
- **HTTPS**, timeouts, retentativas limitadas e backoff; respeitar rate limits e `Retry-After`

</td>
<td width="50%" valign="top">

**🛡️ Operação**
- **Pausar** a integração afetada em bloqueios, erros consecutivos ou dados inconsistentes
- Fila persistente, **recuperação após reinício**, backups e **teste de restauração**
- Limites técnicos de frequência e volume, configuráveis (**sem mínimo comercial**)
- **Testar em canal privado** antes de liberar a publicação pública
- **Monitor externo independente** para avisar se o processo cair

</td>
</tr>
</table>

- 🚫 Não copiar conteúdo não autorizado, não contornar proteções e **não acessar fontes sem permissão**
- ⚠️ Valide preço, disponibilidade, condições e rastreamento. **Se não houver forma permitida de confirmar, retenha a oferta**

---

## 🎯 Escopo do MVP

- [ ] Monitorar **múltiplas fontes autorizadas**
- [ ] Extrair e normalizar as ofertas
- [ ] Identificar os 3 marketplaces *(cada integração só ativa depois de validada)*
- [ ] Banco persistente de **links próprios**
- [ ] Geração Amazon, **se validada**
- [ ] Cadastro **manual** Mercado Livre e Shopee
- [ ] Duplicidade de **12 h** e republicação por **redução de preço**
- [ ] Publicação automática com **imagem autorizada** e **texto próprio**
- [ ] Bot administrativo privado
- [ ] Fila de **links pendentes** e expansão progressiva
- [ ] Alertas de falha e relatórios diários
- [ ] Persistência e recuperação após reinício
- [ ] Testes automatizados
- [ ] Deploy **Docker na VPS**, após confirmar a capacidade

<details>
<summary><b>🔮 Versões futuras (clique para ver)</b></summary>

<br>

WhatsApp · site · painel web · outros nichos · histórico avançado de preços · APIs oficiais quando liberadas · recomendações · IA para parsing complexo · divulgação paga · relatórios comerciais avançados.
*Relatórios semanais e mensais são objetivos da operação e podem vir **depois do núcleo diário**.*

</details>

---

## 🧪 Provas de conceito obrigatórias

A revisão técnica **não altera** as provas de conceito de permissões, links, atribuição, imagens, preços e capacidade da VPS. Elas continuam sendo pré-requisitos para ativar cada integração.

- [ ] Listar fontes específicas e verificar **permissões de acesso e reutilização**
- [ ] Receber mensagens de teste por integração permitida
- [ ] Identificar anúncios originais a partir de URLs e **links encurtados**
- [ ] Testar validade e reutilização de links próprios (**ML e Shopee**)
- [ ] Testar formato, tag e atribuição da **Amazon**, conforme as regras oficiais
- [ ] Confirmar o **Telegram como meio de divulgação aceito** por cada programa/conta
- [ ] Confirmar fontes autorizadas de **imagens, preços e disponibilidade**
- [ ] Verificar orçamento, infraestrutura e limites de uso

> 🟡 **Se uma integração não passar, desabilite-a** e lance as demais **apenas se estiverem validadas**. **Não bloqueie o projeto inteiro** esperando uma API indisponível. **Não presuma** que os três marketplaces serão viáveis em fevereiro.

---

## 📅 Cronograma provisório — fevereiro de 2027

```mermaid
gantt
    title Bot de Promoções: fevereiro
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    section Semanas
    1 - Provas de conceito, permissões, links e observação          :s1, 2027-02-01, 7d
    2 - Núcleo, banco, parsers, provedores, fila e deduplicação    :s2, after s1, 7d
    3 - Admin, templates, notificações, relatórios e testes        :s3, after s2, 7d
    4 - Canal privado, correções, deploy e lançamento condicionado :crit, s4, after s3, 7d
```

> 🔻 Ajuste se houver **estágio**, indisponibilidade de fontes ou integrações. **Janeiro continua dedicado à trilha Python (Bloco 01).** Não antecipe desenvolvimento complexo **em detrimento das prioridades de carreira**.

---

## 🧪 Testes e critérios de aceite

- [ ] Duas fontes com o **mesmo anúncio/preço** **não** geram duas publicações em 12 h
- [ ] **Redução confirmada** permite nova publicação e **reinicia a janela**
- [ ] Após 12 h, **não republicar** sem redescoberta ou revalidação
- [ ] Anúncios **distintos** não são confundidos pelo nome
- [ ] Oferta **sem link próprio fica pendente**, **nunca usa link de terceiros**
- [ ] Link cadastrado para o **anúncio errado é rejeitado**
- [ ] Preço/cupom ausente ou inválido **não é inventado**
- [ ] Falhas de envio e reinício **preservam fila e histórico**
- [ ] Mensagens repetidas e recebidas simultaneamente geram **um único trabalho lógico**
- [ ] Workers interrompidos recuperam jobs após expiração do **lease**
- [ ] Retentativas usam **backoff limitado** e falhas definitivas vão para revisão/`DEAD`
- [ ] Escritas concorrentes respeitam `WAL`, `busy_timeout` e transações curtas
- [ ] Link inválido/expirado ou associado a outra variante **bloqueia a publicação**
- [ ] Oferta envelhecida na fila é **revalidada antes do envio**
- [ ] Resultado ambíguo no Telegram vira `UNCERTAIN`, sem reenvio cego
- [ ] Heartbeat externo detecta processo indisponível e fila parada
- [ ] Backup SQLite em modo WAL é restaurado e conferido
- [ ] Limite da plataforma gera **backoff e alerta adequado**
- [ ] **Usuário não autorizado** não acessa a administração
- [ ] **Pausa** interrompe as publicações; **retomada revalida** ofertas antigas
- [ ] Relatórios **reconciliam** as contagens e distinguem mensagens de ofertas únicas
- [ ] **Backup restaurado com sucesso**
- [ ] Nenhuma fonte, imagem ou divulgação **sem autorização aplicável**

---

## 💰 Orçamento e monetização

| | |
|---|---|
| 💸 **Limite mensal adicional aprovado** | **R$ 50** |
| 🆓 **Custo direto normal** | Python, bibliotecas, SQLite, GitHub e Telegram podem não gerar custo adicional |
| 🖥️ **VPS** | Já planejada, mas **ainda sujeita a contratação e capacidade** |
| ⚠️ **Atenção** | **Não assuma custo zero garantido.** Acompanhe infraestrutura, serviços, impostos e outras despesas |

**🧮 Receita bruta ilustrativa** = compras qualificadas × ticket médio elegível × comissão efetiva média

> 📌 *Exemplo:* 50 compras de R$ 150 com comissão efetiva de 5% = **R$ 375 brutos**, **antes** de despesas e estornos. **Não é previsão nem taxa oficial.**
> **Resultado líquido** = comissões confirmadas − estornos − custos − tributos aplicáveis.

---

## 📈 Crescimento e acompanhamento

- 🤝 **Divulgação orgânica:** amigos, indicações, clientes interessados, grupos que permitam divulgação e, no futuro, YouTube
- 🚫 **Sem spam** e sem adicionar pessoas sem consentimento
- 🚫 **Sem anúncios** antes de comprovar que o canal funciona e é útil

**📊 Indicadores:** cobertura de links · ofertas únicas elegíveis · taxa de publicação · pendências · contribuição por fonte · tempo entre descoberta e envio · falhas · disponibilidade do sistema · crescimento do canal · compras qualificadas · comissões confirmadas.
> Defina metas quantitativas **só depois de ter dados reais**. **Nenhuma meta de faturamento é garantida.**

---

## ❓ Pendências

Todas devem ser resolvidas **conforme a necessidade, antes da operação correspondente**:

- [ ] Nome e identidade visual do canal
- [ ] Visibilidade do canal: **pública ou privada** de entrada
- [ ] Fontes específicas
- [ ] Permissões e termos vigentes
- [ ] Meios de validação de **preço e imagem**
- [ ] Formato e atribuição da **Amazon**
- [ ] Reutilização oficial de links **ML/Shopee**
- [ ] Bibliotecas definitivas
- [ ] Capacidade da **VPS**
- [ ] Limites técnicos
- [ ] Cadência exata de notificações
- [ ] Regras para alterações de condições **que não reduzam preço**

---

<details>
<summary><b>📄 Instruções para o Codex e para o PDF mestre</b></summary>

<br>

**Para implementação**
- Use este documento como **especificação de negócio aprovada e arquitetura preliminar**, **não** como ordem para implementar integrações ainda não validadas
- Em fevereiro: executar **provas de conceito isoladas**, documentar resultados e limitações, propor a arquitetura definitiva e implementar **em etapas com testes**, incluindo fila persistente, idempotência, estados explícitos, revalidação e monitoramento
- Preservar as regras aprovadas: **sem preço mínimo**, **três marketplaces como objetivo**, **janela de 12 horas**, **links próprios**, **expansão progressiva** e **supervisão administrativa**
- Não adicionar complexidade desnecessária nem contornar mecanismos de proteção

**Para o PDF consolidado**
- Manter este bloco independente; apresentar objetivos, decisões, fluxo operacional, estratégia por marketplace, MVP, cronograma, riscos, orçamento, checklists e pendências
- Converter o diagrama Mermaid em figura legível ou redesenhá-lo fielmente
- Distinguir **propostas**, **decisões aprovadas**, **exemplos fictícios** e **funcionalidades condicionais**
- **Não inventar** APIs, ganhos, fontes autorizadas ou resultados de testes
- Preservar a confidencialidade do planejamento pessoal
- **Não gerar o software** nesta etapa de consolidação documental

</details>

---

<div align="center">

⬅️ [Bloco 08 · LinkedIn](Bloco_08_LinkedIn.md) · 🗓️ [Plano Mensal](Plano_Mensal_2027_Integrado.md) · ➡️ [Bloco 10 · Revenda](Bloco_10_Revenda_Negocios_e_Patrimonio.md)

</div>
