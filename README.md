# AI RIDER — starter prototype

A free, static web app / installable PWA prototype. It is designed to be hosted on GitHub Pages.

## Included in this first version
- Responsive dashboard for motorcycle, scooter, bicycle and other riders
- Text command helper and browser speech input/output where supported
- Map search for directions, fuel and repair services
- Weather search shortcut
- Configurable emergency dialler shortcut
- Pre-ride checklist
- Local device preferences
- Basic offline app shell through a service worker

## Important limitations
- This is not connected to a cloud AI model. The assistant uses simple local command matching.
- Voice recognition support varies by browser and device. If unavailable, use the text box.
- SOS only opens the phone dialler. It does not automatically share GPS, message contacts, or dispatch help.
- Map and weather shortcuts need an internet connection.
- Never use or look at the app while moving. Set it up before departure and stop somewhere safe before interacting.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `ai-rider`.
2. Upload `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md` to the repository root (not inside another folder).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages URL to appear. Open it in Safari.
7. In Safari, tap Share → Add to Home Screen.

GitHub Pages hosting is free for public repositories. GitHub may change its interface; if a menu is named slightly differently, look for Pages under repository Settings.

## Next development milestone
Test the deployed app on your device, then choose the first real AI integration and confirm the privacy and emergency workflows before adding them. Do not put private API keys in browser JavaScript or a public repository.
