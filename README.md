# BankShield.AI

Fraud-protection and anti-coercion digital banking platform built with **Next.js 14**, **TypeScript**, and **Tailwind CSS** (`technoVIT'26` Top 5 finalist project).

## Key Features

- **Dynamic Safe Cap & Risk Engine:** Evaluates transaction amounts, call-state telemetry, and authority-coercion keywords to compute risk scores and dynamic caps.
- **Anti-Coercion & Escrow Controls:** Supports distress alerts, reversible escrow holds, and guardian oversight workflows.
- **Voice Warning Accessibility:** Uses the browser Web Speech API (`speechSynthesis`) for clear anti-scam spoken advisories.
- **Multi-Tab Sync:** Synchronizes transaction state across views using `BroadcastChannel` and local storage.

## Tech Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Styling & Icons:** Tailwind CSS, Lucide React
- **Integrations:** Supabase client (`@supabase/supabase-js`)

## Run Locally

```bash
git clone https://github.com/Salih-pv/BankShield-AI.git
cd BankShield-AI
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.
