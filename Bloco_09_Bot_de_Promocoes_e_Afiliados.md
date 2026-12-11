# Bloco 09 — Bot de Promoções e Afiliados

**Planejamento 2027 | Versão 1.0 | Gabriel Oliveira**  
**Status:** escopo aprovado para documentação; implementação prevista para fevereiro de 2027.  
**Arquitetura:** preliminar, condicionada às provas de conceito.

## 1. Objetivo

Construir um agregador automatizado de promoções no Telegram, inicialmente voltado a tecnologia, informática e games, com expansão futura para outras categorias. O sistema deverá descobrir ofertas em fontes autorizadas, eliminar duplicidades, utilizar links próprios de afiliado e publicar automaticamente. O projeto tem três objetivos: consolidar Python e automação, operar uma aplicação real em produção e criar uma potencial fonte complementar de renda.

Não confundir com o radar de compras para revenda: este projeto divulga ofertas ao público e monetiza comissões; o radar busca mercadorias para aquisição própria.

## 2. Decisões aprovadas

| Item | Definição |
|---|---|
| Nicho | Tecnologia, informática e games; expansão posterior |
| Origem | Grupos e canais de promoções autorizados |
| Marketplaces | Mercado Livre, Shopee e Amazon |
| Contas | Gabriel já possui conta de afiliado nos três |
| Destino | Canal Telegram em que somente bot e administradores publicam |
| Formato | Imagem autorizada do produto + texto + link próprio |
| Operação | Monitoramento contínuo e publicação automática após testes |
| Curadoria | Todas as ofertas elegíveis do nicho, sem preço, desconto ou comissão mínimos |
| Duplicidade | Bloqueio por 12 horas desde a última publicação bem-sucedida, salvo redução de preço |
| Volume | Sem limite comercial predefinido; limites técnicos e proteção contra falhas |
| Links ausentes | Fila persistente de cadastramento e expansão progressiva |
| Administração | Bot privado, notificações e relatórios automáticos |
| Divulgação | Amigos, indicações, grupos com permissão e futuramente YouTube |
| Orçamento | Até R$ 50 mensais adicionais; VPS compartilhada planejada |
| Desenvolvimento | Fevereiro de 2027 |

O canal público de entrada livre é uma recomendação, não decisão sobre sua visibilidade. O nome, identidade visual, fontes específicas e horários de relatórios ainda serão definidos. Não divulgar o planejamento pessoal de 2027 como estratégia de marketing.

## 3. Modelo de negócio

O agregador centraliza oportunidades descobertas em diferentes fontes. Não é necessário criar um ranking por desconto, comissão ou popularidade para decidir o que publicar. Os filtros obrigatórios são elegibilidade, nicho, integridade das informações, validade, link próprio, autorização de uso e duplicidade. A velocidade e a variedade são diferenciais desejados, sem sacrificar a confiabilidade.

Receita proveniente de compras qualificadas atribuídas aos links de afiliado, conforme regras dos programas. Não há receita garantida. Não incorporar projeções desse projeto às metas financeiras pessoais antes de validar o negócio.

## 4. Fluxo operacional

```mermaid
flowchart TD
 A[Fontes autorizadas] --> B[Coletor contínuo]
 B --> C[Parser e normalização]
 C --> D[Identificar anúncio e condições]
 D --> E[Validar elegibilidade e dados]
 E --> F[Controle de duplicidade]
 F --> G[Resolver link próprio]
 G -->|Disponível| H[Template e imagem autorizada]
 H --> I[Fila persistente de publicação]
 I --> J[Canal Telegram]
 G -->|Ausente| K[Fila de links pendentes]
 K --> L[Bot administrativo]
 L --> M[Cadastro de link oficial]
 M --> E
 J --> N[Histórico e relatórios]
```

Mensagens inválidas, incompletas, fora do nicho ou sem autorização ficam retidas ou são descartadas com motivo registrado. Uma oferta pendente deve ser revalidada antes de publicar, inclusive após o cadastro de um link. Não copiar textos ou imagens de terceiros sem autorização; produzir template próprio a partir de informações legitimamente obtidas.

## 5. Estratégia de links por marketplace

### Mercado Livre

Gabriel já tentou automatizar o gerador de links e encontrou bloqueios de bots. Não repetir essa abordagem. Não assumir existência de API pública oficial de conversão disponível para sua conta. Gerar links manualmente pelo portal oficial e armazenar a associação ao anúncio correto. Reutilizar somente quando o link continuar válido, elegível e corresponder às condições da oferta.

### Shopee

Gabriel possui conta de afiliado, mas não recebeu acesso à API. Aplicar a mesma estratégia de banco de links gerados oficialmente. Se houver acesso autorizado à API futuramente, substituir o provedor sem reescrever o núcleo.

### Amazon

Investigar geração dinâmica por ASIN e tag de associado. Exemplo conceitual: `https://www.amazon.com.br/dp/ASIN_EXEMPLO?tag=TAG_EXEMPLO`. Não considerar esse formato validado para a conta antes de testar atribuição, regras do programa, canal de divulgação e formato permitido. Se não funcionar, usar links oficiais cadastrados manualmente ou desabilitar a integração até resolver.

### Referências oficiais para validação

- Mercado Livre: https://www.mercadolivre.com.br/l/afiliados-home
- Shopee: https://affiliate.shopee.com.br/
- Amazon: https://associados.amazon.com.br/
- Telegram Bot API: https://core.telegram.org/bots/api
- Telethon: https://docs.telethon.dev/

A disponibilidade de APIs, permissões e condições de uso deverá ser revisada antes da implementação. Não contornar CAPTCHAs, bloqueios de bots ou restrições de acesso.

## 6. Banco de links e expansão progressiva

Não exigir cadastro prévio de 100 anúncios. Iniciar em modo observação durante alguns dias, identificar anúncios recorrentes e priorizar cadastro conforme frequência real. O administrador receberá relatório diário de pendências e notificações seletivas, sem alertas individuais excessivos.

Identificar anúncios por marketplace e identificador externo: ASIN na Amazon, identificador de anúncio/produto aplicável no Mercado Livre e combinação de loja/item na Shopee. Validar vendedor, variante e condições quando necessário. Não associar automaticamente pelo nome comercial: produtos semelhantes podem corresponder a anúncios distintos.

Fluxo de cadastro:

1. O bot informa anúncio pendente, dados disponíveis e URL original.
2. Gabriel gera o link pelo meio oficial.
3. Envia o link ao bot administrativo ou importa lote CSV.
4. O sistema verifica a correspondência com o anúncio e registra o link.
5. Ofertas pendentes são reavaliadas antes de publicar.
6. Futuras ocorrências podem reutilizar o link válido automaticamente.

Registrar data de cadastro, última validação, estado do link e identificador do anúncio. Permitir desativação, substituição e auditoria. Não presumir validade indefinida.

## 7. Coleta e extração de dados

Avaliar Bot API para fontes que autorizem acesso direto e Telethon ou outro mecanismo permitido quando adequado. A participação pessoal em um grupo não garante acesso pelo bot nem autorização para reutilizar seu conteúdo. Cada fonte precisa ser validada antes de ativação.

Usar parsers específicos por fonte, expressões regulares, identificação de URLs e dados estruturados. Extrair marketplace, nome do produto, identificador externo, variação, preço, cupom, forma de pagamento, URL, condições, origem e horário. Resolver links encurtados somente por meios permitidos. Não inventar informação ausente. IA opcional em versão posterior para mensagens difíceis, com validação determinística dos resultados.

## 8. Duplicidade e republicação

A identidade da oferta considera marketplace, anúncio, variante, preço, cupom e condições de pagamento. Links de afiliados diferentes ou textos diferentes não tornam uma oferta nova.

| Ocorrência | Ação |
|---|---|
| Primeira oferta válida | Publicar |
| Mesma oferta dentro de 12 horas | Ignorar |
| Mesmo anúncio com redução de preço confirmada | Publicar imediatamente |
| Mesma oferta após 12 horas | Publicar somente se redescoberta ou validada novamente |
| Mesmo produto em outro anúncio ou marketplace | Tratar como oferta distinta |
| Aumento de preço dentro da janela | Não republicar apenas pelo aumento |

Exemplo: 08h00 R$ 299 publicado; 08h05 repetição bloqueada; 13h00 R$ 279 publicado; 18h00 repetição bloqueada; 01h00 do dia seguinte poderá publicar novamente se a oferta for confirmada. A janela reinicia a cada publicação bem-sucedida. Novo cupom que efetivamente reduza o preço pode constituir redução; demais alterações materiais de condições devem ter tratamento definido durante os testes.

Usar restrições de unicidade, processamento transacional e fila persistente para reduzir condições de corrida. Em falha ambígua de envio, reconciliar quando possível antes de repetir; não prometer entrega exatamente uma vez em chamadas externas.

## 9. Identidade das publicações

Exemplo fictício:

> 🔥 Controle DualSense PS5 — Branco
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
> Publicidade / link de afiliado: podemos receber comissão. Preço e disponibilidade sujeitos a alterações.

Anexar imagem autorizada do produto. Omitir preço anterior, cupom e condições que não estejam confirmados. Se a imagem não puder ser utilizada legitimamente, reter a publicação até definir uma alternativa permitida. Cumprir também os avisos específicos exigidos por cada programa, especialmente Amazon. Não usar identidade visual de terceiros de maneira enganosa.

## 10. Arquitetura preliminar

Monólito modular Python, com dois bots de responsabilidades distintas na mesma aplicação e adaptadores de marketplace independentes. Não construir frontend, API REST própria, Kafka, Redis, RabbitMQ, Kubernetes ou microsserviços inicialmente.

| Componente | Tecnologia sugerida |
|---|---|
| Linguagem | Python |
| Coleta | Telethon ou integração autorizada |
| HTTP | Requests ou HTTPX |
| Publicação e administração | Telegram Bot API |
| Validação | Pydantic |
| Extração | Regex e parsers |
| Banco | SQLite |
| Persistência e migrações | SQLAlchemy e Alembic, se adequados |
| Fila | Persistente no banco |
| Agendamento | APScheduler ou alternativa simples |
| Testes | Pytest |
| Logs | Logging |
| Deploy | Docker em VPS compartilhada |
| Versionamento | GitHub |

As bibliotecas são sugestões, não exigências imutáveis. O Codex deverá confirmar escolhas depois das provas de conceito.

Módulos: collector, parser, validator, deduplicator, affiliate_link_resolver, publisher, admin_bot, reports, persistence, configuration. Provedores: AmazonAffiliateProvider, MercadoLivreAffiliateProvider e ShopeeAffiliateProvider; interface comum para resolução de links.

## 11. Modelo de dados preliminar

| Entidade | Responsabilidade |
|---|---|
| products | Identidade comercial e categoria |
| marketplace_listings | Anúncio específico, marketplace, identificador e variante |
| affiliate_links | Links próprios, estado e validade |
| sources | Fontes autorizadas e estado |
| offers | Dados da oferta, origem, condições e processamento |
| publications | Histórico de envios, identificador Telegram e horário |
| pending_links | Pendências e frequência observada |
| settings | Regras e limites operacionais |
| price_history | Histórico opcional, somente quando permitido |

Relacionamentos centrais: produto 1:N anúncios; anúncio 1:N ofertas e links; oferta 1:N tentativas de publicação. Identificadores externos devem ser únicos no escopo adequado. Valores monetários em centavos inteiros ou Decimal, não float. Definir retenção conforme regras das fontes e programas.

## 12. Bot administrativo privado

Bot publicador: envia e, quando possível e apropriado, atualiza ofertas expiradas. Bot administrativo: controla operação, cadastra links, notifica falhas, fornece relatórios e permite intervenção humana. Restringir acesso por IDs autorizados e separar credenciais.

| Comando sugerido | Função |
|---|---|
| /status | Estado da operação |
| /relatorio | Resumo operacional |
| /pendentes | Links pendentes |
| /cadastrar | Cadastrar link próprio |
| /buscar | Consultar banco |
| /fontes | Listar fontes |
| /adicionar_fonte | Adicionar fonte autorizada |
| /remover_fonte | Desativar fonte |
| /marketplaces | Consultar/gerenciar integrações |
| /pausar | Suspender publicações |
| /retomar | Retomar publicações |
| /erros | Consultar falhas |
| /configuracoes | Ajustar regras e limites |
| /publicar | Inserir oferta manualmente, passando por validação |

Botões interativos são desejáveis para uso no celular. Importação CSV em lote é complementar. Ações críticas devem ter confirmação e registro.

## 13. Notificações e relatórios

| Evento | Tratamento |
|---|---|
| Publicação normal ou duplicidade | Sem notificação individual |
| Link ausente | Fila e relatório agrupado |
| Anúncio muito recorrente sem link | Alerta seletivo |
| Fonte indisponível, bloqueio ou falha crítica | Alerta imediato, com agrupamento de falhas repetidas |
| Processo fora do ar | Monitor independente, se configurado |
| Resumo operacional | Diário |
| Desempenho comercial e fontes | Semanal |
| Custos e resultado líquido | Mensal |

Relatório diário: mensagens recebidas, ofertas únicas elegíveis, duplicidades, publicações, descartes por motivo, pendências, cobertura de links, divisão por marketplace e anúncios prioritários. Relatório semanal: contribuição das fontes (primeiras descobertas), crescimento do canal, desempenho operacional e comissões confirmadas quando disponíveis. Mensal: custos, receita confirmada, estornos e resultado líquido.

Cobertura de links = ofertas únicas elegíveis com link próprio válido / total de ofertas únicas elegíveis. Separar cobertura de taxa de publicação. Se denominador zero, informar indisponível. Não confundir mensagens recebidas com ofertas únicas.

Dados comerciais deverão vir de relatórios oficiais, importações autorizadas ou lançamento manual. Não inventar conversões ou atribuir vendas sem evidência. Horário diário sugerido anteriormente: 22h, ainda configurável.

## 14. Hermes Agent

O bot Python executa operações contínuas; Hermes analisa relatórios, identifica gargalos, recomenda cadastro de links e auxilia decisões estratégicas. O funcionamento do canal não depende de Hermes, LLMs ou APIs de IA. Hermes não altera configurações críticas, movimenta valores ou publica fora das regras sem autorização. Preferir acesso somente leitura aos indicadores.

## 15. Segurança e confiabilidade

- Segredos e tokens em variáveis de ambiente; nunca no Git ou em logs.
- Restringir bot administrativo; validar URLs e entradas; limitar redirecionamentos e destinos permitidos.
- Usar HTTPS, timeouts, retentativas limitadas e backoff; respeitar rate limits e Retry-After.
- Pausar integração afetada em bloqueios, erros consecutivos ou dados inconsistentes.
- Fila persistente, recuperação após reinício, backups e teste de restauração.
- Limites técnicos de frequência e volume, configuráveis; nenhum mínimo comercial de preço ou comissão.
- Testar em canal privado antes de liberar publicação automática pública.
- Monitor externo independente para alertar quando o processo estiver indisponível.
- Não copiar conteúdo não autorizado, contornar proteções ou acessar fontes sem permissão.
- Validar preço, disponibilidade, condições e rastreamento; se não houver forma permitida de confirmar, reter a oferta.

## 16. Escopo do MVP

- [ ] Monitoramento de múltiplas fontes autorizadas.
- [ ] Extração e normalização das ofertas.
- [ ] Identificação dos três marketplaces, com ativação de cada integração condicionada à validação.
- [ ] Banco persistente de links próprios.
- [ ] Geração Amazon, se validada.
- [ ] Cadastro manual Mercado Livre e Shopee.
- [ ] Duplicidade de 12 horas e republicação por redução de preço.
- [ ] Publicação automática com imagem autorizada e texto próprio.
- [ ] Bot administrativo privado.
- [ ] Fila de links pendentes e expansão progressiva.
- [ ] Alertas de falha e relatórios diários.
- [ ] Persistência e recuperação após reinício.
- [ ] Testes automatizados.
- [ ] Deploy Docker na VPS, após confirmar capacidade.

Versões futuras: WhatsApp, site, painel web, outros nichos, histórico avançado de preços, APIs oficiais quando liberadas, recomendações, IA para parsing complexo, divulgação paga e relatórios comerciais avançados. Relatórios semanais/mensais são objetivos da operação, podendo ser implementados após o núcleo diário.

## 17. Provas de conceito obrigatórias

- [ ] Listar fontes específicas e verificar permissões de acesso e reutilização.
- [ ] Receber mensagens de teste por integração permitida.
- [ ] Identificar anúncios originais a partir de URLs e links encurtados.
- [ ] Testar validade e reutilização de links próprios ML e Shopee.
- [ ] Testar formato, tag e atribuição Amazon conforme regras oficiais.
- [ ] Confirmar Telegram como meio de divulgação aceito por cada programa/conta.
- [ ] Confirmar fontes autorizadas de imagens, preços e disponibilidade.
- [ ] Verificar orçamento, infraestrutura e limites de uso.

Se uma integração não passar, desabilitá-la e lançar as demais apenas se estiverem validadas. Não bloquear todo o projeto esperando acesso a APIs indisponíveis. Não assumir que os três marketplaces serão operacionalmente viáveis em fevereiro.

## 18. Cronograma provisório — fevereiro de 2027

| Semana | Entrega |
|---|---|
| 1 | Provas de conceito, permissões, links e modo observação |
| 2 | Núcleo, banco, parsers, provedores, fila e deduplicação |
| 3 | Administração, templates, notificações, relatórios e testes |
| 4 | Canal privado, correções, deploy e lançamento condicionado aos critérios de aceite |

Ajustar cronograma se houver estágio, indisponibilidade de fontes ou integrações. Janeiro permanece dedicado à trilha Python prevista no Bloco 01. Não antecipar desenvolvimento complexo em detrimento das prioridades de carreira.

## 19. Testes e critérios de aceite

- [ ] Duas fontes com mesmo anúncio/preço não geram duas publicações dentro de 12 horas.
- [ ] Redução confirmada permite nova publicação e reinicia janela.
- [ ] Após 12 horas, não republicar automaticamente sem redescoberta ou revalidação.
- [ ] Anúncios distintos não são confundidos pelo nome.
- [ ] Oferta sem link próprio fica pendente, nunca usa link de terceiros.
- [ ] Link cadastrado para anúncio incorreto é rejeitado.
- [ ] Preço/cupom ausente ou inválido não é inventado.
- [ ] Falhas de envio e reinício preservam fila e histórico.
- [ ] Limite da plataforma gera backoff e alerta adequado.
- [ ] Usuário não autorizado não consegue acessar administração.
- [ ] Pausa interrompe publicações; retomada revalida ofertas antigas.
- [ ] Relatórios reconciliam contagens e distinguem mensagens de ofertas únicas.
- [ ] Backup restaurado com sucesso.
- [ ] Nenhuma fonte, imagem ou divulgação sem autorização aplicável.

## 20. Orçamento e monetização

Limite mensal adicional aprovado: R$ 50. Python, bibliotecas, SQLite, GitHub e Telegram em operação normal podem não gerar custo adicional direto. VPS já planejada, mas ainda sujeita a contratação e capacidade. Não assumir custo zero garantido; acompanhar infraestrutura, serviços, impostos e outras despesas.

Receita bruta ilustrativa = compras qualificadas × ticket médio elegível × comissão efetiva média. Exemplo: 50 compras de R$ 150 com comissão efetiva de 5% gerariam R$ 375 brutos, antes de despesas e estornos. Não é previsão nem taxa oficial. Resultado líquido considera comissões confirmadas, estornos, custos e tributos aplicáveis.

## 21. Crescimento e acompanhamento

Divulgação orgânica por amigos, indicações, clientes interessados, grupos que permitam divulgação e futuramente YouTube. Não enviar spam nem adicionar pessoas sem consentimento. Não investir em anúncios antes de comprovar funcionamento e utilidade do canal.

Indicadores: cobertura de links, ofertas únicas elegíveis, taxa de publicação, pendências, contribuição por fonte, tempo entre descoberta e envio, falhas, disponibilidade do sistema, crescimento do canal, compras qualificadas e comissões confirmadas. Definir metas quantitativas após obter dados reais. Nenhuma meta de faturamento garantida.

## 22. Pendências e decisões não tomadas

Nome e identidade visual do canal; visibilidade pública ou privada de entrada; fontes específicas; permissões e termos vigentes; meios de validação de preço e imagem; formato e atribuição Amazon; reutilização oficial de links ML/Shopee; bibliotecas definitivas; capacidade VPS; limites técnicos; cadência exata de notificações; regras para alterações de condições que não reduzam preço. Todas devem ser resolvidas conforme necessidade antes da operação correspondente.

## 23. Instruções para o Codex

Usar este documento como especificação de negócio aprovada e arquitetura preliminar, não como ordem para implementar integrações ainda não validadas. Em fevereiro, executar provas de conceito isoladas, documentar resultados e limitações, propor arquitetura definitiva e implementar em etapas com testes. Preservar as regras aprovadas, principalmente ausência de preço mínimo, três marketplaces como objetivo, janela de 12 horas, links próprios, expansão progressiva e supervisão administrativa. Não adicionar complexidade desnecessária ou contornar mecanismos de proteção.

Para o PDF consolidado do planejamento 2027: manter este bloco independente, apresentar objetivos, decisões, fluxo operacional, estratégia por marketplace, MVP, cronograma, riscos, orçamento, checklists e pendências. Converter o diagrama Mermaid em figura legível ou redesenhá-lo fielmente; distinguir propostas, decisões aprovadas, exemplos fictícios e funcionalidades condicionais. Não inventar APIs, ganhos, fontes autorizadas ou resultados de testes. Preservar a confidencialidade do planejamento pessoal. Não gerar o software nesta etapa de consolidação documental.
