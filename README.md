# Krillion Shared Notebook

A bookmarklet for [playdaily.org/krillion](https://playdaily.org/krillion) that shares answers between players. When a prompt appears, a small panel shows answers other players have recorded, with their scores.

## Install

1. Open `krillion-shared-install.html`.
2. Drag the **Krillion shared** link to your bookmarks bar.
3. Go to playdaily.org/krillion.
4. Click the bookmark **before** pressing Begin Descent.

Click it again if you reload the page.

## Reading the panel

- Answers with a score and tier were recorded from real games.
- Answers marked **(suggestion)** are unchecked ideas from the Datamuse word database. The game may refuse them.
- The status line shows whether the shared server is connected.
- **Export** and **Import** back up or merge your saved answers.

## What gets uploaded

Prompts, answers, scores and tiers that the game shows you. No names.

## Run your own server

1. Create a new Google Sheet and open **Extensions → Apps Script**.
2. Paste in `server.gs` and save.
3. Click **Deploy → New deployment → Web app**.
4. Set **Execute as: Me** and **Who has access: Anyone**.
5. Approve the permissions and copy the address ending in `/exec`.
6. Put that address in the bookmarklet (the install page must be rebuilt with it).

## Good to know

- Anyone with the server address can read stored answers and add fake ones. Delete bad rows in the `answers` tab.
- Use a sheet with nothing else in it, and don't give others edit access.
- Using saved answers in rated or live matches gives you an edge over players who don't have them.
- This is an unofficial tool, not made or endorsed by the game's site.
