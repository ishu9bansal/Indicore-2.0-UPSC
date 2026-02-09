# 🔍 Indicore 2.0 - Repository Audit Report

**Date:** February 9, 2026  
**Version:** 2.0  
**Auditor:** GitHub Copilot Agent  
**Purpose:** Technical audit to identify core production code, legacy/experimental code, and repository cleanup opportunities

---

## 📊 Executive Summary

This Next.js-based UPSC exam preparation platform contains **active production code** mixed with **abandoned implementations** and **experimental assets**. The repository shows signs of architectural evolution from Express.js to Next.js API routes, creating duplicate code structures.

**Key Findings:**
- ✅ **Core System:** Next.js 14 with App Router + Pages Router (hybrid)
- ⚠️ **Dead Code:** Entire `backend/` folder (8 files) - Express.js server never used
- ⚠️ **Legacy Assets:** `legacy codebase/` folder - static HTML prototype
- ⚠️ **Test Assets:** Multiple testing PDFs/images in root directory
- 🔧 **96 Active API Endpoints** across 29 API route directories
- 📦 **1 Unused Dependency:** `jspdf` package not imported anywhere

---

## 🔍 STEP 1 — Project Entry Points

### Main Application Entry Points

#### **Frontend Entry Points**

**App Router (Next.js 14 - Primary UI):**
- **Root Layout:** `app/layout.js` - Global layout with PostHog, auth providers
- **Home Page:** `app/page.js` - Landing page with feature showcase
- **Feature Pages:**
  - `app/chat/page.js` - AI chat interface
  - `app/mock-tests/page.js` - Mock test suite
  - `app/interview-prep/page.js` - Interview preparation
  - `app/essay-builder/page.js` - Essay writing tool
  - `app/pyq-archive/page.js` - Previous year questions
  - `app/profile/page.js` - User profile
  - `app/login/page.js` - Authentication page
  - 15+ additional feature pages

**Pages Router (Legacy UI - Partially Active):**
- `pages/_app.js` - Global app wrapper
- `pages/_document.js` - HTML document structure
- `pages/dashboard.js` - Admin/user dashboard
- `pages/admin.js` - Admin panel
- `pages/analytics.js` - Analytics dashboard
- `pages/analytics-visitors.js` - Visitor tracking
- `pages/view-users.js` - User management
- `pages/settings.js` - Settings page

#### **Backend Entry Points**

**API Routes (Primary Backend - 96 active endpoints):**

| Directory | Count | Purpose |
|-----------|-------|---------|
| `pages/api/ai/` | 11 | AI chat, embeddings, streaming |
| `pages/api/user/` | 10 | User management, preferences, profiles |
| `pages/api/pyq/` | 11 | PYQ search, analysis, ingestion |
| `pages/api/mock-tests/` | 6 | Test generation, evaluation, results |
| `pages/api/interview/` | 5 | Interview prep, DAF analysis, questions |
| `pages/api/essay/` | 4 | Essay generation, evaluation |
| `pages/api/analytics/` | 4 | User analytics, performance tracking |
| `pages/api/auth/` | 3 | NextAuth.js authentication |
| `pages/api/flashcards/` | 3 | Flashcard CRUD operations |
| `pages/api/current-affairs/` | 3 | News, digest generation |
| `pages/api/chat/` | 2 | Chat management, messages |
| `pages/api/personalization/` | 2 | Preference management |
| `pages/api/recommendations/` | 2 | Smart recommendations |
| `pages/api/study-plan/` | 2 | Study plan generation |
| **+ 15 other directories** | 28+ | Various features |

### Startup Scripts

**package.json scripts:**
```json
{
  "dev": "next dev",                    // Development server - PRIMARY
  "build": "next build",                // Production build - PRIMARY
  "start": "next start",                // Production server - PRIMARY
  "test": "jest --watch",               // Testing
  "test:ci": "jest --ci",               // CI testing
  "ingest:pyq": "...",                  // Data ingestion (admin)
  "scrape:upsc": "...",                 // Web scraping (admin)
  "essay:generate": "...",              // Batch essay generation (admin)
  "postinstall": "node scripts/fix-canvas-dep.cjs"  // Build fix
}
```

### Framework Indicators

**Primary Stack:**
- **Next.js 14.0.0** - Full-stack React framework
- **React 18.2.0** - UI library
- **MongoDB + Mongoose** - Database (13 models)
- **NextAuth.js 4.24.0** - Authentication
- **OpenAI API** - AI/LLM integration
- **Azure Cognitive Services** - Speech + Translation
- **Tailwind CSS** - Styling

**Deployment:**
- **Vercel** - Hosting platform (vercel.json present)
- **Environment:** Node.js serverless functions

### Architecture Pattern

**Hybrid Next.js Architecture:**
- **App Router** (`app/`) - Modern Next.js 14 features, newer UI pages
- **Pages Router** (`pages/`) - Legacy pages + all API routes
- **Serverless Functions** - All `pages/api/*` routes deployed as serverless functions

---

## 🧱 STEP 2 — Core Runtime Code

### ✅ Likely Core Production Code

#### **Frontend Components** (`components/`)
- **Path:** `/components/`
- **Purpose:** React UI components for all features
- **Why Active:** Imported across all pages in `app/` and `pages/`
- **File Count:** 48+ components including:
  - `ChatInterface.js` - Main chat UI (52KB)
  - `DAFUploadModal.js` - Interview prep upload
  - `PersonalizedDashboard.js` - User dashboard
  - `VoiceDialog.js` - Speech interface
  - `MockEvaluation.js` - Test evaluation UI
  - Subdirectories: `chat/`, `layout/`, `settings/`, `ui/`

#### **API Layer** (`pages/api/`)
- **Path:** `/pages/api/`
- **Purpose:** Backend API endpoints (RESTful + SSE streaming)
- **Why Active:** 
  - Called by frontend via fetch/axios
  - Referenced in vercel.json rewrites
  - Contains all business logic
- **Key Endpoints:**
  - `ai/chat.js` - AI chat streaming
  - `ai/embeddings.js` - Memory embeddings
  - `user/profile.js` - User management
  - `mock-tests/generate.js` - Test generation
  - `interview/daf-question.js` - Interview questions
  - `pyq/search.js` - Question search

#### **Business Logic** (`lib/`)
- **Path:** `/lib/`
- **Purpose:** Reusable services and utilities
- **Why Active:** Imported heavily by API routes and components
- **File Count:** 50+ services including:
  - `ai-providers.js` (15KB) - OpenAI integration
  - `pyqService.js` (59KB) - PYQ search & analysis
  - `personalizationHelpers.js` (52KB) - User personalization
  - `memoryService.js` - Smart memory system
  - `speechService.js` - Azure Speech SDK
  - `contextual-layer.js` (27KB) - Context management
  - `mongodb.js` - Database connection

#### **Data Models** (`models/`)
- **Path:** `/models/`
- **Purpose:** Mongoose schemas for MongoDB
- **Why Active:** Imported in all API routes
- **Models (13 total):**
  - `User.js` - User accounts + preferences
  - `Chat.js` - Chat sessions
  - `MockTest.js` / `MockTestResult.js` - Testing system
  - `PYQ.js` - Previous year questions
  - `Essay.js` - Essay storage
  - `InterviewSession.js` - Interview prep
  - `Recommendation.js` - Smart recommendations
  - `StudySession.js` - Study tracking
  - `UserInteraction.js` - Analytics
  - `FormulaSheet.js`, `FactUnit.js`, `CurrentAffairsDigest.js`, `Visitor.js`

#### **Admin Scripts** (`scripts/`)
- **Path:** `/scripts/`
- **Purpose:** Data ingestion, batch processing, maintenance
- **Why Active:** Referenced in package.json scripts
- **File Count:** 30 scripts
- **Key Scripts:**
  - `pyq-ingest-all-pscs.js` - Ingest PYQ database
  - `upsc-pyq-scraper.js` - Web scraping
  - `generate-all-essays.js` - Batch essay generation
  - `organize-existing-pyqs.js` - Data organization
  - `fix-canvas-dep.cjs` - Build fix (postinstall hook)
- **Test Scripts (7 files):**
  - `test-*.js` files - Development testing utilities

#### **Configuration Files**
- **Path:** Root directory
- **Purpose:** Build configuration, linting, type checking
- **Why Active:** Used during development and build
- **Files:**
  - `next.config.cjs` - Next.js configuration (167 lines)
  - `tsconfig.json` - TypeScript configuration
  - `tailwind.config.cjs` - Tailwind CSS config
  - `package.json` - Dependencies + scripts
  - `.eslintrc.js` - Linting rules
  - `jest.config.mjs` - Test configuration

#### **Static Assets** (`public/`)
- **Path:** `/public/`
- **Purpose:** Images, fonts, static files served at runtime
- **Why Active:** Referenced in components and pages

#### **App Router Pages** (`app/`)
- **Path:** `/app/`
- **Purpose:** Next.js 14 App Router pages (modern UI)
- **Why Active:** Primary user-facing UI
- **File Count:** 20+ feature directories
- **Structure:**
  - `layout.js` - Root layout
  - `page.js` - Home page
  - Feature directories: `chat/`, `mock-tests/`, `interview-prep/`, etc.

---

## 🧪 STEP 3 — Experimental / Draft / Legacy Code

### ⚠️ Likely Legacy / Experimental / Abandoned Code

#### **🔴 CRITICAL: Dead Backend Implementation**

**Path:** `/backend/`

**Why It's Non-Core:**
- **Complete Express.js server** that is **NEVER IMPORTED** anywhere
- `backend/server.js` - Minimal 8-line Express app with single `/health` endpoint
- Zero references in `package.json` scripts
- Zero imports from `pages/`, `app/`, `components/`, or `lib/`
- Completely superseded by Next.js API routes

**Contents:**
```
backend/
├── server.js          ❌ Express app (8 lines, unused)
├── api/               ❌ 5 dummy endpoints (ping, echo, chat, chats, auth)
├── middleware/        ❌ authMiddleware.js (unused)
├── models/            ❌ DUPLICATE User.js & Chat.js (use /models/ instead)
└── utils/             ❌ DUPLICATE generateChatName.js, store.js
```

**Evidence:**
```bash
# No imports found:
$ grep -r "backend/" pages/ app/ components/ lib/
# (no results)

# backend/server.js content:
const express = require('express');
const app = express();
app.get('/health', (req, res) => res.send('ok'));
module.exports = app;
```

**Status:** ❌ **100% Disconnected from Runtime** - Safe to archive/delete

---

#### **🔴 Legacy Static Prototype**

**Path:** `/legacy codebase/`

**Why It's Non-Core:**
- Static HTML prototype (index.html + style.css)
- Not integrated with Next.js build
- Never referenced in modern codebase
- Appears to be pre-Next.js MVP

**Contents:**
- `index.html` (84KB) - Static landing page
- `style.css` (22KB) - CSS styles

**Status:** ❌ **Completely Disconnected** - Historical artifact

---

#### **⚠️ Test/Development Scripts in Production Dependencies**

**Path:** `/scripts/test-*.js` (7 files)

**Why Likely Non-Essential:**
- Prefixed with `test-` but in production folder
- Not referenced in package.json scripts
- Appear to be ad-hoc testing utilities

**Files:**
- `test-classification.js`
- `test-exam-detection.js`
- `test-flashcard-api.js`
- `test-llm-normalization.js`
- `test-local-api.js`
- `test-pdf-lib.js`
- `test-vocab-api.js`

**Status:** ⚠️ **Development-only** - Should be in separate `/dev-tools/` or `/tests/`

---

#### **Duplicate Model Definitions**

**Issue:** Same models exist in two locations

| Model | Active Location | Duplicate Location |
|-------|----------------|-------------------|
| User.js | `/models/User.js` (13KB) ✅ | `/backend/models/User.js` (979 bytes) ❌ |
| Chat.js | `/models/Chat.js` (2KB) ✅ | `/backend/models/Chat.js` (1.2KB) ❌ |

**Evidence:**
- API routes import from `/models/`, never `/backend/models/`
- Backend versions are simplified/older
- Causes confusion about source of truth

**Status:** ❌ **Duplicates** - Remove `/backend/models/`

---

#### **Duplicate Utility Functions**

**Issue:** Same utilities in two locations

| Utility | Active | Duplicate |
|---------|--------|-----------|
| generateChatName | `/lib/generateChatName.js` ✅ | `/backend/utils/generateChatName.js` ❌ |

**Status:** ❌ **Duplicate** - Remove backend version

---

## 📄 STEP 4 — Non-Code & Reference Material

### 📚 Reference / Non-Executable Assets

#### **Testing Documents in Root**

These files appear to be test data or documentation, not part of deployed system:

| File | Type | Size | Purpose |
|------|------|------|---------|
| `Sample DAF for Testing.pdf` | PDF | N/A | Test data for DAF upload feature |
| `testing DAF.docx` | Word Doc | N/A | Test data for DAF parsing |
| `module5 notes for testing.pdf` | PDF | N/A | Test study material |
| `module_4 (1).pdf` | PDF | N/A | Test study material |
| `Image testing.png` | Image | N/A | Test image upload |
| `Image testing 2.png` | Image | N/A | Test image upload |
| `Testing Document 1.0.txt` | Text | N/A | Test notes/documentation |

**Why Not Part of Runtime:**
- Located in project root (not in `/public/` or `/assets/`)
- Named with "testing" prefix
- Not referenced in any code files
- Too specific to be production content

**Recommendation:** Move to `/test-data/` or `/docs/samples/`

---

#### **Design Assets in Root**

| File | Type | Purpose |
|------|------|---------|
| `Indicore Logo.png` | Image | Logo file (should be in `/public/`) |
| `ARCHITECTURE_DIAGRAM.svg` | SVG | Documentation diagram |

**Status:** Should move logo to `/public/`, keep diagram in `/docs/`

---

#### **Documentation Files**

| File | Location | Status |
|------|----------|--------|
| `README.md` | Root | ✅ Active - primary documentation |
| `AIVideoInterviewPlan.md` | Root | ⚠️ Feature planning doc |
| `docs/architecture.md` | `/docs/` | ✅ Technical architecture |
| `docs/features-guide.md` | `/docs/` | ✅ Feature documentation |
| `diagnosis_output.txt` | Root | ⚠️ Debug output - should delete |

**Recommendation:**
- Move `AIVideoInterviewPlan.md` to `/docs/roadmap/`
- Delete `diagnosis_output.txt` (debug artifact)

---

#### **Configuration Templates**

| File | Purpose |
|------|---------|
| `.env.example` | ✅ Template for environment variables |
| `vercel.json` | ✅ Deployment configuration |
| `.gitignore` | ✅ Git exclusions |

**Status:** All active and necessary

---

## 📦 STEP 5 — Dependency Analysis

### Dependencies Overview

**Total Dependencies:** 41 production + 8 dev dependencies

### 🧩 Possibly Unused or Suspicious Dependencies

#### **1. jspdf (v2.5.1) - UNUSED** ❌

**Issue:** Not imported anywhere in active codebase

**Evidence:**
```bash
$ grep -r "jspdf" pages/ app/ components/ lib/ scripts/
# No results in source code
# Only appears in build artifacts (tsconfig.tsbuildinfo)
```

**Functionality:** PDF generation from client-side

**Why Unused:**
- Already using `puppeteer` + `puppeteer-core` for PDF generation
- No imports found in any source files

**Recommendation:** ❌ **Remove** - Saves bundle size

---

#### **2. pdfjs-dist (v3.11.174) - Potentially Misplaced** ⚠️

**Usage:** Only in scripts and test files, not in runtime code

**Recommendation:** Move to `devDependencies` if only used for development

---

#### **3. pdf-parse (v1.1.1) - Potentially Misplaced** ⚠️

**Usage:** Similar to pdfjs-dist - scripting/testing only

**Recommendation:** Move to `devDependencies`

---

#### **4. Puppeteer Version Mismatch** ⚠️

**Issue:** 
- `puppeteer: ^24.30.0`
- `puppeteer-core: ^24.33.0`

**Concern:** Different versions of related packages may cause issues

**Recommendation:** Align versions to same version (24.33.0)

---

### Dependencies with Confirmed Usage ✅

These are actively used in the codebase:

| Dependency | Used In | Purpose |
|-----------|---------|---------|
| `socket.io` / `socket.io-client` | `lib/websocket.js`, `useWebSocket.js` | Real-time chat |
| `ioredis` | `lib/redisClient.js`, `lib/cacheLayer.js` | Redis caching |
| `puppeteer-core` + `@sparticuz/chromium` | `export-pdf.js` | PDF generation (production) |
| `formidable` | API routes (upload, extract-daf, daf-question) | File uploads |
| `mammoth` | `extract-daf.js` | Word doc parsing |
| `tesseract.js` | `ChatInput.js` | OCR for images |
| `mermaid` | `MermaidRenderer.js` | Diagram rendering |
| `openai` | `lib/ai-providers.js` | ChatGPT integration |
| `axios` | Multiple API calls | HTTP client |
| `cheerio` | Scraping scripts | HTML parsing |
| `mongodb` + `mongoose` | `lib/mongodb.js`, all models | Database |
| `next-auth` | Authentication system | OAuth + sessions |
| `bcryptjs` | User model | Password hashing |

---

### Abandoned Framework Indicators

**None found** - No evidence of:
- Multiple competing ORMs
- Unused frontend frameworks
- Old state management libraries
- Deprecated authentication systems

**Clean dependency management** - Dependencies align with stated tech stack

---

## 🔀 STEP 6 — Multiple Project Versions

### 🔀 Possible Parallel or Legacy Project Versions

#### **Finding: Dual Next.js Router Implementation**

**Situation:**
The project uses **both** Next.js routing systems simultaneously:

1. **Pages Router** (`/pages/`) - Older system
2. **App Router** (`/app/`) - Newer Next.js 14 system

**Analysis:**

| Aspect | Pages Router | App Router |
|--------|-------------|------------|
| **UI Pages** | 6 legacy pages (dashboard, admin, analytics, settings, view-users) | 20+ modern pages (chat, mock-tests, interview-prep, etc.) |
| **API Routes** | ✅ All 96 endpoints | None (API routes don't exist in app router yet) |
| **Status** | Partially migrating to app router | Active - primary UI |
| **Next.js Version** | Classic (still supported) | Modern (Next.js 14) |

**Evidence for App Router Being Primary:**
- More feature pages in `/app/` (20+) vs `/pages/` (6)
- Newer features exclusively in app router
- Better SEO, performance features utilized

**Evidence for Pages Router Still Active:**
- All API routes still in `/pages/api/` (required for serverless functions)
- Some admin pages not yet migrated
- Not fully migrated - ongoing transition

**Conclusion:**
- ✅ **Active Version:** App Router for UI + Pages Router for APIs (valid hybrid)
- ⚠️ **Migration In Progress:** Some pages in both routers create confusion
- Not a problem per se - Next.js supports both simultaneously
- Clean up: Complete migration of legacy pages to app router

---

#### **Finding: Dead Express.js Backend**

**Old Version:** `/backend/` - Express.js REST API

**New Version:** `/pages/api/` - Next.js API Routes

**What Happened:**
- Project originally had standalone Express server
- Migrated to Next.js API routes for serverless deployment
- Old Express code left behind (never cleaned up)

**Evidence:**
- No `npm start` script for Express server
- Backend never imported
- Express is in dependencies but only for Next.js internal use

**Conclusion:**
- ❌ **Old Version:** `/backend/` - Completely abandoned
- ✅ **Active Version:** `/pages/api/` - Production system
- Clean up: Delete entire `/backend/` folder

---

#### **No Multiple Language Rewrites**

**Checked for:**
- Python backend
- Go services
- Java components

**Finding:** ✅ Single-language codebase (JavaScript/TypeScript + Node.js)

---

## 🗺 STEP 7 — High-Level Repo Map

### 🟢 Core System (Review First)

**Priority 1 - Critical Business Logic:**

```
/pages/api/                 96 endpoints - PRIMARY BACKEND
  ├── ai/                   AI chat, embeddings, streaming
  ├── user/                 User management, preferences
  ├── mock-tests/           Test generation & evaluation
  ├── pyq/                  Question search & analysis
  ├── interview/            Interview preparation
  └── [25+ other features]

/lib/                       50+ services - BUSINESS LOGIC
  ├── ai-providers.js       OpenAI integration
  ├── pyqService.js         PYQ search engine
  ├── personalizationHelpers.js  User personalization
  ├── memoryService.js      Smart memory system
  ├── speechService.js      Azure Speech SDK
  └── [45+ other utilities]

/models/                    13 models - DATA LAYER
  ├── User.js               User accounts + preferences
  ├── Chat.js               Chat sessions
  ├── MockTest.js           Testing system
  ├── PYQ.js                Question database
  └── [9 other models]

/app/                       20+ pages - PRIMARY UI (Next.js 14)
  ├── page.js               Landing page
  ├── chat/                 AI chat interface
  ├── mock-tests/           Mock test suite
  ├── interview-prep/       Interview tool
  └── [16+ other features]

/components/                48+ components - UI LIBRARY
  ├── ChatInterface.js      Main chat UI
  ├── DAFUploadModal.js     Interview upload
  ├── PersonalizedDashboard.js  Dashboard
  └── [45+ other components]
```

**What to Focus On:**
1. `/pages/api/` - All backend API logic
2. `/lib/` - Shared services and utilities
3. `/models/` - Database schemas
4. `/app/` - Modern user interface
5. `/components/` - Reusable UI components

---

### 🟡 Supporting but Non-Critical

**Priority 2 - Essential but Lower Risk:**

```
/scripts/                   30 scripts - ADMIN TOOLS
  ├── pyq-ingest-all-pscs.js    Data ingestion
  ├── upsc-pyq-scraper.js       Web scraping
  ├── generate-all-essays.js    Batch generation
  └── [27 other scripts]

/pages/                     6 legacy pages - GRADUAL MIGRATION
  ├── dashboard.js          Admin dashboard
  ├── admin.js              Admin panel
  ├── analytics.js          Analytics
  └── [3 other pages]

/public/                    Static assets - RUNTIME FILES
  ├── logo.png
  ├── grid-pattern.svg
  └── [other assets]

/config files              Build & deployment
  ├── next.config.cjs       Next.js configuration
  ├── tsconfig.json         TypeScript config
  ├── tailwind.config.cjs   Styling config
  └── package.json          Dependencies
```

**What These Do:**
- Scripts: Data management, batch operations (run manually/cron)
- Legacy pages: Older UI pages being migrated to app router
- Public: Images, fonts served to users
- Config: Build system, deployment settings

---

### 🔴 Likely Safe to Ignore for Now

**Priority 3 - Archive or Delete:**

```
❌ /backend/                DEAD CODE - DELETE
  ├── server.js             Unused Express server
  ├── api/                  5 unused endpoints
  ├── models/               Duplicate schemas
  └── utils/                Duplicate utilities
  **Never imported anywhere**

❌ /legacy codebase/        DEAD CODE - DELETE
  ├── index.html            Static prototype
  └── style.css             Old styles
  **Not integrated with Next.js**

⚠️ /scripts/test-*.js      DEV TOOLS - REORGANIZE
  └── 7 test scripts        Move to /dev-tools/

⚠️ Root test files          TEST DATA - REORGANIZE
  ├── Sample DAF for Testing.pdf
  ├── testing DAF.docx
  ├── module5 notes for testing.pdf
  ├── Image testing.png
  └── [3 other test files]
  **Move to /test-data/ folder**

⚠️ Debug artifacts          CLEANUP
  ├── diagnosis_output.txt  Delete
  ├── jest.config.mjs.bak   Delete backup
  └── tsconfig.tsbuildinfo  Build artifact (ignored)
```

**Actions:**
1. **Delete:** `/backend/` and `/legacy codebase/`
2. **Reorganize:** Test scripts and test data
3. **Clean up:** Debug output files
4. **Review:** Build artifacts in .gitignore

---

## 📋 Recommended Actions

### Immediate Cleanup (Low Risk, High Impact)

1. **Delete Dead Backend**
   ```bash
   rm -rf backend/
   ```
   - 8 files creating confusion
   - Zero production impact

2. **Delete Legacy Prototype**
   ```bash
   rm -rf "legacy codebase/"
   ```
   - Static HTML not integrated

3. **Remove Unused Dependency**
   ```bash
   npm uninstall jspdf
   ```
   - Not imported anywhere
   - Reduces bundle size

4. **Organize Test Files**
   ```bash
   mkdir test-data
   mv *testing*.* test-data/
   mv "Sample DAF for Testing.pdf" test-data/
   mv module*.pdf test-data/
   ```
   - Cleaner root directory

5. **Clean Up Debug Files**
   ```bash
   rm diagnosis_output.txt
   rm jest.config.mjs.bak
   ```

### Medium Priority Refactoring

6. **Move Dev Scripts**
   ```bash
   mkdir dev-tools
   mv scripts/test-*.js dev-tools/
   ```

7. **Align Puppeteer Versions**
   ```bash
   npm update puppeteer puppeteer-core
   ```

8. **Move Build-Only Dependencies**
   - Move `pdfjs-dist` and `pdf-parse` to devDependencies if only used in scripts

### Long-Term Architecture

9. **Complete Pages → App Router Migration**
   - Migrate remaining 6 pages from `/pages/` to `/app/`
   - Keep `/pages/api/` (required for API routes)

10. **Update Documentation**
    - Move `AIVideoInterviewPlan.md` to `/docs/roadmap/`
    - Update README with accurate file structure

---

## 🎯 Focus Recommendations

### What Code to Review First (Priority Order)

1. **Security & Auth:**
   - `/pages/api/auth/` - NextAuth configuration
   - `/lib/authUtils.js` - Authentication utilities
   - `/models/User.js` - User schema

2. **Core AI System:**
   - `/pages/api/ai/chat.js` - Main chat endpoint
   - `/lib/ai-providers.js` - OpenAI integration
   - `/lib/memoryService.js` - Memory system
   - `/components/ChatInterface.js` - Chat UI

3. **Data Layer:**
   - `/models/` - All 13 Mongoose schemas
   - `/lib/mongodb.js` - Database connection
   - `/lib/cacheLayer.js` - Redis caching

4. **Critical Features:**
   - `/pages/api/mock-tests/` - Test generation
   - `/pages/api/pyq/` - Question search
   - `/pages/api/interview/` - Interview prep

5. **Frontend Architecture:**
   - `/app/layout.js` - Root layout
   - `/components/` - Component library
   - `/app/page.js` - Landing page

### What to Safely Ignore Initially

1. `/backend/` - Dead code, scheduled for deletion
2. `/legacy codebase/` - Unused prototype
3. Test files in root - Non-production
4. `/scripts/test-*.js` - Development utilities
5. Build artifacts and debug output

---

## 📊 Repository Statistics

| Metric | Count |
|--------|-------|
| **Total API Endpoints** | 96 |
| **Database Models** | 13 |
| **React Components** | 48+ |
| **Service Libraries** | 50+ |
| **Admin Scripts** | 30 |
| **App Router Pages** | 20+ |
| **Pages Router Pages** | 6 (legacy) |
| **Dead Files (backend/)** | 8 |
| **Unused Dependencies** | 1 (jspdf) |
| **Test Files in Root** | 7 |

---

## ✅ Summary

### What Runs in Production

**Core Stack:**
- Next.js 14 with hybrid routing (App Router for UI, Pages Router for APIs)
- 96 serverless API endpoints
- MongoDB database with 13 models
- React 18 frontend with 48+ components
- OpenAI GPT-4 integration
- Azure Speech + Translation services
- NextAuth.js authentication

**Production Folders:**
- `/pages/api/` - Backend
- `/app/` - Frontend (primary)
- `/components/` - UI library
- `/lib/` - Business logic
- `/models/` - Data models
- `/public/` - Static assets

### What is Historical Noise

**Dead Code:**
- `/backend/` - Abandoned Express.js server (8 files)
- `/legacy codebase/` - Static HTML prototype (2 files)
- Duplicate models in `/backend/models/`
- Duplicate utils in `/backend/utils/`

**Test Artifacts:**
- 7 test files in root directory
- 7 test scripts in `/scripts/`
- Debug output files

**Unused Dependencies:**
- `jspdf` package

### Where to Focus Deep Review

**Priority 1 (Critical):**
1. API endpoints in `/pages/api/` - All business logic
2. Services in `/lib/` - AI, personalization, caching
3. Database models in `/models/` - Data integrity

**Priority 2 (Important):**
4. Frontend in `/app/` - User experience
5. Components in `/components/` - UI consistency

**Priority 3 (Supporting):**
6. Scripts in `/scripts/` - Data operations
7. Configuration files - Build optimization

**Ignore:**
- `/backend/` and `/legacy codebase/` - Scheduled for deletion

---

**End of Audit Report**

*This report provides a comprehensive technical assessment of the Indicore 2.0 codebase structure. Use it to prioritize code reviews, plan cleanup efforts, and understand the system architecture.*
