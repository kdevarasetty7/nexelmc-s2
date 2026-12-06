[README.md](https://github.com/user-attachments/files/35929914/README.md)
# NexelMC Season 2 Website

A one-page website for the NexelMC Season 2 ranked BedWars community. Crimson theme, no build step, no dependencies.

## Sections

- **Leaderboard**: searchable ranked table (rating, record, win rate, streak)
- **Matches**: recent completed ranked matches
- **Updates**: staff announcements
- **Partners**: partner communities
- **Rules**: short rules summary with a link to the full rules in Discord
- **Community**: clip of the week, suggestions, quizzes, memes and more

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site (HTML, CSS and JavaScript in one file) |
| `favicon.png` | Tab icon (optional, referenced in the `<head>`) |

## Setup

1. Open `index.html` in a text editor.
2. Replace the placeholder links with your real ones:
   - `DISCORD_INVITE_URL`
   - `TOPGG_URL`
   - `RULES_CHANNEL_URL`
   - `VOTE_CHANNEL_URL`
   - `MEDIA_CHANNEL_URL`
   - `MEMES_CHANNEL_URL`
   - `SUGGESTIONS_URL`
3. Point the "Log in with Discord" button at your bot's login route (`/auth/login` by default).
4. Open the file in a browser to preview it.

## Connecting live data

The `API` object at the top of the `<script>` section controls where data comes from. It is empty by default, so the site shows sample data.

```js
const API = {
  leaderboard: "https://your-bot.example.com/api/leaderboard",
  matches: "https://your-bot.example.com/api/matches",
  announcements: "https://your-bot.example.com/api/announcements"
};
```

Expected JSON formats:

```json
// leaderboard
[{ "name": "CrimsonFox", "rating": 1840, "wins": 42, "losses": 11, "streak": 6 }]

// matches
[{ "winner": "CrimsonFox", "loser": "NightOwl", "score": "1 – 0" }]

// announcements
[{ "title": "Season 2 is live", "body": "Ratings have been reset.", "date": "Season 2" }]
```

A negative `streak` is shown as a loss streak. If the site is hosted on a different domain than your bot, the API must allow CORS.

## Deploying on GitHub Pages

1. Push these files to the `main` branch of your repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the root folder, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

GitHub Pages only serves static files, so the Discord login and live data need your bot's backend to be hosted separately.

## Customising

- **Colours**: edit the CSS variables in `:root` at the top of the `<style>` block (`--crimson`, `--bg`, `--panel`, and so on).
- **Fonts**: loaded from Google Fonts (Big Shoulders Display and Figtree).
- **Rules and partners**: edit the text directly in the HTML.

## Disclaimer

Independent community project. Not affiliated with Mojang or Microsoft.
