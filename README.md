# Shukurov CEFR

CEFR English exam practice preview with two modules:

- **Writing**: random task, timer, live word counter and rule-based checks (length, paragraphs, linking words, sentence length, repetition).
- **Speaking**: Part 1, Part 2, Part 3 and Picture Describe with an animated random question card, prep/speaking timers and in-browser voice recording.

> The writing checks are simple rules, not AI scoring. Estimated levels are not official CEFR results.
> Transcription and AI evaluation need a backend (planned: Next.js API routes + Supabase).

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole preview (single file, no build step) |
| `supabase/schema.sql` | Database schema for the full app (Phase 1) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Run locally

Open `index.html` in a browser. Microphone recording works on `https://` pages and on `localhost`.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `shukurov-cefr`).
2. Upload all files from this folder to the repository root.
3. Go to **Settings -> Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute the site is live at `https://<your-username>.github.io/shukurov-cefr/`.

## Database (optional, for the full app)

1. Create a project at supabase.com.
2. Open the SQL editor and run `supabase/schema.sql`.
3. Keep API keys in environment variables, never in `index.html`.
