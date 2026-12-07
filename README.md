# Audio Router product, privacy, and support

Public product, privacy, support, and accessibility pages for the Audio Router macOS app by PotatoPlanetStudios. The App Store name is Audio Router & Splitter.

[Download Audio Router & Splitter on the Mac App Store](https://apps.apple.com/es/app/audio-router-splitter/id6823676297)

- Product and App Store marketing URL: https://potatoplaneta.github.io/audio-router-privacy/product.html
- Privacy policy: https://potatoplaneta.github.io/audio-router-privacy/
- Support: https://potatoplaneta.github.io/audio-router-privacy/support.html
- Accessibility and controls: https://potatoplaneta.github.io/audio-router-privacy/accessibility.html
- Private support and privacy requests: potatoplanet.studios@gmail.com
- Public bug reports: https://github.com/potatoplaneta/audio-router-privacy/issues

## Publishing

GitHub Pages serves the root of `main`. No build step, dependencies, JavaScript, external fonts, or analytics are required. `.nojekyll` enables static hosting. Push changes to `main` to publish.

`styles.css` extends the visual style from [Wheel Launcher’s privacy and support site](https://github.com/potatoplaneta/wheel-launcher-privacy). The Wave Patch artwork (selected concept #8) is exported from the app’s vector master: `app-icon.png` (256 px), `app-icon-512.png` (512 px), PNG favicons (16/32 px), `favicon.svg`, and the 180 px touch icon. All pages use versioned image URLs to refresh the former cable artwork in browser caches. Update the effective dates when privacy practices change.

For local preview, run `python3 -m http.server 8788 --bind 127.0.0.1`, then open http://127.0.0.1:8788/.

## App integration

Audio Router’s `AudioRouterPrivacyURL` and `AudioRouterSupportURL` Info.plist keys point to these pages. Use the same URLs in App Store Connect’s Privacy Policy URL and Support URL fields. Publishing this repository does not edit App Store Connect metadata.

The root remains the privacy policy; existing root and support URLs are preserved. Set the Marketing URL to `product.html` after publishing and verifying it. The accessibility page explains implemented behavior without claiming complete VoiceOver, keyboard, or measured contrast coverage. It must not be used as evidence that physical-device accessibility QA has passed.

The privacy content was checked against Audio Router’s implementation on October 15, 2026; product and controls guidance was checked on October 23, 2026. Recheck audio processing, permissions, local retention and deletion, StoreKit and Keychain records, pricing, app controls, and support practices when app behavior changes. Keep the private application source out of this public repository.

GitHub Issues are public and require a GitHub account. Direct private support and privacy requests to the email address above.
