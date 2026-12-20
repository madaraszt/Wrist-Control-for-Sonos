# Wrist Control for Sonos website

Static, multilingual website for **Wrist Control for Sonos** (application ID `com.wearapps.sonoswatch`).

## Deployment on GitHub Pages

1. Create a **separate public repository** named `tmwearapps` under your GitHub account. Keep the Android source repository private.
2. Extract the ZIP and upload the **contents** of the `tmwearapps-website` directory to the repository root, including `.nojekyll`, `index.html`, `assets/`, language directories, `privacy/` and `terms/`.
3. In the new repository, go to **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/ (root)`. Save.
4. Wait for the deployment to complete. Open the site while signed out to check that the privacy policy is publicly accessible over HTTPS.
5. Use the resulting privacy policy and reviewed Terms of Service URLs in Play Console.

Expected paths when hosted under `https://madaraszt.github.io/tmwearapps/`:

- Homepage: `https://madaraszt.github.io/tmwearapps/`
- Privacy policy (English): `https://madaraszt.github.io/tmwearapps/privacy/sonoswatch.html`
- Support: `https://madaraszt.github.io/tmwearapps/support.html`
- Terms of Service (English): `https://madaraszt.github.io/tmwearapps/terms/sonoswatch.html`
- Other terms languages: `https://madaraszt.github.io/tmwearapps/terms/<language>/sonoswatch.html`.
- Other policy languages: `https://madaraszt.github.io/tmwearapps/privacy/<language>/sonoswatch.html` (replace <language> with de, fr, it, es, nl, da, nb, sv, or fi).
- Other localized home/support pages live under the language directory, for example `de/index.html` and `de/support.html`.

These example URLs will become usable only after successful deployment. All internal links are relative; the files can also be hosted on a different static host or under a different repository name. No server, external fonts, JS, cookies, remote scripts or analytics are added by this website. A hosting provider may have its own logging and privacy practices.

## Languages

English, German, French, Italian, Spanish, Dutch, Danish, Norwegian Bokmål, Swedish and Finnish. Each language includes a localized homepage, support page, app privacy policy and Terms of Service. The visible language selector links to the same page type in each language without JavaScript or sign-in.

## Source and maintenance

Privacy policy text: `madaraszt/MySonosWatchOS`, branch `main`, tree `1d66c7d0d70ce19957c2c6aa1401ffe7b3e5b2ca`, retrieved 2026-12-19. The 13 `privacy_*` resources come from `app/src/main/res/values*/strings.xml`, rendered in the order of `LocalPrivacyPolicy` in `LocalScreens.kt`. Paragraph breaks are converted to HTML; policy wording is not rewritten. The developer and email come from the non-translatable default string resources. The monochrome smartwatch logo comes from `app/src/main/res/drawable/wrist_control_logo.xml`, converted to browser-compatible SVG without changing the path geometry. Navigation, landing-page layout and brief support instructions are added for the website. No private project documentation or unrelated source files are included.

Before publishing, confirm that the app's policy still describes the released version and that the public contact details remain correct. If the app privacy resources change, update every corresponding website policy and check the links again. Verify that the [Google Play listing](https://play.google.com/store/apps/details?id=com.wearapps.sonoswatch) is accessible before publishing.

## Local preview

Open `index.html` directly or run `python -m http.server 8000` from the site directory and open `http://localhost:8000`.


## Terms of Service — review before publication

The Terms of Service were newly drafted on 2026-12-19 for the app and translated into all ten supported languages. They are not taken from the Android project and have not been legally approved. The terms are separate from the privacy policy. They cover the app licence, local network and compatible devices, third-party products, purchases and refunds, mandatory consumer rights, updates, liability, changes, and support.

Before deploying:
- Confirm the correct legal trader name, business address, phone number and any registration details. Add any mandatory identity/contact disclosures to the site and checkout/listing. The draft uses the name and email already in the project's policy and refers to additional trader contacts in the Google Play listing; no unknown address or number is invented.
- Confirm the actual seller, checkout, pricing and refund/withdrawal procedure for each targeted jurisdiction and the applicable Google Play marketplace model. Make required pre-contract disclosures available before purchase, including any legally required withdrawal instructions/form and required express consent, acknowledgement and confirmation.
- Have the terms and translations reviewed against the actual released app, business model and law in intended markets (including Swiss, EEA and UK consumer rules where applicable). No exclusive court or choice of law is imposed; no statutory rights are waived. Update dates if the terms are revised.
- Ensure users can read the approved terms before buying; a URL on a store listing is not by itself proof of contractual acceptance.
- After deployment check the public HTTPS terms URL without signing in; then enter that URL in the Play Console.

Reference material checked on 2026-12-19 (developer review only):
- Google Play trader status: https://support.google.com/googleplay/android-developer/answer/17594752
- Google Play refund policies: https://support.google.com/googleplay/answer/2479637
- Google Play EEA/UK refund requests: https://support.google.com/googleplay/answer/15575720
- EU consumer guarantees: https://europa.eu/youreurope/citizens/consumers/shopping/guarantees/faq/index_en.htm
- EU digital content law: https://eur-lex.europa.eu/eli/dir/2019/770/oj/eng
- UK Consumer Rights Act 2015: https://www.legislation.gov.uk/ukpga/2015/15/contents
- Swiss SME portal, general terms of sale: https://www.kmu.admin.ch/en/general-terms-and-conditions-of-sale
- Swiss SME portal, cancellation rights: https://www.kmu.admin.ch/en/what-is-a-cancellation-right

The website consists of standard static HTML pages; no script, login, geofencing, or downloadable-only legal document is required to read them. Hosting and HTTPS must still be configured and tested publicly.
