# Beehive Sub Spot

GroupMe posts can share a short Beehive link, like `https://sub.beehivesports.com/?r=CODE`. Opening that link loads this page, which sends the browser on to the existing Google Apps Script claim page and keeps the full original query string, including the `r` code.

This site only forwards to that claim page. It does not handle the claim itself.

If someone opens the site without an `r` code, the page stays here and shows the Beehive Sub Hotline, (385) 420-5258, plus a link to https://www.beehivesports.com. The same note shows when JavaScript is off, so a browser that cannot read the code does not open the claim page without it.

If this page ever breaks, the hotline can switch back to posting the Google claim link directly.
