# EcomClient

A React and TypeScript storefront interface for customer and administrator e-commerce workflows.

## Overview

EcomClient is a Vite-powered single-page application. It provides login and registration routes, customer product/order/profile/checkout pages, and administrator product/user/order pages.

## Key Features

- Login and registration screens
- Customer product browsing, orders, profile, and checkout routes
- Admin product, user, and order management routes
- Shared customer, admin, and public layouts
- Toast notifications and typed React components

## Tech Stack

React 19, TypeScript, Vite, React Router, Tailwind CSS 4, Axios, React Hook Form, Zod, Radix UI, and Sonner.

## Workflow

```mermaid
flowchart LR
    A[Browser URL] --> B[React Router]
    B --> C{Route group}
    C --> D[Public authentication layout]
    C --> E[Customer layout and pages]
    C --> F[Admin layout and pages]
    D --> G[API requests via Axios]
    E --> G
    F --> G
```

## Project Structure

```text
.
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── layouts/
│   ├── pages/
│   └── components/
├── package.json
└── vite.config.ts
```

## Installation and Execution

Requires Node.js and npm.

```bash
git clone https://github.com/gireeshpatgar17/EcomClient.git
cd EcomClient
npm install
npm run dev
```

Create a production bundle with `npm run build`; preview it locally with `npm run preview`.

## Author

**Gireesh Sadanand Patgar** · [GitHub](https://github.com/gireeshpatgar17)
