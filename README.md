# Grand Meridian

A pretend-play luxury hotel for Ollie, the General Manager. One page, no build step, works offline.

## Put it on the iPad
1. In this repo open **Settings → Pages**, set **Branch: main** and **Folder: / (root)**, then save.
2. After a minute the site is live at `https://helloitsj.github.io/ollie-lux-hotel/`.
3. Open that link in **Safari** on the iPad, tap **Share → Add to Home Screen**.
4. Open it once with Wi-Fi so it can save itself, then it works offline.

## What is inside
- 34 rooms over six floors, with Ready, Dirty, Cleaning and In use states
- Check-in with an on-screen keyboard, party size, loyalty tier, payment (cash, card or mobile), booking code and keycards
- Room service menu, room-specific messages, and calls to Kitchen, Security, Housekeeping, Taxi and Helicopter
- Checkout with a worked-out bill, extra for staff and payment
- Revenue, costs, staffing and profit, with plain-words help
- Progress saves on the iPad. **Reset game** on the Revenue screen starts a new hotel.

Prices, tax and service charge are placeholders and live at the top of `index.html`.
Saved data lives in the browser under `gm.v1`. Bump `CACHE` in `sw.js` after any change so iPads pick up the new version.
