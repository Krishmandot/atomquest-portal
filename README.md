# AtomQuest Portal

A goal and performance management portal where employees set goals, managers approve them, and progress is tracked and scored.

**Live demo:** https://atomquest-portal-kappa.vercel.app

## What it does

- Role-based views for employees, managers and HR admin
- Employees create goals with a thrust area, unit of measurement, target and weightage, and log achievements against them
- Approval workflow: goals move from draft to submitted, and managers can approve them or return them for revision with comments
- Automatic performance score per goal, computed from target vs achievement and capped at 150
- Managers and admin can push shared goals (like "Zero safety incidents") to every employee at once
- Admin overview of all goals across the organization
- Email notifications on goal submission, approval and return, sent with the Resend API

## Demo

The app runs on seeded demo data, so no sign-up is needed. On the login screen, pick any user to see that role's view (employee, manager or admin).

## Tech stack

- Next.js (App Router) and React
- Tailwind CSS for styling
- Resend for transactional email

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

To enable email notifications, add your Resend key to `.env.local`:

```
RESEND_API_KEY=your_key_here
```
