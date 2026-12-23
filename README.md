# CINESTREAM — Website + PWA starter

A phone-friendly static starter with a dark purple/blue theme.

## Included
- Responsive landing page and demo video catalog
- Search and category filters
- Creator interest form (demo only; not transmitted to a server)
- PWA manifest and service worker
- Install prompt where supported

## Important limitations
This is a frontend prototype. It does NOT yet provide real accounts, secure admin login, cloud uploads, creator document storage, video hosting, payments, analytics, or multi-platform publishing. Do not collect real personal information or copyright documents through this demo. Add a secure backend and privacy/security review before public use.

The 70/30 split is a proposed commercial arrangement, not a guaranteed platform payout. Use signed non-exclusive distribution agreements and calculate shares from clearly defined net revenue.

## Deploy free starter
1. Create a GitHub repository.
2. Upload all files in this folder to the repository root.
3. In Cloudflare Pages, create a project and connect the GitHub repository.
4. Framework preset: None; build command: blank; output directory: `/` or `.` depending on dashboard validation.
5. Deploy. Use the HTTPS `pages.dev` URL to test PWA installation.

## Android APK
After deploying to HTTPS:
1. Open https://www.pwabuilder.com/ on a computer or phone browser.
2. Enter your deployed website URL and run the PWA checks.
3. Follow PWABuilder's Android package flow. It may generate a Trusted Web Activity package requiring Android build/signing steps.
4. Test the APK on your own phone before sharing.
5. Keep the website on the same HTTPS domain. For production TWA, configure Digital Asset Links (`/.well-known/assetlinks.json`) with the signing certificate fingerprint from the generated app.

A free APK build is possible with suitable tooling, but Google Play distribution requires a paid Play Console developer account. Do not assume every generated package is immediately Play Store ready.

## Editing demo catalog
Edit the `demoVideos` array in `app.js`. These are placeholder listings and contain no real video playback URLs.
