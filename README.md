# Our Story, Charné ❤️

A private-feeling, mobile-first romantic experience designed to open in a phone browser from a QR code.

## Planned experience
- Cinematic black and deep-red romantic theme
- Our story and memories gallery
- Animated personal letter
- 100 reasons why I love you
- Personal video section
- Promise section
- Responsive layout and music controls

## Deployment
The site entry point should be `index.html`. Once the complete HTML and its media assets are committed, enable GitHub Pages in **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

The original single-file HTML package with 15 embedded photos is retained separately in the ChatGPT file library. It still needs to be transferred intact as `index.html`; this README alone is not the live site.

## Current publishing setup
The repository now uses the GitHub Actions workflow in `.github/workflows/deploy.yml` to publish the committed `index.html` to GitHub Pages.
