# Shalima web invitation: GitHub Pages upload steps

Files in this folder:
- `index.html`: the invitation page
- `img/`: cover art, card, border strip and link-preview image
- `fonts/`: the fonts the page uses
- `music.mp3`: the background song (starts when the envelope is opened; guests can pause it with the music button)

## Upload (about 5 minutes, all in the browser)
1. Sign in at github.com, tap **+ → New repository**. Name it e.g. `aniq-mahnoor-shalima`, set it to **Public**, tick **Add a README**, then **Create repository**.
2. In the repository, tap **Add file → Upload files**. Drag in `index.html` **and** the `img` and `fonts` folders (keep the folder names). Include `music.mp3` too. Tap **Commit changes**.
   - On a phone, upload from a computer if folders won't drag; or upload the zip contents one folder at a time using "Create new file" with a path like `img/` (folders must keep their names).
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/(root)**, then **Save**.
4. Wait 1–2 minutes. Your link appears at the top of that page: `https://YOUR-USERNAME.github.io/aniq-mahnoor-shalima/`
5. For a nice WhatsApp preview picture: open `index.html` on GitHub (pencil icon) and change
   `<meta property="og:image" content="img/og.jpg">` to the full address,
   `https://YOUR-USERNAME.github.io/aniq-mahnoor-shalima/img/og.jpg`, then commit.

## Editing later
Event text on the details section is plain text in `index.html` (search for "Sunday", "Karachi Parsi", or the RSVP list near the bottom). The card itself is your image `img/card.jpg`.
