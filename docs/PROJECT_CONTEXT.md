# PROJECT_CONTEXT — EQUUS

> Memória técnica e funcional. Leia este arquivo no início de cada sessão.  
> Mantido abaixo de 250 linhas. Atualizar após toda implementação relevante.

---

## A. Visão Geral

**Equus** é um app de gestão de centro de treinamento equestre. Público: treinadores, gestores e proprietários de cavalos no contexto da equitação crioula/ABCCC (Brasil). Proposta: organizar plantel, cobranças, saúde, treinamentos e competições em um único lugar, offline-first, sem custo de servidor.

**Funcionalidades principais:** Gestão de animais, proprietários, mensalidades (PDF), saúde/manejo, treinamentos, reprodução, agenda, competições (incluindo Freio de Ouro), portal do proprietário, importação de registro ABCCC.

---

## B. Arquitetura Técnica

**Stack:** Vanilla JS (IIFE, sem bundler), CSS customizado, HTML estático. Nenhum framework.

**Formato:** Single-page app em 4 arquivos: `app.js` (~680 linhas), `app.css`, `sw.js`, `index.html`.

**Ambientes:**

| Ambiente | Pasta | Banco | Repo Git | URL |
|----------|-------|-------|----------|-----|
| Dev | `Equus-dev/` | IndexedDB local | (sem git) | localhost:3456 |
| Alpha (CT) | `Equus-v2/` | Supabase Alpha | `equus-ct` | Netlify |
| GT (CT) | `Equus-v2-gt/` | Supabase GT | `equus-ct-gt` | Netlify |

**Diferença dev→prod:** `LOCAL_IDB` substituído por `SUPA` (cliente Supabase com `SUPA_URL` + `SUPA_KEY`), badge DEV removido, `init()` diferente. Todo código de feature é idêntico (a abstração `IDB` isola o backend).

**Service Worker:** Cache-first. Versão em `CACHE = 'equus-v2.X-prod'`. Bump forçar atualização no cliente. Netlify requer `Cache-Control: no-store` para `sw.js`.

**Versões SW atuais:**
- Dev: `equus-dev-17`
- Alpha: `equus-v2.10-prod`
- GT: `equus-v2.11-prod`

**Bibliotecas:**
- `jspdf.umd.min.js` (2.5.2) — vendored, cacheado no SW. `window.jspdf.jsPDF`
- `pdfjs-dist@3.11.174` — CDN, não cacheado. `window.pdfjsLib` (lazy, importação ABCCC)
- `tesseract.js@5` — CDN, não cacheado. `window.Tesseract` (lazy, OCR)

**Deploy:** Netlify auto-deploy em push para `main`. **Não fazer push sem autorização explícita.**

---

## C. Mapeamento do Código

### `app.js` (fonte de verdade em `Equus-dev/`)

| Seção | Linhas aprox. | O que faz |
|-------|--------------|-----------|
| IDB / SUPA | 1–18 | Abstração de banco (IndexedDB dev / Supabase prod) |
| Auth | 19–30 | PBKDF2, sessão em sessionStorage, roles |
| Utilitários | 31–46 | `esc`, `money`, `dateISO`, `isoToBR`, `brToISO`, `uid`, `resizeImage` |
| Tipos/Roles | 47–51 | `TYPES`, `ROLES_PT`, `ICO`, `ico()` |
| Estado | 52–55 | `S` (view state), `D` (data cache) |
| loadAll/cfg | 55–57 | Carrega todos os stores; `cfg()` retorna configurações do CT |
| Helpers | 58–71 | `owner`, `animal`, `charge`, `itemList`, `totalC`, `statusC`, etc. |
| UI Components | 72–83 | `toast`, `btn`, `modal`, `field`, `panel`, `kpi`, `pageHead` |
| Navegação | 84–98 | `NAV`, `shell()`, `clientShell()`, `render()`, `openDrawer()` |
| Dashboard | 99–118 | `pageDashboard()` com KPIs, agenda próxima, alertas |
| Plantel | 119–127 | `pageAnimals()`, `pageAnimalDetail()` (tabs: resumo, saúde, atividade, financeiro, reprodução, galeria, provas) |
| Proprietários | 128–134 | `pageOwners()`, `pageOwnerDetail()` |
| Treinamentos | 135–136 | `pageTraining()` |
| Reprodução | 137–141 | `pageBreeding()` |
| Saúde | 142–145 | `pageHealth()` |
| Financeiro | 146–150 | `pageFinance()` |
| Agenda | 151–152 | `pageAgenda()` com `groupByTopic`, `daysSelect` |
| Competições | 153–238 | `pageCompetitions()`, `pageEventDetail()`, `renderEventInscriptions()`, `renderEventResults()`, `renderFOResults()` |
| FO Motor | 89–94 | `jAvg`, `calcFO`, `buildFOFromForm`, `updateFOCalc` (ABCCC 2027, 9 fases) |
| Configurações | 424–432 | `pageSettings()` |
| Importação ABCCC | 434–448 | `impExtract`, `parseABCCC`, `impFindDup`, UI helpers, `window.impHandleFile`, `modalImport` |
| Modais | 449+ | `modalAnimal`, `modalOwner`, `modalCharge`, `modalHealth`, `modalFOResult`, etc. |
| handleAction | final | Dispatcher central de eventos `data-action` |
| submitForm | final | Handler central de forms |

### Outros arquivos
- `app.css` — Estilos. Seções marcadas: `COMPETITIONS`, `FREIO DE OURO`, `LOGO DO CENTRO`, `MENSALIDADE—DESPESAS`, `AGENDA—PERIODO E TOPICOS`, `IMPORTACAO INTELIGENTE`
- `sw.js` — Service worker cache-first
- `index.html` — Shell HTML mínimo, carrega `app.css` e `app.js`
- `horse-mark.png` — Logo dourado do Equus (256×256, fundo transparente)
- `jspdf.umd.min.js` — jsPDF vendored

---

## D. Banco de Dados

**Stores (IndexedDB dev / tabelas Supabase prod):**

| Store | Finalidade | Chave | Índices |
|-------|-----------|-------|---------|
| `users` | Usuários do sistema | `id` | `username` (único) |
| `settings` | Config do CT (key/value) | `key` | — |
| `owners` | Proprietários | `id` | `name` |
| `animals` | Animais do plantel | `id` | `ownerId`, `type` |
| `activities` | Treinamentos | `id` | `animalId`, `date` |
| `healthRecords` | Cuidados de saúde | `id` | `animalId` |
| `charges` | Mensalidades | `id` | `animalId`, `ownerId`, `dueDate` |
| `payments` | Pagamentos de mensalidade | `id` | `chargeId` |
| `tasks` | Agenda / tarefas | `id` | `date`, `animalId` |
| `notices` | Log de simulações de cobrança | `id` | — |
| `events` | Provas / competições | `id` | `date` |
| `inscriptions` | Inscrições em provas | `id` | `eventId`, `animalId` |
| `results` | Resultados de prova | `id` | `inscriptionId`, `eventId` |
| `eventExpenses` | Despesas de prova | `id` | `eventId` |

**Modelo de cobrança (`charges`):**
- `items` como array `[{label, amount}]` (formato atual)
- Backward-compatible com objeto `{training, boarding, feed, farrier, vet, extra}` via `itemList(c)`

**Supabase (prod):** RLS por usuário autenticado. Isolamento de dados por CT via auth. Tabela `health_records` → `healthRecords` via `_SMAP`. Chave `sb_publishable` (sem `Authorization: Bearer`).

---

## E. Módulos e Funcionalidades

| Módulo | Status | Funcionalidades | Limitações / Pendências |
|--------|--------|-----------------|------------------------|
| Dashboard | ✅ Estável | KPIs, próximos compromissos por tópico, alertas de saúde, vencimentos próximos | — |
| Plantel | ✅ Estável | CRUD animais, foto, medidas, reprodução, galeria, provas, importação ABCCC | — |
| Importação ABCCC | ✅ Estável | PDF digital (pdf.js) + OCR imagem (tesseract), `parseABCCC`, detecção de duplicidade | Requer internet na 1ª vez (CDN) |
| Proprietários | ✅ Estável | CRUD, consentimento WA/e-mail, acesso cliente (role owner) | — |
| Portal do proprietário | ✅ Estável | clientShell, fichas animais, mensalidades, provas | Limitado ao role `owner` |
| Treinamentos | ✅ Estável | Registro de atividades por animal | — |
| Reprodução | ✅ Estável | Éguas de cria, prenhez, parto | — |
| Saúde e manejo | ✅ Estável | CRUD cuidados, custo ao proprietário, lançar na mensalidade vigente, alertas sanitários | — |
| Financeiro | ✅ Estável | Mensalidades, pagamentos, PDF cobrança com logo, filtros | Envio de e-mail removido temporariamente |
| Agenda | ✅ Estável | Tarefas, agrupamento por tópico, seletor de período (7/15/30/60/90/todas) | — |
| Competições | ✅ Estável | Eventos, inscrições, resultados genéricos, despesas | — |
| Freio de Ouro (resultado) | ✅ Motor implementado | `calcFO`, `modalFOResult`, `renderFOResults` (9 fases ABCCC 2027) | **Plano aprovado mas não testado em UI** |
| Configurações | ✅ Estável | Logo CT, nome, PIX, templates WA/e-mail, backup JSON, usuários | Envio real requer integração externa |

---

## F. Decisões Técnicas e Regras Permanentes

**Fluxo de desenvolvimento obrigatório:**  
Dev (`Equus-dev/`) → testar → aprovar → propagar manualmente para `Equus-v2/` e `Equus-v2-gt/` → commit → push/deploy só com autorização.

**Código:**
- Estilo terse: funções em uma linha, sem comentários desnecessários
- Sem frameworks, sem build step
- Nunca reescrever arquivo inteiro — usar Edit com old_string/new_string exatos
- Sempre `node --check app.js` após edições em produção

**Branding:**
- Logo CT: PNG fundo transparente, `D.settings.logo`, aparece na sidebar + PDF
- Símbolo Equus: `horse-mark.png` (256×256 PNG dourado) em `ICO.horse`
- Ícone Plantel: path SVG cabeça de cavalo de perfil (`ICO.paw`) — viewBox 24×24, escalado

**Dinheiro:** sempre `money-input` class (input text, formata `R$ X,XX`). Nunca `type=number` para R$. Armazenar como float (centavos/100).

**Datas:** `date-input` class (dd/mm/aaaa mask). `isoToBR`/`brToISO` para conversão. Armazenar como ISO `YYYY-MM-DD`.

**Supabase grátis:** 2 projetos ativos por org. Para 3º projeto independente: nova conta Supabase em outro e-mail.

**jsPDF:** `window.jspdf.jsPDF` (não `window.jsPDF`). Sempre verificar `window.jspdf?.jsPDF` antes de usar.

**pdf.js / tesseract:** lazy-load via CDN. Nunca cachear no SW (mantém app leve/offline).

**SW bumping:** sempre incrementar CACHE string ao publicar features em prod. Prod: `equus-v2.X-prod`. Dev: `equus-dev-X`.

---

## G. Estado Atual do Desenvolvimento

**Data:** 2026-12-02
**Última tarefa:** Pipeline de backup diário (GitHub Actions → pg_dump → GPG AES-256 → Backblaze B2) — operacional em ambos os repos de prod.

**Estado dos repos:**
- `Equus-dev/` — fonte de verdade, sem git, SW `equus-dev-18`
- `Equus-v2/` (equus-ct) — sincronizado com origin/main ✅
- `Equus-v2-gt/` (equus-ct-gt) — sincronizado com origin/main ✅

**Funcionalidades implementadas em Equus-dev (pendentes de propagação para prod):**
- Gestão de usuários em Configurações (admin): adicionar e excluir usuários com modal
- Novo cargo `supervisor`: acesso total exceto Financeiro e Proprietários
- NAV e proteção de rotas já implementados para supervisor

**Infraestrutura de backup (prod):**
- `.github/workflows/backup.yml` nos dois repos — roda diariamente às 3h UTC
- Conexão via Session Pooler do Supabase (não direct connection — só tem IPv6)
- 7 GitHub Secrets necessários por repo: `SUPABASE_DB_HOST`, `SUPABASE_DB_USER`, `SUPABASE_DB_PASSWORD`, `B2_KEY_ID`, `B2_APP_KEY`, `B2_BUCKET`, `BACKUP_PASSPHRASE`
- Guia completo de reprodução para novos CTs na memória do Claude Code

**Plano pendente:** Freio de Ouro scoring UI — `modalFOResult`, `renderFOResults`, `submitForm` case `fo-result-form`. Implementar em dev, depois propagar. Plano aprovado em `.claude/plans/velvet-plotting-heron.md`.

**Riscos:**
- pdf.js / tesseract dependem de CDN na 1ª carga (importação ABCCC requer internet)
- Freio de Ouro: motor `calcFO` implementado mas UI não testada em browser
- Gestão de usuários e role supervisor: implementados em dev, ainda não propagados para prod
