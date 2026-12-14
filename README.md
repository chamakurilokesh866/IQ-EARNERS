![IQ Earners](assets/banner.svg)

# IQ Earners — Skill-Based Quiz & Mock-Exam Platform 🧠

**Live product:** [iqearners.online](https://iqearners.online) · A WiseNtry product

![IQ Earners live site](https://image.thum.io/get/width/1280/crop/800/https://iqearners.online)

**60 courses · 796 lessons** for UPSC, SSC, Banking, Railways and state exams — plus daily quizzes, live tournaments with published prize pools, mock exams and a leaderboard ranked by score, then time. One-time entry fee of ₹99: pay & join to create your account.


## The problem

Millions of aspirants in India prepare for competitive exams (UPSC, SSC, Banking) largely in regional languages, on mobile phones, with fragmented free material of uneven quality. Practice is the highest-value activity, but structured, exam-pattern practice with feedback in **English, Telugu and Hindi** is hard to find in one place.

## What I built

IQ Earners is a skill-based quiz and mock-exam platform:

1. **Exam-pattern practice** — quizzes and mock exams structured around UPSC / SSC / Banking patterns, so practice mirrors the real test.
2. **Trilingual content** — material in **English, Telugu and Hindi**, because comprehension in your own language is a competitive advantage, not a nice-to-have.
3. **AI tutor bot (IQ Bot)** — an in-product assistant that helps learners with questions and guidance while they practise, available to visitors and registered users.
4. **Courses + practice together** — structured course content alongside quizzes, so learners can move from learning a topic to testing it immediately.
5. **Secure, gated access** — account-based entry with username-gated access and an admin-controlled entry-fee setting, plus an owner-only admin/AI-agent tooling layer for content operations (drafts are reviewed before publishing).

## Product decisions worth noting

- **Language as a feature, not a translation afterthought:** content is designed to work across three languages, including correct rendering of Telugu script.
- **AI with a human gate:** AI assists with drafting content and tutoring, but generated material stays in draft until reviewed — accuracy matters more than volume in exam prep.
- **Mobile-first, low-friction:** the audience is primarily on phones; the product is built as a fast web app rather than requiring an install.
- **Payments are admin-configurable:** the entry fee is a setting with audit logging, not hardcoded — pricing can change without a deploy.

## Tech stack

- **Frontend / app:** Next.js, TypeScript, React (liquid-glass UI)
- **Backend / data:** Node.js APIs, PostgreSQL (Supabase), row-level security
- **AI:** LLM-powered tutor bot and content-drafting assistance
- **Hosting / CI:** Vercel, GitHub Actions (typecheck, lint, tests, e2e gates on pull requests)


## My role

Solo builder: product, design, full-stack development, AI integration, content operations tooling, deployment and CI discipline (branch + PR workflow with required checks before merge).

## What this demonstrates

- Shipping and operating a live consumer product end-to-end
- Multilingual product engineering (EN/TE/HI)
- Responsible AI integration: drafts + human review, owner-only admin tooling
- Production engineering habits: CI gates, migrations, audit logging, access control

---

**Author:** Lokesh Chamakuri — M.Sc. Data Science student, Berlin · [GitHub](https://github.com/chamakurilokesh866) · [LinkedIn](https://www.linkedin.com/in/lokeshchamakuri/)
