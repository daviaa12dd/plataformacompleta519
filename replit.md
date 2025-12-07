# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing.

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation and progress tracking. Supports professional slug-based URLs (e.g., `/minha-empresa/form/cadastro-clientes`) with automatic slug generation and backward compatibility for UUID-based URLs.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache, with intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for compliance reports with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system monitors CPF compliance status changes in Supabase Master and updates WhatsApp lead labels (e.g., "CPF aprovado", "CPF reprovado").
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes.
-   **Revendedora Feature Export System:** Comprehensive export configuration for the revendedora feature module, including all admin, reseller, and public pages, hooks, components, services, contexts, and layouts.
-   **Leads Pipeline/Kanban:** Integrates form submissions and client data from WhatsApp into a multi-stage pipeline, automatically assigning labels and persisting client data across stages.
-   **Data Export System:** Allows exporting 46+ database tables to JSON or Excel (.xlsx) with metadata, individually or all at once.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.
-   **Security:** SQL Injection prevention via Drizzle ORM, multi-tenant isolation for reads and writes through `tenantId` filtering and validation, and secure API endpoints.
-   **Supabase-Only Mode:** Application can run entirely on Supabase without local PostgreSQL tables, with fallback mechanisms for leads pipeline and credentials.
-   **Mobile Responsiveness:** Redesigned navigation (Drawer-based "Mais" menu), responsive form wizard, and adaptable admin pages with vertical stacking, horizontal scrolling for tables, and touch-friendly elements.

## Supabase Configuration (IMPORTANTE PARA NOVAS IMPORTAÇÕES)

### Secrets Necessários
Configure estes secrets no Replit antes de iniciar:
- `REACT_APP_SUPABASE_URL` - URL do projeto Supabase (ex: https://xxx.supabase.co)
- `REACT_APP_SUPABASE_ANON_KEY` - Chave anônima do Supabase

### Tabelas de Configuração
1. **`app_settings` (PostgreSQL Local)**: Armazena `supabase_url`, `supabase_anon_key`, `active_form_id`, `active_form_url`
2. **`supabase_config` (PostgreSQL Local)**: Credenciais criptografadas por tenant
3. **`app_settings` (Supabase Externo)**: Apenas `active_form_id` e `active_form_url`

### Comportamento ao Selecionar Formulário Ativo
- Rota: `POST /api/formularios/config/ativo`
- Arquivo: `server/routes/formularios.ts`
- Campos atualizados: `active_form_id` e `active_form_url` (NÃO altera `supabase_url`)

### Prioridade de Credenciais
1. Secrets do Replit (REACT_APP_SUPABASE_URL)
2. Banco PostgreSQL local (supabase_config)
3. Arquivo local (data/supabase-config.json)

### Rotas Principais
- `/login` - Login
- `/formulario` - Plataforma de formulários (requer login)
- `/form/:id` - Formulário público

## External Dependencies
-   **Supabase PostgreSQL:** Main database and authentication service.
-   **Evolution API:** For WhatsApp Business integration.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching (currently using in-memory cache).
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **Fabric.js:** Used for the Canva-style label designer.
-   **PDFKit + bwip-js:** For server-side PDF generation with barcodes/QR codes for printing.
-   **Tailwind CSS, Radix UI, Shadcn/ui:** Frontend styling and UI components.
-   **React Query (TanStack), React Router DOM, Wouter:** Frontend state management and routing.