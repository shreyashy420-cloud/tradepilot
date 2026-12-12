# TradePilot

A private trading journal starter built with React, Vite and Supabase.

## Setup (no code editing beyond configuration)
1. Install Node.js LTS from https://nodejs.org/ if it is not installed.
2. Extract this ZIP folder.
3. In the project folder, duplicate `.env.example` and rename the copy to `.env`.
4. In `.env`, replace the example URL and key with your Supabase Project URL and **publishable** key. Never use a `service_role` or secret key in the browser.
5. Open a terminal in this folder and run `npm install`, then `npm run dev`.
6. To create a production build, run `npm run build`.

## Supabase notes
- This app expects the `accounts` and `trades` tables from the initial TradePilot schema.
- Create the `account_rules` table as described in the setup SQL.
- Keep the `trade-screenshots` bucket private. Upload object names under a folder named with the authenticated user's UUID.
- For a personal-only app, disable public sign-ups after creating the owner user. The owner can be created in Supabase Authentication > Users.
- Enable email/password sign-in and configure the Supabase Auth Site URL and redirect URLs for local development and the deployed Vercel domain.

## Current starter scope
- Supabase email/password sign-in, sign-up UI and password-reset email flow.
- Dashboard overview and P&L summary from recorded trades.
- Manual trade entry and basic prop/broker account records.
- Journal list, basic analytics cards, calendar placeholder, risk settings overview.
- USD display and IST date rendering.

MT5/cTrader connector, automatic catch-up, CSV import, full prop-firm rule engine, two-image upload workflow, PDF/Excel reports and complete analytics are planned as later implementation stages. Live platform sync requires a connector running on a computer with the trading terminal/API access; this browser app alone cannot sync trades when the computer is off.
