# Calven — app prototype

This is a responsive, ChatGPT-inspired front-end prototype with Calven branding. It includes a mobile layout, sidebar, new chat, prompt suggestions, and sample/demo replies.

**Important:** It is not connected to a live AI model yet. The demo replies are examples, not genuine model-generated answers. Do not advertise it as a working AI assistant until a provider has been connected and tested.

## Preview locally
Open `index.html` in a browser.

## Publish free with GitHub Pages
1. Sign in at https://github.com/
2. Create a **public** repository named `calven-app`.
3. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root.
4. Go to Settings → Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Choose `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site and open the URL shown there.

GitHub Pages is static hosting. It cannot safely hold private API keys or run the secure server endpoint required for AI API calls.

## Install on Android
Once published, open the site in Chrome on Android. Use the browser menu and choose **Add to Home screen** or **Install app** if offered. This creates an app-like shortcut/PWA experience; it is not yet a Play Store APK.

## Next steps before public launch
- Connect a model provider through a server-side endpoint (never put API keys in browser JavaScript or a public repository).
- Check provider's current free-tier, commercial-use, privacy and pricing terms.
- Add sign-in, secure database-backed chat history, rate limits and abuse prevention.
- Publish a privacy policy and terms, and provide data deletion/contact routes.
- Add payments only after you can reliably estimate and control inference costs.

A free allowance is not unlimited free usage. Set usage limits and monitor costs before inviting users.
