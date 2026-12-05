# Project Development Plan: AI Job & Internship Copilot

## 1. Project Overview
An AI-assisted job discovery, triage, and application automation tool designed to streamline applying for internships, co-ops, and full-time roles across platforms like LinkedIn and Handshake.

### Core User Workflow
1. **Aggregate:** Pull and normalize job listings based on user criteria (role, location, graduation date, keywords).
2. **Triage (Yes/No):** Present a clean card-based queue where the user quickly approves or skips listings.
3. **Auto-Fill & Draft:** For approved roles, parse the application form, auto-fill standard fields from a master user profile, and use the OpenAI API to draft tailored cover letters or short-answer responses.
4. **Human-in-the-Loop (HITL) Review:** Pause and notify the user whenever custom essays, missing profile data, or final submission confirmations are required.
5. **Track:** Log every application with status, submission date, job snapshot, and recruiter/contact info in a central tracker.

---

## 2. Recommended Tech Stack
* **Frontend:** React / Next.js (or Streamlit for a rapid local Python MVP) with Tailwind CSS for the Yes/No triage queue and CRM-style tracker.
* **Backend:** Python (FastAPI) — ideal for combining OpenAI SDK calls, data parsing, and browser automation in one ecosystem.
* **Browser Automation:** Playwright (using a persistent browser context so you log into LinkedIn/Handshake manually once rather than hardcoding credentials).
* **Database:** SQLite (local MVP) or PostgreSQL / Supabase (for multi-user or cloud sync).
* **AI Engine:** OpenAI API (`gpt-4o` for complex essay/cover letter generation and form field mapping; `gpt-4o-mini` for fast job description parsing and keyword extraction).

---

## 3. Database Schema (MVP)

### `user_profile`
* `id`, `full_name`, `email`, `phone`, `linkedin_url`, `github_url`, `portfolio_url`
* `university`, `major`, `gpa`, `graduation_date`
* `resume_text` (parsed plain text for LLM context), `resume_file_path`
* `custom_qa_bank` (JSON: saved answers to common questions like work authorization, relocation, etc.)

### `job_listings`
* `id`, `external_id`, `platform` (LinkedIn, Handshake, Company Site)
* `title`, `company`, `location`, `job_type` (Internship, Co-op, Full-time)
* `description_raw`, `extracted_requirements` (JSON)
* `apply_url`, `date_scraped`
* `triage_status` (`pending`, `approved`, `rejected`)

### `applications`
* `id`, `job_id` (FK -> `job_listings.id`)
* `status` (`drafting`, `needs_user_input`, `ready_to_submit`, `applied`, `interviewing`, `rejected`, `offer`)
* `generated_cover_letter` (Text)
* `custom_questions` (JSON array: `{question, ai_draft, user_approved}`)
* `date_applied`, `contact_name`, `contact_email`, `notes`

---

## 4. Phased Development Roadmap

### Phase 1: Foundation & Master Profile (Week 1)
* [ ] Initialize repo structure (`/backend`, `/frontend`, `/automation`, `.env` for `OPENAI_API_KEY`).
* [ ] Set up database tables and CRUD endpoints.
* [ ] Build the **User Profile & Resume Parser**: upload a PDF resume, extract raw text, and save reusable baseline answers (work auth, availability, skills).
* [ ] Build the **Application Tracker UI**: table view with status filters, dates, and editable contact fields.

### Phase 2: Job Ingestion & Yes/No Triage Queue (Week 2)
* [ ] Build a job ingestion pipeline (start with URL paste + Playwright scraper for search result pages).
* [ ] Use `gpt-4o-mini` to standardize messy job descriptions into clean summaries (key skills, sponsorship rules, deadline).
* [ ] Build the **Triage UI**: keyboard-shortcut enabled (`Y` / `N` or swipe cards) to rapidly sort `pending` jobs into `approved` or `rejected`.

### Phase 3: AI Drafting & HITL Notification System (Week 3)
* [ ] Build the **Form Analyzer**: inspect application URLs to extract required text inputs, file uploads, and essay prompts.
* [ ] Create the **OpenAI Drafting Service**: generate tailored cover letters and short-answer responses grounded strictly in `user_profile.resume_text` to prevent hallucinations.
* [ ] Implement **HITL Interrupts**: flag applications as `needs_user_input` when unknown questions appear, surfacing them in a "Needs Attention" inbox for user review and editing.

### Phase 4: Assisted Auto-Fill & Browser Execution (Week 4)
* [ ] Build Playwright auto-fill scripts for common ATS platforms (Workday, Greenhouse, Lever) and Handshake Quick Apply.
* [ ] Enforce a **Hard Stop Before Submit**: have the bot fill all fields, attach the resume, and pause on the final review screen so the user clicks "Submit" manually.
* [ ] Automatically update `applications.status` to `applied` and log `date_applied` upon completion.

---

## 5. Architecture & Risk Guardrails
* **Platform ToS & Bot Detection:** LinkedIn and Handshake aggressively block headless browsers and automated scraping. Use a headed Playwright session attached to your local Chrome profile, throttle requests with randomized delays, and prioritize direct ATS links (Greenhouse/Lever) where possible.
* **No Hallucinated Credentials:** Prompt the OpenAI API to flag missing skills or experiences rather than inventing metrics or past roles on applications.
* **Secret Management:** Keep `OPENAI_API_KEY` and session cookies strictly in `.env` and `.gitignore`.
* 
