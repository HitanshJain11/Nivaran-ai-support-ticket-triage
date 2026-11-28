# Nivaran AI – Support Ticket Triage Bot

🚀 **Live Demo:** [Click here to try Nivaran AI](https://ticket-triage-bot.ai.studio/)

An AI-powered support ticket triage application built using Gemini API and prompt engineering.

# Support Ticket Triage Bot

A full-stack AI customer support ticket classification dashboard built with **React**, **Node.js (Express)**, **Recharts**, and the **Google Gemini API** (`@google/genai`). Designed to demonstrate structured JSON outputs, automated support routing, analytics visualization, and **Zero-Shot vs. Few-Shot prompt engineering**.

## Features

1. **Ticket Triage**: Submit customer complaints to a secure Node.js backend that classifies tickets using Gemini structured JSON output (`category`, `urgency`, `sentiment`, `summary`, `suggested_team`, `draft_reply`).
2. **Ticket History**: Automatically persists every analyzed ticket in browser `localStorage` with Ticket ID, customer message, classification details, date, live search, and Category/Urgency filters.
3. **Dashboard**: Displays Total, High, Medium, and Low urgency metrics alongside Recharts visualizations for Category distribution, Urgency breakdown, and Sentiment distribution.
4. **Prompt Lab**: Side-by-side live comparison running two distinct backend prompts—**Zero-Shot** (instructions + schema only) vs. **Few-Shot** (same instructions + schema + 4 labelled example tickets)—plus a live backend prompt inspector.

## Project Structure

### Backend (Node.js + Express + Gemini API)
- `server.ts` — Express server entry point serving `/api/*` and Vite (dev) / `dist/` (production)
- `server/routes.ts` — API routes (`/api/health`, `/api/prompts`, `/api/triage`, `/api/prompt-lab/compare`)
- `server/geminiService.ts` — Server-side `@google/genai` SDK client, structured JSON schema, validation, and error handling
- `server/prompts.ts` — Centralized Zero-Shot and Few-Shot prompts and fixed classification taxonomy

### Frontend (React + TypeScript + Tailwind CSS + Recharts)
- `src/App.tsx` — Main dashboard layout and page navigation
- `src/components/Sidebar.tsx` — Responsive sidebar navigation
- `src/components/DashboardView.tsx` — KPI metrics and Recharts visualizations
- `src/components/TicketTriageView.tsx` — Ticket submission form and classification card
- `src/components/TicketHistoryView.tsx` — Searchable, filterable ticket history table
- `src/components/PromptLabView.tsx` — Zero-Shot vs. Few-Shot side-by-side prompt lab
- `src/components/TriageResultCard.tsx` — Reusable structured ticket card with raw JSON viewer
- `src/utils/storage.ts` — `localStorage` ticket persistence
- `src/utils/api.ts` — Backend API client

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and add your Gemini API key:
   ```bash
   cp .env.example .env
   ```
   Edit `.env`:
   ```env
   GEMINI_API_KEY="your_actual_gemini_api_key"
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.

## Production Build & Deployment

```bash
npm run build
NODE_ENV=production npm start
```

Set `GEMINI_API_KEY` as a secret environment variable in your hosting provider (Cloud Run, Render, Railway, etc.). Never commit `.env` to GitHub.
