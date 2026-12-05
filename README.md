# THE SIA EXPERIENCE
### A Personal Portfolio & Content Management System

A personal portfolio designed to document my work, experience, skills, projects, and ongoing journey in technology and creative fields.

**THE SIA EXPERIENCE** combines a cinematic public-facing portfolio with a private content management dashboard, allowing portfolio content to be managed without repeatedly modifying the application's source code.

---

## Overview

This project is a personal portfolio web application built to serve as a central space for presenting and managing my academic, technical, and creative work.

It consists of two main interfaces:

- **Public Portfolio:** A dark-themed, cinematic interface featuring personal information, projects, skills, experience, education, achievements, certifications, and AI-related explorations.
- **Admin Dashboard:** A private content management interface for updating portfolio information, managing projects, uploading documents, and controlling published content.

The application uses Supabase for authentication, database storage, and file management. It also includes a fallback data layer for displaying default portfolio content.

## Key Features

### Public Portfolio

- Cinematic introduction and interactive profile navigation.
- Personal profile and academic information.
- Dynamic project showcase and individual project pages.
- Skills and technical interests.
- Experience and education sections.
- Certificates and achievements.
- AI Lab for documenting experiments and explorations.
- Contact and social media links.

### Admin Dashboard

- Protected administrator authentication.
- Overview dashboard and activity tracking.
- Profile and biography management.
- Project creation, editing, and deletion.
- Project descriptions, technology stacks, and image galleries.
- Certificate and document uploads.
- Skills and proficiency management.
- Education and experience management.
- Achievement and AI Lab management.
- Social link management.
- Resume management.
- Website settings and section visibility controls.

### Content Management

The portfolio is designed around structured content rather than hardcoded page information.

With the Supabase backend configured, content can be managed through the admin dashboard, making it easier to expand the portfolio as new projects, experiences, and achievements are added.

---

## Tech Stack

| Category | Technology |
|---|---|
| Frontend | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Routing | React Router |
| Styling | CSS |
| Animations | Framer Motion |
| Icons | Lucide React |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| File Storage | Supabase Storage |
| Deployment Workflow | GitHub Actions |
| Hosting Target | GitHub Pages |

---

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase account (for backend functionality)

### 1. Clone the repository

```bash
git clone https://github.com/SayantikaRacha/Portfolio.git
cd Portfolio
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root using `.env.example` as a reference.

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Do not commit your actual `.env` file or expose service-role credentials.

### 4. Configure Supabase

1. Create a Supabase project.
2. Execute `supabase/schema.sql` in the SQL Editor.
3. Execute `supabase/seed.sql` to insert the initial portfolio content.
4. Create the storage buckets required by the application.
5. Configure the administrator account and add its user ID to the `admin_users` table.
6. Verify the Row Level Security policies and authentication configuration.

Refer to the SQL files in the `supabase/` directory for the database structure and initial data.

### 5. Run the development server

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

### 6. Build for production

```bash
npm run build
```

### 7. Preview the production build

```bash
npm run preview
```

---

## Project Structure

```text
Portfolio/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   └── sayantika.jpg
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── admin/
│   │   ├── icons/
│   │   └── public/
│   │
│   ├── contexts/
│   │   └── AuthContext.tsx
│   │
│   ├── lib/
│   │   ├── api.ts
│   │   └── supabase.ts
│   │
│   ├── pages/
│   │   ├── admin/
│   │   └── public/
│   │
│   ├── styles/
│   │   └── global.css
│   │
│   ├── App.tsx
│   └── main.tsx
│
├── supabase/
│   ├── schema.sql
│   └── seed.sql
│
├── .env.example
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## Deployment

The repository includes a GitHub Actions workflow at:

`.github/workflows/deploy.yml`

The workflow is configured to:

1. Install dependencies.
2. Build the application.
3. Generate production assets.
4. Upload the build to GitHub Pages.
5. Deploy the application.

Configure GitHub Pages to use GitHub Actions and add the required Supabase environment variables as repository Actions secrets.

---

## Current Project Focus

This project is intended to evolve alongside my academic and professional journey.

Future improvements may include:

- More detailed project case studies.
- A richer personal journey and experience timeline.
- Better content discovery and search.
- Improved mobile interactions and accessibility.
- Additional content categories.
- More advanced dashboard analytics.

The objective is to maintain a portfolio that remains useful as my experience, interests, and body of work grow.

---

## Author

**Sayantika Das**

Computer Science & Engineering Student  
Amrita Vishwa Vidyapeetham, Coimbatore

- GitHub: [@SayantikaRacha](https://github.com/SayantikaRacha)
- LinkedIn: [Sayantika Das](https://www.linkedin.com/in/sayantika-das-a623043b2/)

---

*Built with curiosity, experimentation, and a desire to keep creating.*
