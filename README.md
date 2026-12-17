# UPI Transaction Fraud Detection App

A web application that helps flag potentially suspicious UPI (Unified Payments Interface) transactions, built as part of my MSc in Applied Data Science portfolio.

## Overview

UPI is India's most widely used real-time payment system, and transaction fraud is a growing concern for everyday users. This project explores how a simple, user-friendly interface backed by cloud services can surface risky transactions early, combining data-science thinking with a modern web stack.

## Tech Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend / Services:** Firebase
- **Hosting:** Firebase App Hosting (`apphosting.yaml`)

## Features

- Clean, responsive interface for reviewing UPI transactions
- Flags transactions that look potentially suspicious so they can be reviewed
- Firebase-backed services for data handling and deployment

## Getting Started

```bash
# Install dependencies
npm install

# Run the development server
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

## Configuration

Copy `.env.example` to `.env.local` and fill in your own Firebase project values:

```bash
cp .env.example .env.local
```

Never commit real credentials — `.env*` files are excluded via `.gitignore` (except `.env.example`).

## Author

**Infant Winfred L A** — Data Analyst, MSc Applied Data Science
[LinkedIn](https://www.linkedin.com/in/iwfred18) · [GitHub](https://github.com/iwfred18)
