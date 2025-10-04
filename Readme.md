# 📈 Full-Stack Trading Platform

> AI-powered modern stock market app built with Next.js, Shadcn, Better Auth, and Inngest! Track real-time prices, set personalized alerts, explore company insights, and manage watchlists.

## 🌟 Overview

A comprehensive financial platform featuring real-time stock tracking, AI-powered insights, and automated workflows. The admin dashboard allows managing stocks, publishing news, and monitoring user activity, while event-driven workflows power automated alerts, AI-driven daily digests, earnings notifications, and sentiment analysis—perfect for developers who want a dynamic, real-time financial platform.

## 🔋 Features

### 📊 Core Trading Features

- **Stock Dashboard** - Track real-time stock prices with interactive line and candlestick charts, including historical data
- **Advanced Filtering** - Filter stocks by industry, performance, or market cap
- **Powerful Search** - Intelligent search system to quickly find the best stocks
- **Watchlist & Alerts** - Create personalized watchlists and set alert thresholds for price changes or volume spikes
- **Real-Time Notifications** - Instant email notifications to stay on top of the market

### 🏢 Company Analysis

- **Company Insights** - Detailed financial data including PE ratio, EPS, revenue
- **News & Filings** - Recent news, SEC filings, and analyst ratings
- **Sentiment Analysis** - AI-powered sentiment scores for informed decision-making

### 🤖 AI-Powered Features

- **Automated Workflows** - Event-driven processes powered by Inngest
- **AI Alerts & Summaries** - Personalized market summaries and daily digests
- **Earnings Notifications** - Automated earnings report notifications
- **Smart Insights** - AI-driven analysis for data-driven decisions

### 👨‍💼 Admin Dashboard

- **Stock Management** - Add, update, and manage stock listings
- **News Publishing** - Publish and manage financial news
- **User Monitoring** - Track user activity and engagement
- **Analytics & Insights** - Business intelligence and trading metrics

### ⚙️ Advanced Features

- **Customizable Notifications** - Fine-tune alerts based on user preferences
- **Real-Time Data Sync** - Live price updates and market data
- **Responsive Design** - Optimized for desktop, tablet, and mobile
- **High Performance** - Built with modern technologies for speed and scalability

## 🛠️ Tech Stack

### 🚀 Frontend

- **[Next.js](https://nextjs.org/)** - Powerful React framework with SSR and API routes
- **[TypeScript](https://www.typescriptlang.org/)** - Statically typed JavaScript for better code quality
- **[Shadcn](https://ui.shadcn.com/)** - Customizable, accessible React components
- **[TailwindCSS](https://tailwindcss.com/)** - Utility-first CSS framework

### 🔐 Authentication & Security

- **[Better Auth](https://better-auth.com/)** - Framework-agnostic authentication library
  - Email/password login
  - Social sign-on (Google, GitHub, Apple)
  - Multi-factor authentication

### 🗄️ Backend & Database

- **[MongoDB](https://www.mongodb.com/)** - Flexible NoSQL database with JSON-like documents
- **[Nodemailer](https://nodemailer.com/)** - Email sending for notifications and alerts

### 📊 Data & APIs

- **[Finnhub](https://finnhub.io/)** - Real-time financial data API
  - Stock, forex, and cryptocurrency data
  - Fundamental data and economic indicators
  - Financial news and market insights

### 🔄 Automation & Workflows

- **[Inngest](https://www.inngest.com/)** - Event-driven workflows and background jobs
  - Real-time alerts and notifications
  - AI-powered automated processes
  - Reliable, scalable workflow management

### 🤖 AI Integration

- **[Gemini API](https://ai.google.dev/)** - Google's AI for intelligent insights and analysis

### 🔍 Code Quality

- **[CodeRabbit](https://coderabbit.ai/)** - AI-powered code review assistant
  - Automated bug detection
  - Best practice enforcement
  - Consistent code quality

## 🤸 Quick Start

### Prerequisites

Make sure you have the following installed:

- **Git** - Version control
- **Node.js** (v18 or higher) - JavaScript runtime
- **npm** - Node Package Manager

### 📥 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Bhavesh-Solminde/Full-Stack-Trading-Platform.git
   cd Full-Stack-Trading-Platform
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env` file in the root directory:

   ```env
   NODE_ENV='development'
   NEXT_PUBLIC_BASE_URL=http://localhost:3000

   # FINNHUB API
   NEXT_PUBLIC_FINNHUB_API_KEY=your_finnhub_api_key
   FINNHUB_BASE_URL=https://finnhub.io/api/v1

   # MONGODB
   MONGODB_URI=your_mongodb_connection_string

   # BETTER AUTH
   BETTER_AUTH_SECRET=your_auth_secret
   BETTER_AUTH_URL=http://localhost:3000

   # GEMINI AI
   GEMINI_API_KEY=your_gemini_api_key

   # NODEMAILER
   NODEMAILER_EMAIL=your_email@example.com
   NODEMAILER_PASSWORD=your_email_password
   ```

4. **Get API Keys**

   Sign up for the following services:

   - **[MongoDB](https://www.mongodb.com/)** - Database hosting
   - **[Finnhub](https://finnhub.io/)** - Financial data API
   - **[Google AI Studio](https://ai.google.dev/)** - Gemini API access
   - **[Inngest](https://www.inngest.com/)** - Workflow automation

### 🚀 Running the Application

1. **Start the development server**

   ```bash
   npm run dev
   ```

2. **Start Inngest development server** (in a separate terminal)

   ```bash
   npx inngest-cli@latest dev
   ```

3. **Open your browser**
   ```
   http://localhost:3000
   ```

## 📁 Project Structure

```
Full-Stack-Trading-Platform/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   ├── dashboard/         # Dashboard pages
│   └── components/        # Page components
├── components/            # Reusable UI components
├── lib/                   # Utility functions and configurations
├── public/               # Static assets
├── types/                # TypeScript type definitions
├── inngest/              # Inngest workflow functions
└── README.md
```

## 🎯 Key Features in Detail

### 📈 Real-Time Trading Dashboard

- Live stock price updates
- Interactive charts (line & candlestick)
- Historical data visualization
- Performance metrics and analytics

### 🔔 Smart Alert System

- Price threshold alerts
- Volume spike notifications
- Earnings announcement alerts
- Custom alert conditions

### 🤖 AI-Powered Insights

- Daily market summaries
- Sentiment analysis of news
- Automated earnings reports
- Personalized investment insights

### 👥 User Management

- Secure authentication flow
- Personal watchlists
- Notification preferences
- Trading history and analytics

## 🚀 Deployment

### Production Build

```bash
npm run build
npm start
```

### Environment Setup

- Update `NEXT_PUBLIC_BASE_URL` to your production domain
- Update `BETTER_AUTH_URL` to your production URL
- Ensure all API keys are properly configured

## 🤝 Community & Support

If you're getting started and need assistance or face any bugs, join our active Discord community with over 50k+ members. It's a place where people help each other out.

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript checks

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Bhavesh Solminde**

- GitHub: [@Bhavesh-Solminde](https://github.com/Bhavesh-Solminde)
- LinkedIn: [Bhavesh Solminde](https://www.linkedin.com/in/bhaveshsolminde/)

## 🙏 Acknowledgments

- **Finnhub** for comprehensive financial data API
- **Inngest** for powerful workflow automation
- **Better Auth** for seamless authentication
- **Shadcn** for beautiful UI components
- **Next.js** community for excellent framework

---

⭐ **If you find this project helpful, please give it a star!** ⭐

Built with ❤️ for the trading and developer community
