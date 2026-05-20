# Donathell Backend

The backend service for the Donathell donation platform, providing a REST API, Server-Sent Events (SSE) for real-time updates, and data persistence.

[![Node.js](https://img.shields.io/badge/Node.js-Backend-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5-lightgrey.svg)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248.svg)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-PubSub-DC382D.svg)](https://redis.io/)

**Frontend Repository:** [DolgopolovArseniy/donathell-front](https://github.com/DolgopolovArseniy/donathell-front)

**Developer Contact:**

- [LinkedIn](https://www.linkedin.com/in/arseniydolgopolov/)
- [Email](mailto:arseniy.dolgopolov@outlook.com)

---

## Overview

Donathell Backend is an Express 5 application serving as the API and data layer for the Donathell platform. It handles user authentication via JWT, manages donation transactions in MongoDB, and utilizes Redis Pub/Sub to implement real-time Server-Sent Events (SSE).

---

## Architecture

The backend utilizes Redis for broadcasting real-time events across potential multiple server instances, ensuring clients receive immediate donation updates via SSE.

```mermaid
flowchart LR
    Client([Client Browser])
    API[Express Server]
    DB[(MongoDB)]
    Redis[(Redis Pub/Sub)]

    Client -- "POST /transactions" --> API
    API -- "Save Transaction" --> DB
    API -- "Publish Event" --> Redis
    Redis -- "Subscribe Event" --> API
    API -- "SSE (data: transaction)" --> Client
```

---

## API & Data Implementation

### Endpoints (Postman)

| Action | Screenshot |
| :--- | :--- |
| **Signup** | ![Signup Endpoint](docs/images/post-signup-postman.png) |
| **Get Current User** | ![Get Me Endpoint](docs/images/get-me-postman.png) |
| **Get User by Slug** | ![Get User Endpoint](docs/images/get-user-by-slug-postman.png) |
| **Create Transaction** | ![Post Transaction](docs/images/post-transactions-postman.png) |
| **Get Transactions** | ![Get Transactions](docs/images/get-transactions-postman.png) |
| **Get Stats** | ![Get Stats](docs/images/get-stats-postman.png) |

### Database Schema (MongoDB Compass)

| Collection | Screenshot |
| :--- | :--- |
| **Users** | ![Users Collection](docs/images/mongodb-compass-users.png) |
| **Transactions** | ![Transactions Collection](docs/images/mongodb-compass-transactions.png) |

---

## Tech Stack Architecture

### Backend

- **Node.js & Express 5:** Handles HTTP requests, routing, and middleware orchestration.
- **MongoDB & Mongoose:** Stores `Users` and `Transactions` with defined schemas and validation.
- **Redis (ioredis):** Implements a Pub/Sub mechanism to broadcast donation events, allowing the SSE stream to push updates to connected clients.
- **Authentication & Security:** Uses `jsonwebtoken` for stateless authentication, `bcrypt` for password hashing, `helmet` for HTTP headers, and `cors` for cross-origin access.

---

## AI-Assisted Development

AI was utilized in this project primarily to assist with writing boilerplate code and to aid in understanding specific concepts and logic, such as the implementation details of Server-Sent Events and Redis Pub/Sub integration. The core architecture, database design, and API structure were developed independently.

---

## Future Features

- ⚡ **Bun Migration:** Move the backend from Node.js to Bun to improve execution speed.
- 📊 **CSV Export:** Implement functionality for content creators to download their donation history.
- 🎯 **Goals & Targeted Gatherings:** Introduce a feature where users can set up targeted fundraising campaigns with progress tracking.

---

## Local Setup

```bash
# Clone the repository
git clone https://github.com/DolgopolovArseniy/donathell-back.git
cd donathell-back

# Install dependencies
npm install

# Setup your config.env file
# Create a config.env in the root directory and add:
# DATABASE=<your-mongodb-uri>
# DATABASE_PASSWORD=<your-mongodb-password>
# JWT_SECRET=<your-jwt-secret>
# JWT_EXPIRES_IN=90d

# Start the development server
npm run dev
```
