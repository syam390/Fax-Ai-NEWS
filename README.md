# NewsTip AI Fax 📨

> **AI-powered fax intake and intelligence extraction for modern newsrooms.**

NewsTip AI Fax processes uploaded fax documents — tips, leaks, press releases, court filings, and anonymous submissions — using Google Gemini 1.5 Pro Vision to extract structured journalistic intelligence, automatically redact PII, and surface them in a review dashboard.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🤖 **AI Extraction** | Gemini 1.5 Pro Vision parses PDFs and images into structured JSON |
| 🛡️ **PII Redaction** | Phones, emails, addresses, SSNs automatically masked |
| 📋 **Review Queue** | Filterable, searchable sidebar with confidence scores |
| 📄 **Document Preview** | In-browser PDF embed and image viewer |
| ✏️ **Editable Fields** | Editors can correct AI summaries before approving |
| 🔔 **Slack Integration** | One-click forward to newsroom Slack channel |
| 🌗 **Dark / Light Mode** | System-aware with manual toggle |
| 💾 **Persistent Storage** | Tips persist across browser refreshes via localStorage |
| 🎭 **Demo Mode** | Works without an API key using realistic mock data |

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/yourorg/newstip-ai-fax.git
cd newstip-ai-fax
npm install
```

### 2. Configure Environment

```bash
cp .env.local.example .env.local
```

Edit `.env.local`:

```env
# Required: Get your key at https://aistudio.google.com/app/apikey
VITE_GEMINI_API_KEY=your_key_here

# Optional: Slack webhook for "Send to Slack" feature
VITE_SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T.../B.../...
```

> **No API key?** The app runs in **demo mode** — uploading any document returns a realistic mock tip so you can explore all UI features.

### 3. Run Development Server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## 📁 Project Structure

```
newstip-ai-fax/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Badges.tsx          # Category, Sensitivity, Confidence, Status badges
│   │   ├── EmptyState.tsx      # Onboarding screen with feature highlights
│   │   ├── ExtractionDisplay.tsx # AI results panel with entity grid, JSON viewer
│   │   ├── Header.tsx          # App header with live indicator and theme toggle
│   │   ├── ReviewQueue.tsx     # Sidebar: searchable, filterable, sortable tip list
│   │   ├── TipCard.tsx         # Individual tip card in the sidebar
│   │   ├── TipPreview.tsx      # Right pane: doc preview + action buttons
│   │   ├── ToastContainer.tsx  # Toast notification system
│   │   └── UploadBox.tsx       # Drag-and-drop file upload with progress
│   ├── hooks/
│   │   ├── useLocalStorage.ts  # Persistent state + useTheme hook
│   │   └── useToast.ts         # Toast management hook
│   ├── services/
│   │   └── extractionService.ts # Gemini API integration + PII redaction
│   ├── utils/
│   │   ├── fileUtils.ts        # File validation and base64 helpers
│   │   ├── helpers.ts          # Tailwind class helpers for badges/colors
│   │   ├── piiRedactor.ts      # Regex-based PII redaction patterns
│   │   └── storage.ts          # localStorage utilities
│   ├── App.tsx                 # Root component and state management
│   ├── index.css               # Tailwind directives + global styles
│   ├── main.tsx                # React entry point
│   └── types.ts                # TypeScript interfaces
├── .env.local.example
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

---

## 🔌 Gemini API Integration

The extraction service (`src/services/extractionService.ts`) sends documents to **Gemini 1.5 Pro** as inline base64 data with a structured system prompt.

### System Prompt (exact)

```
You are a senior newsroom intake AI for a major media publisher. Analyze this 
fax/document (tip, leak, press release, legal filing, etc.). Extract structured 
info. Protect sources: flag anonymous/high-risk. Be neutral/factual. Output ONLY 
valid JSON matching this schema: { ... }
```

### Supported File Types

| Type | MIME |
|---|---|
| PDF | `application/pdf` |
| JPEG | `image/jpeg` |
| PNG | `image/png` |
| WebP | `image/webp` |
| GIF | `image/gif` |

Max size: **20MB**

### Extraction Schema

```typescript
{
  id: string;                    // UUID
  processedAt: string;           // ISO 8601
  source: {
    name: string | null;
    contact: string | null;
    anonymous: boolean;
  };
  category: 'Politics' | 'Crime' | 'Investigations' | 
            'Business' | 'Environment' | 'Entertainment' | 'Other';
  entities: {
    people: string[];
    organizations: string[];
    locations: string[];
    datesEvents: string[];
  };
  summary: string;               // 2–5 sentences
  sensitivity: 'Low' | 'Medium' | 'High' | 'Critical';
  confidence: number;            // 0–100
  reviewRequired: boolean;       // true if confidence < 75 or sensitivity High+
}
```

---

## 🚢 Deployment

### Vercel (Recommended)

```bash
npm run build
npx vercel --prod
```

In your Vercel dashboard → **Settings → Environment Variables**, add:
```
VITE_GEMINI_API_KEY = your_key_here
```

### Netlify

```bash
npm run build
```

Drag the `dist/` folder to [app.netlify.com/drop](https://app.netlify.com/drop), or connect your repo.

In Netlify → **Site settings → Environment variables**, add `VITE_GEMINI_API_KEY`.

### Azure Static Web Apps

```yaml
# .github/workflows/azure-static.yml
- name: Build
  run: npm ci && npm run build
  env:
    VITE_GEMINI_API_KEY: ${{ secrets.VITE_GEMINI_API_KEY }}
```

Build output: `dist/` · Build command: `npm run build`

---

## 🔐 Security Notes

- **API keys** are exposed in the browser bundle via `VITE_` prefix. For production, proxy Gemini calls through a backend/edge function.
- **Slack webhooks** via direct fetch will fail in production due to CORS. Use a serverless function or proxy.
- **Documents are not stored** server-side — all processing is client-side via the Gemini API. `fileDataUrl` is stored only in `localStorage`.
- **PII redaction** is a best-effort regex pass. For high-sensitivity newsrooms, add a second Gemini NER pass in `extractionService.ts`.

---

## 🛠️ Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server (port 5173) |
| `npm run build` | TypeScript compile + Vite production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | ESLint check |

---

## 📦 Key Dependencies

| Package | Version | Purpose |
|---|---|---|
| `react` | 18.x | UI framework |
| `vite` | 6.x | Build tool |
| `typescript` | 5.x | Type safety |
| `tailwindcss` | 3.x | Styling |
| `@google/generative-ai` | 0.21.x | Gemini API client |
| `lucide-react` | 0.468.x | Icon system |
| `uuid` | 11.x | UUID generation |

---

## 🎨 Design System

The UI uses a custom newsroom-inspired palette:

- **Ink** — warm off-black/off-white for backgrounds and text
- **Wire** — news-wire blue for accents and interactive elements
- **Amber** — editorial gold for primary actions and highlights
- **Fonts**: Playfair Display (headings) · DM Sans (body) · JetBrains Mono (code/meta)

---

## 📄 License

MIT © Your Newsroom
