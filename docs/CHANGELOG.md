# CHANGELOG — EQUUS

> Histórico cronológico de desenvolvimento. Registrar: data, módulo, o quê, arquivos, decisões, pendências.

---

## 2026-12-02 — Pipeline de Backup Automático

**Módulos:** Infraestrutura / DevOps
**Status:** ✅ Operacional nos dois repos de prod

### Implementado
- **GitHub Actions cron diário (3h UTC):** pg_dump via Session Pooler Supabase → gzip → GPG AES-256 → Backblaze B2
- **Arquivo:** `.github/workflows/backup.yml` nos repos equus-ct e equus-ct-gt
- **Mantém 1 backup:** cada execução apaga o anterior (`backup-latest.dump.gz.gpg`)
- **7 GitHub Secrets** configurados por repo: `SUPABASE_DB_HOST`, `SUPABASE_DB_USER`, `SUPABASE_DB_PASSWORD`, `B2_KEY_ID`, `B2_APP_KEY`, `B2_BUCKET`, `BACKUP_PASSPHRASE`

### Decisões técnicas
- Session Pooler em vez de Direct Connection (host `db.<ref>` só tem IPv6, inacessível pelo GitHub Actions)
- SSL via `PGSSLMODE: require` env var (pg_dump v18 não aceita `--sslmode` como flag)
- GPG via `--passphrase-file` + `--pinentry-mode loopback` (evita problemas com caracteres especiais na senha)
- Runner efêmero: não limpar arquivos intermediários além do `/tmp/.gpg-pass`

### Arquivos criados
- `Equus-v2/.github/workflows/backup.yml`
- `Equus-v2-gt/.github/workflows/backup.yml`

---

## 2026-11-29 — Gestão de Usuários + Role Supervisor

**Módulos:** Configurações → Usuários
**Status:** ✅ Implementado em Equus-dev — ⏳ pendente propagação para prod

### Implementado
- **Seção Usuários em Configurações** (visível apenas para admin): lista todos os usuários (exceto owners) com nome, cargo e @username
- **Modal Adicionar usuário:** campos nome, username, senha, confirmar senha, cargo — validações completas, exibe código de recuperação após criação
- **Excluir usuário:** modal de confirmação com nome/cargo; botão desabilitado para o próprio admin logado e para o último admin restante
- **Novo cargo `supervisor`:** acesso a tudo exceto Financeiro e Proprietários; NAV filtrado; proteção de rota em `renderPage()`; mobile nav troca `financeiro` por `treinos`
- **`ROLES_PT`** atualizado com `supervisor: 'Supervisor'`

### Arquivos modificados
- `Equus-dev/app.js` — `ROLES_PT`, `shell()`, `renderPage()`, `pageSettings()`, `modalAddUser()`, `submitForm` case `add-user-form`, `handleAction` cases `addUser`/`deleteUser`/`confirmDeleteUser`

---



**Módulos:** Configurações → Aparência  
**Status:** ✅ Concluído em dev e prod (não publicado no Netlify)

### Implementado
- **Dark mode refatorado para grafite:** paleta escura removida do verde-escuro (`#0d1a14`) para grafite real (`--bg:#1a1a1c`, `--card:#2c2c2e`, `--border:#38383a`, `--ink:#f0f0f2`). Todos os ~40 overrides de elemento atualizados para cinza/grafite. Acento verde da marca (`#72c994`) preservado em ícones, tags e links.
- **Temas Âmbar e Terracota removidos:** `themeColors` agora tem apenas Verde (padrão) e Azul-ardósia. Blocos CSS `html.theme-amber` e `html.theme-terra` deletados. `applyTheme()` simplificado.
- **Sistema de dark mode + temas propagado para prod:** `Equus-v2/` e `Equus-v2-gt/` receberam o sistema completo de temas (variáveis CSS, seletores, dark block, JS, Aparência em Configurações) — que ainda não havia sido aplicado.

### Arquivos modificados
- `Equus-dev/app.js` — `themeColors` (apenas verde + blue), `applyTheme()` simplificado
- `Equus-dev/app.css` — dark mode refeito para grafite; `theme-amber` e `theme-terra` removidos
- `Equus-dev/sw.js` → `equus-dev-18`
- `Equus-v2/app.js` + `Equus-v2/app.css` + `Equus-v2/sw.js` → `equus-v2.11-prod`
- `Equus-v2-gt/app.js` + `Equus-v2-gt/app.css` + `Equus-v2-gt/sw.js` → `equus-v2.12-prod`

### Decisões
- Manter verde como cor de acento no dark mode (identidade da marca), fundo grafite neutro
- Apenas 2 opções de tema (verde e azul) — vermelho/laranja retirados a pedido do usuário

### Pendências
- Publicação no Netlify (aguardando crédito)

---

## 2026-11-26 — Importação ABCCC + Custo de Saúde + Edição de Cuidados

**Módulos:** Plantel, Saúde, Financeiro  
**Status:** ✅ Concluído em dev e prod (não publicado no Netlify — sem crédito)

### Implementado
- **Importação inteligente de registro genealógico (ABCCC):** upload de PDF digital (pdf.js via CDN) ou imagem/foto (tesseract.js via CDN). Parser `parseABCCC` extrai SBB, RP, sexo, pelagem, nascimento, pai (SBB do Pai → `nameBySbb`), mãe (SBB da Mãe → `nameBySbb`), nome (âncora `Nome do Animal … Data de Nascimento`). Reconstrução de linhas por coordenada Y (`transform[5]`) — crítico para PDFs digitais.
- **Custo de saúde na mensalidade:** campo `cost` em `modalHealth` com máscara `money-input`, checkbox "Lançar na mensalidade vigente" (`chargeOwner`). No submit: busca cobrança do mês vigente, insere linha com label `kind` ou adiciona nova cobrança se não existir.
- **Editar/excluir cuidado de saúde:** `modalHealth(aId, id)` com modo edição — pré-preenche campos, sincroniza cobrança (`stripFrom` + `affected` Map + `chargeLineId`).

### Arquivos modificados
- `Equus-dev/app.js` (+`IMP`, `loadScript`, `ensurePdfjs`, `ensureTesseract`, `impExtract`, `parseABCCC`, `impFindDup`, `impStepsBar`, `impUploadUI`, `impProcessingUI`, `impErrorUI`, `impResultUI`, `window.impHandleFile`, `modalImport`; `modalHealth` com edição; handler `health-form` com sync cobrança)
- `Equus-dev/app.css` (+`.imp-steps`, `.imp-drop`, `.imp-proc`, `.imp-spin`, `.imp-actions`, `.imp-step`, `.imp-raw`, `.import-banner`)
- `Equus-dev/sw.js` → versão `equus-dev-17`
- `Equus-v2/` e `Equus-v2-gt/` — mesmas alterações aplicadas (SW: v2.10-prod / v2.11-prod). Commitados, **não pushed**.

### Bugs corrigidos
- `impExtract` juntava tudo em uma linha: corrigido com reconstrução por Y-coordinate (grouping `Math.abs(y-cy)<=3`)
- Pai/mãe: nome no mesmo bloco que SBB. Corrigido com `nameBySbb` usando regex uppercase-run
- Nome do animal: na mesma linha que SBB. Corrigido com âncora `Nome do Animal … Data de Nascimento`

### Pendências
- Publicação no Netlify (aguardando crédito)

---

## 2026-11-25 — Símbolo, Mensalidade em R$, Agenda por Período/Tópico, Ícone Plantel

**Módulos:** Configurações (branding), Financeiro, Agenda, Dashboard, Navegação  
**Status:** ✅ Concluído e publicado em produção

### Implementado
- **Símbolo do Equus:** `horse-mark.png` (256×256 PNG com fundo transparente, ouro) substitui ícone SVG inline. Aparece na sidebar (`ICO.horse`), avatares de animais e PDFs.
- **Mensalidade em R$:** Modelo de dados migrado de `items:{training,boarding,...}` (objeto) para `items:[{label,amount}]` (array). Helper `itemList(c)` normaliza ambos. Máscara `money-input` (input text, formatação `R$ #.##0,00`). Rows dinâmicas via `expenseRowHTML`, `addExpenseRow`, `removeExpenseRow`. Date mask `date-input` (dd/mm/aaaa) com `isoToBR`/`brToISO`.
- **Agenda por período e tópico:** `daysSelect` (7/15/30/60/90/todas dias), `groupByTopic`, `TASK_TOPICS` com `taskTopic` (heurística por keyword). Aplicado em Dashboard e página Agenda.
- **Ícone Plantel:** `ICO.paw` substituído por path de cabeça de cavalo de perfil (escalado 1.5384× para caber no viewBox 24×24).

### Arquivos modificados
- `Equus-dev/app.js`, `app.css`, `sw.js` (equus-dev-15 → equus-dev-16)
- `Equus-dev/horse-mark.png` (novo arquivo — não cacheado em dev, cacheado em prod)
- Produção: mesmos arquivos + `horse-mark.png` copiado

---

## 2026-11-24 — PDF de Cobrança com Logo + Correção de Modais

**Módulos:** Financeiro, Configurações  
**Status:** ✅ Concluído e publicado em produção

### Implementado
- **PDF de cobrança:** `generateInvoicePDF(chargeId)` via jsPDF 2.5.2 (vendored `jspdf.umd.min.js`). Inclui logo do CT se configurado (PNG ou JPEG), cabeçalho, dados do proprietário/animal, tabela de itens, total, rodapé com PIX. Compartilhar (Web Share API) ou baixar.
- **Logo do CT:** Upload via `center-logo-input`, redimensionado com `resizeImage(file, 900, 'image/png')`, salvo em `D.settings.logo`. Aparece na sidebar e no PDF.
- **Correção modal:** `.modal-footer { flex-wrap: wrap }` + mobile `.btn { flex: 1 1 140px }`. Botão e-mail removido temporariamente.

### Arquivos adicionados
- `Equus-dev/jspdf.umd.min.js` (365730 bytes, vendored, não CDN)
- `Equus-v2/jspdf.umd.min.js`, `Equus-v2-gt/jspdf.umd.min.js`

---

## 2026-11-22 — Módulo de Competições Completo + Correções Auth/SW

**Módulos:** Competições, SW, Auth  
**Status:** ✅ Concluído e publicado

### Implementado
- Eventos, inscrições, resultados genéricos, despesas de prova
- Portal do proprietário: aba Provas (`pageClientAnimal`)
- Pontuação Freio de Ouro: `jAvg`, `calcFO`, `updateFOCalc`, `modalFOResult`, `renderFOResults`, `buildFOFromForm` (motor ABCCC 2027, 9 fases)

### Corrigido
- Remoção do header `Authorization: Bearer` (causava 401 com chave `sb_publishable`)
- SW: header `Cache-Control: no-store` no Netlify para `sw.js`
- Deleção de cobrança com limpeza de pagamentos vinculados

---

## 2026-11-18 — Lançamento Inicial (Alpha + GT)

**Status:** ✅ Publicado no Netlify

- Estrutura base: auth (PBKDF2), IndexedDB (dev) / Supabase (prod)
- Módulos: Dashboard, Plantel, Proprietários, Treinamentos, Reprodução, Saúde, Financeiro, Agenda, Configurações
- Portal do proprietário (role `owner`)
- Service worker cache-first com atualização forçada via postMessage

---

## Plano pendente — Freio de Ouro: Motor de Pontuação (ABCCC 2027)

**Status:** 🔵 Plano aprovado, implementação pendente  
**Arquivo de plano:** `.claude/plans/velvet-plotting-heron.md`

Motor completo com 9 fases, 3 jurados, cálculo em tempo real, `modalFOResult`, `renderFOResults`. Implementar em dev primeiro.
