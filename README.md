# AIOStreams Netflix Theme

A Netflix-inspired custom CSS theme for the [AIOStreams](https://aiostreams.org) web app: dark `#141414` canvas, red accent, a fading top navigation bar, a full-bleed hero, a Netflix-style player and readable subtitles. It is one CSS file with no build step.

> Unofficial fan theme. Not affiliated with or endorsed by Netflix, Inc. or the AIOStreams project. It contains no Netflix logos, artwork or fonts.

## Features

- **Palette:** `#141414` background, `#181818` panels, Netflix-red accent applied through the app's own colour variables, so buttons, switches and progress bars follow automatically.
- **Top navigation bar:** a black-to-transparent gradient that becomes solid on scroll, small tabs beside the logo, and a rounded-square avatar. Works with the Pill, Bar and Fade styles.
- **Hero / billboard:** left and bottom shading, a large heavy title, a white Play button and a grey translucent More Info button, with thin-bar carousel dots.
- **Rows and posters:** Netflix-scale row titles, dark full-height arrow handles, 4px corners, thin red progress lines, a white focus frame for remote and keyboard use, and a dark "mini-modal" hover preview.
- **Title page:** a Netflix-style details screen with a big episode number, 16:9 thumbnails and divider lines, plus boxed age ratings and green scores.
- **Settings and dialogs:** dark cards, a red active-tab marker and a consistent dark treatment for menus and modals.
- **Player:** a red timeline that grows on hover, large white controls, a black audio and subtitles panel, Skip Intro, Next Episode, Still Watching and a pause screen.
- **Subtitles:** white text with a heavy drop shadow and no background box (browser player).
- **TV mode:** the interface scales to 120% on TV layouts, and the seek thumb and larger controls stay visible without hover.

## Install

### Option A: paste the file

1. Open `aiostreams-netflix-theme.css` and copy its contents.
2. In AIOStreams go to **Settings → Theme → Custom CSS**, paste, then press **Apply CSS** and **Keep**.

The Custom CSS box has a character limit, so if the paste is rejected use Option B.

### Option B: import from this repo (recommended)

Put this single line in **Settings → Theme → Custom CSS**:

```css
@import url('https://curiousnomad.github.io/aiostreams-netflix-theme/aiostreams-netflix-theme.css');
```

Then press **Apply CSS** and **Keep**. Anything you write below the import overrides the hosted file, and you automatically receive updates when the theme is updated (browsers may cache the file for a few minutes).

## Recommended app settings

CSS can style the app but cannot change its layout, so set these in AIOStreams:

| Setting | Value |
| --- | --- |
| Accent colour | `#E50914` |
| Background colour | `#141414` |
| Navigation | Top bar, Fade style |
| Poster shape (rows) | Wide / landscape |
| Background from artwork | Off |
| Glass panels | Off |

**Subtitles in the desktop, Android and TV apps** are drawn by the app, so set them in the app's subtitle settings: white text, drop-shadow edge, no background, largest size that fits.

## Customising

All main colours live in the `:root` block at the top of the file:

```css
--nf-bg: #141414;
--nf-surface: #181818;
--nf-red: #e50914;
--nf-match: #46d369;
```

Other common tweaks:

- **TV size:** change `font-size: 120%` under `html[data-tv]`.
- **Card size:** edit the two `flex-basis` rules in the "Rows, posters, cards" section.
- **Logo:** the `[data-ui='brand-logo']` rule near the top bar sets an optional red text wordmark. Change the text, point `url()` at your own logo, or delete the rule to keep the app's logo.
- **Hide captions under posters:** uncomment the rule marked "True-Netflix look".
- **Subtitle size:** adjust `font-size: 130%` in the `video::cue` block.

## Troubleshooting

- **Nothing changes:** open the stylesheet link in a browser. You should see the raw CSS. A 404 means the URL is mistyped or the site isn't published yet. Check the browser console (F12) for a Content-Security-Policy error, which would mean the server blocks external stylesheets. Host the file on your own domain instead.
- **A rule is ignored:** add `!important` to that single property. Hero and title gradients are the most likely to need it.
- **Locked out of the UI:** add `?safe` to the address to load the app without custom CSS, then fix or remove the rule.
- **The bar never turns solid on scroll:** the effect needs the page to scroll at window level and a browser with scroll-driven animation support. Otherwise the gradient simply stays.

## Credits

- Built from the selectors documented in the [AIOStreams web app CSS reference](https://aiostreams.org/reference/web-app-css/).
- Typeface: [Inter](https://rsms.me/inter/) (SIL Open Font License), loaded from Google Fonts.

## License

MIT. See `LICENSE`.
