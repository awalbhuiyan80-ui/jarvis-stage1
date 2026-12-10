JARVIS — STAGE 1 ANDROID PROTOTYPE

WHAT THIS IS
A small installable-web-app prototype for Android. It includes:
- Chat-style command interface
- Voice input when supported by the browser
- Text-to-speech when supported
- Local memory
- Product caption and marketplace listing drafts
- Approval queue (drafts only; nothing is posted or sent)

IMPORTANT LIMITATIONS
- This is not yet a full AI model. The first command handler uses simple local rules.
- It is not connected to Facebook, Instagram, TikTok, LINE, Mercari, Rakuma or Yahoo.
- Browser localStorage is not encrypted. Do not store passwords, payment data,
  identity documents or sensitive personal information.
- Clearing browser site data may erase saved memories and drafts.
- Voice recognition support varies by browser and may require internet.

HOW TO INSTALL ON ANDROID FOR FREE
A Progressive Web App needs an HTTPS website to install reliably. The easiest
zero-cost route is GitHub Pages:

1. On your phone, open https://github.com and create/sign in to an account.
2. Create a new PUBLIC repository named jarvis-stage1.
3. Upload index.html, manifest.webmanifest and sw.js from this folder.
4. In the repository, open Settings -> Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select main and /(root), then Save.
7. Wait for GitHub Pages to publish the site. Open the published HTTPS address
   in Chrome on Android.
8. In Chrome, tap the three-dot menu -> Add to Home screen (or Install app).
9. Open JARVIS from your home screen.

If you want the repository to remain private, GitHub Pages availability may
depend on your plan/settings. A public repository means the app source is public;
it does not publish your local memories, which stay in the browser on your phone.

NEXT STAGE
Connect a real AI model through a secure backend or a carefully selected provider.
Never put a secret API key directly in this web app's JavaScript: anyone who can
inspect the app could extract it. We will also add encrypted storage and proper
account integrations before enabling external actions.
