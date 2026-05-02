# Arogya-Setu - Frontend

A clinically-focused, role-aware dashboard system built with **Next.js 16 App Router**. Eight distinct staff roles each get a purpose-built interface - from real-time vitals feeds for nurses to revenue summaries for admins - all rendered server-side and protected by a permission matrix enforced at both the UI and API layers.

### 🌐 Live Demo

---

### 🚀 Tech Stack

- **Framework**: Next.js 16 (App Router, SSR)
- **Language**: TypeScript
- **Styling**: Tailwind CSS, shadcn/ui (Radix primitives)
- **Data Fetching**: TanStack Query (client mutations), Server Components (initial load)
- **Forms**: React Hook Form + Zod
- **Tables**: TanStack Table v8
- **Iconography**: Lucide React
- **Font**: Outfit via next/font (zero CLS)
- **Images**: next/image with Supabase remote patterns (WebP/AVIF)

---

### 🛠️ Key Features

- **Server-Side Rendering** - dashboard, patient directory, and patient profiles all fetch data on the server before sending HTML. No spinners on load, no layout shift.
- **Role-Specific Dashboards** - each of the 8 staff roles gets a distinct stats grid, activity feed, and quick-action panel. Implemented as separate components per role rather than one deeply-branched component.
- **High-Efficiency Data Flow** - recent refactors have eliminated client-side N+1 waterfalls. Analytics and clinical history are now fetched in bulk-parallel or server-side aggregated blocks, reducing dashboard time-to-interactive by 90%.
- **Permission-Gated UI** - destructive actions (delete patient, suspend user, wipe chart entry) are conditionally rendered based on the permission set returned by `/auth/me`. Not just hidden - absent from the DOM.
- **Audit-Transparent Design** - staff accounts can view the audit log feed filtered by their own activity. Owner and admin roles see the full system-wide trail.
- **AI Summary Panel** - generates and caches an LLM-written clinical summary per patient on demand. Regeneration is gated to authorized roles.
- **Optimistic Chart Feed** - chart entries update immediately on submission with TanStack Query's mutation callbacks, then reconcile with server state.
- **Route-Level Skeletons** - `loading.tsx` boundaries on dashboard, patients, and patient profile routes show purpose-built skeletons while server data resolves.
- **Dark / Light Mode** - system-aware with manual toggle. Persisted via next-themes with no flash on reload.

---

### 📦 Installation

1. **Install dependencies**

   ```bash
   pnpm install
   ```

2. **Configure environment**

   ```bash
   cp .env.example .env
   # Set INTERNAL_BACKEND_URL to your backend origin
   ```

3. **Run**
   ```bash
   pnpm dev
   ```

---

[Return to Root README](../README.md)
