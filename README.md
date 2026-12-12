# Kal-Cali

Financial literacy, made fun. Kal-Cali is a Hebrew web app that teaches young adults how to manage their money: reading a pay slip, taxes, pension, insurance, credit cards and national insurance. Each topic is broken into short milestones, and users collect stickers and track their progress as they learn.

Built for and handed over to the [Mityaalim](https://www.mityaalim.org) nonprofit.

**Live app:** [kal-cali.vercel.app](https://kal-cali.vercel.app)

![Kal-Cali welcome screen](kalcali_homepage.jpeg)

## Features

- **Six learning topics:** pay slip, tax, pension, insurance, credit cards and national insurance, each split into bite-sized milestones.
- **Progress tracking:** per-topic and overall progress bars, saved to each user's profile.
- **Stickers and rewards** for completed milestones.
- **Gender-adapted content:** all text is written in both masculine and feminine Hebrew forms, and users can switch at any time.
- **Simulated chats** that walk through real-life conversations, such as asking a pension advisor where to start or an insurance representative what car insurance covers.
- **Personal notebook** and a **financial dictionary** of key terms.
- **Onboarding guide** for first-time users.
- **Accounts:** email sign-up with verification, Google sign-in, password reset and personal details.
- **Contact form** that emails the nonprofit directly.

## Tech stack

Next.js 14 (App Router) · React 18 · TypeScript · Firebase Authentication · Cloud Firestore · Firebase Admin SDK · Nodemailer · Vercel

## Architecture

```mermaid
flowchart LR
    User --> App["Next.js app on Vercel"]
    App -- "sign-up, login, Google" --> Auth["Firebase Auth"]
    App -- "progress, stickers, profile" --> DB["Cloud Firestore"]
    App -- "topic content" --> JSON["JSON content files"]
    App -- "contact form" --> Mail["Nodemailer"]
    Cron["Scheduled cleanup call"] -- "API key" --> Cleanup["api/cleanup-users"]
    Cleanup --> Admin["Firebase Admin"]
    Admin --> Auth
```

- **Content as data.** Every topic, milestone, dictionary entry and chat lives in JSON files under `src/lib/content`, with separate masculine and feminine text. Adding or editing content doesn't require code changes.
- **User progress** is stored per user in Firestore, by topic and milestone.
- **API routes:**
  - `GET /api/topics/[topic]` serves a topic's content.
  - `POST /api/send-email` sends contact form messages.
  - `POST /api/cleanup-users` removes accounts that stayed unverified or incomplete for 48 hours. It is protected by an API key and uses the Firebase Admin SDK.

## Project structure

```
src/
├── app/            # Pages (App Router) and API routes
│   ├── [topic]/    # Topic pages, milestones, chats and summaries
│   └── api/        # topics, send-email, cleanup-users
├── components/     # Shared UI: header, modals, sign-up flow, onboarding
├── context/        # React context (sign-up state)
├── hooks/          # useMilestone, useDictionary
└── lib/
    ├── content/    # Topic and dictionary content (JSON)
    └── firebase/   # Firebase client, auth and admin setup
```

## Running locally

Requires Node.js 18 or later and a Firebase project with Authentication and Firestore enabled.

```bash
git clone https://github.com/rotemmin/kal-cali.git
cd kal-cali
npm install
```

Copy `.env.local.template` to `.env.local` and fill in the values:

```
# Firebase (client)
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

# Firebase Admin (server, used by the cleanup route)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=
CLEANUP_API_KEY=

# Contact form
EMAIL_USER=
EMAIL_PASSWORD=
```

Start the development server:

```bash
npm run dev
```

The app runs at http://localhost:3000.

## Team

Built by a team of three developers and extended by [Rotem Minai](https://github.com/rotemmin) through 2025.
