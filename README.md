# Fitness Tracker: AI workout and diet planner

**Live:** https://fitness-tracker-frontend-two-puce.vercel.app

Tell it your goal, diet preference, equipment and body stats. An LLM writes you a
**7-day workout plan** and a **7-day Indian diet plan** (Andhra Pradesh dishes) with calories
and macros per day. An **AI coach** answers questions and can change the plan when you ask, and a
weekly **progress check-in** (new weight + feedback) makes it adjust the plan for the next week.

Built by **Revanth** (solo project).

---

## Features

| Screen | What it does |
|---|---|
| **Onboarding** | Goal (fat loss, muscle gain, maintenance), diet (veg / non-veg), equipment, weight, height, age, gender |
| **Dashboard** | The active plan: today's workout, meals, calories, protein, carbs and fats |
| **AI Coach** (chat) | Ask anything about your plan; ask for a change ("no rice at dinner", "I only have dumbbells") and the plan is rewritten |
| **Progress** | Log your weight and how the week went; the AI updates the plan from it |

## How the AI part works

1. **Prompt with context.** The backend builds the prompt from the user's health profile, the active
   plan and the latest progress log, and asks for one JSON object in a fixed shape
   (`detailedAnalysis`, `workoutPlan[]`, `dietPlan[]`; for chat, `response` + optional `updatedPlan`).
2. **Model fallback chain.** Free models on OpenRouter often return rate-limit or overload errors
   (429 / 503) or an empty reply. `chatWithFallback` tries up to 7 models in order and moves to the
   next one automatically, so a plan is still produced when one provider is down.
3. **Robust JSON extraction.** Reasoning models wrap their answer in `<think>…</think>` blocks, and
   others add code fences or text around the JSON. `extractJSON` strips those, then tries a direct
   parse, then the outermost `{…}`, and logs the raw reply if all fail.
4. **Plans are versioned.** A new plan (from onboarding, a chat change or a progress check-in) is
   stored as a new row and marked active; the previous plan is kept, marked inactive. Chat messages
   are saved too.

Code: `backend/src/services/ai.service.ts`, `backend/src/routes/fitness.routes.ts`.

## Tech stack

- **Frontend:** Next.js 14, React, TypeScript, Tailwind CSS (deployed on Vercel)
- **Backend:** Node.js, Express, TypeScript, Prisma ORM (deployed on Render)
- **Data:** PostgreSQL (users, health profiles, AI plans, chat messages, progress logs), Redis, MinIO
- **AI:** OpenRouter (free models with automatic fallback)
- **Infra:** Docker Compose (Postgres, Redis, MinIO, backend, frontend, Nginx)

```
Browser (Next.js) ──► Express API ──► Prisma ──► PostgreSQL
                          │
                          └──► OpenRouter (model 1 → model 2 → … → model 7)
```

## Run it locally

Prerequisites: Node.js 20+, pnpm, Docker Desktop.

```bash
git clone https://github.com/borrarevanth4-droid/Fitness-Tracker.git
cd Fitness-Tracker
pnpm install

cp .env.example .env          # add your OPENROUTER_API_KEY (https://openrouter.ai/keys)

docker compose up --build -d  # Postgres, Redis, MinIO

pnpm --filter backend prisma migrate dev
pnpm --filter backend prisma db seed

pnpm dev
```

- Frontend: http://localhost:3000
- API: http://localhost:4000
- MinIO console: http://localhost:9001 (local default login `minioadmin` / `minioadmin`)

## Known limitations

- The fitness screens currently run as a single demo user, so it's a personal planner, not
  multi-user yet. Register, login and JWT auth exist in the API (`/api/auth`) but aren't wired into
  the fitness flow.
- OpenRouter retires free models often. If every model fails, update the list in
  `backend/src/services/ai.service.ts` (see https://openrouter.ai/models?q=free).
- The `lab`, `challenges` and `recordings` pages, and the experiments, lab and recordings modules in
  the backend, are left over from an earlier physics-simulation prototype this repo started from.
  They aren't part of the fitness app, and the backend doesn't mount their routes.
