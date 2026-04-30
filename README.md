# Reyu Diamond App (BE)

Reyu Diamond App is a role-based marketplace app with secure auth, KYC management, and a scalable MongoDB + Firebase backend.

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-brightgreen)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.x-red)](https://expressjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-green)](https://mongodb.com)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-purple)](https://stripe.com)

Reyu Jewels BE is a production-ready **diamond/jewels B2B marketplace backend**. Supports role-based trading: retailers/wholesalers/manufacturers/brokers with auctions, direct deals, escrow, KYC, real-time chat, ads, ratings, notifications, and admin tools.

## ✨ Features
- 🔐 **Secure Auth**: JWT, email/OTP verification, password reset
- 🆔 **KYC Management**: Document upload/verification (admin approval)
- 📦 **Inventory**: Media uploads (Cloudinary), barcode generation
- 🛒 **Auctions & Bids**: Timed auctions w/ cron auto-close, live bidding
- 💬 **Real-time Chat**: Socket.io conversations/messages
- 🤝 **Deals Workflow**: Negotiate → Escrow (Stripe) → Ship/Deliver/Dispute → PDF contract
- 💰 **Payments**: Stripe Connect (onboarding/payouts), payment intents
- 📢 **Ads & Requirements**: Ad placements, buyer requirements posting
- ⭐ **Ratings & Badges**: User ratings, achievement badges
- 🔔 **Notifications**: FCM push, in-app unread counts
- 👨‍💼 **Admin Dashboard**: Stats, user/ads/deals/auctions oversight, dispute resolution
- 📊 **More**: Cron jobs, PDF gen (Puppeteer), logging (Winston), rate limiting

## 🛠 Tech Stack
| Category | Technologies |
|----------|--------------|
| Runtime | Node.js, Express 5 |
| Lang/DB | TypeScript, MongoDB (Mongoose) |
| Real-time | Socket.io |
| Payments | Stripe Connect/Escrow |
| Media | Cloudinary, Multer |
| Email/Push | Nodemailer, Firebase FCM |
| Utils | JWT/bcrypt, Zod/Validator, Puppeteer/PDFKit, Winston, node-cron |
| Security | Helmet, CORS, Rate Limit, Custom Middlewares |

## 📁 Project Structure
```
server/
├── src/
│   ├── config/     # DB, Cloudinary, Stripe, Email, Firebase
│   ├── controllers/ # Feature handlers (auth, deal, auction, etc.)
│   ├── models/     # Mongoose schemas (User, Deal, Inventory, etc.)
│   ├── routes/     # API routes
│   ├── services/   # Business logic
│   ├── middlewares/ # Auth, upload, validation, permissions
│   ├── utils/      # Logger, OTP, templates, errors
│   └── server.ts   # Entry point
├── package.json
└── tsconfig.json
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB Atlas/Compass
- Stripe/Cloudinary/Firebase accounts

### Setup
```bash
# Clone & Install
git clone <repo>
cd reyu-diamond-app
npm install  # root deps
cd server && npm install

# Env Setup (copy .env.example → .env)
# See Environment Variables below

# Seed Data
cd server
npm run seed:admin  # npx tsx src/scripts/seed-admin.ts
npm run seed:badges # npx tsx src/scripts/seed-badges.ts
```

### Run
```bash
# Development (nodemon + tsx)
npm run dev  # root: concurrently server/client (server only focus)

# Or direct
cd server && npm run dev

# Production
npm run build  # tsc
npm start      # node dist/server.js
```

Base URL: `http://localhost:5000/api`

## 📖 API Documentation
See [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) for **all endpoints** (methods, auth, payloads).

Postman: Import [Reyu Jewels BE API.postman_collection.json](./Reyu Jewels BE API.postman_collection.json)

## 🌟 Seeding & Scripts
```bash
npx tsx server/src/scripts/seed-admin.ts
npx tsx server/src/scripts/seed-badges.ts
```