# 🏋️ AI Fitness Trainer

> An intelligent, voice-enabled fitness coaching application powered by AI — built with Next.js, Convex, Clerk, and Google Generative AI.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-ai--fitnesstrainer-brightgreen?style=for-the-badge&logo=vercel)](https://ai-fitnesstrainer-kappa.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Convex](https://img.shields.io/badge/Convex-EE342F?style=for-the-badge&logo=convex&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-Private-red?style=for-the-badge)

---

## ✨ Features

- 🤖 **AI-Powered Coaching** — Personalized fitness advice via Google Generative AI & OpenAI
- 🎙️ **Voice Interaction** — Hands-free coaching experience powered by Vapi AI
- 🔐 **Authentication** — Secure sign-in/sign-up via Clerk
- ⚡ **Real-Time Data** — Live updates with Convex as the backend database
- 🎨 **Modern UI** — Clean, responsive interface built with shadcn/ui and Tailwind CSS
- 📱 **Fully Responsive** — Optimized for desktop and mobile

---

## 🛠️ Tech Stack

| Layer          | Technology                                      |
|----------------|-------------------------------------------------|
| Framework      | Next.js 16 (App Router, Turbopack)              |
| Language       | TypeScript                                      |
| Styling        | Tailwind CSS v4, shadcn/ui                      |
| Auth           | Clerk                                           |
| Database       | Convex (real-time backend)                      |
| AI (Text)      | Google Generative AI, OpenAI                    |
| AI (Voice)     | Vapi AI                                         |
| Deployment     | Vercel                                          |

---

## 📁 Project Structure

```
ai_fitnesstrainer/
├── src/
│   ├── app/              # Next.js App Router pages & layouts
│   ├── components/       # Reusable React components
│   └── lib/              # Utility functions & API helpers
├── convex/               # Convex backend schema & functions
├── public/               # Static assets
├── .env.local            # Environment variables (not committed)
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- A [Clerk](https://clerk.com/) account (for auth)
- A [Convex](https://convex.dev/) account (for real-time DB)
- A [Google AI Studio](https://aistudio.google.com/) API key
- An [OpenAI](https://platform.openai.com/) API key
- A [Vapi](https://vapi.ai/) account (for voice features)

### 1. Clone the Repository

```bash
git clone https://github.com/jazaakhan/ai_fitnesstrainer.git
cd ai_fitnesstrainer
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the root:

```env
# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Convex
NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url
CONVEX_DEPLOY_KEY=your_convex_deploy_key

# Google Generative AI
GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_key

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Vapi
NEXT_PUBLIC_VAPI_API_KEY=your_vapi_public_key
VAPI_PRIVATE_KEY=your_vapi_private_key
```

### 4. Set Up Convex

```bash
npx convex dev
```

This will link your project to your Convex deployment and start the backend.

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🌐 Deployment

This app is deployed on **Vercel** and live at:
**[https://ai-fitnesstrainer-kappa.vercel.app](https://ai-fitnesstrainer-kappa.vercel.app)**

To deploy your own instance:

1. Push the repo to GitHub
2. Import it in [Vercel](https://vercel.com)
3. Add all environment variables in Vercel's project settings
4. Deploy the Convex backend: `npx convex deploy`

---



## 👤 Author

**Jazaa Khan**

[![GitHub](https://img.shields.io/badge/GitHub-jazaakhan-181717?style=flat-square&logo=github)](https://github.com/jazaakhan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jazaakhan02-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/jazaakhan02)

---

> ⭐ If you found this project helpful, please consider giving it a star!
