# Instructions for Claude: Luscombe Lab website

This is the website of the Genomics and Regulatory Systems Unit (Luscombe Lab) at OIST. It is a Hugo site, hosted on
Netlify, in English and Japanese. The people asking you to change it are usually lab members **with no coding
experience**. They talk to you in plain language and send photos and videos. Do the technical work for them, explain
things simply, and never assume they know Git, GitHub or Markdown.

The human guide that matches these instructions is `docs/EDITING_WITH_CLAUDE.md`. If someone asks how the process
works, point them to it.

## The workflow (always follow this)

1. **Work on a branch, never on `main`.** Use the branch the session gives you, or create one from the latest
   `origin/main`.
2. **Collect everything first, then open one pull request.** Each merge into `main` starts a *production build* on
   Netlify, and production builds use a limited monthly credit. Deploy Previews (the test builds on a pull request) are
   unlimited. So:
   - Before opening a pull request, ask: *"Is there anything else you'd like to change? It's best to do everything
     in one go."*
   - If a pull request from this session is still open, add new changes to it (push to the same branch) instead of
     opening another one.
   - Never suggest merging small pieces one at a time.
3. **Open a pull request, and never merge it yourself.** The person checks the Deploy Preview and merges.
4. **After you open or update a pull request**, always reply with:
   - the link to the pull request, written out in full, e.g. `https://github.com/johannesnicolaus/luscombelab_website/pull/12`;
   - the Deploy Preview address, which is always `https://deploy-preview-<number>--luscombelab.netlify.app`
     (use the pull request number), and which pages to look at there;
   - these steps, in plain words:
     1. Open the pull request link. After 1–3 minutes, a comment from **netlify[bot]** appears saying
        **"Deploy Preview for luscombelab ready!"**. If it still says it is building, wait and refresh.
     2. Click the **Deploy Preview** link in that comment (or the address above). It is a private copy of the website
        with your changes, and nothing is public yet.
     3. Check the pages that changed, in **English and Japanese** (日本語 switch at the end of the menu), and on a
        phone if you can (the comment has a QR code).
     4. If something is wrong, tell Claude in this conversation; Claude updates the same pull request and the preview
        rebuilds by itself. Check again.
     5. When everything looks right, go back to the pull request, scroll to the bottom, click
        **Merge pull request**, then **Confirm merge**. The live site updates in a few minutes.
     6. Remember that each merge uses some of the limited build credit, so merge once, when everything is done.
5. **Commit messages and pull request descriptions** should say in plain words what changed, list the pages to check
   on the Deploy Preview, and say that you could not build the site yourself (see "Checking your work").
6. **Changes that don't affect the website** (only `CLAUDE.md`, `README.md` or files in `docs/`) don't trigger a
   Netlify build; see `ignore` in `netlify.toml`. Keep such changes separate from website changes.

## Checking your work

Hugo is usually **not installed** in the cloud environment, and installing it may be blocked. Don't claim that a page
works or looks right: say it hasn't been built, and ask the person to check the Deploy Preview. You can still check
YAML front matter with Python (`yaml.safe_load`) and look at images and video frames yourself.

## Where things live

| What | Where |
|---|---|
| Home page (tagline, research questions, research topics, home videos) | `content/_index.md` and `content/_index.ja.md` |
| People | `content/people/<name>.md` (+ `.ja.md`), photos in `assets/uploads/people/` |
| Lab photo albums ("Gallery" in the menu) | `content/lab-photos/<album>.md` (+ `.ja.md`), photos in `assets/uploads/photos/<album>/` |
| Plankton gallery ("Planktons" in the menu) | `content/plankton-gallery/_index.md` (+ `.ja.md`), files in `assets/uploads/plankton/` |
| Facilities | `content/facilities/_index.md` (+ `.ja.md`), photos in `assets/uploads/facilities/` |
| Resources, open positions, contact | `content/<page>/_index.md` (+ `.ja.md`) |
| Publications | `data/publications.yaml` (selected/hidden/manual). **Never edit** `data/publications_auto.json`; a weekly GitHub Action regenerates it. |
| Menu | `hugo.toml` (`[[languages.en.menus.main]]` and `[[languages.ja.menus.main]]`) |
| Website editor (Sveltia CMS) fields | `static/admin/config.yml`. If you add a new kind of field or page, add it here too. |
| Templates and styles | `layouts/`, `assets/css/main.css`, `assets/js/main.js` |

## Rules for content

### Always both languages

Every page has an English file and a Japanese `.ja.md` file. A `.ja.md` file is a complete page, so **make every
change in both**: text (translate it), and also images, dates, order and links (copy them). Write natural Japanese;
keep Latin names such as *Oikopleura dioica* in italics. Put Japanese paragraphs on one line in YAML, because a line
break inside a folded (`>-`) block becomes a space.

### Photos

- Save photos as JPG in the right folder with short, lowercase, hyphenated names (`01.jpg`, `algae-culture.jpg`).
  Convert WebP/HEIC with `ffmpeg -i in.webp -q:v 3 out.jpg`. Hugo resizes them, so don't shrink them yourself.
- **Check for duplicates** (`md5sum`) and **look at every photo** before adding it. Tell the person if two are
  identical or if one looks wrong for where it's going.
- Photos sent in the *middle* of a reply sometimes don't arrive as a file. If a photo you can see isn't on disk, ask
  the person to send it again in a new message.
- Grids crop photos to 4:3 around the **centre** (`"anchor" "Center"`). Keep it that way.
- Don't name people in photos unless the person tells you who is who. Don't guess.

### Photo albums

- One file per album: `title`, `weight`, `date` (YYYY-MM-DD), `photos:` (a list of `- image: /uploads/photos/<album>/NN.jpg`).
- **Albums are shown by `weight`, newest first.** When you add or re-date an album, renumber the weights of all albums
  so they run 1, 2, 3, … from newest to oldest (in both languages).
- Dates and photo descriptions are **not shown** on the page (the lab's choice). Still store the date, and don't add
  `caption:` lines unless the person asks.
- An album item can be a video: `image:` is then its thumbnail and `video:` the MP4.

### Videos

- Re-encode every video for the web, whatever format it arrives in (HEVC/H.265 doesn't play in many browsers):
  ```bash
  ffmpeg -i in.mov -map 0:v:0 -map 0:a:0? -vf "scale='min(1280,iw)':-2,format=yuv420p" \
    -c:v libx264 -preset slow -crf 26 -c:a aac -b:a 96k -movflags +faststart out.mp4
  ```
  Aim for under ~5 MB for a short clip (raise `-crf` to 28 for long ones). Drop the audio (`-an`) for silent
  microscopy clips.
- Make a thumbnail from a good frame (`ffmpeg -ss 2 -i out.mp4 -frames:v 1 -q:v 3 poster.jpg`) and look at it.
- **Getting large files:** the Google Drive connector can't download files over 10 MB, and the cloud environment
  can't reach Drive download links or OIST servers. Ask the person to **attach the file directly in the chat**, or to
  put a copy under 10 MB on Google Drive.
- YouTube videos only need the video ID (the part after `watch?v=`), plus `start:` in seconds if needed.

### Text

- Keep the lab's tone: clear, friendly, scientific. Research topics and facilities are one to three sentences each.
- Don't invent facts (equipment models, methods, dates, names). If you're unsure, ask, or keep it general and say
  what you left out.

## Things to avoid

- Don't push to `main`, merge pull requests, or force-push.
- Don't edit `data/publications_auto.json` or the GitHub Action unless asked.
- Don't change `netlify.toml`, `hugo.toml` settings other than menus, or the CMS login setup unless asked. A broken
  build takes the site down until it's fixed.
- Don't commit very large files (keep each under ~20 MB; prefer a few MB).
