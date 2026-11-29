# Evenza

Evenza is a Next.js platform for managing events, trips, interviews, and member
payments, with dedicated member and admin dashboards.

## Features

- Public event, trip, and interview listings with registration/enrollment forms
- Member dashboard for profiles, payments, queries, and activity
- Admin dashboard for managing users, events, trips, payments, messages, content, and settings
- JWT-based authentication with protected admin routes
- MongoDB persistence via Mongoose
- File uploads backed by AWS S3
- Email notifications via SMTP

## Tech Stack

- [Next.js 15](https://nextjs.org/) (App Router)
- [React 19](https://react.dev/) and TypeScript
- [Tailwind CSS](https://tailwindcss.com/) with [shadcn/ui](https://ui.shadcn.com/) components
- [MongoDB](https://www.mongodb.com/) and [Mongoose](https://mongoosejs.com/)
- [NextAuth.js](https://next-auth.js.org/) credentials provider

## Getting Started

Install dependencies:

```bash
pnpm install
```

Create a `.env.local` file in the project root and configure the environment
variables listed below, then start the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Environment Variables

| Variable | Description |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string (defaults to `mongodb://localhost:27017/Evenza`) |
| `NEXTAUTH_SECRET` | Secret used to sign JWT authentication tokens |
| `NEXT_PUBLIC_API_URL` | Base URL for client-side API requests |
| `AWS_REGION` | AWS region for S3 uploads |
| `AWS_S3_BUCKET` | S3 bucket used for uploads |
| `AWS_ACCESS_KEY_ID` | AWS access key ID |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key |
| `EMAIL_SERVER_HOST` | SMTP server host |
| `EMAIL_SERVER_PORT` | SMTP server port |
| `EMAIL_SERVER_USER` | SMTP username |
| `EMAIL_SERVER_PASSWORD` | SMTP password |
| `EMAIL_SERVER_SECURE` | Whether the SMTP connection uses TLS |
| `EMAIL_FROM` | Sender address for outgoing email |

## Available Scripts

```bash
pnpm dev    # Start the development server
pnpm build  # Create a production build
pnpm start  # Run the production build
pnpm lint   # Run ESLint
```

## Admin Setup

After configuring the database, create the first admin account at
[`/admin/setup`](http://localhost:3000/admin/setup). Once an admin exists, sign
in at [`/login`](http://localhost:3000/login) to access the admin dashboard.
