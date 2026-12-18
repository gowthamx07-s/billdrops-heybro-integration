# BillDrops POS & HEY BRO Storefront Integration

Architecture and integration overview for a multi-part retail and e-commerce system deployed on **Vercel** with **Supabase** and **Cloudinary**.

> *Note: Application source code and credentials are kept private because this system supports live websites (`billdrops.com`).*

## System Components
- **BillDrops POS & Customer Ledger** (`billdrops.com`) – Core billing, orders, and customer records.
- **Atelier Apparel Admin Panel** – Product management panel syncing uploaded apparel images to Cloudinary and catalog data to Supabase.
- **HEY BRO Storefront** – Customer-facing clothing store displaying products filtered by `client_id`.

## Order Sync Flow (Initial Webhook Implementation — Later Removed)
```text
HEY BRO Storefront (Checkout)
        │
        │  HTTP POST (JSON: order, customer details, address)
        ▼
/api/webhook/heybro-order (BillDrops on Vercel)
        │
        ▼
Supabase Database (clients, products, POS tables + RLS)
```

## My Contributions
- Configured **Supabase** tables (`clients`, `products`, and POS schema tables), **Row-Level Security (RLS)** policies, and table permissions.
- Integrated **Cloudinary** image uploads and filtered storefront catalog queries by `client_id`.
- Built and tested a checkout webhook (`/api/webhook/heybro-order`) to sync storefront orders, customer details, and addresses to BillDrops by debugging JSON payloads and webhook logs (later removed during project changes).
- Managed **Vercel** environment variables and production redeployments.

## Tech Stack
`JavaScript` • `Vite` • `Supabase (PostgreSQL, RLS)` • `Webhooks (HTTP/JSON)` • `Cloudinary` • `Vercel`
