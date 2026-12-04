# Pending — office / home / personal to-do list

One static page. No server, nothing to keep awake. Hosted free on GitHub Pages.

- Tabs: **All · Office · Home · Personal**, with counts of what's pending.
- Each task: optional due date (overdue shows red, today amber) and an ⚑ Important flag. Important first, then by due date.
- Tap the text to edit, ⇄ to move to another list, 📅 to change the date, ✕ to delete (with Undo).
- Ticked tasks drop into **Done**; "Clear done" empties it.
- Press `n` on a keyboard to jump to the add box.
- **Auto-grouping:** as you type, the Office / Home / Personal chip picks itself (marked ✨auto) from
  English and Bahasa Malaysia words — *basuh pinggan, pergi pasar, beli barang anak dekat stationary* → Home;
  *hantar laporan, mesyuarat, slide bengkel* → Office; *road tax, servis kereta, klinik gigi* → Personal.
  Tap a different chip to override. When you override, or move a task with ⇄, it learns those words for next time
  (and the learned words sync to your other devices).

## Files
| File | What |
|---|---|
| `index.html` | the whole app |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | lets phones "Add to Home screen" as an app |
| `sw.js` | opens offline with the last-loaded copy |

## Deploy on GitHub Pages (no git needed)
1. github.com → **New repository** → name it e.g. `pending` → **Public** → Create.
   (Pages on a free account needs a public repo. Only the app code goes there — your tasks never do.)
2. On the empty repo page, click **uploading an existing file**, drag in every file from this folder
   (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`) → **Commit changes**.
3. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
4. After a minute the site is at `https://<your-username>.github.io/pending/`.

To update later: open the file on GitHub → ✏️ edit, or upload the new copy over it.

## Sync between office, home and phone
Without sync, each browser keeps its own list (like the grocery checklist).
To share one list everywhere, the app stores it in a **secret Gist** in your GitHub account:

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.
   - Repository access: *Public repositories* (read-only — the minimum).
   - Account permissions → **Gists: Read and write**. Nothing else.
2. Open the app → ⚙ → paste the token → **Connect & sync**. The first device creates the Gist.
3. On every other device, paste the **same token** → Connect. It finds the same Gist automatically.

It syncs a second after each change, when you switch back to the tab, and every 2 minutes while open.
If two devices edit the same task, the later edit wins. Deleted tasks stay deleted everywhere.

Notes
- The token is stored only in that browser. On a shared office PC, use **Disconnect this device** when done.
- A secret Gist is unlisted, but anyone who has its exact link can read it — keep passwords out of tasks.
- ⚙ → **Export backup** downloads a JSON copy; **Import backup** merges one back in.
