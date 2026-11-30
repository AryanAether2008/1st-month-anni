# Our First Month ♡

A handcrafted, Pinterest-inspired digital scrapbook for a first-month anniversary.
Three little scenes: an opening envelope, five Polaroid frames joined by a red
string of fate, and a handwritten letter. Built with plain React + CSS + SVG —
no backend, no database, no external services.

---

## 1. Personalise it (the only two things you need to touch)

### Your five photographs

1. Put your photos in the `public/photos/` folder.
2. Name them exactly: `photo1.jpg`, `photo2.jpg`, `photo3.jpg`, `photo4.jpg`, `photo5.jpg`.
3. Write each photo's caption in `src/content.ts` (the `caption:` lines).

That's it. Until a file exists, its frame shows a cute "Place a memory here"
placeholder. Photos are cropped to fit their frames automatically (no distortion),
and the frames keep their size, tilt, position and shadows. Captions are plain
text from the code file, so they look identical for everyone, everywhere.

You can also use `.png` files — if so, update the filenames in `src/content.ts`.

### The music

Drop your song into the `public/music/` folder, named exactly `bgm.mp3`
(mp3, ogg or m4a all work — if you use another format, update the filename
in `src/hooks/useBgm.ts`). It plays softly on loop across the whole site,
starting automatically when the "Open this little world" button is pressed
(and the corner button pauses/resumes it any time).

### The words

Everything you might want to edit lives in **one file**: `src/content.ts` —

- the five photo **captions**
- **the letter** (blank line = new paragraph)
- the headings and button texts

---

## 2. Run it locally

You need [Node.js](https://nodejs.org) installed.

```bash
npm install
npm run dev
```

Open the address shown in the terminal (usually http://localhost:5173).

## 3. Build for production

```bash
npm run build
```

The finished website is written to the `dist/` folder.

## 4. Deploy to GitHub Pages

The project is already configured for GitHub Pages: the build uses **relative
paths**, so it works from any repository name or subfolder.

1. Create a GitHub repository and push this project to it.
2. Build and publish:

```bash
npm run build
npx gh-pages -d dist
```

(Or, without extra tools: in your repository, go to **Settings → Pages** and
choose **GitHub Actions**, then use the standard "Deploy static content"
workflow with `dist` as the folder.)

Your site will be live at `https://<your-username>.github.io/<your-repo-name>/`
— no configuration changes needed.

Because the site is a single page with no routing, refreshing any URL on
GitHub Pages works perfectly.

## 5. Good to know

- The music button (bottom corner) plays your song from `public/music/bgm.mp3`
  on loop; until you add one, it plays a soft generated melody instead.
- The music starts the moment "Open this little world" is pressed — that same
  tap unlocks the sound, which is what browsers require. The corner button
  then works as a normal pause/play toggle.
- Animations respect your device's reduced-motion setting.
- Works on mobile: the five frames stack into a vertical scrapbook with
  string connectors between them.
