# My Library

A personal book tracker web app for iPhone: Library, What's Next?, Stats and 2027 Goal.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `my-library`).
2. Upload every file in this folder to the repository's main branch: `index.html`, `manifest.webmanifest`, `sw.js`, the `icon-*.png` files and `favicon.png`.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/my-library/`.

## Add it to your iPhone

1. Open the site in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open it from the new Home Screen icon. It runs full screen and works offline.

## Your data

- Your changes (read / reading, added or removed books) are saved on the phone, inside the Home Screen app.
- The first time it opens, it includes the changes you made in the Claude version (Dream Big read; Celebration of Discipline and Iron Gold reading; Light Bringer added as Red Rising #6).
- Use **Stats → Backup → Save backup** now and then. **Restore backup** loads a backup file, for example on a new phone.
- Deleting the Home Screen app deletes its saved changes, so save a backup first.

## Up Next and quick add

- On a book's details, tap **Pin to Up Next** to put it in the Up Next row on What's Next?. Marking it read unpins it.
- Use the **Quick add** box at the top of What's Next? to find a book by title, author or ISBN (from Open Library) and add it with its cover.

## Google Sheet sync

See `sheet-sync` setup in the project notes: paste the script into your Book List sheet, deploy it as a web app, then paste its link and key into **Stats → Google Sheet Sync**. Every change after that updates the sheet.

## More like this

Tap any book, then **More like this**. It opens Claude with a ready-made request for 5 similar books (skipping ones you've read in that genre). You need to be signed in to Claude.
