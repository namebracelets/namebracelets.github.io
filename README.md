# namebracelets.github.io

The short address for the French Market calendar: **namebracelets.github.io** (said aloud: "name bracelets dot github dot io").

`index.html` sends visitors straight to the calendar at https://namebracelets.github.io/Calendar-/ (the app's own repository is `namebracelets/Calendar-`). Both addresses are the same website, so vendors' saved reports, settings and recovery codes carry over, and the old address keeps working.

Set up 2026-12-24 at Adam's request. Don't give this site a custom domain: on a root site like this one, a custom domain would move the calendar to that domain too, and vendors' saved reports would be left behind on the old address.

`app/index.html` is the short address for the calendar's "Get The App" page: **namebracelets.github.io/app**, on the QR code and at the end of the monthly vendor updates. In a browser it goes to https://namebracelets.github.io/Calendar-/app/; inside the installed app it goes straight to the calendar.

The calendar app's scope (in `Calendar-/manifest.webmanifest`) is this whole site, so once someone has the app, their Android phone or computer opens links to these addresses in the app (Adam, 2026-12-24). That's why nothing else should be published under namebracelets.github.io/… without first changing the app's scope back to `./`.
