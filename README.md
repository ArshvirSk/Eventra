<!-- Banner: add docs/banner.png here -->

<h1 align="center">Eventra</h1>

<p align="center">College fest and event planning workspace — scheduling, tasks, budgets and committee coordination in one dashboard.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?logo=firebase&logoColor=black" />
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-1.5_Pro-4285F4?logo=google&logoColor=white" />
</p>

## What is Eventra?

College fests are run by committees that juggle room bookings, volunteer rosters, budgets and deadlines across several spreadsheets. Eventra gives a organising committee one workspace: a college is registered once, committee members sign in with the college code, and the dashboard brings events, tasks, venues, budget and notifications together. AI assistance is used to suggest who on the team should take a task, based on skills and current workload.

## Screenshots

| Landing page | Features |
| --- | --- |
| ![Landing page](docs/screenshots/01-home.png) | ![Features page](docs/screenshots/02-features.png) |

| Committee member login | Sign up with invitation code |
| --- | --- |
| ![Login](docs/screenshots/05-login.png) | ![Sign up](docs/screenshots/06-signup.png) |

| About | Contact |
| --- | --- |
| ![About](docs/screenshots/03-about.png) | ![Contact](docs/screenshots/04-contact.png) |

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| College registration | Multi-step form that registers a college and creates its account record | `src/pages/RegisterCollege.jsx` |
| Authentication | Email/password sign-in and sign-up, Google popup sign-in, session listener, protected routes | `src/firebase/auth.js`, `src/components/auth/ProtectedRoute.jsx` |
| Dashboard shell | Tabbed workspace: overview, events, tasks, budget, notifications | `src/pages/Dashboard.jsx` |
| Event scheduling | Event list plus conflict and venue panels, and an event form that writes to the `events` collection | `src/components/dashboard/events/EventScheduling.jsx`, `src/components/firebase/EventForm.jsx` |
| Task management | Task board with per-task assignment state | `src/components/dashboard/tasks/TaskManagement.jsx` |
| AI task assistant | Sends task requirements and team profiles to Gemini (`gemini-1.5-pro`) and asks for a ranked assignment with reasoning and a confidence score | `src/components/dashboard/TaskAI.jsx`, `src/services/ai/generativeAI.js` |
| Budget tracking | Allocation, expense and income panels | `src/components/dashboard/budget/BudgetManagement.jsx` |
| Notifications | Notification panel inside the dashboard | `src/components/dashboard/notifications/NotificationsPanel.jsx` |
| Settings | Profile and account settings screen | `src/pages/Settings.jsx` |

### Status / Roadmap

- **Dashboard data is seeded in component state.** Overview, venues, budget and notification lists are initialised with sample values in `src/pages/Dashboard.jsx`; only the user record lookup and the event form write go through Firestore. Treat dashboard numbers as demo content until collections are wired.
- **Marketing copy outpaces the build.** The Features page describes calendar sync with Google Calendar/Outlook and drag-and-drop scheduling; neither is implemented in the code, so they are roadmap items, not features.
- Google sign-in depends on the Firebase project's authorised domains; it will not work on an unregistered host.

## Architecture

```
Eventra/
├─ src/
│  ├─ pages/            # Home, Features, About, Contact, Login, SignUp,
│  │                    # RegisterCollege, Dashboard, Settings
│  ├─ components/
│  │  ├─ auth/          # ProtectedRoute
│  │  ├─ dashboard/     # overview, events, tasks, budget, notifications, TaskAI
│  │  ├─ features/      # landing-page sections
│  │  ├─ firebase/      # EventForm (writes to Firestore)
│  │  └─ layout/        # Layout, Navbar
│  ├─ firebase/         # config.js, auth.js, firestore.js, users.js, FirebaseContext
│  ├─ services/ai/      # Gemini prompts (task assignment)
│  └─ App.jsx           # route table
├─ .env.template
└─ vite.config.js
```

```mermaid
flowchart LR
    U[Committee member] --> R[React + Vite SPA]
    R -->|email/password, Google popup| A[Firebase Auth]
    R -->|user + college docs, events| F[Cloud Firestore]
    R -->|task assignment prompt| G[Gemini 1.5 Pro]
    G -->|assignment, reasoning, confidence| R
```

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19, react-router-dom 7, Tailwind CSS 4, framer-motion, react-icons |
| Auth | Firebase Authentication (email/password, Google popup) |
| Data | Cloud Firestore and Storage via the Firebase Web SDK |
| AI | `@google/generative-ai`, model `gemini-1.5-pro` |
| Build | Vite 6, ESLint 9 |

## Setup

### Prerequisites

- Node.js 20 or newer and npm
- A Firebase project (for auth and Firestore) and a Google AI Studio key (for the AI assistant)

### Install

```bash
git clone https://github.com/ArshvirSk/Eventra.git
cd Eventra
npm install
```

```powershell
git clone https://github.com/ArshvirSk/Eventra.git
Set-Location Eventra
npm install
```

### Environment variables

Copy `.env.template` to `.env` and set:

| Variable | Purpose |
| --- | --- |
| `VITE_GOOGLE_AI_API_KEY` | Google AI Studio key used by the task-assistant service |

The Firebase web config is not read from the environment — it is defined directly in `src/firebase/config.js`. Replace it with your own project's config if you are running your own instance.

### Run

```bash
npm run dev      # Vite dev server (http://localhost:5173)
npm run build    # production build into dist/
npm run preview  # serve the production build
npm run lint     # ESLint
```

## Routes

| Path | Page | Access |
| --- | --- | --- |
| `/` | Home | Public |
| `/features` | Features | Public |
| `/about` | About | Public |
| `/contact` | Contact | Public |
| `/login` | Committee member login | Public |
| `/signup` | Sign up (invitation code) | Public |
| `/register-college` | College registration | Public |
| `/dashboard` | Dashboard | Protected |
| `/settings` | Settings | Protected |

## Status

The public site and the auth flow are complete. The dashboard renders working screens over seeded demo data; Firestore persistence for events, tasks and budgets is the next step.

## Team

- Arshvir Singh Kalsi ([@ArshvirSk](https://github.com/ArshvirSk))
- Rutu

## License

No license file is present in this repository.

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
