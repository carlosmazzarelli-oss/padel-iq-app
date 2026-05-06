# Padel iQ

A 100-point padel player evaluation app across six domains (Groundstroke Control, Serve & Return, Volley, Wall Play, Overheads, Tactical IQ).

Built with Vite + React + Tailwind. Saves assessments to the browser's `localStorage`.

## Run Locally

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

## Build

```bash
npm run build
```

Output goes to `dist/`.

## Deploy to Netlify

### Option A — Drag & drop (fastest)

1. Run `npm install && npm run build` locally.
2. Go to [app.netlify.com](https://app.netlify.com), find the **Sites** page.
3. Drag the `dist/` folder into the drop zone. Done — you'll get a live URL in seconds.

### Option B — Connect a Git repo (recommended for ongoing edits)

1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. In Netlify, click **Add new site → Import an existing project**.
3. Pick your repo. Netlify auto-detects the settings from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`
4. Click **Deploy**. Future `git push` events will redeploy automatically.

### Option C — Netlify CLI

```bash
npm install -g netlify-cli
npm run build
netlify deploy --prod --dir=dist
```

## Notes

- **Data storage**: Assessments are saved to the user's browser `localStorage`. They persist on the same browser/device but don't sync across devices. If you need multi-device sync later, swap the storage helpers in `src/App.jsx` for a backend (Netlify Blobs, Supabase, Firebase, etc.).
- **Custom domain**: After deploying, go to **Site settings → Domain management** in Netlify to add a custom domain.
