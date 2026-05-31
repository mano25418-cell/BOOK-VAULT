# BookVault — Cross-Device Book Reader

A premium web-based book reader that lets you upload, store, and read PDF/EPUB files from any device with full sync, bookmarks, translation, dark mode, read-aloud, and progress tracking.

## Architecture Overview

```mermaid
graph TD
    subgraph "Frontend (Vite + React)"
        A[React SPA] --> B[PDF.js Renderer]
        A --> C[epub.js Renderer]
        A --> D[Web Speech API - TTS]
        A --> E[Theme Engine]
    end

    subgraph "Supabase (Cloud Backend)"
        F[Supabase Auth]
        G[PostgreSQL Database]
        H[Supabase Storage - Buckets]
    end

    A <-->|supabase-js client| F
    A <-->|supabase-js client| G
    A <-->|supabase-js client| H
    
    subgraph "External"
        J[MyMemory Translation API]
    end
    A -->|Free, no key| J
```

### Tech Stack

| Layer | Technology | Reason |
|:---|:---|:---|
| **Frontend** | Vite + React 19 | Fast dev, component model ideal for complex reader UI |
| **PDF Rendering** | PDF.js (pdfjs-dist) | Mozilla's industry-standard PDF renderer |
| **EPUB Rendering** | epub.js | Best open-source EPUB renderer with CFI support |
| **Auth** | Supabase Auth | Email/password + OAuth, built-in session management |
| **Database** | Supabase PostgreSQL | Real-time sync, Row Level Security, zero backend code |
| **File Storage** | Supabase Storage | Bucket-based file storage with signed URLs |
| **TTS** | Web Speech API (SpeechSynthesis) | Free, no API key, works in all modern browsers |
| **Translation** | MyMemory API | Free (1000 words/day), no API key required |
| **Routing** | React Router v7 | Client-side routing between library and reader |
| **Styling** | CSS Modules + CSS Variables | Dark/light/sepia theming, scoped styles |

> [!NOTE]
> **No custom backend server needed!** Supabase handles auth, database, and file storage. The app is a pure static frontend that can be deployed anywhere (Vercel, Netlify, or even opened locally).

## User Setup Required

> [!IMPORTANT]
> You will need a **free Supabase account** ([supabase.com](https://supabase.com)). The free tier includes:
> - 50,000 monthly active users (Auth)
> - 500 MB database
> - 1 GB file storage
> - Unlimited API requests
>
> After creating a project, you'll paste your **Project URL** and **Anon Key** into the app's `.env` file. I'll include clear setup instructions in the README.

## Proposed Changes

### Project Structure

```
e:\PROJECT\
├── public/
│   └── pdf.worker.min.mjs     # PDF.js web worker
├── src/
│   ├── components/
│   │   ├── Auth/               # Login, Register, AuthGuard
│   │   ├── Layout/             # AppShell, Sidebar, Header
│   │   ├── Library/            # BookGrid, BookCard, UploadModal
│   │   ├── Reader/             # ReaderView, PdfReader, EpubReader
│   │   │   ├── PdfReader.jsx
│   │   │   ├── EpubReader.jsx
│   │   │   ├── ReaderToolbar.jsx
│   │   │   ├── TranslationPopup.jsx
│   │   │   └── TtsControls.jsx
│   │   ├── Bookmarks/          # BookmarkPanel
│   │   └── Settings/           # SettingsPanel, ThemeToggle
│   ├── hooks/                  # useAuth, useBooks, useReader, useTts
│   ├── context/                # AuthContext, ThemeContext
│   ├── lib/
│   │   ├── supabase.js         # Supabase client init
│   │   ├── tts.js              # Web Speech API wrapper
│   │   └── translation.js     # MyMemory API wrapper
│   ├── styles/
│   │   ├── variables.css       # CSS custom properties, themes
│   │   ├── global.css          # Reset, base typography
│   │   └── components/         # Per-component CSS modules
│   ├── App.jsx
│   └── main.jsx
├── .env.example                # VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY
├── index.html
├── vite.config.js
├── package.json
└── README.md                   # Setup instructions
```

---

### Supabase Setup

#### Database Schema (PostgreSQL)

```sql
-- Books metadata
CREATE TABLE books (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  author TEXT DEFAULT 'Unknown',
  format TEXT NOT NULL CHECK (format IN ('pdf', 'epub')),
  file_path TEXT NOT NULL,        -- Path in Supabase Storage
  cover_path TEXT,                -- Cover image path in Storage
  file_size BIGINT,
  total_pages INTEGER,
  uploaded_at TIMESTAMPTZ DEFAULT NOW()
);

-- Bookmarks
CREATE TABLE bookmarks (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  book_id UUID REFERENCES books(id) ON DELETE CASCADE,
  label TEXT DEFAULT 'Untitled Bookmark',
  location TEXT NOT NULL,          -- Page number (PDF) or CFI (EPUB)
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Reading progress
CREATE TABLE reading_progress (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  book_id UUID REFERENCES books(id) ON DELETE CASCADE,
  location TEXT NOT NULL,          -- Current page/CFI
  percentage REAL DEFAULT 0,
  scroll_offset REAL DEFAULT 0,   -- For scroll mode resume
  last_read_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, book_id)
);

-- User settings (synced across devices)
CREATE TABLE user_settings (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE,
  theme TEXT DEFAULT 'dark' CHECK (theme IN ('dark', 'light', 'sepia')),
  font_family TEXT DEFAULT 'Inter',
  font_size INTEGER DEFAULT 18,
  line_height REAL DEFAULT 1.6,
  content_width TEXT DEFAULT 'medium' CHECK (content_width IN ('narrow', 'medium', 'wide')),
  reading_mode TEXT DEFAULT 'paginated' CHECK (reading_mode IN ('paginated', 'scroll')),
  tts_speed REAL DEFAULT 1.0,
  tts_voice TEXT,
  translation_lang TEXT DEFAULT 'en'
);

-- Row Level Security: users can only access their own data
ALTER TABLE books ENABLE ROW LEVEL SECURITY;
ALTER TABLE bookmarks ENABLE ROW LEVEL SECURITY;
ALTER TABLE reading_progress ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_settings ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users access own books" ON books
  FOR ALL USING (auth.uid() = user_id);
CREATE POLICY "Users access own bookmarks" ON bookmarks
  FOR ALL USING (auth.uid() = user_id);
CREATE POLICY "Users access own progress" ON reading_progress
  FOR ALL USING (auth.uid() = user_id);
CREATE POLICY "Users access own settings" ON user_settings
  FOR ALL USING (auth.uid() = user_id);
```

#### Storage Bucket
- Bucket name: `books`
- Policy: Authenticated users can upload/read files in their own folder (`{user_id}/`)
- File path pattern: `{user_id}/{book_id}.{ext}`

---

### Frontend Components

#### [NEW] src/lib/supabase.js
- Initialize Supabase client with env vars (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`)
- Export client instance for use throughout the app

#### [NEW] src/context/AuthContext.jsx
- Wraps Supabase Auth session management
- Provides `user`, `signIn`, `signUp`, `signOut`
- Auto-restores session from localStorage
- Listens to `onAuthStateChange` for real-time session updates

#### [NEW] src/context/ThemeContext.jsx
- Dark / light / sepia mode toggle
- Applies `data-theme` attribute to `<html>`
- Syncs theme preference to Supabase `user_settings`

#### [NEW] src/components/Auth/LoginPage.jsx
- Premium login/register form with glassmorphism card
- Email + password auth via Supabase Auth
- Toggle between login and register modes
- Error handling with animated feedback

#### [NEW] src/components/Auth/AuthGuard.jsx
- Wraps protected routes, redirects to login if unauthenticated

---

#### [NEW] src/components/Layout/AppShell.jsx
- Main app layout: sidebar + content area
- Responsive: bottom nav on mobile, sidebar on desktop
- Header with search bar, theme toggle, user avatar menu

#### [NEW] src/components/Layout/Sidebar.jsx
- Navigation: Library, Recent, Bookmarks, Settings
- Collapsible on mobile (hamburger menu)
- Active route highlighting with smooth indicator animation

---

#### [NEW] src/components/Library/Library.jsx
- Fetches books from Supabase `books` table
- Grid layout of BookCards with skeleton loading
- Upload FAB (floating action button)
- Search bar filters by title/author
- Sort by: recent, title, progress

#### [NEW] src/components/Library/BookCard.jsx
- Book cover thumbnail (extracted or generated gradient)
- Title, author, format badge
- Progress bar at bottom
- Hover: scale-up animation, quick-action overlay (read, delete, info)
- "Continue Reading" badge with last position

#### [NEW] src/components/Library/UploadModal.jsx
- Full-screen modal with drag-and-drop zone
- Accepts `.pdf`, `.epub` files
- Uploads file to Supabase Storage
- Extracts metadata (title, author from EPUB; filename for PDF)
- Creates entry in `books` table
- Upload progress bar with animated feedback

---

#### [NEW] src/components/Reader/ReaderView.jsx
- Main reader container — routes to PdfReader or EpubReader based on book format
- Downloads book file from Supabase Storage (signed URL)
- Restores last reading position from `reading_progress` table
- Contains toolbar overlay, bookmark panel, TTS controls

#### [NEW] src/components/Reader/ReaderToolbar.jsx
- Top bar: back button, book title, bookmarks toggle, settings gear
- Bottom bar: progress slider, page/location indicator, reading mode toggle
- Auto-hides after 3 seconds, reappears on tap/hover
- Floating buttons: TTS, translate mode

#### [NEW] src/components/Reader/PdfReader.jsx
- **PDF.js** integration with `<canvas>` rendering
- **Page mode**: Single page view, prev/next with swipe gestures
- **Scroll mode**: All pages stacked vertically, smooth scrolling
- Zoom controls (pinch on mobile, buttons on desktop)
- Text layer overlay for text selection → translation
- High-DPI canvas rendering for crisp text
- Auto-saves progress to Supabase every 10 seconds

#### [NEW] src/components/Reader/EpubReader.jsx
- **epub.js** integration in sandboxed iframe
- **Page mode**: Paginated flow with chapter navigation
- **Scroll mode**: `scrolled-doc` flow mode
- CFI-based location tracking for precise bookmarks
- Chapter list in sidebar
- Font/size/spacing adjustments applied to EPUB content
- Auto-saves progress to Supabase every 10 seconds

#### [NEW] src/components/Reader/TranslationPopup.jsx
- Appears on text selection in the reader
- Floating tooltip positioned near selection
- Calls MyMemory API with selected text
- Shows translation + detected source language
- Target language dropdown (persisted in settings)

#### [NEW] src/components/Reader/TtsControls.jsx
- Floating bottom bar when TTS is active
- Play/pause, skip sentence, stop
- Speed control (0.5× – 2.0×)
- Voice picker dropdown (browser voices)
- Highlights current sentence being spoken
- Auto-advances to next page/chapter when done

---

#### [NEW] src/components/Bookmarks/BookmarkPanel.jsx
- Slide-out right panel
- Lists all bookmarks for current book (sorted by position)
- "Add bookmark here" button with optional label input
- Each bookmark: label, page/location, timestamp
- Click to jump, swipe to delete
- Synced to Supabase `bookmarks` table

---

#### [NEW] src/components/Settings/SettingsPanel.jsx
- Accessible from sidebar or reader toolbar
- **Font size**: Slider (12px – 36px) with live preview
- **Font family**: Inter, Georgia, Merriweather, OpenDyslexic
- **Line height**: Slider (1.2× – 2.0×)
- **Content width**: Narrow / Medium / Wide toggle
- **Reading mode**: Page-by-page ↔ Continuous scroll toggle
- **Theme**: Dark / Light / Sepia with preview swatches
- **TTS**: Default voice, speed
- **Translation**: Target language
- All settings auto-saved to Supabase `user_settings`

---

### Styling & Theming

#### [NEW] src/styles/variables.css
```css
/* Example theme tokens */
[data-theme="dark"] {
  --bg-primary: #0f172a;
  --bg-secondary: #1e293b;
  --bg-glass: rgba(30, 41, 59, 0.8);
  --text-primary: #f1f5f9;
  --accent: #8b5cf6;
  --accent-gradient: linear-gradient(135deg, #8b5cf6, #06b6d4);
}
[data-theme="light"] { /* light tokens */ }
[data-theme="sepia"] { /* warm reading tokens */ }
```

#### [NEW] src/styles/global.css
- Google Fonts import (Inter, Merriweather)
- CSS reset & base typography
- Smooth scrollbar styling
- Animation keyframes (fadeIn, slideUp, pulse, shimmer)
- Focus-visible styles for accessibility

---

## Key Features Summary

| # | Feature | Implementation |
|:--|:--------|:---------------|
| 1 | **Cross-Device Sync** | Supabase DB + Storage — all data cloud-synced per user |
| 2 | **PDF & EPUB Support** | PDF.js canvas renderer + epub.js iframe renderer |
| 3 | **Bookmarks** | Page number (PDF) / CFI (EPUB), stored in Supabase |
| 4 | **Translation** | Text selection → MyMemory API → floating popup |
| 5 | **Font & Typography** | Size slider, font picker, line height, content width |
| 6 | **Scroll & Page Modes** | Continuous scroll or paginated, per-user preference |
| 7 | **Dark / Light / Sepia** | CSS variables, smooth transitions, synced preference |
| 8 | **Read Aloud (TTS)** | Web Speech API, sentence highlighting, speed control |
| 9 | **Reading Progress** | Auto-save position + percentage, resume from any device |

---

## Design Aesthetic

- **Color Palette**: Deep navy dark mode (#0f172a), violet-to-cyan accent gradient
- **Typography**: Inter (UI) + Merriweather (reading), Google Fonts
- **Cards**: Glassmorphism with backdrop-blur, soft glow shadows
- **Animations**: Page transitions, hover lift effects, skeleton loaders, progress animations
- **Layout**: Clean, spacious, premium — inspired by Apple Books & Kindle
- **Mobile**: Fully responsive with touch gestures (swipe pages, pinch zoom)

---

## Verification Plan

### Automated Tests
1. `npm run dev` — verify app starts without errors
2. Test Supabase connection — login/register flow
3. Upload a PDF and an EPUB — verify they appear in library
4. Open each format — verify rendering works
5. Test bookmarks: add, list, jump-to, delete
6. Test progress: change pages, close, reopen — verify resume
7. Test scroll mode vs page mode toggle
8. Test font size slider — verify live update
9. Test dark/light/sepia theme toggle
10. Test TTS play/pause/stop
11. Test text selection → translation popup
12. Test from second browser/incognito — verify same account sees same data

### Manual Verification
- Open app on desktop and phone simultaneously
- Read a few pages on desktop, switch to phone — verify progress synced
- Toggle theme on one device, verify it syncs to other
