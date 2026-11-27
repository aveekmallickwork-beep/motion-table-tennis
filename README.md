# 🏓 Motion Table Tennis

A 3D-style table tennis game you play against the CPU with **motion controls**. It is pure HTML/JS with no server, no libraries and no internet needed. Install it once and play anywhere, even offline.

## Controls
| Mode | How it works |
|---|---|
| 🖱️ **Mouse / Touch** | The paddle follows your cursor or finger. Click, tap or press Space to serve. |
| 📱 **Tilt** | Uses the phone's gyroscope. Tilt left/right to move and forward/back to go up/down. Swing the phone to serve. 🎯 recalibrates. |
| 📷 **Camera** | Webcam motion tracking that runs entirely on your device. Wave your hand and the paddle follows. Swing fast to serve. |

**Tips:** hit the ball off-centre to aim left or right. Swing faster for a faster shot. First to 11 wins, and you must win by 2.

## Put it on GitHub (free hosting with GitHub Pages)
1. Create a new **public** repository on GitHub, for example `motion-table-tennis`.
2. Upload all the files in this folder: **Add file → Upload files**, then drag them in and commit.
3. Go to **Settings → Pages**. Set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click **Save**.
4. Wait about a minute. Your game will be live at `https://<your-username>.github.io/motion-table-tennis/`.

Or from a terminal:
```bash
git init && git add . && git commit -m "Motion Table Tennis"
git branch -M main
git remote add origin https://github.com/<your-username>/motion-table-tennis.git
git push -u origin main
```

## Playing offline
- Open the GitHub Pages link once while you're online. A service worker caches the whole game.
- After that it loads with **no internet**: in airplane mode, if GitHub is down, anywhere.
- Install it like an app: on desktop Chrome/Edge use **Install app** (in the menu or address bar). On Android use **Add to Home screen**. On iPhone, open it in Safari and use **Share → Add to Home Screen**.
- You can also just double-click `index.html` on your computer. Everything is in that one file.

> The camera and tilt modes need a secure page (`https://` or a local file). GitHub Pages is https, so both work there.

## Files
- `index.html`: the entire game (rendering, physics, AI, motion tracking, sound)
- `sw.js`: offline cache (service worker)
- `manifest.webmanifest` and `icon-*.png`: let it install as an app
