# QuizRush — starter app

A responsive, installable-style quiz game MVP built with HTML, CSS and vanilla JavaScript.

## Run locally
Open `index.html` in a browser. For service-worker/PWA testing, serve this folder over localhost (for example, VS Code Live Server).

## Publish free
1. Create a GitHub repository named `quizrush`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
4. Wait for deployment and open the published Pages URL.
5. Test on Android Chrome; use the browser menu's Install app / Add to Home screen option when available.

You can also deploy the same folder to Netlify or Vercel.

## Monetization — not connected yet
- Ad revenue: apply to an ad network such as Google AdSense (web) or Google AdMob (native Android). Approval is not guaranteed. Do not place ads until the site has original content, privacy disclosures, and complies with the provider's policies.
- Premium: add paid quiz packs or remove-ads subscription only after implementing secure payment verification and a backend.
- Do not promise cash prizes or pay users for quiz answers.

## Important limitations
- This is a front-end MVP. Scores, streaks and points are stored only in the user's browser.
- There is no global leaderboard, login, cloud sync, admin panel, payment system or live ad integration.
- The included questions are starter content. Add and fact-check a larger original question bank before public launch.
- Add a privacy policy, terms, contact details and analytics consent where legally required before monetizing.
