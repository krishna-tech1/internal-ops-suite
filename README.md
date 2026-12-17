# Internal Operations Suite

End-to-end internal business operations suite with a **Node.js + Express** backend (`backend/`), a **React + TypeScript + Vite** web portal (`web/`), and a **Flutter** companion mobile app (`mobile/`).

**Live Deployment:** [https://internal-tool-phi.vercel.app](https://internal-tool-phi.vercel.app)

## Tech Stack

- Node.js & Express + Bcryptjs
- React, TypeScript & Vite + React Router v7
- Flutter & Dart (`internal_boss_app`)
- Vercel Serverless & Static Hosting

## Project Structure

- `backend/` — Node.js API (`src/app.js`) with Vercel config
- `web/` — TypeScript + React admin/web dashboard
- `mobile/` — Flutter mobile client

## Getting Started

```bash
git clone https://github.com/krishna-tech1/internal-ops-suite.git
cd internal-ops-suite/backend && npm install && npm run dev
cd ../web && npm install && npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
