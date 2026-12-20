# praxisolv3d.org

The website of PraxiSolv3D LLC, served with GitHub Pages at https://praxisolv3d.org/:

- Company home page: https://praxisolv3d.org/
- Tektite: Career Vault support: https://praxisolv3d.org/tektite/
- Tektite privacy policy: https://praxisolv3d.org/tektite/privacy/
- Tektite terms of use: https://praxisolv3d.org/tektite/terms/

This repository holds only the website. The app's code is not here.

The pages are plain HTML and one style sheet, with no scripts, cookies, analytics or outside requests, so GitHub Pages serves the files as they are (`.nojekyll`). Each page's Content Security Policy line allows only the site's own style sheet and pictures, so drawings are inline SVG and no page may use a script, a `style` attribute or a `data:` picture. `CNAME` names the custom domain. When a policy page changes, update its "Last updated" date; the privacy and terms pages also list their sections under "On this page", so add a new section there too and update the section count beside that heading.

The home page leads with Tektite: the guide-star G in a ring of four record stars, four drawn feature cards, a More inside list of four short teasers that end with "And a few things we will let you find for yourself", and the company card. Until Tektite is on the App Store, the hero shows a plain "Coming soon to the App Store" line with no link, and no Apple badge or App Store link appears anywhere. The support, privacy and terms pages put their title on the sky and their words on a reading panel that follows the phone's light or dark setting. Text sizes follow the reader's iPhone text size setting in Safari.

The night sky behind the pages moves with CSS animations only: stars drift and twinkle, a shooting star crosses now and then, the home page's constellation draws itself once and its ring of stars turns once every two minutes. The home page's record stars are wireframe stars like the app's, each turning on its own leaning axis every 11 to 16 seconds. As you scroll, the four feature drawings act out their words, the More inside stars spin into place, section heading stars on the support, privacy and terms pages grow and light, near sky stars slide a little faster than far ones, and in-page links glide. Home page sections rise into view as you scroll, and pages cross-fade as you move between them, in browsers that support it. `sky/` holds the two repeating star tiles. Everything stays still for anyone who turns on Reduce Motion, and the Pause motion switch at the top of each page stops the sky, the ring, the constellation and the turning stars and shows every drawing finished.

`galactary/` holds only redirect pages to `tektite/`, so old Galactary addresses keep working after the rename to Tektite.
