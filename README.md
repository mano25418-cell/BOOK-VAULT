# BookValut

Cross-device PDF and EPUB reader with cloud sync, bookmarks, translation, themes, and read-aloud.

## Quick start (local)

### 1. Supabase

1. Create a project at [supabase.com](https://supabase.com).
2. Run [`supabase/schema.sql`](./supabase/schema.sql) in **SQL Editor**.
3. If the `books` table already exists, also run [`supabase/migrations/001_add_summary.sql`](./supabase/migrations/001_add_summary.sql).
4. Create a **private** Storage bucket named `books`.
5. Run [`supabase/storage-policies.sql`](./supabase/storage-policies.sql).
6. **Authentication → Providers → Email**: disable “Confirm email” for easier testing.

### 2. Environment

```bash
cp .env.example .env
```

```
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 3. Run

```bash
npm install
npm run dev
```

Open **http://localhost:5173**

---

## Host online (free)

BookValut is a static Vite app. Deploy to **Vercel** or **Netlify** and add your env vars in the dashboard.

### Vercel

1. Push this folder to GitHub.
2. [vercel.com](https://vercel.com) → **Add Project** → import repo.
3. **Environment variables**:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy. Your app will be at `https://your-app.vercel.app`.

### Netlify

1. Push to GitHub.
2. [netlify.com](https://netlify.com) → **Add site** → import repo.
3. Build: `npm run build`, Publish: `dist`.
4. **Site settings → Environment** → add the same two variables.
5. Deploy.

### Supabase after deploy

In Supabase → **Authentication → URL configuration**, add your live URL:

- **Site URL**: `https://your-app.vercel.app`
- **Redirect URLs**: `https://your-app.vercel.app/**`

---

## Mobile use

- Works in the phone browser (responsive layout + bottom nav).
- On Android Chrome: **Menu → Add to Home screen** for an app-like icon.
- On iPhone Safari: **Share → Add to Home Screen**.

---

## Features

- Bookshelf with **Continue Reading** and cover grid
- **Update Book** modal (title, author, summary, **cover photo upload**)
- PDF & EPUB reader with progress bar, TOC, themes, bookmarks, TTS
- Cloud sync via Supabase

See [`implementation_plan.md`](./implementation_plan.md) for the full roadmap.
