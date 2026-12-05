# THE SIA EXPERIENCE
### A Personal Portfolio & Content Management System

A cinematic, interactive portfolio designed to bring together my work, projects, technical interests, and learning journey — with a dedicated dashboard to manage portfolio content.

**Built with React, TypeScript, Vite, and Supabase.**

[GitHub Repository](https://github.com/SayantikaRacha/Portfolio) · [Developer Profile](https://github.com/SayantikaRacha)

---

## ✨ Overview

**THE SIA EXPERIENCE** is a personal portfolio project that combines a public-facing portfolio with an administrative content management interface.

Rather than treating a portfolio as a static resume, the goal is to build an evolving digital space where projects, skills, achievements, certifications, and experiences can be organised and presented as my journey develops.

The project focuses on three areas:

- **Personal branding:** Presenting work and experiences through a cohesive digital identity.
- **Content management:** Making portfolio updates easier through an administrative dashboard.
- **Interactive experience:** Creating a responsive interface with purposeful animations and navigation.

## 🚀 Key Features

### Public Portfolio
- Personal introduction and profile section
- Project showcase with individual project details
- Skills and technical interests
- Experience and education
- Certifications and achievements
- AI Lab section
- Contact and social links
- Responsive layouts and animated interactions

### Admin Dashboard
A dedicated interface intended to manage portfolio content without manually editing individual page components.

The dashboard includes sections for:

- Profile and personal information
- Projects and project details
- Skills and skill categories
- Certifications
- Experience and education
- Achievements
- AI Lab content
- Files and media
- Social links
- Site settings

### Backend & Data Management
- Supabase integration for database operations
- PostgreSQL database schema
- Authentication infrastructure
- Supabase Storage for media and documents
- Row Level Security (RLS) policies

*Backend-dependent functionality requires the Supabase project and environment variables to be configured.*

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Routing | React Router |
| Styling | CSS |
| Animations | Framer Motion |
| Icons | Lucide React |
| Backend & Database | Supabase, PostgreSQL |
| Authentication | Supabase Auth |
| File Storage | Supabase Storage |
| Deployment Workflow | GitHub Actions |
| Hosting Target | GitHub Pages |

## 📁 Project Structure

```text
Portfolio/
├── public/
│   ├── icons.svg
│   ├── favicon.svg
│   └── 404.html
│
├── src/
│   ├── components/
│   │   ├── admin/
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
│   ├── App.tsx
│   └── styles/
│       └── global.css
│
├── supabase/
│   ├── schema.sql
│   └── seed.sql
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── .env.example
├── package.json
└── vite.config.ts
```

## ⚙️ Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase project (for backend functionality)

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

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use the Supabase project URL and publishable/anon key from your project settings. Never expose your Supabase service role key in frontend code.

### 4. Set up Supabase

In your Supabase SQL Editor:

1. Execute `supabase/schema.sql`.
2. Execute `supabase/seed.sql` if you want to populate the initial sample data.
3. Configure the required Storage buckets.
4. Configure administrator access and authentication.

Storage buckets referenced by the project:

- `profile-images`
- `project-covers`
- `project-gallery`
- `certificates`
- `resumes`
- `experience-media`
- `ai-lab-media`

Review the project's storage policies and access permissions before making uploaded content public.

### 5. Run locally

```bash
npm run dev
```

### 6. Build for production

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## 📌 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Runs TypeScript checks and builds the application |
| `npm run lint` | Runs Oxlint |
| `npm run preview` | Previews the production build |

## 🌐 Deployment

The repository includes a GitHub Actions workflow at:

```text
.github/workflows/deploy.yml
```

The workflow is configured to build and deploy the project to GitHub Pages when changes are pushed to the configured branches.

Before deployment:

1. Configure the required GitHub repository secrets:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
2. Enable GitHub Pages with GitHub Actions as the deployment source.
3. Verify the deployment workflow completes successfully.

The repository includes a relative Vite base path (`./`) to support deployment in a subdirectory.

## 🧭 Development Roadmap

The project is intended to evolve alongside my academic and professional journey.

| Area | Planned Direction |
|---|---|
| Portfolio CMS | Improve content editing and management |
| Project Showcase | Add richer case studies and project documentation |
| Media Management | Improve certificate and project asset handling |
| User Experience | Refine responsive layouts and interactions |
| Accessibility | Strengthen keyboard navigation and accessibility |
| Performance | Optimise loading, assets, and animations |
| Analytics | Explore privacy-conscious portfolio analytics |

## 👩‍💻 About the Developer

I'm **Sayantika**, also known as Sia — a Computer Science and Engineering student interested in Artificial Intelligence, Generative AI, emerging technologies, and creative technology.

I enjoy exploring the intersection of technology, design, communication, and problem-solving. This portfolio is one of my ongoing projects to document that journey and build a professional digital presence.

**Connect with me:**

- GitHub: [@SayantikaRacha](https://github.com/SayantikaRacha)
- LinkedIn: [Sayantika](https://www.linkedin.com/)

---

## 📄 License

This project is maintained as a personal portfolio project. Please contact me before reusing its design, assets, or implementation as a complete portfolio template.

---

<sub>Built with curiosity, creativity, and a little bit of code. ✦</sub>
