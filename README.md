# StreamFusion — Setup Guide

## How to use

1. Download all 3 files into the same folder:
   - `index.html` — main hub
   - `chat-popout.html` — standalone chat window
   - `events-popout.html` — standalone events window

2. Open `index.html` in your browser.

3. Paste your channel names/links and click Connect:
   - **Twitch** — just your channel name (e.g. `ninja` or full URL)
   - **YouTube** — paste the live stream URL (`youtube.com/watch?v=XXXXX`) or just the video ID
   - **Kick** — your channel name (e.g. `xqc`)

---

## Popout windows (for Stream Deck / OBS / second monitor)

After connecting, click **↗ Chat popout** or **↗ Events popout**.

The popout URLs auto-include your channel names, e.g.:

```
chat-popout.html?tw=ninja&yt=VIDEO_ID&kk=xqc
```

**For OBS Browser Source** — add the full file:// path or host locally. Transparent background:

```
chat-popout.html?tw=ninja&transparent=1
```

**For Stream Deck** — use the "Open URL" action with the full path to `chat-popout.html?tw=yourchannel`

**To embed in a webpage:**
```html
<iframe src="chat-popout.html?tw=ninja" width="400" height="600" frameborder="0"></iframe>
```

---

## Platform notes

### Twitch ✓ Works out of the box
- Connects anonymously to Twitch IRC — no login needed
- Full emoji support (Twitch emotes + Unicode)
- Detects: subs, resubs, gifted subs, mystery gift subs

### Kick ✓ Works out of the box (when CORS allows)
- Uses Kick's public Pusher websocket
- Detects: subs, gifted subs, messages
- *Note: Kick's API may block browser requests from local files. Host on a server (even `localhost`) for best results.*

### YouTube — needs API key
YouTube requires OAuth/API key for live chat polling. Steps:

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project → Enable **YouTube Data API v3**
3. Create an API key
4. In `index.html`, find `YOUR_YT_API_KEY` and replace it (or we can add the key input to the UI)

For now, YouTube connects in limited mode (shows video ID status).

---

## Hosting locally (recommended for Kick CORS fix)

```bash
cd your-streamfusion-folder
python3 -m http.server 8080
```

Then open: `http://localhost:8080`

Popout URLs: `http://localhost:8080/chat-popout.html?tw=ninja&kk=xqc`
