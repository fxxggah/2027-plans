<div align="center">

# 📣 BLOCO 09 — Bot de Promoções e Afiliados

**Planejamento Estratégico Pessoal e Profissional · 2027**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0-8957e5?style=for-the-badge)
![Status](https://img.shields.io/badge/escopo-aprovado-2da44e?style=for-the-badge)
![Quando](https://img.shields.io/badge/implementa%C3%A7%C3%A3o-fevereiro%2F2027-1f6feb?style=for-the-badge)
![Arquitetura](https://img.shields.io/badge/arquitetura-preliminar-f0883e?style=for-the-badge)

[⚡ Resumo](#-resumo-em-30-segundos) •
[✅ Decisões](#-decisões-aprovadas) •
[🔄 Fluxo](#-fluxo-operacional) •
[🔗 Links](#-estratégia-de-links-por-marketplace) •
[♻️ Duplicidade](#️-duplicidade-e-republicação) •
[🏗️ Arquitetura](#️-arquitetura-preliminar) •
[🧪 Testes](#-testes-e-critérios-de-aceite) •
[❓ Pendências](#-pendências)

</div>

> 🟡 **Status:** escopo aprovado para documentação; implementação em **fevereiro de 2027**. **Arquitetura preliminar, condicionada às provas de conceito.**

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
    sources ||--o{ offers : origem
    marketplace_listings ||--o{ pending_links : pendências
```

> 💰 **Valores monetários** em **centavos inteiros** ou `Decimal`, **nunca float**. **Identificadores externos** únicos no escopo adequado. Defina a **retenção** conforme as regras das fontes e dos programas.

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
- Em fevereiro: executar **provas de conceito isoladas**, documentar resultados e limitações, propor a arquitetura definitiva e implementar **em etapas com testes**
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
