# CuteStuff.lk — E-commerce case study

[Visit the live storefront](https://cutestufflk.netlify.app/)

## Problem

Small personalized-gift retailers need a storefront that is easy to browse on mobile, plus a practical way to manage products, orders and invoices without relying on disconnected manual records.

## Solution

CuteStuff.lk is a responsive full-stack storefront for stationery and personalized gifts. The project combines customer-facing browsing with an administrative workflow that supports product, inventory, order and invoice management.

## Selected capabilities

- Responsive catalog, product search and category navigation
- Mobile-friendly shopping experience
- Product variants and personalized gift options
- Administrative product, order and inventory workflows
- Branded invoice generation, preview, PDF printing and download

## Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Data and authentication | Supabase, PostgreSQL |
| Product media | Cloudinary |
| Hosting | Netlify |

## Architecture overview

```mermaid
flowchart LR
  A[Customer storefront] --> B[React application]
  C[Authorized admin] --> B
  B --> D[Supabase authentication and data]
  B --> E[Cloudinary media]
  B --> F[Invoice preview and PDF output]
  G[Netlify hosting] --> B
```

The diagram describes the high-level application architecture rather than private implementation details.

## Engineering highlights

- Build responsive interfaces for narrow and wide screens.
- Keep product, order and invoice workflows organized and validate inputs.
- Use role-aware access and separate administrative responsibilities.
- Test changes before production deployment; verify release behavior and resolve regressions.

## Current status

The storefront and invoice tooling are live. The mobile navigation, expanding search and rotating banners have been released. Future enhancements are treated separately from the existing live functionality.

## Lessons and next steps

A good business application is not just a polished interface: it must support reliable operations, accurate records and a simple customer experience. The next focus is validating the storefront with real customers and using their feedback to prioritize further iteration.

## Source and privacy

This is a public portfolio case study, not an open-source release. Business source code, customer and order data, private configuration and administrative details remain private. The live storefront is the public demonstration.
