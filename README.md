# Personal Drive Sync branding site

Buildless static pages for a personal Google Drive OAuth client used with rclone. No dependencies, JavaScript, forms, or analytics.

## Google Auth Platform branding URLs

| Field | URL |
| --- | --- |
| Application homepage | https://abhijeetadarsh.github.io/rclone-branding/ |
| Privacy policy | https://abhijeetadarsh.github.io/rclone-branding/privacy.html |
| Terms of service | https://abhijeetadarsh.github.io/rclone-branding/terms.html |

Use **Personal Drive Sync** as the Google consent screen application name, or replace that name throughout the HTML before submitting. Set Google's support and developer email fields to your own monitored email. Public contact currently uses repository issues.

## Hosting

GitHub Pages serves the repository root from the `main` branch. No build or deployment dependencies. Alternatively, upload the three HTML files, `styles.css`, and `favicon.svg` to any static host.

Preview: `python3 -m http.server 8080` from this directory.

## Content assumptions to check

This describes personal use, rclone running on your own device/server, no operator backend storing user data, and no advertising, data sale, or AI training. Update the policies if your actual setup differs. It is not a public multi-user service. Do not add credentials, rclone configurations, tokens, or private files to this repository.

These links alone do not guarantee Google verification. Follow Google's current scope, domain ownership, and verification requirements for your app. For personal use, follow rclone's current instructions for audience, publishing status, and the Desktop app client type.

## References

- [Official rclone Google Drive setup](https://rclone.org/drive/#making-your-own-client-id)
- [Google brand verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification)
- [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
