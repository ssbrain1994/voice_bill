# VoiceBill POS

Conversational voice-to-bill restaurant POS with multi-table floor management, built as a single static page (`index.html`).

## Features
- **Hands-free voice billing** (`en-IN`, `hi-IN`, `en-US`) with single-turn auto-stop, duplicate-result protection, and TTS echo suppression
- **Natural commands**: Add multiple dishes, repeat (`add`), `update <dish> to <qty>`, `remove`/`delete` (before or after dish), `cart`, `undo`, `table <N>`, `all tables`, `how many tables are empty`, `how many pending bills`, `final bill`, `close table <N>`
- **3-state color-coded table floor plan**:
  - **Vacant (Red)** — empty, cannot generate a bill
  - **Pending (Amber)** — open bill, editable
  - **Final (Green 🔒)** — locked after final bill generation (only reprint or free table allowed)
- **Mobile mic-first UI** with bottom navigation (`Mic`, `Tables`, `Cart`, `Chat`, `Menu`) and tap-table-to-open-bill
- **80mm thermal receipt print** styling, CGST/SGST split, discounts, custom menu manager, CSV export, and `localStorage` persistence

## Deploy to Vercel
1. Push this repo to GitHub (`main` branch).
2. Open https://vercel.com/new and import `ssbrain1994/voice_bill`.
3. Leave build command and output directory blank/default, then click **Deploy**.
4. Open the HTTPS `vercel.app` URL in Chrome/Edge and allow microphone permission.
