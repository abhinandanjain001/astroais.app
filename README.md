# ✨ Astrois — AI-Powered Astrology Platform

<p align="center">
  <b>A modern astrology platform combining personalized Kundli calculations, AI-powered conversations, and practical daily guidance.</b>
</p>

<p align="center">
  <a href="https://astroais.app">
    <img src="https://img.shields.io/badge/Live%20Website-astroais.app-gold?style=for-the-badge" alt="Live Website" />
  </a>
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-blue?style=for-the-badge&logo=typescript" alt="TypeScript" />
</p>

## 🌟 About The Project

**Astrois** is a premium astrology web application designed to make personalized astrological insights more accessible through modern web technologies and artificial intelligence.

The platform combines personal birth details, Kundli calculations, multilingual AI astrology conversations, and practical daily guidance in one experience.

It focuses on bringing traditional astrology concepts together with modern AI-powered interactions and a user-friendly digital platform.

🌐 **Live Application:** https://astroais.app

## ✨ Key Features

### 🔐 User Authentication & Personal Profiles
- Firebase-powered user authentication.
- Personal birth details management.
- Individualized user profiles.

### 🔮 Personalized Kundli
- Generate personalized Kundli based on birth details.
- View calculated astrological information.
- Download Kundli as an image.

### 🤖 AI Astrology Chat
- AI-powered astrology conversations using OpenRouter.
- Multilingual chat experience.
- Personalized conversational interactions.

### 📅 Daily Guidance & Goals
- Free daily practical guidance.
- Checkable daily goals.
- Daily reflections organized by user, profile, and date.

### 💳 Secure Payment Integration
- Razorpay checkout integration.
- Server-side payment verification.
- Multiple access options:
  - ₹5 — Chat Pass
  - ₹199 — Day Pass
  - ₹1,999 — 30-Day Pass

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Framework | Next.js 16 |
| Frontend | React 19 |
| Language | TypeScript |
| Authentication | Firebase |
| AI Integration | OpenRouter |
| Payments | Razorpay |
| Database ORM | Drizzle ORM |
| UI | Base UI, Radix UI, Shadcn ecosystem |
| Styling | Tailwind CSS 4 |
| Validation | Zod |
| Deployment | Vercel |

## 🚀 Getting Started

Follow these steps to run Astrois locally.

### Prerequisites

- Node.js 22.13 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/abhinandanjain001/astroais.app.git
```

### 2. Navigate to the project

```bash
cd astroais.app
```

### 3. Install dependencies

```bash
npm ci
```

### 4. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env.local
```

Configure the required environment variables using your own Firebase, OpenRouter, Razorpay, and other service credentials as applicable.

Refer to `.env.example` and the project documentation for the exact variable names.

**Security:** Never commit `.env.local`, API keys, payment secrets, or private credentials.

### 5. Start the development server

```bash
npm run dev
```

### 6. Open the application

Visit:

```text
http://localhost:3000
```

## 🏗️ Production Build

To create and run a production build locally:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

Run lint checks:

```bash
npm run lint
```

## 🌍 Deployment

Astrois is deployed as a Next.js application using Vercel.

To deploy your own instance:

1. Import the GitHub repository into Vercel.
2. Configure the required environment variables.
3. Verify Firebase and OpenRouter configuration.
4. Configure Razorpay credentials for payment functionality.
5. Deploy the application.
6. Verify authentication, Kundli generation, AI chat, and payment flows.

## 🔒 Security & Privacy

- API credentials are maintained through environment variables.
- Payment verification is performed server-side.
- Firebase is used for authentication.
- Never expose private service credentials in client-side code.

## 🎯 Project Objectives

- Build a real-world AI-powered web application.
- Integrate generative AI into a domain-specific product.
- Implement user authentication and personal profiles.
- Explore payment gateway integration and server-side verification.
- Develop a scalable, modern web application architecture.
- Combine traditional astrology concepts with conversational AI.

## 👨‍💻 Developer

**Abhinandan Jain**

Software Developer | AI & Full Stack Development Enthusiast

- GitHub: [@abhinandanjain001](https://github.com/abhinandanjain001)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/abhinandanjain1725/)

## ⭐ Support

If you find Astrois interesting, consider giving the repository a ⭐ on GitHub.

Feedback, suggestions, and contributions are welcome!

---

<p align="center">
  <b>Where Traditional Astrology Meets Artificial Intelligence. ✨</b>
</p>

<p align="center">
  <a href="https://astroais.app">Explore Astrois</a>
</p>
