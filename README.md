# Billy Goat

Billy Goat is a bills and pay calendar that installs on your phone like an app. It shows what's due next, what's left after each payday, every bill and its cost per month, a payment history you can tick off, and a timeline. It works offline, and everything stays on your phone.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The app itself |
| `manifest.webmanifest` | Its name, icon and colours, so the phone can install it |
| `service-worker.js` | Lets it open with no internet |
| `icons/` | The home-screen icons |

## Put it online (free, with GitHub Pages)

A phone can only install the app from a web address, so it needs hosting. GitHub Pages is free.

1. On GitHub, create a new **public** repository, for example `finance-calendar`.
2. Upload everything in this folder (keep the `icons` folder as it is) and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two, your app is at `https://YOUR-USERNAME.github.io/finance-calendar/`.

## Install it on your phone

Open the link and tap the **Install** button at the top of the app. On Android Chrome it installs straight away. Everywhere else it shows the steps for that phone. You can also do it by hand:


- **iPhone:** open the link in **Safari**, tap **Share**, then **Add to Home Screen**.
- **Android:** open the link in **Chrome**, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).

It then opens full screen from its own icon, like any other app.

## Using it

New users get a short welcome tour the first time they open the app. It can be shown again from **Settings**.


- **Home:** what's due next, next income, what's left after bills, and each payday.
- **Payments:** Upcoming, History and Everything. Tick each bill once it's paid.
- **Bills:** every bill with its cost per month, and the timeline.
- **Edit:** add or change your income and bills. Use **+ Price change** under a bill when its price goes up or down from a date (when that date comes, the app asks you to accept the new price, keep the old one, or be reminded tomorrow), and **One-off changes** for a single different payday or bill (a short pay week, time off with no pay, or one bigger bill).
- **Settings:** light or dark mode, tips on or off, how many months to show, currency, backups and printing.

Every few days, the first time you open the app it shows a short tip about one feature. **Show me** takes you straight to it.

## Your data

Your details are saved on the phone, inside the app, and never sent anywhere. Use **Settings → Back up data** now and then. Use **Restore a backup** to move your details to a new phone.

## Updating the app

If you change any file, also change `VERSION` at the top of `service-worker.js` (for example to `finance-calendar-v3`), then upload. Phones pick up the new version the next time the app is opened with internet.

## Without hosting

You can also just open `index.html` in a browser. Everything works, but it can't be installed to the home screen or work offline that way.
