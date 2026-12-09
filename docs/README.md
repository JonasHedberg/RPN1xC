# RPN 1xC — website and support

The website, help center, privacy policy and public issue tracker for **RPN 1xC**, the app with three classic RPN calculators based on the HP 12C, HP 15C and HP 16C, for iPhone, iPad and Mac.

**Website:** https://jonashedberg.github.io/rpn1xc/

| Page | URL | Used as |
|---|---|---|
| Home | `/` | App Store **Marketing URL** |
| Help Center | `/help.html` | Help for iPhone & iPad and for Mac |
| Support | `/support.html` | App Store **Support URL** |
| Privacy Policy | `/privacy.html` | App Store **Privacy Policy URL** |

## Support

Questions, bug reports, calculation reports and feature requests are handled in
[Issues](https://github.com/JonasHedberg/rpn1xc/issues). Please choose one of the forms. Issues are public, so never include personal or confidential information.

## Publishing with GitHub Pages

1. Create the public repository `JonasHedberg/rpn1xc` and push the contents of this folder to `main`, including the hidden `.github` folder and `.nojekyll`.
2. **Settings › Pages:** Source *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. **Settings › General › Features:** make sure **Issues** is on.
4. **Issues › Labels:** create the labels `bug`, `calculation`, `enhancement` and `question` (the forms add them automatically if they exist).

The site is plain HTML, CSS and JavaScript with no build step, no external fonts, no cookies and no analytics.

## App Store

RPN 1xC on the App Store: https://apps.apple.com/app/rpn-1xc/id6843621122

The link is written into every App Store button and also set in the constant `APP_STORE_URL` at the top of `assets/js/site.js`. Safari on iPhone and iPad also shows Apple's Smart App Banner (`apple-itunes-app`, app ID 6843621122). Apple prefers its official badge artwork; to use it, download it from Apple's *App Store Marketing Tools* and replace the buttons marked `data-appstore`.

## Structure

```
index.html          Home: features, calculators, platforms, screenshots, heritage, disclaimer
help.html           Help Center with an iPhone & iPad / Mac switch, search and FAQ
support.html        How to get support through GitHub Issues
privacy.html        Privacy policy for the app and this website
404.html            Not-found page
assets/css/         Styles
assets/js/site.js   App Store link, navigation, display demo, gallery, help search
assets/img/         App icon, screenshots and the social sharing image
.github/            Issue forms
```

## Legal

© 2026 Jonas Hedberg. All rights reserved. The app, its source code, design, screenshots and texts on this site may not be copied without permission.

RPN 1xC is an independent app based on the HP 12C, HP 15C and HP 16C calculators. It is a separately written program, not an emulator running HP's firmware or ROM. It is not made, sponsored, endorsed or approved by HP Inc. or Hewlett Packard Enterprise. HP, Hewlett-Packard, HP 12C, HP 15C and HP 16C are trademarks of HP Inc. or its affiliates, used only to identify the calculators the app is based on.
