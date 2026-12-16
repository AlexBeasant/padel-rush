# Padel Rush

Arcade padel in the browser. One file (`index.html`), no build step.

## Put it on GitHub Pages (about 5 minutes)
1. Create a new public repo, e.g. `padel-rush`.
2. Upload `index.html`, `cover-1200x630.png` and `cover-630x500.png` to the repo root.
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute it's live at `https://YOUR-USERNAME.github.io/padel-rush/`.
5. Optional: in `index.html`, change `<meta property="og:image" content="cover-1200x630.png">` to the full URL
   (`https://YOUR-USERNAME.github.io/padel-rush/cover-1200x630.png`) so WhatsApp/iMessage show the picture when people share links.

## Test live play
Open the game on your laptop, press **Play a friend live**, copy the invite link and open it on your phone
(or send it to someone). The match starts when they open it. Keep the host page open.

- Live play connects the two browsers directly (WebRTC) using the free public PeerJS connection service.
  It's fine for testing; if lots of people use it, run your own (`npx peer --port 9000`) and point the game at it.
- Some office/hotel/mobile networks block direct connections. If a friend can't connect, try another network.
  The fix at scale is a paid "TURN" relay (e.g. Twilio, Cloudflare, Metered) — only worth it once people are using it.

## Upload to itch.io / CrazyGames / Poki
- Zip `index.html` (+ covers) and upload as an HTML5 game. Use `cover-630x500.png` as the itch cover.
- Before uploading to a portal, set `const SITE_URL='https://YOUR-USERNAME.github.io/padel-rush/';` near the
  "live play" section of `index.html`, so challenge and invite links open your own site rather than the portal's frame.
- CrazyGames Basic Launch needs no SDK. For Full Launch they require their SDK; their SDK has its own invite links
  for multiplayer, which we'd plug into the live mode then.

## Links the game understands
- `#ch-2450-sam` — "Sam challenged you: beat 2,450" (Blitz score challenge)
- `#live-abc12345-alex` — join Alex's live match
