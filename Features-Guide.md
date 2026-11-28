# Features Guide

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/features-overview.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/features-overview-light.svg">
  <img src="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/features-overview.svg" alt="Corevia Features Overview" width="100%"/>
</picture>

## Sales & Growth Modules

- **Leads & Pipeline**: Track leads across stages (`NEW → CONTACTED → QUALIFIED → CONVERTED / LOST`), monitor total pipeline value and conversion rate, and convert qualified leads into Clients & Deals in 1 click.
- **Commercial Quotes**: Build multi-line proposals with discounts, VAT, and validity dates, track statuses (`DRAFT`, `SENT`, `ACCEPTED`, `DECLINED`, `EXPIRED`), and convert accepted quotes directly into Deals/Orders.
- **Deals, Clients, Companies & Products**: High-speed searchable tables, Client 360° Timeline & Notes, Excel (`.xlsx`) export, and **CSV / XLSX Bulk Import** directly from Clients and Products views.
- **Payments, Invoices & Documents**: Track partial/full payments, advances, overdue escalations, voids, contracts, and proforma invoices.
- **Tasks & Reports**: Switchable **Table / Kanban Board**, priorities, comments, and monthly/annual analytics.

## Navigation & Productivity

- **Global Command Palette (`Ctrl+K` / `Cmd+K`)**: Instant search across clients, companies, leads, quotes, deals, tasks, products, and workspace pages (works on both EN and RU keyboard layouts).
- **Favorites / Pins & Recents**: Pin frequently accessed entities directly in the sidebar.
- **Live WebSocket Sync**: Open views update automatically when teammates create or edit records; live sidebar presence shows who is online and what page they are viewing.

## AI Assistant & Oversight

- **SSE Streaming**: Real-time token streaming with Markdown tables and collapsible `<details>` product blocks.
- **Clickable Deep Links**: Jump directly to referenced `#ORD-...` orders and invoices from assistant replies.
- **UUID Chat History**: Create, switch, and delete persistent AI sessions.
- **AI Oversight** *(Protected Admin only)*: Review employee AI conversations with automated risk flags.

## Encrypted Team Chats

- **Per-Chat AES-256-GCM Encryption**: Isolated keys for both direct messages and group rooms, including encrypted file and image attachments.
- **Message Actions**: Right-click any message to **Reply** (quote), **Forward**, **Copy**, or **Delete** (*for everyone* / *for me*).
- **Notifications**: Live `online` / `last seen` / `typing...` indicators, unread counters, custom audio alerts, in-app toasts, and native OS notifications when minimized.

## Webhooks & API Keys *(Admin)*

- Issue and revoke `crv_*` inbound API keys with one-time secret reveal and copyable `POST /api/webhooks/leads` snippets.
- Manage outgoing webhook subscriptions (`whsec_*`) and inspect delivery statuses.
