# GroupChat AI iPhone PWA

This is the iPhone/Safari version.

Important: ChatGPT's built-in file preview can block JavaScript. This app needs to open in Safari or be hosted as a small static website.

## Fastest ways to run on iPhone

### Option A: Host it for free, then open in Safari
1. Unzip this folder.
2. Upload `index.html` and `manifest.json` to GitHub Pages, Netlify, Vercel, or any static host.
3. Open the hosted link in Safari on iPhone.
4. Tap Share.
5. Tap Add to Home Screen.

### Option B: Use the raw HTML directly
1. Open `index.html` in Safari, not the ChatGPT preview.
2. If it opens in a preview that blocks sliders, share/open it externally in Safari.

### Option C: Turn it into a real iOS app later
The HTML/JS can be wrapped in a simple WKWebView app in Xcode. That produces an installable iPhone app, but it requires a Mac and Apple developer tooling.

## What works
- Real sliders
- Ingest cadence control
- Direct-ask override
- Charts
- Forecast table
- Fake group chat demo
