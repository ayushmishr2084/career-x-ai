# CareerX AI — Build Your Career with AI

A complete, modern SaaS career assistance platform built with **React**, **Vite**, **Node.js (Express)**, and **Supabase** (PostgreSQL + Authentication).

**Zero Python** — pure JavaScript full-stack architecture.

## Included Features

1. **AI Resume Analyzer** — Upload real PDF (or TXT) resumes, extract text privately in the browser with `pdfjs-dist`, compute an ATS compatibility score, inspect section audits, catch mistakes & weak phrasing, and view actionable improvements.
2. **Job Matcher** — Enter skills and years of experience to score and rank matching career roles with exact required/preferred skill overlap and filters.
3. **Skill Gap Analyzer** — Compare your current skills against any target role or a custom pasted job description, view readiness score, missing critical skills, and estimated learning hours.
4. **Learning Roadmap** — Generate a sequenced week-by-week learning roadmap with real curated official docs & interactive courses, plus checkable progress tracking.
5. **Interview Preparation** — Practice role-specific technical, behavioral (STAR), and system design questions with sample answers, tips, personal notes, and practiced tracking.
6. **ATS Resume Builder** — Build a professional resume with live A4 preview, 3 templates (*Modern Navy*, *Executive Banner*, *Classic Centered*), save/load multiple drafts, and download selectable-text PDFs via `jsPDF`.
7. **Accounts & Workspace** — Login, Registration, Forgot Password, User Dashboard with real progress charts, Profile Management, Saved History, and Sign Out.

## Quick Start (Beginner-Friendly)

1. **Install dependencies** (already done if run by the assistant):
   ```powershell
   npm install
   ```

2. **Connect Supabase (recommended for cloud auth & saved history):**
   - Create a free project at https://supabase.com
   - Open **SQL Editor → New query**, paste the contents of `supabase/schema.sql`, and click **Run**.
   - Copy `.env.example` to `.env` and fill in:
     ```env
     VITE_SUPABASE_URL=https://your-project-id.supabase.co
     VITE_SUPABASE_ANON_KEY=your-public-anon-key
     ```
   - *(Optional)* Add `GEMINI_API_KEY` or `OPENAI_API_KEY` in `.env` to enrich Resume Analysis, Roadmaps, and Interview Prep with live LLM insights. These keys stay strictly on the Node.js backend and are **never** sent to the browser.

3. **Run locally (frontend + backend together):**
   ```powershell
   npm run dev
   ```
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:3001/api/health

4. **Production build & run:**
   ```powershell
   npm run build
   npm start
   ```

## Security Notes

- Never commit `.env` to Git (protected by `.gitignore`).
- Only the Supabase **anon/public** key is used in the frontend. All database tables enforce **Row Level Security (RLS)** so users can only access their own records.
- Do **not** place `SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, or `OPENAI_API_KEY` with a `VITE_` prefix.
- If `.env` is not configured yet, the app transparently labels **Local Workspace Mode** so you can still test every single feature immediately using browser storage.
