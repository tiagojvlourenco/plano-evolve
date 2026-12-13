# PERFUME ADVISOR — Fase 0: investigação e arquitetura

> Estado: **proposta para aprovação**. Nada foi implementado.
> Investigação feita a 13/12/2026. Todas as afirmações sobre terceiros têm a fonte na secção 15. As afirmações que vêm de fontes secundárias, ou que ainda não confirmei, estão assinaladas.

---

## 0. Resumo

**O que é possível fazer já, só com o que controlamos**

- PWA instalável no iPhone e no Mac, com modo offline, modo claro e escuro e atualizações controladas.
- Base de dados Supabase com segurança por linha (RLS), uma conta e registos públicos desligados.
- Catálogo próprio e curado. Cada dado tem a fonte registada. Sem fonte, a app mostra «Informação não disponível».
- Preços **inseridos por ti** (com loja, ligação e data).
- Verificação automática diária de **páginas de produto que tu registas**, só nas lojas cujos termos o permitam e sem contornar proteções. Testei a Douglas PT: as páginas de produto publicam preço, moeda e código EAN em dados estruturados normalizados.
- Meteorologia do IPMA (gratuita e sem chave).
- Recomendações sazonais, perfumes semelhantes e um consultor baseado em regras, todos com justificação.

**O que depende de terceiros**

- **Feeds de preços das lojas** (Awin e CJ). A Douglas PT, a Primor, a Sephora PT e a Parfumdreams PT estão na Awin; a Notino PT parece estar na CJ. Estas redes só aceitam *publishers* com um site público ativo, e cada loja aprova o pedido individualmente. **Uma app pessoal e privada não cumpre esse requisito.** Fica fora desta fase.
- **APIs públicas de preços das lojas portuguesas**: não encontrei nenhuma. O KuantoKusta tem uma API, mas é para vendedores gerirem o catálogo, não para consultar preços.
- **Dados de comunidade** (Fragrantica, Parfumo): não têm API pública, e os termos da Fragrantica proíbem a recolha automática. Não os uso.
- **Fixação e projeção**: nenhuma fonte oficial as publica. Proponho que venham só da tua avaliação pessoal.
- **IA paga**: é opcional e fica para depois do consultor por regras. Os custos estimados estão na secção 6.

**Custo de operação previsto: 0 € por mês**, usando o 2.º projeto gratuito do Supabase e alojamento estático gratuito. Opcionalmente, o Supabase Pro custa 25 a 35 USD por mês (secção 6).

**Decisões que preciso de ti** (detalhes na secção 14):
1. Modelo de dados: tratar cada concentração (EDT, EDP, Parfum…) como uma composição própria.
2. Estratégia de preços inicial: inserção manual e verificador de páginas, loja a loja.
3. Onde fica o código: um repositório novo e privado.
4. ~~Supabase~~ — decidido: 2.º projeto gratuito, com cópia de segurança semanal.

---

## 1. Arquitetura técnica

### 1.1 Abordagens consideradas

| | A. SPA Vite + React + TS + Supabase **(recomendada)** | B. Next.js + Supabase (Vercel) | C. JavaScript puro, como a Evolve |
|---|---|---|---|
| Servidor próprio | Nenhum: site estático; o backend é o Supabase | Runtime Node/Edge da Vercel | Nenhum |
| Offline / PWA | Simples: a «casca» da app fica toda em cache | Mais complexo com SSR (páginas geradas no servidor) | Simples, mas sem tipagem |
| SEO | Desnecessário (app privada com login) | É o ponto forte, mas não precisamos dele | — |
| Custo / complexidade | Mínimos | Maiores (2 plataformas de execução) | Mínimos, mas difícil de manter com React/TS |
| Pedido do projeto | React + TS ✔ | Next.js «se justificado» ✘ | React/TS ✘ |

**Escolha: A.** O Next.js não se justifica aqui. A app é privada e não precisa de SEO, e a lógica de servidor (preços, meteorologia, segredos) fica nas Edge Functions do Supabase. Uma SPA estática é a forma mais simples e fiável de ter offline completo no Safari do iPhone. Se um dia houver páginas públicas (catálogo aberto), reavaliamos.

### 1.2 Stack definitiva

| Camada | Escolha | Porquê |
|---|---|---|
| Linguagem | TypeScript (modo estrito) | Tipos partilhados entre a app, a BD e as Edge Functions |
| UI | React + React Router | Preferência do projeto |
| Build | Vite | Rápido; plugin PWA maduro |
| Estilos | Tailwind CSS com *design tokens* próprios (cores, tipografia, espaçamento) | Modo claro/escuro por variáveis CSS |
| Dados remotos | `@supabase/supabase-js` + TanStack Query | Cache, repetição de pedidos e estado de rede |
| Dados locais | IndexedDB (biblioteca `idb`) | Catálogo e últimos preços disponíveis offline, com data |
| PWA | `vite-plugin-pwa` (Workbox), atualização em modo *prompt* | Service Worker, *precache* e aviso «Nova versão» |
| Validação | Zod | Formulários, respostas da API e conectores |
| Testes | Vitest + Testing Library; Playwright (Chromium **e WebKit**); testes SQL de RLS | O WebKit aproxima o comportamento do Safari |
| Backend | Supabase: Postgres + RLS, Auth, Edge Functions (Deno), Cron (`pg_cron` + `pg_net`), Vault | Pedido do projeto; plano gratuito chega |
| Alojamento | Cloudflare Pages (preferência) ou Vercel Hobby, ambos gratuitos | O Vercel Hobby só permite uso pessoal não comercial, o que serve aqui. Confirmo na Fase 1 |
| CI e manutenção | GitHub Actions | Testes, *ping* anti-pausa (o padrão que já usas na Evolve) e cópia de segurança semanal |

Não usamos: Next.js, Redux, bibliotecas de componentes pesadas, serviços pagos de *scraping* (Apify, Firecrawl e semelhantes), nem modelos de IA pagos nas Fases 1 a 3.

### 1.3 Organização do código (proposta)

```
perfume-advisor/
  app/                  PWA (React)
    src/screens/        Início, Explorar, Comparar, Favoritos, Coleção, Ficha, Gestão
    src/ui/             componentes reutilizáveis (design system)
    src/data/           cliente Supabase, sincronização IndexedDB, consultas
  core/                 TypeScript puro, sem React nem Supabase: corre no browser e no Deno
    search/             normalização (acentos), pesquisa aproximada, filtros
    pricing/            equivalência de produtos, frescura, anomalias, preço/ml
    recommend/          pontuação sazonal explicável
    similarity/         motor de semelhança documentado
    assistant/          interpretador de pedidos em português (regras)
  supabase/
    migrations/         esquema, RLS, índices, funções SQL
    functions/          price-check, weather-sync (e no futuro assistant)
    tests/              testes de permissões (RLS)
  docs/                 README, arquitetura, dados, fontes, operação…
```

A pasta `core/` é a chave para não duplicar lógica. As regras de preço, frescura e recomendação existem uma única vez e são testadas uma vez. O browser usa-as para pesquisa e recomendações offline; as Edge Functions usam-nas para verificar preços e alertas.

---

## 2. Diagrama de componentes

```
┌──────────────────────── iPhone / Mac (Safari, Chrome) ───────────────────────┐
│ PWA (React + TypeScript)                                                     │
│ ┌───────────────┐   ┌─────────────────────┐   ┌───────────────────────────┐  │
│ │ Ecrãs         │──▶│ core/ (TS puro)     │   │ IndexedDB                 │  │
│ │ Início        │   │ pesquisa, filtros   │◀─▶│ catálogo completo         │  │
│ │ Explorar      │   │ preços/frescura     │   │ últimos preços (c/ data)  │  │
│ │ Comparar      │   │ recomendação        │   │ favoritos, coleção        │  │
│ │ Favoritos     │   │ semelhança          │   └───────────────────────────┘  │
│ │ Coleção       │   │ consultor (regras)  │                                  │
│ │ Gestão (priv.)│   └─────────────────────┘                                  │
│ └──────┬────────┘                                                            │
│ Service Worker: casca da app em cache, imagens, página offline, «Nova versão»│
└────────┼─────────────────────────────────────────────────────────────────────┘
         │ HTTPS · chave pública + sessão do utilizador · tudo filtrado por RLS
┌────────▼──────────────────────── Supabase (região UE) ───────────────────────┐
│ Auth: 1 conta (registos desligados)                                          │
│ PostgreSQL + RLS: catálogo · lojas · ofertas · histórico · dados pessoais    │
│ Edge Functions (únicas com segredos):                                        │
│   price-check   agendada (diária) e manual ─▶ conectores por loja            │
│   weather-sync  IPMA, 2×/dia                                                 │
│   assistant     (futuro, opcional) modelo de IA com ferramentas              │
│ Supabase Cron (pg_cron + pg_net) ─▶ chama price-check e weather-sync         │
└────────┬───────────────────────┬───────────────────────┬─────────────────────┘
         ▼                       ▼                       ▼
  Lojas: só as páginas      IPMA open data          Scento Perfume API
  de produto registadas,    (previsão diária)       (pré-preenchimento do
  termos verificados                                 catálogo, só na Gestão)

GitHub Actions: CI (testes) · ping anti-pausa · cópia de segurança semanal (pg_dump)
Alojamento estático: Cloudflare Pages (ou Vercel Hobby)
```

### 2.1 Fluxos principais

1. **Abrir a app (com ou sem rede).** O Service Worker serve a casca da app e o IndexedDB dá o catálogo imediatamente. Com rede, a app pede só o que mudou desde a última sincronização (`updated_at`) e os preços atuais.
2. **Pesquisa e filtros.** Correm no próprio dispositivo, sobre o catálogo local (centenas de perfumes, poucos KB). Resultado: instantâneo e funciona offline.
3. **Verificação diária de preços.** O Supabase Cron chama `price-check`, que processa as ofertas devidas, loja a loja, com limites de ritmo. Por cada oferta, ou grava uma observação válida, ou regista o erro. No fim, avalia os alertas de preço.
4. **Atualizar agora** (botão na ficha). Chama `price-check` com a tua sessão, só para as ofertas desse perfume, e respeita um intervalo mínimo por oferta.
5. **Recomendações.** O `core/recommend` combina o perfil olfativo, a estação, a previsão do IPMA (em cache), as tuas preferências e os preços **atuais e válidos**.

---

## 3. Estrutura da base de dados

### 3.1 Alterações ao modelo que pediste, e porquê

| Pedido | Proposta | Razão |
|---|---|---|
| `perfume_variants.concentration` (EDT, EDP e Parfum como variantes do mesmo perfume) | **Cada concentração é um perfume (composição) próprio**, agrupado numa **linha** (`fragrance_lines`, por exemplo «Sauvage»). A variante passa a ser o **volume + formato**. | É comum EDT, EDP e Parfum da mesma linha terem pirâmides diferentes. Com notas por perfume e concentração na variante, a app mostraria notas erradas para algumas concentrações. A ficha continua a mostrar «Concentrações disponíveis» (os perfumes irmãos da linha). Confirmo as pirâmides de cada caso na Fase 2. |
| — | `perfume_variants.packaging`: normal, recarga, frasco recarregável, coffret, tester, miniatura | É comum o mesmo perfume e volume existir em frasco normal e em recarga, com EAN e preços diferentes. Coffrets e testers nunca entram na comparação por omissão. |
| `perfumes.season_scores`, `occasion_scores` | **Não são guardados**: são calculados pelo `core/recommend` a partir das notas (regras documentadas e versionadas) | Evita duplicar informação derivada e evita apresentar como facto algo que é uma estimativa. |
| `perfumes.longevity`, `projection` | Nova tabela `personal_assessments` (a tua avaliação) | Nenhuma fonte oficial publica fixação ou projeção. Os valores da comunidade não estão disponíveis legalmente. Sem avaliação tua, a app mostra «Informação não disponível». |
| `fragrance_family` (texto) | Tabela `fragrance_families` (taxonomia própria e documentada) | Filtros consistentes e sem grafias diferentes. |
| — | Tabela `sources` e colunas `*_source_id` | Exigência do projeto: cada dado tem fonte identificada. |
| Tabelas pessoais sem dono | `user_id` em favoritos, coleção, alertas, preferências e avaliações | Necessário para o RLS; permite expansão futura sem migrar dados. |
| `price_history` com uma linha por consulta | **Episódios de preço**: uma linha por preço e disponibilidade, com `first_seen_at` e `last_seen_at` | Não repete o mesmo preço, mantém a continuidade («preço estável desde…») e guarda todas as alterações. |
| — | `check_runs`, `weather_cache`, `search_history`, `app_admins` | Monitorização das execuções, cache do IPMA, histórico de consultas (Fase 5) e controlo da Gestão. |

### 3.2 Esquema (pseudo-DDL de desenho; o SQL final é escrito e testado na Fase 1)

```sql
-- Tipos
gender_t        = masculino | feminino | unissexo
concentration_t = extrait_de_parfum | parfum | eau_de_parfum | eau_de_toilette
                | eau_de_cologne | eau_fraiche | outra
note_layer_t    = saida | coracao | fundo | sem_piramide   -- marcas que publicam só uma lista
packaging_t     = normal | recarga | recarregavel | coffret | tester | miniatura
availability_t  = disponivel | esgotado | desconhecido
check_status_t  = ok | erro_http | bloqueado | erro_leitura | variante_nao_confirmada
                | anomalia | manual
source_kind_t   = marca_oficial | retalhista | api_terceiros | avaliacao_pessoal | outra

sources            (id, kind, url, title, retrieved_at, notes)

brands             (id, name UNIQUE, country, website, logo_url, created_at)
fragrance_lines    (id, brand_id → brands, name, UNIQUE(brand_id, name))
fragrance_families (id, name UNIQUE, description)               -- taxonomia própria
accords            (id, name UNIQUE)                            -- cítrico, aromático, amadeirado…
fragrance_notes    (id, name UNIQUE, name_en, aliases text[], accord_id → accords)

perfumes (
  id, brand_id → brands, line_id → fragrance_lines NULL,
  name, concentration concentration_t, gender gender_t,
  description, description_source_id → sources,
  family_id → fragrance_families NULL, family_source_id → sources,
  release_year int CHECK (1900..2100), perfumers text[],
  image_url, image_source_id → sources,
  status (rascunho | verificado), created_at, updated_at,
  UNIQUE (brand_id, name, concentration))

perfume_notes (perfume_id → perfumes, note_id → fragrance_notes, layer note_layer_t,
               position smallint, source_id → sources NOT NULL,
               PRIMARY KEY (perfume_id, note_id, layer))

perfume_variants (
  id, perfume_id → perfumes, volume_ml numeric(6,1) CHECK (> 0),
  packaging packaging_t DEFAULT 'normal', ean text NULL CHECK (formato EAN-8/13, dígito de controlo),
  product_name, discontinued bool, source_id → sources, created_at,
  UNIQUE (perfume_id, volume_ml, packaging),
  UNIQUE (ean) WHERE ean IS NOT NULL)

stores (
  id, name, website, country DEFAULT 'PT', currency DEFAULT 'EUR',
  connector (manual | pagina_produto | feed_afiliado), active bool,
  terms_url, terms_reviewed_at, terms_summary,        -- o conector só liga com os termos revistos
  check_interval_hours DEFAULT 24, min_delay_seconds DEFAULT 20, max_checks_per_run DEFAULT 30,
  paused_until, consecutive_failures int DEFAULT 0, shipping_note)

product_offers (
  id, variant_id → perfume_variants, store_id → stores,
  product_url, store_sku,
  current_price numeric(10,2) CHECK (> 0), previous_price numeric(10,2),
  currency DEFAULT 'EUR' CHECK (= 'EUR'),
  availability availability_t,
  last_checked_at, last_successful_check_at,
  last_status check_status_t, last_error text,
  origin (manual | automatica), variant_confirmed_by (ean | manual) NULL,
  UNIQUE (store_id, variant_id))

price_history (                                  -- episódios: só observações válidas
  id, offer_id → product_offers, price numeric(10,2), availability availability_t,
  first_seen_at, last_seen_at, run_id → check_runs NULL)

check_runs  (id, trigger (agendado | manual), store_id NULL, started_at, finished_at,
             checked, unchanged, changed, failed, status)
system_logs (id, created_at, level (info | aviso | erro), category, message,
             context jsonb, run_id NULL)
weather_cache (location_id, forecast_date, t_min, t_max, weather_type, fetched_at, source,
               PRIMARY KEY (location_id, forecast_date))

-- Dados pessoais (todos com user_id = auth.uid())
app_admins            (user_id PK)
favorites             (user_id, perfume_id, created_at, PRIMARY KEY (user_id, perfume_id))
personal_collection   (id, user_id, variant_id, store_id NULL, purchase_price, purchase_date,
                       personal_rating smallint CHECK (1..10), notes, status (tenho | acabou | ofereci))
personal_assessments  (user_id, perfume_id, longevity smallint CHECK (1..5),
                       projection smallint CHECK (1..5), seasons text[], occasions text[], notes,
                       PRIMARY KEY (user_id, perfume_id))
price_alerts          (id, user_id, variant_id, target_price CHECK (> 0), active,
                       created_at, triggered_at, last_notified_price)
user_preferences      (user_id PK, preferred_genders gender_t[], preferred_brands uuid[],
                       preferred_families uuid[], avoided_notes uuid[], preferred_seasons text[],
                       preferred_intensity smallint, budget_min, budget_max CHECK (>= budget_min),
                       preferred_occasions text[], ipma_location_id)
search_history        (id, user_id, query, filters jsonb, created_at)   -- mantém as últimas N
```

### 3.3 Integridade e regras automáticas

- **Chaves estrangeiras** com `ON DELETE RESTRICT` no catálogo (não se apaga um perfume com ofertas ou histórico) e `CASCADE` só nos dados pessoais do próprio utilizador.
- **Gatilhos (triggers):** `updated_at` automático; ao gravar uma observação de preço, atualizar o episódio corrente (`last_seen_at`) ou abrir um novo se o preço ou a disponibilidade mudaram; passar `current_price` para `previous_price` quando o preço muda.
- **Preço por ml** é sempre calculado (`current_price / volume_ml`), nunca guardado.
- **Um perfume só passa a «verificado»** se tiver descrição com fonte e pelo menos uma lista de notas com fonte. A verificação é feita na Gestão.

### 3.4 Índices

- `pg_trgm` e `unaccent` em `perfumes.name`, `brands.name` e `fragrance_notes.name` (pesquisa no servidor, para o consultor e a Gestão).
- Índices em todas as chaves estrangeiras; `product_offers (store_id, last_checked_at)` para escolher as ofertas devidas; `price_history (offer_id, first_seen_at DESC)`; índice único parcial em `ean`.

### 3.5 Segurança por linha (RLS)

| Tabelas | Ler | Escrever |
|---|---|---|
| Catálogo, lojas, ofertas, histórico, fontes, meteorologia | utilizador autenticado | `is_admin()` (Gestão); as Edge Functions escrevem com a *service role*, só no servidor |
| `check_runs`, `system_logs` | `is_admin()` | só a *service role* |
| Dados pessoais | `user_id = auth.uid()` | `user_id = auth.uid()` |
| Papel anónimo (`anon`) | **nada** | **nada** |

Os registos públicos ficam desligados no Supabase Auth. Na Fase 1, os testes de permissões confirmam cada linha desta tabela: o anónimo não lê nada, um segundo utilizador de teste não vê os teus dados e um não administrador não escreve no catálogo.

### 3.6 Volume previsto

200 a 500 perfumes, cerca de 1 000 variantes e algumas centenas de ofertas. Com episódios, o histórico de preços cresce poucos milhares de linhas por ano. Tudo isto fica abaixo de 50 MB, contra os 500 MB do plano gratuito.

---

## 4. Fontes de dados de perfumaria

| Fonte | Tipo | Conteúdo | Termos / limitações | Decisão |
|---|---|---|---|---|
| **Sites oficiais das marcas** | Página pública | Descrição, pirâmide de notas, concentrações, volumes | Leitura humana; nós registamos o facto e a fonte | **Fonte primária de referência.** Cada perfume é verificado contra a página da marca |
| **Scento Perfume API** | API REST gratuita, sem chave | Mais de 1 400 perfumes, mais de 140 marcas e mais de 400 matérias-primas. Pirâmides com origem declarada na lista da marca ou de um retalhista autorizado; família; perfumes vizinhos | Pede cache e ritmo razoável, e proíbe a cópia integral para reconstruir uma base concorrente. Sem preços nem avaliações. **A secção específica da API nos termos ainda não foi confirmada por mim** | **Pré-preenchimento** na Gestão: importação pontual de perfumes escolhidos, com fonte gravada, e depois verificação na marca. A app não depende da API em tempo real |
| **Open Beauty Facts** | Base aberta (ODbL), API e *dumps* | Códigos de barras e nomes de produtos de beleza | Partilha-igual (ODbL); a cobertura de perfumes não foi verificada | **Opcional**, para confirmar EANs. A usar só se a cobertura for útil |
| **Páginas de produto dos retalhistas** | Página pública | EAN, volumes e formatos por loja | O mesmo tratamento das ofertas (secção 5) | Fonte de EAN e variantes quando registas uma oferta |
| Fragrantica | Site comunitário | Notas, acordes, votos de estação, fixação, projeção | Sem API pública. Os termos (em vigor desde 14/01/2026) só permitem acesso programático por acordo escrito, proíbem *scraping* e exigem consentimento prévio para uso em sistemas de IA *(segundo a leitura da Scento, fonte secundária; confirmar no original)* | **Excluída** |
| Parfumo | Site comunitário | Idem | Sem API pública; já enviou pedidos DMCA contra cópias dos seus dados | **Excluída** |
| Fragella, Fraganty | APIs pagas (free tier de 20 pedidos/mês, pago a partir de 12 USD; fonte secundária) | Muitos perfumes, fixação, «sillage» | Proveniência de comunidade; a Fragella declara que **prevê valores em falta** | **Excluídas**: incompatíveis com «não inventar dados» |
| FragDB, ParfumDB | Ficheiros de dados pagos | Derivados da Fragrantica / Parfumo | A proveniência herda as restrições das fontes originais | **Excluídas** |
| **IPMA** (api.ipma.pt, dados abertos) | API pública gratuita, sem chave | Previsão diária por concelho: temperaturas mínima e máxima, tipo de tempo | O aviso legal do IPMA permite uso pessoal sem fins lucrativos. Atualiza cerca de 2 vezes por dia *(fonte secundária)* | **Fonte meteorológica**, com cache de 6 h |
| Open-Meteo | API pública | Previsão | Gratuita para uso não comercial | Alternativa se o IPMA falhar |

### 4.1 Como se constrói o catálogo inicial

1. Defines (ou aprovas uma proposta minha) uma lista inicial de cerca de 60 perfumes, 20 por género, que cresce até 150 a 200.
2. Na Gestão: «Importar da Scento» pré-preenche a pirâmide, a família e a descrição de origem, e grava a fonte e a data. Quando um perfume não existe lá, o registo é manual.
3. Fica em estado **rascunho** até confirmares, ou corrigires, contra a página oficial da marca (guardada como fonte). Só depois passa a **verificado** e aparece nas recomendações.
4. As variantes (volume, formato, EAN) vêm da página da marca ou da oferta registada numa loja.
5. **Imagens:** guardamos a ligação e a origem. As imagens são material protegido por direitos de autor; numa app privada, para referência pessoal, o risco é baixo, mas **se o projeto ficar público é preciso usar imagens licenciadas**. Sem imagem, a app mostra um marcador elegante com as iniciais da marca.

---

## 5. Preços nas lojas portuguesas: possibilidades reais

### 5.1 O que verifiquei por loja

| Loja | API pública | Programa de afiliados (feed) | robots.txt (13/12/2026) | Observações |
|---|---|---|---|---|
| **Douglas PT** | Não encontrei | **Awin** («Douglas_PT», atribuição de 30 dias). As fontes divergem: um diretório diz que está ativo, outro que está pausado. Os termos proíbem usar os dados de produto da Douglas no Google Merchant Center | Páginas de produto permitidas; proíbe `/compare`, `/listing` e parâmetros de pesquisa | **Testado:** a página de produto publica preço, moeda e **EAN (gtin13)** em microdados schema.org e Open Graph, para a variante selecionada |
| **Primor** (pt.primor.eu) | Não encontrei | **Awin** (perfis PT e ES; atribuição de 30 dias; vendas validadas em 45 a 50 dias) | Páginas de produto permitidas; proíbe pesquisa e filtros | A página lista vários volumes com **PVR, PVP e o preço mínimo dos últimos 30 dias**. O conector tem de ler o **PVP**, nunca o PVR |
| **Sephora PT** | Não encontrei | **Awin** (o programa foi lançado pela primeira vez em PT; a comissão de 6% vem de fonte secundária) | Não verificado | Os conteúdos dos afiliados precisam de aprovação prévia |
| **Notino PT** | Não encontrei | **CJ Affiliate** (segundo diretórios de terceiros; a página oficial da Notino FR remete para a CJ) | Páginas de produto permitidas; proíbe `/api/` e imagens | A loja é operada pela Notino Italia s.r.l. As **condições gerais de venda** não falam de acesso automático; falta ver se existem termos de utilização do site em separado |
| **Perfumes & Companhia** | Não encontrei | **Não encontrei** | Não verificado | Só verificação de página ou inserção manual |
| **El Corte Inglés PT** | Não encontrei | Só encontrei o programa de Espanha (Awin ES) | Não verificado | Idem |
| **Wells** | Não encontrei | **Não encontrei** | Não verificado | Idem |
| Parfumdreams PT | — | **Awin** (proíbe publicidade por SEO) | — | Loja adicional possível |
| **KuantoKusta** (comparador) | API **para vendedores** (gerir produtos, stock, encomendas) | — | — | **Não serve** para consultar preços |

### 5.2 As três vias, por ordem de fiabilidade e legitimidade

**Via 1. Inserção manual (já, 100% fiável quanto à origem).**
Colas a ligação da loja, escolhes a variante e indicas o preço. A app grava «Inserido manualmente em dd/mm/aaaa». Serve qualquer loja e é sempre a base de recurso.

**Via 2. Verificador de páginas de produto (já, condicionado a cada loja).**
- Consulta **só as ligações que tu registaste**: não percorre catálogos nem faz pesquisas na loja. São poucas dezenas de páginas, no máximo uma vez por dia cada.
- **Só fica ativo numa loja depois de lermos os termos de utilização do site** (fica registado em `stores.terms_reviewed_at` e `terms_summary`) e de confirmarmos o `robots.txt`, verificado também em cada execução.
- Identifica-se honestamente (*user agent* próprio), respeita um intervalo mínimo entre pedidos e **nunca contorna proteções**: sem *proxies* rotativos, sem navegador automatizado para resolver desafios. Se a loja bloquear (403, 429 ou desafio anti-bot), a oferta fica em «Erro na consulta», a loja é pausada e passa a modo manual.
- Lê dados estruturados normalizados (schema.org Product/Offer em JSON-LD ou microdados, Open Graph `product:price:amount`). Só usa um adaptador específico da loja quando não há alternativa.
- **Confirma a variante pelo EAN**. Se o EAN da página não coincidir com o da variante, o preço **não** é aceite (`variante_nao_confirmada`).
- Enquadramento legal: o direito *sui generis* das bases de dados (Diretiva 96/9/CE) protege contra a extração substancial ou sistemática. Ler o preço de algumas dezenas de produtos para uso pessoal está longe disso, mas **os termos de cada loja prevalecem**: se proibirem, não ativamos.
- Limitação prática: as Edge Functions saem de IPs de *datacenter*, que algumas lojas bloqueiam. Só o teste na Fase 3, loja a loja, dirá quais funcionam. **Não prometo cobertura de nenhuma loja antes desse teste.**

**Via 3. Feeds de afiliados (depende de terceiros; não recomendada agora).**
É a via «oficial» para dados de preços em massa, mas exige:
- conta de *publisher* na Awin, com um site operacional, os termos de *publisher* e uma caução reembolsável (1 EUR/GBP/USD segundo a central de ajuda; 5 £ nas páginas do Reino Unido);
- aprovação loja a loja (Douglas, Primor, Sephora);
- conta na CJ para a Notino;
- uso dos dados **para promover as lojas**, de acordo com os termos de cada programa.

Para uma app pessoal e privada isto não é aplicável sem criar um site público, o que muda a natureza do projeto. Fica documentado como caminho futuro.

> Opcional e gratuito: escrever a cada loja a pedir autorização para a monitorização pessoal. É pouco provável que respondam, mas uma resposta positiva remove a dúvida.

### 5.3 Regras de comparação

- Só se comparam ofertas da **mesma variante**: mesmo perfume (composição e concentração), mesmo volume e mesmo formato. Coffrets e testers ficam fora por omissão.
- O **«Melhor preço»** só considera ofertas **Atualizadas, disponíveis, com a variante confirmada e sem anomalia**.
- Mostra-se o preço de venda ao público com IVA, como a loja o anuncia. **Não** se incluem preços de cartão de cliente, cupões ou portes; a nota de portes de cada loja aparece à parte.
- O preço por ml aparece sempre que existe volume.

---

## 6. Limitações e custos

### 6.1 Por integração

| Integração | Custo | Limites relevantes | Fiabilidade |
|---|---|---|---|
| Supabase Free | 0 € | 500 MB de BD, 5 GB de tráfego, 500 000 invocações de Edge Functions por mês, 2 projetos ativos, **pausa após 1 semana sem atividade**, **sem cópias de segurança automáticas** | Boa, com *ping* anti-pausa e cópia semanal por GitHub Actions (o padrão que já usas na Evolve) |
| Supabase Pro (opcional) | 25 USD/mês numa organização só para este projeto, **ou** 35 USD/mês se a tua organização atual (com a Evolve) passar a Pro: 25 de plano + 2 × 10 de computação − 10 de crédito incluído. A Evolve também deixa de pausar | 8 GB, cópias diárias guardadas 7 dias, sem pausa | Alta |
| Alojamento (Cloudflare Pages / Vercel Hobby) | 0 € | O Vercel Hobby só permite uso pessoal não comercial | Alta |
| Domínio próprio | Opcional, ~10–15 €/ano | Não é necessário (subdomínio gratuito) | — |
| IPMA | 0 € | Uso pessoal sem fins lucrativos; ~2 atualizações por dia | Alta; fallback para Open-Meteo |
| Scento Perfume API | 0 € | Sem quota publicada; não copiar integralmente | Média (terceiro); por isso guardamos uma cópia com fonte, sem dependência em tempo real |
| Verificador de páginas | 0 € (cabe nas invocações gratuitas) | Termos de cada loja; bloqueios; mudanças de HTML | **Variável por loja**, medida e mostrada na Gestão |
| Feeds de afiliados | 0 € (caução reembolsável) | Requer site público e aprovação | Alta, mas **não aplicável agora** |
| Web Push (alertas no iPhone) | 0 € | iOS 16.4 ou superior, só com a app instalada no ecrã principal e com permissão pedida após um toque | A testar no teu iPhone (secção 13) |

### 6.2 Consultor com IA (opcional, só depois da Fase 4)

Estimativa, em USD, para cerca de 10 perguntas por dia (≈300 por mês). Pressupostos: cada pergunta tem 2 pedidos ao modelo, com ~6 000 *tokens* de entrada (instruções, ferramentas e resultados do catálogo) e ~800 de saída; total mensal ≈ 3,6 M de entrada e 0,5 M de saída. Preços de tabela da Anthropic (novembro de 2026), sem a poupança da cache de *prompts*. **O raciocínio interno do modelo também conta como saída**, por isso o valor real pode ser mais alto. Mede-se antes de decidir.

| Modelo | Preço por milhão de *tokens* (entrada / saída) | Custo estimado por mês |
|---|---|---|
| Claude Haiku 5.5 | 0,10 / 0,50 USD | ≈ 0,60 USD |
| Claude Sonnet 5.5 | 2 / 10 USD | ≈ 12 USD |
| Claude Opus 5.5 | 4 / 20 USD | ≈ 24 USD |

Com limite de gastos definido na consola, o custo fica controlado. A decisão (fazer ou não, e com que modelo) fica para depois de usares o consultor por regras.

### 6.3 Total previsto

**0 € por mês** na configuração recomendada. Custos opcionais: Supabase Pro (25 a 35 USD/mês), IA (0,60 a 24 USD/mês, estimado) e domínio.

---

## 7. Estratégia de atualização automática

### 7.1 Agendamento

- **Supabase Cron**, todos os dias às 06:30 (hora de Lisboa): chama `price-check` em modo «agendado». Cada loja tem a sua frequência (`check_interval_hours`, 24 h por omissão).
- **Meteorologia:** às 07:00 e às 19:00 chama `weather-sync` para a tua localidade.
- O pedido do Cron leva um segredo guardado no Vault. A função recusa chamadas sem esse segredo ou sem uma sessão de administrador.
- **Anti-pausa:** um *ping* do GitHub Actions a cada 3 dias. Não é seguro assumir que a atividade interna do `pg_cron` evita a pausa, por isso não dependemos dela.

### 7.2 Processamento (por loja, sequencial)

```
ofertas devidas = ativas, loja ativa, loja não pausada,
                  last_checked_at < agora − intervalo da loja
para cada loja:
  até max_checks_per_run ofertas, com min_delay_seconds entre pedidos:
    robots.txt permite? (em cache 24 h)  → se não: erro_leitura + aviso, loja em manual
    pedir a página (timeout de 15 s)
    403 / 429 / desafio anti-bot          → «bloqueado»: pausa a loja 24 h, sem repetir
    5xx / timeout                         → repetir no máximo 2× (30 s, 2 min); depois «erro_http»
    ler dados estruturados → validar com Zod
       moeda ≠ EUR, preço ausente ou ≤ 0  → «erro_leitura»
       EAN diferente do da variante       → «variante_nao_confirmada»
    controlo de anomalias (7.4)           → «anomalia» (em quarentena)
    ok → gravar a observação (episódio) e atualizar a oferta
no fim: check_runs com os totais; avaliar os alertas de preço; registar os erros em system_logs
3 falhas seguidas numa loja → aviso na Gestão (e falha visível no GitHub Actions, como na Evolve)
```

- **Atualizar agora:** o mesmo fluxo, só para as ofertas de um perfume, no máximo uma vez a cada 30 minutos por oferta.
- **Sem pedidos desnecessários:** ofertas inativas, lojas pausadas e ofertas verificadas há pouco tempo são saltadas.

### 7.3 Frescura apresentada (calculada no `core/pricing`, não guardada)

| Estado | Regra | Como aparece |
|---|---|---|
| **Atualizado** | Última tentativa OK e última verificação bem-sucedida há menos de 1,5 × o intervalo da loja (36 h por omissão) | Preço normal; «Verificado hoje às 06:41» |
| **Desatualizado** | Última verificação bem-sucedida mais antiga do que isso | Preço em cinzento; «Último preço confirmado a 02/12» |
| **Indisponível** | Última leitura válida diz «esgotado» | «Esgotado (verificado a …)» |
| **Erro na consulta** | Última tentativa falhou | Último preço válido em cinzento, com a data, e o motivo («Loja bloqueou o pedido») |
| **Fonte não verificada** | Loja sem termos revistos, ou variante sem confirmação por EAN | Etiqueta de aviso; nunca entra no «Melhor preço» |
| **Manual** | Inserido por ti | «Inserido manualmente a 10/12»; passa a Desatualizado ao fim de 7 dias |

A data apresentada é sempre a da **última verificação bem-sucedida**, nunca a da última execução da tarefa.

### 7.4 Deteção de anomalias

- O preço novo é menos de 50% ou mais de 200% do último preço válido da mesma oferta → quarentena. Faz-se uma nova leitura 1 hora depois; se o preço se mantiver, é aceite com a etiqueta «Variação grande confirmada».
- O preço por ml fica fora do intervalo plausível face às outras lojas para a mesma variante (por exemplo, menos de metade da mediana) → quarentena e aviso na Gestão.
- O volume ou o nome lido na página contradiz a variante → `variante_nao_confirmada`.
- Erros de leitura repetidos numa loja geralmente significam que o HTML mudou → aviso «Conector da loja X precisa de revisão».

### 7.5 Histórico

Só observações válidas entram no histórico. O mesmo preço e a mesma disponibilidade prolongam o episódio (`last_seen_at`); uma alteração abre um episódio novo. O gráfico da ficha mostra os períodos sem verificação válida como intervalos vazios, sem os preencher com estimativas.

---

## 8. Motores de inteligência (metodologias)

Todos os motores são funções puras no `core/`, com versão (`metodologia v1`) e testes com casos fixos. Os pesos abaixo são **parâmetros editoriais do projeto, não factos**. Estão documentados e podem ser afinados.

### 8.1 Perfil olfativo (base comum)

Cada nota tem um acorde (taxonomia própria: cítrico, aromático, verde, aquático, floral, frutado, especiado, amadeirado, âmbar/oriental, gourmand, almiscarado, couro, resinoso e fumado). O perfil de um perfume é a soma das suas notas por acorde, ponderada por camada: saída 0,25, coração 0,35, fundo 0,40, porque o fundo domina a maior parte do tempo de uso. Perfis sem pirâmide usam pesos iguais. O perfil é **derivado das notas publicadas** e é mostrado como tal.

A **intensidade estimada** (1 a 5) combina a concentração e o peso dos acordes densos (âmbar, gourmand, resinoso, couro e fumado). Aparece sempre como «estimativa».

### 8.2 Recomendações sazonais

- **Estações** climatológicas: primavera março–maio, verão junho–agosto, outono setembro–novembro, inverno dezembro–fevereiro. É possível escolher outra estação.
- **Pontuação** (0 a 100):
  - 45% afinidade com a estação: perfil de acordes × matriz acorde–estação. Por exemplo, cítrico tem 0,9 / 1,0 / 0,4 / 0,2 em P / V / O / I; gourmand tem 0,2 / 0,0 / 0,7 / 1,0.
  - 25% adequação à temperatura máxima prevista pelo IPMA para os próximos dias: intensidade face a faixas de temperatura. Sem dados meteorológicos, este peso passa para a estação.
  - 15% as tuas preferências (famílias e marcas preferidas; notas evitadas penalizam).
  - 15% ocasião, se pedida.
- **Matriz acorde × estação (v1, parâmetro editorial):**

  | Acorde | Primavera | Verão | Outono | Inverno |
  |---|---|---|---|---|
  | cítrico | 0,9 | 1,0 | 0,4 | 0,2 |
  | aquático | 0,7 | 1,0 | 0,3 | 0,1 |
  | verde | 0,9 | 0,7 | 0,4 | 0,2 |
  | aromático | 0,8 | 0,8 | 0,6 | 0,4 |
  | floral | 0,9 | 0,6 | 0,5 | 0,4 |
  | frutado | 0,8 | 0,8 | 0,5 | 0,3 |
  | especiado | 0,3 | 0,1 | 0,9 | 0,9 |
  | amadeirado | 0,5 | 0,3 | 0,9 | 0,8 |
  | âmbar/oriental | 0,2 | 0,1 | 0,8 | 1,0 |
  | gourmand | 0,2 | 0,0 | 0,7 | 1,0 |
  | almiscarado | 0,6 | 0,5 | 0,6 | 0,6 |
  | couro | 0,3 | 0,1 | 0,8 | 0,9 |
  | resinoso | 0,2 | 0,1 | 0,8 | 1,0 |
  | fumado | 0,2 | 0,1 | 0,8 | 0,9 |

- **Filtros rígidos:** género (pelas tuas preferências) e orçamento. O orçamento conta **só com preços Atualizados**. Perfumes sem preço confirmado aparecem num grupo à parte, «Sem preço atual confirmado».
- Como a afinidade vem das **notas** de cada perfume e não do rótulo da família, dois perfumes «amadeirados» podem ter estações diferentes. É isto que o projeto pede.
- **Explicação** gerada a partir dos dois ou três fatores que mais contribuíram, por exemplo: «Recomendado para o verão: perfil cítrico e aromático (bergamota, limão, lavanda) e intensidade leve, adequada às máximas de 31 °C previstas pelo IPMA para Lisboa.»

### 8.3 Perfumes semelhantes

- **Semelhança** (0 a 1) = 0,50 × Jaccard ponderado das notas (com os pesos de camada) + 0,35 × cosseno dos perfis de acordes + 0,15 × mesma família.
- **Apresentação sem percentagens:** «Muito próximo» (≥ 0,70), «Próximo» (0,50–0,69) e «Partilha elementos» (0,30–0,49). Cada resultado lista as **notas e acordes em comum** e **o que difere** (por exemplo, «mais especiado: acrescenta cardamomo e pimenta-rosa»).
- **Alternativas mais económicas e premium:** perfumes «Próximos» ou melhores, comparados pelo **preço por ml** da melhor oferta **Atualizada**, com a diferença em € e em %. Sem preço atual, não entram nesta lista.
- A metodologia fica documentada em `docs/` e testada com pares fixos, para as alterações não mudarem resultados sem querermos.

### 8.4 Consultor de perfumaria

- **Versão 1 (regras, sem custos):** um interpretador em português extrai a intenção do pedido:
  - género: «masculino», «para ela»;
  - estação: «verão»;
  - orçamento: «até 70 €», «entre 40 e 80»;
  - ocasião: «trabalho», «noite»;
  - gosto: «doces» → gourmand/baunilha; «amadeirados» → amadeirado;
  - referência: «semelhante ao Bleu de Chanel», procurada no catálogo de forma aproximada;
  - critério: «melhor relação qualidade/preço» → pontuação ÷ preço por ml.
- A interpretação aparece como **etiquetas editáveis** («Entendi: masculino · verão · até 70 €») e a resposta usa os motores 8.2 e 8.3.
- **Respostas:** justificação, preço atual com a loja, a ligação e a data, e avisos («preço desatualizado», «sem preço confirmado»). Os preços e os dados vêm **sempre da base de dados**, nunca de texto gerado.
- **Versão 2 (opcional):** a Edge Function `assistant` chama um modelo de IA com **ferramentas** que consultam as mesmas funções. O texto do modelo só explica; preços, lojas e datas são mostrados pela interface a partir dos resultados das ferramentas. Custos na secção 6.2.

---

## 9. Design e navegação

### 9.1 Identidade

- **Paleta:**
  - claro: fundo `#FAF8F4` (branco quente), texto `#141414`, areia `#E9E2D6`, bege `#CDBFA9`, dourado discreto `#A8874F`, só em pormenores (estrela de favorito, «Melhor preço»);
  - escuro: fundo `#0F0F0E`, superfícies `#1A1917`, texto `#F2EEE7`, o mesmo dourado.
- **Tipografia:** uma serifada de exibição para títulos e nomes de perfumes (por exemplo, Cormorant Garamond) e a fonte do sistema (SF Pro no iPhone e no Mac) para o texto e os números. As fontes ficam alojadas na própria app, para funcionarem offline.
- Espaçamento generoso, cantos suaves, fotografia em destaque sobre fundo neutro, animações curtas (150–250 ms) e respeito por «Reduzir movimento».
- Tema claro e escuro automático, segundo o sistema, com opção manual nas definições.

### 9.2 Navegação

- **iPhone:** barra inferior com 5 separadores (Início, Explorar, Comparar, Favoritos, Coleção) e o botão **✦ Consultor** fixo no topo, sempre a um toque.
- **Mac:** a mesma estrutura numa barra lateral à esquerda.
- **Gestão:** acessível pelas Definições, só para administrador (não aparece na navegação principal).
- **Comparar:** (a) preços por loja de uma variante e (b) até 3 perfumes lado a lado (notas, perfil, estação, preço por ml).

### 9.3 Esboços

```
INÍCIO (iPhone)                          FICHA DO PERFUME
┌──────────────────────────────┐         ┌──────────────────────────────┐
│ Boa tarde        ✦ Consultor │      │ ‹                     ♡  ⋯   │
│ ┌──────────────────────────┐ │         │        [ fotografia ]        │
│ │ Pesquisar perfume ou nota│ │         │ MARCA                        │
│ └──────────────────────────┘ │         │ Nome do perfume              │
│ Para este inverno · 14 °C    │         │ Eau de Parfum · Masculino    │
│ ┌────┐ ┌────┐ ┌────┐  →      │         │ Família olfativa             │
│ │img │ │img │ │img │         │         │ ─────────────────────────────│
│ └────┘ └────┘ └────┘         │         │ Melhor preço  ● Atualizado   │
│ «Âmbar e especiarias…»       │         │ 100 ml · x,xx €/ml           │
│                              │         │ xxx,xx €  Loja X  ›          │
│ Oportunidades de preço       │         │ verificado hoje 06:41        │
│ Perfume A · −18% · Loja Y ›  │         │ [Ver todas as lojas (4)]     │
│ Perfume B · −12% · Loja X ›  │         │ ─────────────────────────────│
│                              │         │ Notas: saída, coração, fundo │
│ Os teus favoritos  →         │         │ Estação  ▮▮▮▯ Outono/Inverno │
│ Novidades no catálogo  →     │         │ Porquê: …                    │
├──────────────────────────────┤         │ Concentrações: EDT · EDP ·…  │
│ ⌂  Explorar  ⇄  ♡  ▤         │         │ Histórico de preços ▁▂▂▁▃    │
└──────────────────────────────┘         │ Semelhantes · Mais económicos│
                                         └──────────────────────────────┘
```

(Esboço com marcadores de posição: não contém dados reais.)

Princípio: cada ecrã responde a uma pergunta. Na ficha, o essencial (preço confirmado, perfil, estação) aparece primeiro; o detalhe (todas as lojas, histórico, fontes) fica um toque abaixo.

---

## 10. PWA e offline

- Manifest com nome, cores e ícones (incluindo os 180 px do iPhone e ícones *maskable*), `display: standalone` e ecrãs de arranque do iPhone gerados por script (como já fazes na Evolve).
- Service Worker (Workbox):
  - *precache* da casca da app e das fontes;
  - imagens em cache (cache primeiro, no máximo ~300 imagens, 60 dias);
  - **nunca** guarda em cache as respostas da API do Supabase. Os dados offline vivem no IndexedDB, com a data de cada um.
- **Atualização controlada:** quando há versão nova, aparece «Nova versão disponível — Atualizar». A app nunca se atualiza a meio de uma ação.
- **Sem rede:** uma faixa discreta («Sem ligação — a mostrar dados guardados em 13/12 às 09:12»). Todos os preços mantêm a etiqueta de frescura (secção 7.3); offline, nenhum preço aparece como «Atualizado» se tiver mais de 36 h. «Atualizar agora» fica desativado.
- **Armazenamento local:** catálogo, últimos preços, favoritos, coleção e preferências. **Não** guarda nada além da sessão do Supabase (necessária) e apaga tudo ao terminar a sessão.
- **Login no iPhone:** e-mail e palavra-passe (ou código de 6 dígitos por e-mail). **Não usar** *magic links*: no iPhone abrem no Safari e não na app instalada, que tem um armazenamento separado.

---

## 11. Segurança e manutenção

- **Credenciais:** no frontend, só a chave pública do Supabase. A *service role* existe apenas nas variáveis das Edge Functions. A *connection string* da BD fica só nos *secrets* do GitHub (para a cópia de segurança). O segredo do Cron fica no Vault.
- **RLS** em todas as tabelas, com testes automáticos (secção 3.5). Registos públicos desligados.
- **Validação:** Zod no cliente e nas funções, e restrições `CHECK` na BD, a última linha de defesa.
- **Edge Functions:** verificam o JWT e `is_admin()` (ou o segredo do Cron), aceitam CORS só da origem da app e aplicam limites de frequência à atualização manual.
- **Erros e logs:** `system_logs` e `check_runs`, consultáveis na Gestão. As mensagens para o utilizador são claras e em português.
- **Cópias de segurança:** no plano gratuito, `pg_dump` semanal pelo GitHub Actions, guardado como artefacto privado (retenção de 8 semanas), e um procedimento de reposição testado na Fase 6. No plano Pro, cópias diárias automáticas.
- **Gestão privada** (`/gestao`, só administrador):
  - estado da última execução e falhas por loja;
  - erros recentes;
  - «Atualizar preços agora»;
  - perfumes (rascunho → verificado, fontes);
  - lojas (termos revistos, intervalos, pausa);
  - estado da BD (contagens, tamanho, última cópia).
- Na Fase 6 corremos os avisos de segurança e desempenho do Supabase (*advisors*).

---

## 12. Plano de desenvolvimento

Cada fase termina com uma demonstração e testes a passar, e **só avança com a tua aprovação**.

| Fase | Entregáveis | Critérios de aceitação (secção 14 do pedido) | Testes |
|---|---|---|---|
| **1. Fundação** | Repositório novo; Vite, React, TS e Tailwind com *design tokens*; navegação (barra inferior / lateral); claro e escuro; PWA (manifest, ícones, arranque, SW, página offline, «Nova versão»); projeto Supabase (UE); migrações do esquema completo, RLS e índices; login; CI; *ping* anti-pausa; cópia semanal; publicação no alojamento | 12, 14 (base) | Unitários de base; testes de permissões RLS; E2E de login; instalação real no iPhone |
| **2. Catálogo** | Taxonomia (famílias, acordes, notas); Gestão de perfumes, variantes, notas e fontes; importação da Scento com fonte; fluxo rascunho → verificado; ~60 perfumes verificados; sincronização para IndexedDB; pesquisa (nome, marca, nota, sem acentos, tolerante a erros); filtros combináveis e ordenação; ficha | 1, 2, 3, 4 | Unitários de pesquisa e filtros; integridade (sem perfume verificado sem fonte); E2E de pesquisa → ficha, offline incluído |
| **3. Preços** | Lojas com revisão de termos documentada; ofertas manuais; conector genérico de páginas (schema.org / Open Graph / microdados) e adaptadores por loja quando necessário; Cron, *worker*, repetições, pausas e logs; episódios de histórico; anomalias; frescura; comparação; «Atualizar agora»; monitorização na Gestão; relatório de cobertura real por loja | 5, 6, 7, 8 | Unitários de equivalência, frescura, anomalias e episódios com páginas de teste **sintéticas**; integração da função com servidor simulado (OK, 403, 429, 5xx, EAN errado); E2E da comparação |
| **4. Inteligência** | Perfil olfativo; recomendações sazonais com IPMA; semelhantes; alternativas económicas e premium; consultor por regras | 9 | Casos fixos de pontuação e explicação; interpretador com ≥ 50 frases de teste em português; nenhum preço sem data |
| **5. Personalização** | Preferências; favoritos; coleção; avaliação pessoal (fixação, projeção); alertas de preço (na app, mais Web Push se funcionar no teu iPhone; e-mail como alternativa); histórico de consultas | 10, 11 | E2E de favoritos e coleção (persistência entre sessões e dispositivos); alerta disparado por preço simulado |
| **6. Polimento e auditoria** | Revisão completa; segurança (RLS, segredos, *advisors*); desempenho (arranque no iPhone, tamanho da app); offline; testes reais no iPhone (Safari e app instalada) e no Mac (Safari e Chrome); reposição de cópia de segurança; documentação final | 13, 14, 15 e todos | Lista de verificação manual por dispositivo; E2E completos em Chromium e WebKit |

**Documentação mantida desde a Fase 1:** README, arquitetura, modelo de dados, configuração e variáveis de ambiente, fontes de dados (incluindo a revisão de termos por loja), integrações, estratégia de atualização, metodologias dos motores, testes, custos e limitações conhecidas.

---

## 13. Riscos técnicos e soluções

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Lojas bloqueiam pedidos vindos de *datacenter* | Alta em algumas | Menos preços automáticos | Não contornamos: a loja passa a manual e aparece «Erro na consulta». O relatório de cobertura da Fase 3 diz a verdade |
| Termos de uma loja proíbem acesso automático | Média | Idem | O conector não é ativado; fica a inserção manual |
| Preço errado: outra variante, PVR em vez de PVP, preço de cartão | Média | Alto (confiança) | Confirmação por EAN; regras por loja; quarentena de anomalias; «Melhor preço» só com ofertas confirmadas |
| A loja muda o HTML | Alta ao longo do tempo | Leituras falham | Preferir dados estruturados normalizados; deteção de erros repetidos; aviso na Gestão |
| Dados de catálogo errados | Média | Alto | Fonte obrigatória; rascunho → verificado; «Informação não disponível» em vez de estimar |
| A Scento API muda ou termina | Média | Baixo | Usada só para importação; a cópia com fonte fica na nossa BD (se os termos o permitirem, confirmado antes da Fase 2) |
| Supabase gratuito pausa ou perde dados | Baixa / média | Alto | *Ping* anti-pausa; `pg_dump` semanal com reposição testada; Pro como alternativa |
| Web Push no iPhone na UE | Incerto | Médio | Testar no teu iPhone na Fase 5; alternativas: aviso na app e e-mail |
| Armazenamento do Safari apagado | Baixa com a app instalada | Baixo | Os dados vivem no servidor; o local é só cache, com data |
| *Magic link* abre fora da app no iPhone | Certa | Login falha | E-mail e palavra-passe ou código |
| Imagens: direitos ou ligações quebradas | Média | Baixo | Fonte registada; marcador elegante; imagens licenciadas se o projeto ficar público |
| Custos de IA crescem | Baixa | Médio | Consultor por regras primeiro; limite de gastos; medição antes de decidir |
| Âmbito cresce demasiado | Média | Médio | Fases com aprovação; nada fora do pedido sem necessidade real |
| Misturar este projeto com o repositório da Evolve | — | Médio | Repositório e projeto Supabase separados |

---

## 14. Decisões pendentes

1. **Modelo «composição»** (secção 3.1): cada concentração é um perfume próprio, agrupado por linha; a variante é volume + formato. *Recomendo.*
2. **Preços nesta fase:** inserção manual e verificador de páginas de produto ativado loja a loja depois de lermos os termos; feeds de afiliados ficam como caminho futuro. *Recomendo.*
3. **Repositório:** criar um repositório **novo e privado** (`perfume-advisor`) na tua conta GitHub. Este documento fica provisoriamente em `plano-evolve/docs/perfume-advisor/` e é movido na Fase 1. *Recomendo, e preciso da tua autorização para criar o repositório.*
4. **Supabase — decidido a 13/12/2026:** 2.º projeto **gratuito** na organização atual, com *ping* anti-pausa e cópia de segurança semanal por GitHub Actions (0 €). O Pro fica como opção futura.

**Decisões que tomei e podes rever:** Vite em vez de Next.js; Cloudflare Pages (ou Vercel Hobby); fixação e projeção só pela tua avaliação; estações climatológicas; pesos dos motores (secção 8); pesquisa e recomendações no dispositivo; login por palavra-passe em vez de *magic link*; consultor por regras antes de IA.

---

## 15. Fontes consultadas (13/12/2026)

Lojas e afiliados
- Awin — Douglas_PT (merchant 43809): https://ui.awin.com/merchant-profile/43809 · termos: https://ui.awin.com/merchant-profile-terms/43809/brand
- Diretórios com o estado do programa Douglas_PT (divergentes): https://www.affilitizer.com/programs/douglas.pt · https://www.cuelinks.com/campaigns/douglas_pt-affiliate-program
- Awin — Primor: https://ui.awin.com/merchant-profile/17837 · https://ui.awin.com/merchant-profile-terms/17837
- Awin — Sephora PT: https://ui.awin.com/merchant-profile/27940
- Notino PT (diretórios; rede CJ): https://www.affilitizer.com/programs/notino.pt · página oficial de afiliação (FR): https://www.notino.fr/programme-affiliation/
- Notino — condições gerais PT: https://i.notino.com/files/15/condicoes_gerais_pt.pdf
- El Corte Inglés ES (Awin): https://ui.awin.com/merchant-profile/13075
- Parfumdreams PT: programa na Awin referido nos resultados de pesquisa (perfil exato não confirmado)
- Awin — adesão de *publishers* e caução: https://success.awin.com/articles/en_US/Knowledge/How-do-I-join-Awin-as-a-Publisher · https://www.awin.com/gb/compliance-and-regulations/application-process-and-joining-fee
- KuantoKusta — API para vendedores (descrições de integradores): https://www.zunapro.com/portugal/pt/mercado/kuantokusta · https://help.beezup.com/en/articles/11457409-kuantokusta-product-publication
- robots.txt lidos: https://www.notino.pt/robots.txt · https://www.douglas.pt/robots.txt · https://www.primor.eu/robots.txt
- Página de produto testada (dados estruturados): https://www.douglas.pt/p/dior-sauvage-eau-de-toilette-876970
- Página Primor com PVR, PVP e mínimo de 30 dias: https://pt.primor.eu/pt_pt/dior-sauvage-eau-de-toilette-para-homem-112332.html

Catálogo
- Scento Perfume API: https://www.scento.com/developers/perfume-api · comparação de APIs (escrita pela Scento): https://www.scento.com/developers/perfume-apis-compared · termos: https://www.scento.com/terms-of-service#perfume-api
- Fragrantica — termos (a confirmar no original): https://www.fragrantica.com/terms-of-service.phtml
- Parfumo — pedido DMCA a um conjunto de dados: https://huggingface.co/datasets/FragDBnet/fragrance-database/discussions/2
- Fragella: https://api.fragella.com
- Open Beauty Facts (licença e dados): https://wiki.openfoodfacts.org/ODBL_License · https://wiki.openfoodfacts.org/API/OpenBeautyFacts

Meteorologia
- IPMA — aviso legal: https://www.ipma.pt/opencms/pt/siteinfo/index.html · exemplo de uso da API: https://github.com/JohnTrabusca/IPMA-API

Plataforma
- Supabase — preços oficiais: https://supabase.com/pricing
- Supabase — Cron e agendamento de Edge Functions: https://supabase.com/docs/guides/functions/schedule-functions · https://supabase.com/docs/guides/database/extensions/pgcron
- Vercel Hobby (uso pessoal não comercial): https://vercel.com/docs/plans/hobby
- WebKit — Web Push para apps no ecrã principal: https://webkit.org/?p=13878
- Preços dos modelos Claude: tabela da documentação da Anthropic (novembro de 2026)
