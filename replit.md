# ExecutiveAI Pro - Plataforma SaaS de IA para Negócios

## 🎉 REPLIT SETUP - PROJECT IS READY!

**✅ Status:** This project is configured and running on Replit! (Updated: October 15, 2025 - Latest Import)

### What's Configured:
- ✅ PostgreSQL database created and migrations applied
- ✅ Node.js dependencies installed (598 packages)
- ✅ Dev server running on port 5000 with Vite HMR
- ✅ Deployment configured for VM (stateful server)
- ✅ Application fully functional in mock mode
- ✅ Frontend accessible via webview with dark theme
- ✅ UI consistency: All pages with matching dark header backgrounds
- ✅ .gitignore file created for proper version control

### Quick Start:
1. **Access the app:** Click the "Webview" tab to see the running application
2. **Login:** Default credentials are:
   - Email: `admin@empresa.com`
   - Password: `123456`
3. **Configure integrations (optional):** 
   - Go to `/configuracoes` to set up Supabase, Google Calendar, etc.
   - Go to `/faturamento` → Settings to configure Pluggy

### Development:
- **Workflow:** "Dev Server" is already running
- **Logs:** Check workflow logs for server output
- **Database:** PostgreSQL is available via `DATABASE_URL` environment variable

### Deployment:
- Click the **Deploy** button in Replit when ready
- Type: VM (stateful server)
- Build: `npm run build`
- Run: `npm start`

---

## 🚨 ECONOMIA DE CRÉDITOS - IMPORTAÇÃO EM 0 CRÉDITOS

### ⚡ INSTRUÇÕES PARA NOVA IMPORTAÇÃO (0 CRÉDITOS)

Quando importar este projeto do GitHub para um novo Replit:

#### **PASSO 1: Importar sem usar o Agent** ❌ NÃO clique em "Let Agent set this up"
1. Vá em: https://replit.com/import
2. Cole a URL do seu repositório GitHub
3. ⚠️ **IMPORTANTE:** Quando aparecer "Let Agent set this up" → **PULE/SKIP**
4. Clique em "Import without setup" ou "Skip Agent"

#### **PASSO 2: Criar Banco PostgreSQL (pela UI, não pelo Agent)**
1. Abra: Tools → Database
2. Clique: "Create PostgreSQL Database"
3. Aguarde criação (DATABASE_URL será criado automaticamente)

#### **PASSO 3: Executar 3 comandos no Shell**
```bash
# 1. Instalar dependências
npm install

# 2. Criar tabelas do banco
npm run db:push

# 3. Iniciar servidor
npm run dev
```

#### **PASSO 4: Configurar Credenciais (pela Interface Web)**
Configure diretamente na aplicação (SEM usar Replit Secrets):

1. **Pluggy (Faturamento)**: 
   - Acesse: `/faturamento` → Configurações
   - Cole: Client ID e Client Secret

2. **Supabase (Workspace)**: 
   - Acesse: `/configuracoes` 
   - Cole: URL e Anon Key

3. **Google Calendar** (opcional):
   - Acesse: `/configuracoes`
   - Configure OAuth

4. **N8N Webhook** (opcional):
   - Acesse: `/faturamento/anexos`
   - Configure webhook URL

#### **✅ PRONTO! 0 CRÉDITOS GASTOS!**

---

## 📚 DOCUMENTAÇÃO CONSOLIDADA

### 🚀 **COMEÇAR AQUI (Importação/Exportação - 0 Créditos)**

**Guias Práticos (Novos - October 15, 2025):**
- ⭐ **[README_IMPORTACAO.md](README_IMPORTACAO.md)** - Guia rápido (3 passos)
- ⭐ **[GUIA_ZERO_CREDITOS.md](GUIA_ZERO_CREDITOS.md)** - Guia completo e detalhado
- ⭐ **[COMANDOS_RAPIDOS.md](COMANDOS_RAPIDOS.md)** - Cola de comandos
- ⭐ **[RESUMO_VISUAL.md](RESUMO_VISUAL.md)** - Diagramas e fluxogramas
- 📋 **[INDICE_DOCUMENTACAO.md](INDICE_DOCUMENTACAO.md)** - Índice completo

**Script Automático:**
- ⚡ **[import-zero-creditos.sh](import-zero-creditos.sh)** - Importação em 1 comando

### 📦 **Arquivos Consolidados (70+ arquivos → 3 arquivos):**

- 📖 **[DOCS_EXPORTACAO_IMPORTACAO.md](DOCS_EXPORTACAO_IMPORTACAO.md)** (132KB)
  - TODOS os guias de exportação/importação em 0 créditos
  - 26 documentos consolidados
  - Checklists, comandos rápidos, economia de créditos

- 🔧 **[DOCS_TECNICAS_COMPLETAS.md](DOCS_TECNICAS_COMPLETAS.md)** (182KB)
  - TODA a documentação técnica da plataforma
  - 26 documentos técnicos consolidados
  - Arquitetura, setup, troubleshooting, Pluggy, Supabase

- 📜 **[DOCS_LEGACY_BANCO.md](DOCS_LEGACY_BANCO.md)** (123KB)
  - Versões antigas da documentação (referência histórica)
  - 18 documentos legacy consolidados

**💡 Use Ctrl+F para buscar nos arquivos consolidados!**

### ⚡ Scripts Automatizados:

```bash
# Setup completo automatizado (após importar)
bash setup-importacao-zero-creditos.sh
```

### 💡 Por que estava gastando créditos?

**❌ ANTES (1000-2000 créditos):**
1. Importar do GitHub
2. **Clicar em "Let Agent set this up"** ← AQUI GASTA!
3. Agent configura tudo
4. 💸 Resultado: 1000-2000 créditos

**✅ AGORA (0 créditos):**
1. Importar do GitHub
2. **PULAR o Agent** (Skip)
3. Executar 3 comandos
4. 🎉 Resultado: 0 créditos!

---

## 📦 COMO EXPORTAR ESTA PLATAFORMA (0 Créditos)

### 1. Salvar Credenciais Manualmente (5 minutos)

**Não use o Agent! Faça você mesmo:**

1. **Pluggy**: Acesse `/faturamento` → Configurações → Copie Client ID e Secret → Salve em arquivo local
2. **Supabase**: Acesse `/configuracoes` → Copie URL e Anon Key → Salve em arquivo local
3. **Google Calendar**: Acesse `/configuracoes` → Copie credenciais → Salve em arquivo local
4. **N8N**: Acesse `/faturamento/anexos` → Copie webhook URL → Salve em arquivo local

### 2. Backup do Banco PostgreSQL (OBRIGATÓRIO se tem dados)

```bash
# Execute no Shell do Replit
pg_dump $DATABASE_URL > backup_postgres.sql

# Depois baixe o arquivo via Files
```

### 3. Backup do Estado das Automações (OBRIGATÓRIO se usa automações)

```bash
# Copie o conteúdo do arquivo
cat data/automation-state.json

# Salve em arquivo local: automation-state-backup.json
```

### 4. Exportar Código (1 minuto)

1. Clique nos 3 pontos (...) no canto superior direito
2. "Download as zip"
3. Pronto!

### 5. Push para GitHub (Melhor opção)

```bash
git add .
git commit -m "backup: preparação para exportação"
git push
```

**Vantagem:** Na próxima importação, basta importar do GitHub novamente!

---

## ✅ STATUS DO PROJETO

**✨ Plataforma 100% Funcional - Pronta para Exportação - October 15, 2025 ✨**

### Latest Update - October 15, 2025 21:26 (GitHub Import Configured)

**✅ GITHUB IMPORT SETUP COMPLETO:**
- ✅ Projeto importado do GitHub com código fonte completo (src/, server/, shared/)
- ✅ PostgreSQL database provisionado e configurado
- ✅ NPM dependencies instaladas (598 packages)
- ✅ Database schema criado com sucesso (10 tables via Drizzle ORM)
- ✅ .gitignore file criado para version control adequado
- ✅ Workflow "Dev Server" configurado e rodando na porta 5000
- ✅ Deployment configurado (VM target, npm run build, npm start)
- ✅ Vite HMR funcionando com allowedHosts: true para Replit proxy
- ✅ Aplicação totalmente funcional em mock mode (Supabase opcional)
- ✅ Dashboard executivo carregando com tema dark premium
- ✅ Todos os componentes e rotas funcionando corretamente
- ✅ Cores de UI consistentes: Workspace e Gestão Financeira agora com fundos escuros corretos
- ✅ Ícone Wallet restaurado na página de Gestão Financeira
- ✅ Botão "Conectar Novo Banco" centralizado com espaçamento otimizado
- ✅ **PRONTO PARA USO E EXPORTAÇÃO**

### Previous Update - October 15, 2025 20:10 (Header Fixo Escuro)

**✅ CORREÇÃO DE UI - HEADER SEMPRE ESCURO:**
- ✅ Header fixado com fundo escuro (#0A0A0A) independente do tema
- ✅ Logo NEXUS agora sempre visível em ambos os temas (claro/escuro)
- ✅ Textos de navegação sempre claros para contraste perfeito
- ✅ Resto da aplicação continua respondendo normalmente ao tema escolhido
- 📝 Alteração em: `src/components/HeaderNavigation.tsx`

### Previous Update - October 15, 2025 16:20 (Consolidação Completa!)

**✅ CONSOLIDAÇÃO DE ARQUIVOS CONCLUÍDA:**
- 📦 **11 diretórios git** (88MB) → `GIT_HISTORY_CONSOLIDATED.md`
- 📜 **18 scripts** espalhados → `SCRIPTS_CONSOLIDADOS.md`
- 🗑️ **14MB attached_assets** duplicados → documentado para remoção
- 💾 **Total liberável:** ~102MB (comando único em `ARQUIVOS_PARA_DELETAR.txt`)
- ✅ **100% das informações preservadas** em 3 documentos consolidados

**⚠️ IMPORTANTE - SEGURANÇA GIT:**
- ✅ .gitignore atualizado para proteger arquivos sensíveis (credentials.json, automation_state.json)
- ⚠️ Repositório git local tem problemas (index.lock) - NÃO tente corrigir sem orientação
- ⚠️ Se precisar usar git/GitHub: primeiro delete a pasta `.git` e inicialize um novo repositório
- ✅ Aplicação 100% funcional independente do estado do git

**Setup Completed:**
- ✅ GitHub repository imported with complete source code (src/, server/, shared/)
- ✅ PostgreSQL database provisioned and configured
- ✅ NPM dependencies installed (598 packages in 36s)
- ✅ Database schema created successfully (10 tables via Drizzle ORM)
- ✅ .gitignore file created for proper version control
- ✅ Workflow "Dev Server" configured and running on port 5000
- ✅ Deployment configured (VM target, npm run build, npm start)
- ✅ Vite HMR working with allowedHosts: true for Replit proxy
- ✅ Application fully functional in mock mode (Supabase optional)
- ✅ Dashboard executivo loading with premium dark theme
- ✅ All components and routes working correctly
- ✅ Security: AES-256-GCM encryption for credentials (production-ready)
- ✅ **READY FOR USE AND EXPORT**

### Previous Update - October 15, 2025 (GitHub Import Successfully Configured)

**Infrastructure:**
- ✅ NPM dependencies installed (599 packages)
- ✅ PostgreSQL database configured (DATABASE_URL available)
- ✅ Database schema created (10 tables via Drizzle ORM)
- ✅ Drizzle config file working correctly
- ✅ Workflow "Dev Server" configured and running on port 5000
- ✅ Deployment configured (VM target, npm build, npm start)
- ✅ Vite configured with allowedHosts: true for Replit proxy
- ✅ Application fully functional in mock mode
- ✅ Server running on port 5000 with Express + Vite middleware
- ✅ All server/ and shared/ directories present and functional

**Dual-Write Implementation (NEW):**
- ✅ Upload endpoints now save to BOTH PostgreSQL local AND Supabase
- ✅ `/api/attachments/upload` → Saves to local files + Supabase files table
- ✅ `/api/files/manual` → Saves manual entries to both databases
- ✅ Graceful error handling - continues even if Supabase fails
- ✅ Attachments page combines both data sources (local + cloud)

**Application Status:**
- ✅ Running in mock mode (Supabase optional)
- ✅ All navigation routes working
- ✅ Vite HMR connected and working
- ✅ Dashboard executivo carregando com tema dark premium
- ✅ Todos os componentes funcionais
- ✅ Health check endpoint responding
- ✅ Ready for production deployment
- ✅ **Dual-write architecture active** - uploads save to PostgreSQL + Supabase
- ✅ **PRONTA PARA EXPORTAÇÃO**

**Critical Fix Applied - October 15, 2025 (Latest Import):**
- ✅ Fixed crypto.randomUUID() module initialization issue in shared/db-schema.ts:
  - Changed from `$defaultFn(() => randomUUID())` to `.default(sql\`gen_random_uuid()\`)`
  - The $defaultFn was executing during module load, causing server hang
  - Now uses SQL-level UUID generation which executes at insert time
  - Server now starts successfully within 2-3 seconds
- ✅ PostgreSQL database already provisioned (DATABASE_URL configured)
- ✅ Database schema pushed successfully with gen_random_uuid() defaults
- ✅ .gitignore file created for proper version control
- ✅ Workflow "Dev Server" configured and running on port 5000
- ✅ Deployment configuration set (VM, npm build, npm start)

**Previous Fixes - October 14, 2025:**
- ✅ Created missing `shared/db-schema.ts` with complete Drizzle schema
- ✅ Fixed `vite.config.ts` to include `allowedHosts: true` (critical for Replit proxy)
- ✅ All 10 database tables created successfully
- ✅ Server running with Express + Vite integration
- ✅ Frontend React dashboard loading correctly
- ✅ Google Calendar credentials persistence fixed
- ✅ Calendar events loading fixed

---

## 🎯 ESTRUTURA DO PROJETO

Este projeto contém **DUAS plataformas integradas**:

### 1️⃣ **ExecutiveAI Pro** (CRM/Gestão)
- **Dashboard Executivo** - Análise de negócios e clientes
- **Google Calendar** - Sincronização de eventos e reuniões
- **Workspace** - Editor estilo Notion (páginas, databases, Kanban)
- **Autenticação JWT** - Sistema multi-tenant
- **Banco de dados**: Supabase (PostgreSQL)

### 2️⃣ **Plataforma de Faturamento** (Pluggy)
- **Conexão Bancária** - Via Pluggy.ai (Open Banking)
- **Dashboard Financeiro** - Transações e faturas de cartão
- **Análise de Gastos** - Projeções e insights
- **Upload de Anexos** - Recibos e notas fiscais (com dual-write)
- **Banco de dados**: PostgreSQL local (Replit) + Supabase (cloud)

---

## 💾 DUAL-WRITE ARCHITECTURE (Upload de Anexos)

**Sistema de Redundância:** Arquivos salvos em DOIS bancos de dados simultaneamente

### Como Funciona:
1. **Upload de arquivo** (`/api/attachments/upload`) ou **entrada manual** (`/api/files/manual`)
2. ✅ Salva no PostgreSQL local (Replit) → tabela `files` e `attachments`
3. ✅ Salva no Supabase (cloud) → tabela `files` (se configurado)
4. 🔄 Página de anexos combina ambas as fontes

### Vantagens:
- ✅ **Redundância de dados** - arquivos em 2 lugares
- ✅ **Funciona offline** - se Supabase cair, usa PostgreSQL local
- ✅ **Sincronização automática** - novos uploads aparecem em ambos
- ✅ **Graceful degradation** - funciona mesmo sem Supabase configurado

### Endpoints Afetados:
- `POST /api/attachments/upload` → Dual-write ativo
- `POST /api/files/manual` → Dual-write ativo
- `GET /api/supabase/files` → Busca do Supabase
- `GET /api/files` → Busca do PostgreSQL local

---

## 🗄️ BANCOS DE DADOS

### PostgreSQL Local (Replit)
**Usado para:** Plataforma de Faturamento (Pluggy)

**Tabelas (10):**
1. `pluggy_items` - Conexões bancárias
2. `pluggy_config` - Configurações Pluggy
3. `cached_transactions` - Transações
4. `cached_invoices` - Faturas
5. `cache_metadata` - Metadados de sync
6. `attachments` - Anexos/recibos
7. `files` - Arquivos processados
8. `transaction_attachments` - Relações
9. `supabase_config` - Config Supabase
10. `n8n_config` - Config webhook

### Supabase (PostgreSQL Externo)
**Usado para:** Workspace, CRM, Clientes

**Tabelas (3):**
1. `workspace_pages` - Páginas estilo Notion
2. `workspace_databases` - Databases personalizadas
3. `workspace_boards` - Quadros Kanban

---

## ⚡ Quick Start (Primeira Vez)

### 1. Instalar Dependências
```bash
npm install
```

### 2. Criar Tabelas do Banco
```bash
npm run db:push
```

### 3. Iniciar Aplicação
```bash
npm run dev
```

**Acesse:** https://your-repl-url.replit.dev

### 4. Configurar Credenciais (via Interface)
- **Pluggy**: `/faturamento` → Configurações
- **Supabase**: `/configuracoes`
- **Google Calendar**: `/configuracoes`

---

## 📁 Estrutura de Arquivos

```
projeto/
├── src/                     # Frontend React
│   ├── components/          # Componentes
│   ├── pages/              # Páginas
│   └── lib/                # Utilidades
│
├── server/                  # Backend Express
│   ├── index.ts            # Servidor principal
│   ├── routes/             # Rotas API
│   └── lib/                # Serviços
│
├── shared/                  # Código compartilhado
│   └── db-schema.ts        # Schema Drizzle
│
├── package.json            # Dependências
├── vite.config.ts          # Config Vite
├── drizzle.config.ts       # Config Drizzle
└── start.sh               # Script de inicialização
```

---

## 🚀 Deploy (Produção)

**Configuração:**
- Tipo: VM (servidor sempre ativo)
- Build: `npm run build`
- Run: `npm start`

Clique em **Deploy** no Replit para publicar.

---

## 💡 Troubleshooting

### Problema: "DATABASE_URL not found"
**Solução:**
```bash
# Criar banco via UI: Tools → Database → Create PostgreSQL Database
# Depois rodar: npm run db:push
```

### Problema: Supabase não configurado
**Solução:**
- Acesse `/configuracoes`
- Configure URL e Anon Key
- Ou continue usando mock mode

### Problema: Credenciais Pluggy inválidas
**Solução:**
1. Obtenha credenciais em: https://dashboard.pluggy.ai/
2. Configure em: `/faturamento` → Configurações
3. Teste a conexão

### Problema: Workspace vazio
**Solução:**
```bash
# Executar setup do Supabase
node setup-replit-import.mjs
```

---

## 🔗 Links Úteis

- **Pluggy Dashboard**: https://dashboard.pluggy.ai/
- **Supabase Dashboard**: https://app.supabase.com/
- **Documentação Pluggy**: https://docs.pluggy.ai/

---

## 📚 Documentação Adicional

### Para Economia de Créditos:
- **ECONOMIA_CREDITOS_MASTER.md** - Índice master
- **GUIA_EXPORTACAO_ZERO_CREDITOS.md** - Guia completo exportação/importação
- **CHECKLIST_IMPORTACAO_ZERO_CREDITOS.md** - Checklist de validação
- **setup-import-zero-credits.sh** - Script automatizado
- **validar-setup.sh** - Script de validação

### Para Features:
- **GARANTIA_FATURAS_COMPLETAS.md** - Sistema de faturas
- **TROUBLESHOOTING_FATURAS.md** - Diagnóstico de problemas
- **ARQUITETURA_E_AUTOMACOES.md** - Arquitetura da plataforma

---

**Última atualização:** October 14, 2025  
**Versão:** 4.0.0 - Setup Otimizado Zero Créditos  
**Status:** ✅ Totalmente configurado e funcional
