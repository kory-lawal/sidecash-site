# SideCash

**Buy, rent and hire on campus. Coming soon.**

SideCash is a campus marketplace built by students, for students. It lets students sell what they do not need, rent what they only need once, and hire each other for their skills, all with small prices that fit a student budget and with payment handled safely inside the app.

Live waitlist: https://sidecash-site.vercel.app

## What SideCash is about

Students already trade on campus through WhatsApp groups and word of mouth. It works, but it is messy: no trust, no proof of payment, and no record when a rented item comes back damaged. SideCash puts all of it in one place.

- **Sell.** List provisions (like Milo sachets), textbooks, gadgets and hostel gear with as many photos as you like. Buyers pay in the app, and the seller is paid after hand-over, minus a small fee.
- **Rent.** Borrow a calculator, ring light, camera or projector for a day or more. Both sides sign a rental agreement first, and the renter repays in full for any damage.
- **Services.** Students offer skills such as video editing, videography, typing and slides, design and writing. They upload photos and videos of past work as a portfolio, and others book and pay in the app.
- **Who has this?** Cannot find something? Post a request with a budget and students who have it reply.
- **Vendor shops.** Campus vendors who sell things in school but have no website get their own online shop page, a link to share, and in-app orders and payments.
- **Wallet.** See your total balance and withdraw to your own bank account whenever you want.

### Safe by design

- Payment is held by SideCash until the buyer has collected the item and confirmed.
- Delivery is a meet-up on campus, and the buyer shows a code to collect.
- Rentals always come with an agreement.
- Sign up with Google or any email (no school email needed) and confirm it with a code. The name you sign up with must match your bank account name.

### One university at a time

When you create an account or log in you choose your university from a list of Nigerian universities. You only see posts, requests and people from that university, and only they can see yours. **Fountain University** is open first and every other university shows as "Coming soon". They will open one by one, and later SideCash will be open to all universities.

## Prices are cheap on purpose

Examples used on the site: rent a scientific calculator for ₦500 a day, a roll of Milo sachets for ₦1,000, typing and slides from ₦700, a ring light for ₦800 a day. Every seller sets their own price.

## About this repository

This repo is the coming-soon landing page and waitlist. It is a static site with no build step.

| File | What it does |
| --- | --- |
| `index.html` | The whole page: styles, layout and the waitlist script. Dark by default with a light mode switch, and a burger menu on mobile only. |
| `config.js` | Holds the address of the waitlist receiver. |
| `images/` | Photos used in the phone mock-ups and sections. |
| `apps-script/Code.gs` | The Google Apps Script that receives sign-ups and writes them to a Google Sheet. |
| `favicon.svg`, `logo-full.svg` | Logo files. |

### How the waitlist works

1. A visitor enters their **name**, **email** and **what they expect from SideCash**. Nothing else is collected.
2. The page sends it to a Google Apps Script web app.
3. The script validates it, ignores duplicate emails, and adds a row to the "SideCash Waitlist" Google Sheet (Signed up at, Name, Email, What they expect).

To set up your own copy: create a Google Sheet, paste `apps-script/Code.gs` into a script project, set the sheet ID in the script, deploy it as a web app (execute as you, access for anyone), and put the web app address in `config.js`.

### Deploying

Any static host works. This site is deployed on Vercel from the `main` branch, so every commit to `main` redeploys automatically. To preview locally, open `index.html` in a browser.

## Status

The app itself is in design (a clickable prototype covering login, university selection, home, listings, checkout, rental agreements, services, requests, inbox, profile and wallet). Building starts after the waitlist opens.

## Credits

Photos from [Unsplash](https://unsplash.com). The sachets photo is by Johnnybam via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hanging_sachets_of_beverages,_seasonings,_and_basins_of_garri_at_a_Nigerian_provision_shop.jpg) (cropped), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). Milo is a trademark of Nestlé and is shown only as an example of a product students sell.
