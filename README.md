# Rozmee Apps

Source for [rozmeeapps.github.io/rozmeeapps](https://rozmeeapps.github.io/rozmeeapps/), the website for Rozmee's Android apps.

## Phone Widgets

- [App page](https://rozmeeapps.github.io/rozmeeapps/): home screen widgets for Android
- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/phone-widgets-privacy-policy.html): the URL used in the app and on the Google Play listing. Keep it stable.

## MotionCalm

- [App page](https://rozmeeapps.github.io/rozmeeapps/motioncalm.html): vehicle motion cues for passengers
- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/motioncalm-privacy-policy.html): used in the app and on the Google Play listing. Keep it stable.
- [Terms & Conditions](https://rozmeeapps.github.io/rozmeeapps/motioncalm-terms.html): used in the app. Keep it stable.
- Support: rozmee.dev@gmail.com

## Hidden Settings

- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/hidden-settings-privacy-policy.html): used in the app and on the Google Play listing. Keep it stable.
- [Terms & Conditions](https://rozmeeapps.github.io/rozmeeapps/hidden-settings-terms.html): used in the app. Keep it stable.
- Support: rozmee.dev@gmail.com

## Locket Photo Maker

- [App page](https://rozmeeapps.github.io/rozmeeapps/locket-photo-maker.html): resize and print photos for lockets (SEO keywords, FAQ and app JSON-LD)
- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/locket-photo-privacy-policy.html): used in the app and on the Google Play listing (`com.locketphoto.maker.print`). Keep it stable.
- Support: rozmee.dev@gmail.com

## Apps Updater

- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/apps-updater-privacy-policy.html): used in the app and on the Google Play listing (`com.rozmee.apps.updatemanager`). Keep it stable.
- Support: rozmee.dev@gmail.com

## Screen Pets

- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/screen-pets-privacy-policy.html): used in the app and on the Google Play listing (`com.shimeji.petsonscreen`). Keep it stable. Covers the current version (no internet, no ads) and the planned AdMob ads and Google Play Pro subscriptions; update it before releasing those.
- [Terms & Conditions](https://rozmeeapps.github.io/rozmeeapps/screen-pets-terms.html): used in the app (paywall and settings). Keep it stable. Includes the rules for ad unlocks and Pro subscriptions.
- Support: rozmee.dev@gmail.com

## Lineleaf

- [Privacy policy](https://rozmeeapps.github.io/rozmeeapps/lineleaf-privacy-policy.html): used on the Google Play listing (`com.lineleaf.ardrawing`). The app shows the same text in Settings. Keep the URL stable.
- Support: rozmee.dev@gmail.com

## Structure

- `index.html`: Phone Widgets landing page (SEO metadata, JSON-LD)
- `phone-widgets-privacy-policy.html`: Phone Widgets privacy policy
- `motioncalm.html`, `motioncalm-privacy-policy.html`, `motioncalm-terms.html`: MotionCalm pages
- `assets/phone-widgets/`: app icon and Outfit fonts (SIL OFL, see `OFL.txt`); the fonts are shared with MotionCalm
- `assets/motioncalm/`: MotionCalm icon (SVG) and shared stylesheet (light and dark themes)
- `hidden-settings-privacy-policy.html`, `hidden-settings-terms.html`: Hidden Settings pages
- `assets/hidden-settings/`: Hidden Settings icon (SVG) and stylesheet (the MotionCalm stylesheet in the app's blue)
- `locket-photo-maker.html`, `locket-photo-privacy-policy.html`: Locket Photo Maker app page and privacy policy
- `assets/locket-photo/`: Locket Photo Maker icon (PNG), screenshots (WebP), share image and stylesheet (the Hidden Settings stylesheet in the app's rose and gold)
- `apps-updater-privacy-policy.html`: Apps Updater privacy policy
- `assets/apps-updater/`: Apps Updater icon (SVG) and stylesheet (the Hidden Settings stylesheet in the app's indigo and violet)
- `screen-pets-privacy-policy.html`, `screen-pets-terms.html`: Screen Pets privacy policy and terms
- `assets/screen-pets/`: Screen Pets icon (SVG) and stylesheet (the Apps Updater stylesheet in the app's violet and peach)
- `lineleaf-privacy-policy.html`: Lineleaf privacy policy (English and Spanish)
- `assets/lineleaf/`: Lineleaf icon (SVG) and stylesheet (the Screen Pets stylesheet in the app's yellow and blue)
- `robots.txt`, `sitemap.xml`: search engine discovery
- `404.html`: custom error page

Plain HTML/CSS on GitHub Pages (deploy from `main`, root). No build step is needed.

## Local preview

```sh
python3 -m http.server 8000
```

## Contact

- Phone Widgets: rozmee.apps@gmail.com
- MotionCalm: rozmee.dev@gmail.com
- Hidden Settings: rozmee.dev@gmail.com
- Locket Photo Maker: rozmee.dev@gmail.com
- Apps Updater: rozmee.dev@gmail.com
- Screen Pets: rozmee.dev@gmail.com
