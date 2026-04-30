## 💎 Reyu Diamond App

Reyu Diamond App is a secure, role-based marketplace designed for seamless diamond trading between verified users.

### 🚀 Key Features
- 🔐 Secure authentication with role-based access control (RBAC)
- 🪪 KYC management for verified and trusted transactions
- ⚡ Scalable backend using MongoDB and Firebase
- 🔄 Real-time data handling and updates
- 🛡️ Production-ready architecture focused on security and performance

### 🧠 Overview
The system is built to ensure trust, compliance, and efficiency in diamond trading workflows. Its modular backend architecture allows easy scalability and integration with future services.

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
