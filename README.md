# Financial Tax Planning Software (财务税务筹划软件)

This is a Next.js application for intelligent tax planning, built based on the PRD v1.0.

## Features

- **Enterprise Management**: Add and manage enterprise details.
- **Intelligent Tax Planning**: Generate tax optimization strategies based on enterprise profile.
- **Policy Library**: Browse and search tax policies and regulations.
- **Dashboard**: Overview of managed enterprises and tax savings.

## Tech Stack

- **Frontend**: Next.js (App Router), React, Ant Design, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: SQLite (via Prisma ORM)

## Getting Started

1.  **Install Dependencies**:
    ```bash
    npm install
    ```

2.  **Initialize Database**:
    ```bash
    npx prisma generate
    npx prisma db push
    ```

3.  **Run Development Server**:
    ```bash
    npm run dev
    ```

4.  **Open Browser**:
    Navigate to [http://localhost:3000](http://localhost:3000).

## Project Structure

- `app/`: Next.js App Router pages and API routes.
- `components/`: Reusable UI components.
- `lib/`: Utility functions and database client.
- `prisma/`: Database schema.
- `public/`: Static assets.

## Notes

- The current version uses a local SQLite database (`dev.db`).
- Tax planning logic is simulated for demonstration purposes in the prototype.
