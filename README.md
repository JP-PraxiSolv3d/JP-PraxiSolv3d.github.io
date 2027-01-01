# praxisolv3d.org

The website of PraxiSolv3D LLC, served with GitHub Pages at https://praxisolv3d.org/:

- Company home page: https://praxisolv3d.org/
- Tektite: Career Vault support: https://praxisolv3d.org/tektite/
- Tektite privacy policy: https://praxisolv3d.org/tektite/privacy/
- Tektite terms of use: https://praxisolv3d.org/tektite/terms/

This repository holds only the website. The app's code is not here.

The pages are plain HTML and one style sheet, with no scripts, cookies, analytics or outside requests, so GitHub Pages serves the files as they are (`.nojekyll`). Each page's Content Security Policy line allows only the site's own style sheet and pictures, so drawings are inline SVG or the site's own SVG files and no page may use a script, a `style` attribute or a `data:` picture. `CNAME` names the custom domain. When a policy page changes, update its "Last updated" date; the privacy and terms pages also list their sections under "On this page", so add a new section there too and update the section count beside that heading.

The home page leads with Tektite: the Tektite logo in a ring of four record stars, four drawn feature cards, a More inside list of four short teasers that end with "And a few things we will let you find for yourself", and the company card. Until Tektite is on the App Store, the hero shows a plain "Coming soon to the App Store" line with no link, and no Apple badge or App Store link appears anywhere. The support, privacy and terms pages put their title on the sky and their words on a reading panel that follows the phone's light or dark setting. Text sizes follow the reader's iPhone text size setting in Safari.

The night sky behind the pages moves with CSS animations only: stars drift and twinkle, a shooting star crosses now and then, and the ring of stars around the home page's logo turns once every two minutes. The home page's record stars are wireframe stars like the app's, each turning on its own leaning axis every 11 to 16 seconds. As you scroll, the four feature drawings act out their words, the More inside stars spin into place, section heading stars on all four pages grow and light, near sky stars slide a little faster than far ones, and in-page links glide. The guide star hops to the section you pick or scroll to, draws a line of light under the title to a gold star at the other end, and marks the current section in the On this page list on wide screens. Home page sections rise into view as you scroll, and pages cross-fade as you move between them, in browsers that support it. `sky/` holds the two repeating star tiles and `title-star.svg` for the On this page list mark. Everything stays still for anyone who turns on Reduce Motion, and the Pause motion switch at the top of each page stops the sky, the ring, the turning stars and the guide star's hop and shows every drawing finished.

`tektite/brand/` holds the Tektite logo files, copied unchanged from the app's `docs/brand/` folder with its README, which says how to use them: `tektite-logo.svg` is the header mark and the home and support page logo, `tektite-favicon.svg` is the browser tab icon, and `tektite-logo-wordmark.svg` is kept for pages that introduce the app. The logo is drawn for night backgrounds, which the header and heroes always are; printed pages put it on a night panel (`#060A14`). `tektite/icon.png` is the logo on that night panel at 180 by 180 pixels, for the iPhone home screen. When the logo changes, copy the new files over these and render `icon.png` again.
