# Pesquisa: Enriquecimento de Leads com Dados Públicos

> **Data:** 2026-03-22
> **Objetivo:** Identificar APIs e fontes de dados públicos para aumentar o valor do Nuvnia Leads

---

## 1. Análise do Produto Atual (leads.nuvnia.com)

### O que já temos

| Aspecto | Detalhe |
|---------|---------|
| Base de dados | 40M+ empresas brasileiras (Receita Federal) |
| Atualização | Mensal (sincronização com dados governamentais) |
| Filtros | Estado, cidade, CNAE (1.300+), porte, capital social |
| Dados por lead | CNPJ, razão social, nome fantasia, email, telefone, endereço, CNAE principal/secundários, natureza jurídica, capital social |
| Exportação | CSV/Excel (50 a 1.000 leads conforme plano) |
| Tempo de resposta | < 2 segundos |
| API própria | "Coming soon" no plano Business |

### Planos e Pricing

| Plano | Preço | Consultas/mês | Exportação | Diferenciais |
|-------|-------|---------------|------------|--------------|
| Free | R$0 | 10 | Não | Dados básicos, suporte email |
| Starter | R$97 | 200 | 50 leads | Contatos completos |
| Pro | R$197 | 1.000 | 200 leads | Sócios, filtros avançados, suporte prioritário |
| Business | R$397 | 5.000 | 1.000 leads | API (em breve), suporte WhatsApp |

### Público-alvo
- Vendedores autônomos e freelancers
- Corretores de seguros e contadores
- Pequenas equipes de vendas
- Agências de marketing B2B
- Gerentes comerciais

---

## 2. Análise Competitiva

### Speedio
- **+80 filtros** de segmentação
- **117 fontes** de dados cruzadas (não apenas Receita Federal)
- Validação de telefones ativos em tempo real
- Dados de **decisores e funcionários por cargo**
- Enriquecimento de CRM integrado
- API documentada
- **Preço:** Plano personalizado (stack completa ~R$5-10K/mês)

### Econodata
- 23M+ empresas ativas
- **Score exclusivo** de assertividade de contato
- Calculadora de mercado potencial
- Mapa de conexões societárias
- Integração Zapier (+3.000 apps: RD Station, HubSpot, Pipedrive, Salesforce, Dynamics)
- **Planos:** Lite (50 créditos/mês) e Premium (personalizado)

### Gaps do Nuvnia vs Concorrentes

| Feature ausente | Speedio | Econodata | Impacto |
|----------------|---------|-----------|---------|
| +80 filtros avançados | ✅ | ✅ | Alto |
| Validação email/telefone em tempo real | ✅ | ✅ | Alto |
| Dados de decisores por cargo | ✅ | ✅ | Alto |
| Enriquecimento de CRM | ✅ | ✅ | Alto |
| Integração CRM/Zapier | ✅ | ✅ | Alto |
| Lead scoring | ❌ | ✅ | Alto |
| Integração WhatsApp | ❌ | ❌ | Médio |
| Múltiplas fontes de dados | ✅ (117) | ✅ | Alto |
| Mapa de conexões societárias | ❌ | ✅ | Médio |

### Percepção de mercado
- Nuvnia **sem presença no Reclame Aqui** (marca pouco conhecida)
- Site principal nuvnia.com quase vazio (oportunidade SEO perdida)
- Proposta de valor: "10x mais barato que concorrentes" — precisa de mais diferenciação

---

## 3. APIs Disponíveis para Enriquecimento

### 3.1 Dados Cadastrais e Validação (Core)

#### BrasilAPI — 100% Grátis, sem autenticação
- **URL:** https://brasilapi.com.br/docs
- **Open source**, pode ser self-hosted
- **Rate limit:** Não documentado oficialmente

**Endpoint CNPJ** (`GET /cnpj/v1/{cnpj}`):

| Categoria | Campos retornados |
|-----------|-------------------|
| Básicos | `razao_social`, `nome_fantasia`, `porte` |
| Endereço | `uf`, `cep`, `logradouro`, `numero`, `bairro`, `municipio` |
| Contato | `email`, `ddd_telefone_1`, `ddd_telefone_2`, `ddd_fax` |
| Atividade | `cnae_fiscal`, `cnae_fiscal_descricao`, `cnaes_secundarios[]` |
| Situação | `situacao_cadastral`, `data_situacao_cadastral`, `motivo_situacao_cadastral` |
| Regime tributário | `regime_tributario[]` (ano, forma), `opcao_pelo_simples`, `opcao_pelo_mei` |
| Sócios (QSA) | `qsa[]` (nome, CPF/CNPJ, qualificação, data entrada) |
| Financeiro | `capital_social`, `valor_patrimonio_liquido` |
| Datas | `data_inicio_atividade`, `data_opcao_pelo_simples`, `data_exclusao_simples` |

**Outros endpoints úteis:**

| Endpoint | Path | Uso para Leads |
|----------|------|----------------|
| CEP v2 | `GET /cep/v2/{cep}` | Geolocalização (lat/lng) para mapa de leads |
| DDD | `GET /ddd/v1/{ddd}` | Validar DDD → estado/cidade |
| RegistroBR | `GET /registrobr/v1/{domain}` | Verificar se domínio .br existe |
| Bancos | `GET /banks/v1` | Contextual |
| Câmbio | `GET /cambio/v1/moedas` | Contextual |
| Taxas | `GET /taxas/v1` | Selic, CDI para contexto |
| FIPE | `GET /fipe/preco/v1/{codigo}` | Se leads de concessionárias |
| PIX | `GET /pix/v1/participants` | Verificar se empresa aceita PIX |
| Corretoras CVM | `GET /cvm/corretoras/v1/{cnpj}` | Enriquece corretoras |

#### OpenCNPJ — Grátis
- **URL:** https://opencnpj.org/
- API pública + dataset no Google BigQuery para consultas analíticas em massa
- Ideal para validação em lote e enriquecimento bulk

#### CNPJá — Freemium
- **URL:** https://cnpja.com/api/open
- Sem autenticação para consulta básica
- Dados cadastrais + Simples Nacional + MEI em tempo real
- Bom como fallback

#### ReceitaWS — Freemium
- 3 requisições/minuto grátis
- Situação cadastral em tempo real

### 3.2 Validação de Contatos

#### Validação de Email

| API | Free tier | Funcionalidades | URL |
|-----|-----------|-----------------|-----|
| Mailboxlayer | 1.000 req/mês | Syntax, MX, disposable, score qualidade | mailboxlayer.com |
| AbstractAPI Email | 100 req/mês | Syntax, MX, disposable, SMTP check | abstractapi.com |
| DeBounce | 100 créditos teste | Verificação transacional cloud | debounce.io |
| Snov.io | 50 créditos/mês | Verificação + integração lead gen | snov.io |

#### Validação de Telefone

| API | Free tier | Funcionalidades | URL |
|-----|-----------|-----------------|-----|
| NumVerify | 100 req/mês | Operadora, tipo (celular/fixo), localização | numverify.com |
| CaptainVerify | Freemium | Validade email + celular, limpeza de listas | captainverify.com |

### 3.3 Dados Geográficos e Demográficos

| API | Custo | Dados | Uso |
|-----|-------|-------|-----|
| IBGE Localidades | 100% grátis | Municípios, estados, PIB, população | Enriquecer com dados econômicos da região |
| ViaCEP | 100% grátis | Endereço completo por CEP | Padronizar e completar endereços |
| Nominatim (OSM) | Grátis (1 req/s) | Geocodificação (lat/lng) | Mapa de leads, proximidade |
| BrasilAPI CEP v2 | 100% grátis | CEP + lat/lng | Alternativa ao Nominatim |

### 3.4 Dados Financeiros, Governo e Compliance

#### Portal da Transparência API
- **URL:** https://portaldatransparencia.gov.br/api-de-dados
- **Custo:** Grátis (cadastro de email para token)
- **Rate limit:** 90 req/min (6h-24h) | 300 req/min (0h-6h)
- **Busca por CNPJ:** Sim

| Endpoint | Dados | Uso para Leads |
|----------|-------|----------------|
| Contratos | Contratos do Executivo Federal | Badge "Fornecedor do Governo" |
| Licitações | Processos licitatórios federais | Empresas que participam de licitações |
| CEIS | Cadastro de Empresas Inidôneas e Suspensas | Red flag de compliance |
| CNEP | Cadastro de Empresas Punidas | Red flag de compliance |
| CEPIM | Cadastro de Entidades Privadas Sem Fins Lucrativos Impedidas | Filtro ONGs |
| Despesas | Gastos por fornecedor | Volume de contratos gov por CNPJ |
| Servidores | Dados de servidores públicos | Contextual |

#### Banco Central API
- **URL:** https://dadosabertos.bcb.gov.br/
- **Custo:** 100% grátis
- Taxas de juros, câmbio, inflação, indicadores econômicos

#### CVM Dados Abertos
- **URL:** https://dados.cvm.gov.br/
- **Custo:** 100% grátis
- Empresas listadas, fundos, demonstrações financeiras

### 3.5 Regime Tributário (Simples/MEI)

| API | Custo | Dados |
|-----|-------|-------|
| BrasilAPI (incluso no CNPJ) | Grátis | `opcao_pelo_simples`, `opcao_pelo_mei`, datas adesão/exclusão |
| Sintegrapi | Pago | Situação detalhada, períodos exclusão, motivos |
| CNPJá | Freemium | Simples + MEI em tempo real |
| DBDireto | Pago | Simples + SIMEI + pendências |
| API Simples Nacional | Pago | Situação atual contribuinte |

### 3.6 Número de Funcionários (CAGED/RAIS)

- **Não existe API pública por CNPJ** — dados exigem download bulk
- **PDET** (Min. Trabalho) disponibiliza estatísticas agregadas
- **Base dos Dados** (BigQuery) disponibiliza CAGED tratado e cruzável por CNPJ raiz
- **Estratégia:** Download periódico → cruzamento por CNPJ → campo "estimativa de funcionários"
- **Impacto:** Dado de altíssimo valor — justifica plano premium

### 3.7 Google Places API

| Item | Detalhe |
|------|---------|
| Crédito mensal | US$200 grátis (~10K-20K lookups/mês) |
| Dados retornados | Nome, endereço, telefone, website, rating, reviews, fotos, horário |
| Free tier por SKU | Essentials: 10K/mês, Pro: 5K/mês, Enterprise: 1K/mês |
| Busca por | Nome fantasia + endereço da empresa |
| **Uso:** | Cruzar CNPJ → nome fantasia → Google Places → rating, website, reviews |

### 3.8 Domínio e Presença Digital

| API | Custo | Uso |
|-----|-------|-----|
| BrasilAPI RegistroBR | Grátis | Verificar existência de domínio .br |
| WhoisXML API | 500 req/mês grátis | WHOIS completo (dono, CNPJ, data) |
| who-dat (open source) | Self-host grátis | WHOIS/RDAP sem CORS |
| Registro.br WHOIS | Grátis (web) | CNPJ do dono do domínio .br |

### 3.9 Tecnografia (Stack do Site)

| API | Custo | Dados |
|-----|-------|-------|
| BuiltWith Free API | Grátis (1 req/s) | Tecnologias usadas no site (CMS, e-commerce, analytics) |
| Wappalyzer | 50 lookups/mês grátis | Stack tecnológico completo |
| **Uso:** | Filtro "empresas que usam Shopify/WordPress/HubSpot" |

### 3.10 Visual e UX

| API | Custo | Uso |
|-----|-------|-----|
| Clearbit Logo API | 100% grátis | Logo da empresa por domínio |
| Google Custom Search | 100 req/dia grátis | Encontrar site, redes sociais |

---

## 4. Dores do Mercado B2B Brasileiro

### Principais dificuldades de vendedores na prospecção

| # | Dor | Frequência | Solução via Nuvnia |
|---|-----|------------|-------------------|
| 1 | Dados de contato desatualizados/inválidos | Muito alta | Validação email/telefone em tempo real |
| 2 | Não encontrar o decisor certo | Muito alta | Dados QSA (sócios) + LinkedIn lookup |
| 3 | Qualificação ruim dos leads | Alta | Lead scoring automático |
| 4 | Ciclo de vendas longo | Alta | Intent signals + filtros avançados |
| 5 | Falta de integração CRM/WhatsApp | Alta | Zapier ou API direta |
| 6 | Volume vs qualidade (leads demais, conversão baixa) | Alta | Score de assertividade |
| 7 | Desalinhamento marketing-vendas | Média | Métricas e relatórios compartilhados |
| 8 | Falta de mão de obra qualificada para prospecção | Alta | Automação e self-service |
| 9 | Escalabilidade (capacidade de gerar + trabalhar leads) | Média | Exportação em massa + API |

### Integrações mais pedidas por vendedores B2B

| Integração | Importância | Plataformas de referência |
|------------|-------------|---------------------------|
| WhatsApp Business API | Crítica (3x mais engajamento vs canais tradicionais) | SocialHub, Ploomes |
| CRM (Pipedrive, HubSpot, RD Station) | Crítica | Leads2b, Econodata |
| Email marketing (Mailchimp, ActiveCampaign) | Alta | Via Zapier |
| Zapier (hub de integrações) | Alta | Econodata |
| Google Sheets | Média | Direto via API |

---

## 5. Intent Data e Buyer Signals

### Conceito
Dados que indicam **intenção de compra** de uma empresa — quando ela está ativamente pesquisando soluções.

### Estado no Brasil
- **Ainda raro** — poucos players oferecem
- **Oportunidade competitiva** significativa

### Fontes possíveis
- Reverse IP: identificar empresas que visitam o site do cliente
- Downloads e formulários: ações que indicam interesse
- Busca por categoria: empresas pesquisando soluções específicas
- HubSpot tracking code: reverse-IP + enrichment automático
- Gartner Digital Markets: 9M+ compradores de software/mês

### Oportunidade para Nuvnia
Oferecer um **pixel/script** que clientes instalam no site → identifica empresas visitantes → gera leads quentes automaticamente.

---

## 6. Lead Scoring — Modelo Proposto

### Critérios e pesos

| Critério | Peso | Fonte do dado | Custo |
|----------|------|---------------|-------|
| Email válido (MX check) | +20 | Mailboxlayer | Grátis (1K/mês) |
| Telefone válido + celular | +15 | NumVerify | Grátis (100/mês) |
| Tem website ativo | +15 | BrasilAPI RegistroBR | Grátis |
| Rating Google > 4.0 | +10 | Google Places | Grátis (US$200 crédito) |
| Capital social > R$100K | +10 | BrasilAPI CNPJ | Grátis |
| Empresa ativa > 2 anos | +10 | BrasilAPI CNPJ | Grátis |
| Fornecedor do governo | +10 | Portal Transparência | Grátis |
| Tem sócios cadastrados | +5 | BrasilAPI CNPJ | Grátis |
| Simples Nacional (não MEI) | +5 | BrasilAPI CNPJ | Grátis |
| **Score máximo** | **100** | — | — |

### Classificação

| Faixa | Classificação | Ação sugerida |
|-------|---------------|---------------|
| 80-100 | 🔥 Quente | Abordar imediatamente |
| 50-79 | 🟡 Morno | Nutrir com conteúdo |
| 0-49 | 🔵 Frio | Baixa prioridade |

---

## 7. Estratégias de Monetização

### Modelos de Pricing

| Modelo | Prós | Contras | Quem usa |
|--------|------|---------|----------|
| Assinatura fixa (atual) | Receita previsível, simples | Cliente pode subutilizar e cancelar | Speedio, Econodata |
| Créditos por consulta | Paga pelo que usa, barreira baixa | Receita imprevisível | B2BLeads, Infosimples |
| Híbrido (assinatura + créditos) | Melhor dos dois mundos | Mais complexo | Apollo.io, ZoomInfo |

**Recomendação:** Migrar para **modelo híbrido** — manter planos atuais + "créditos de enriquecimento" como add-on (ex: R$0,05/lead enriquecido).

### White Label / Revenda
- Oferecer a plataforma com a marca do parceiro (agências, consultorias)
- Margem para revendedor: 30-50%
- Modelo comprovado no Brasil (Chat2Desk, vhsys, VendaERP)
- **Canal de escala** sem aumento de custo de aquisição

### API as a Service
- Monetizar a API do plano Business como produto standalone
- Público: desenvolvedores, SaaS que precisam de dados de empresas
- Modelo: pay-per-call (R$0,01-0,10 por consulta)

### SEO como canal de aquisição
- Criar ferramentas gratuitas (como Econodata faz com "gerador de leads grátis")
- Keywords alvo: "consulta CNPJ", "prospecção B2B", "lista de empresas"
- Conversão: ferramenta grátis → cadastro → upgrade para plano pago

---

## 8. Mercado de Data Enrichment

### Números globais
- Mercado global de data enrichment: **US$2,4 bi (2023) → US$4,6 bi (2030)**
- Crescimento impulsionado por IA e automação de vendas

### Referências internacionais

| Empresa | Base de dados | Modelo |
|---------|--------------|--------|
| ZoomInfo | 1.3B+ perfis, 600M+ contatos, 135M+ telefones | Enterprise SaaS |
| People Data Labs | 1.5B perfis, 250M empresas | API |
| Clearbit (HubSpot) | Enriquecimento por domínio/email | API |
| Apollo.io | Contatos + empresas + sequências | Freemium |
| Bloomberg | Filings regulatórios | Terminal |

### Caso de sucesso
- **Tesco** economiza ~£6M/ano usando dados climáticos para prever vendas e estoque
- **Zillow/Redfin** construídas sobre dados imobiliários públicos
- **Jusbrasil/Escavador** monetizam dados judiciais públicos no Brasil

---

## 9. Roadmap Priorizado

### Por Impacto × Esforço

| # | Feature | APIs | Esforço | Impacto | Custo API |
|---|---------|------|---------|---------|-----------|
| 1 | Lead scoring automático | BrasilAPI, Mailboxlayer | Médio | Altíssimo | Grátis |
| 2 | Filtro Simples/MEI/Lucro Presumido | BrasilAPI (já incluso) | Baixo | Alto | Grátis |
| 3 | Badge "Fornecedor do Governo" | Portal Transparência | Médio | Alto | Grátis |
| 4 | Validação email/telefone com score | Mailboxlayer + NumVerify | Baixo | Alto | Grátis |
| 5 | Mapa interativo de leads | BrasilAPI CEP v2 (lat/lng) | Médio | Médio-Alto | Grátis |
| 6 | Lançar API (Business plan) | Infraestrutura própria | Médio | Alto | — |
| 7 | Rating Google nos leads | Google Places | Médio | Médio | Grátis (US$200) |
| 8 | White label para agências | Infraestrutura própria | Alto | Alto | — |
| 9 | Integração Zapier/CRM | Zapier API | Médio | Alto | Pago |
| 10 | Intent data (pixel visitantes) | Reverse IP + enrichment | Alto | Altíssimo | Pago |

### Fases de implementação

**Fase 1 — Quick Wins (grátis, alto impacto):**
1. Integrar BrasilAPI (CNPJ + CEP + DDD) para completar dados
2. Adicionar filtro Simples Nacional / MEI
3. ViaCEP para padronizar endereços
4. Clearbit Logo API para logos nos resultados

**Fase 2 — Diferenciação (freemium):**
5. Validação de email (Mailboxlayer)
6. Validação de telefone (NumVerify)
7. Geocodificação + mapa interativo
8. Lead scoring baseado nos dados acima

**Fase 3 — Premium (justifica planos mais caros):**
9. Portal Transparência (badge governo)
10. BuiltWith/Wappalyzer (filtro por tecnologia)
11. Google Places (rating, reviews)
12. CAGED/RAIS (estimativa de funcionários)

**Fase 4 — Escala:**
13. Lançar API própria
14. White label para agências
15. Integração Zapier/CRM
16. Intent data (pixel)

---

## 10. Fontes e Referências

### APIs e Dados
- BrasilAPI: https://brasilapi.com.br/docs
- OpenCNPJ: https://opencnpj.org/
- CNPJá: https://cnpja.com/api/open
- Portal da Transparência: https://portaldatransparencia.gov.br/api-de-dados
- Banco Central: https://dadosabertos.bcb.gov.br/
- IBGE: https://servicodados.ibge.gov.br/api/docs
- ViaCEP: https://viacep.com.br/
- Google Places: https://developers.google.com/maps/documentation/places/web-service/usage-and-billing
- BuiltWith Free API: https://api.builtwith.com/free-api
- Wappalyzer: https://www.wappalyzer.com/api/
- Clearbit Logo: https://logo.clearbit.com/
- Mailboxlayer: https://mailboxlayer.com/
- NumVerify: https://numverify.com/
- WhoisXML API: https://whois.whoisxmlapi.com/
- CAGED (Base dos Dados): https://basedosdados.org/dataset/562b56a3-0b01-4735-a049-eeac5681f056

### Análise de mercado
- Speedio: https://speedio.com.br/
- Econodata: https://www.econodata.com.br/
- McKinsey — External Data: https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/harnessing-the-power-of-external-data
- GovFacts — Public Data Companies: https://govfacts.org/accountability-ethics/transparency/open-government-open-data/how-private-companies-turn-public-data-into-billion-dollar-products/
- Data Enrichment Companies: https://veridion.com/blog-posts/data-enrichment-companies/

### Dores de mercado
- Desafios Prospecção B2B: https://speedio.com.br/blog/desafios-da-prospeccao-de-leads-b2b/
- Problemas Vendas B2B Brasil: https://reev.co/os-5-maiores-problemas-em-vendas-b2b-brasil/
- Lead Scoring: https://datastone.com.br/blog/2025/09/03/lead-scoring-como-classificar-e-priorizar-leads/
- Intent Data B2B: https://www.gtmengineer.com.br/post/aquisicao-de-clientes-b2b-sistemas-sinais-automacao-pratica
- Pricing SaaS B2B: https://www.abseed.com.br/blog/precificacao-saas-b2b
- CRM + WhatsApp: https://www.socialhub.pro/blog/ferramenta-prospeccao-b2b-whatsapp-crm/
