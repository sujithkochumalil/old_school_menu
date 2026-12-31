# Old School Tea QR Menu

A QR code menu for cafes, built with Flutter web and Firestore. You scan the code on the table and the menu opens in the browser. There is no app to install.

Live demo: https://old-school-tea-menu.web.app/r/old-school-tea?t=5

This is a demo project. Old School Tea is just the shop I used as an example, and the prices are not real.

## Screenshots

| Menu | Search | Item | Not found |
|---|---|---|---|
| <img src="screenshots/menu.jpg" width="200"> | <img src="screenshots/search.jpg" width="200"> | <img src="screenshots/item.jpg" width="200"> | <img src="screenshots/not-found.jpg" width="200"> |

## Features

- The menu updates live. If a price changes or an item sells out in Firestore, phones that already have the page open update without a refresh.
- One build works for any number of shops. The shop and table number come from the URL.
- Search, a veg-only filter, and category chips that follow you as you scroll.
- A "Popular right now" row for items tagged `Bestseller`.
- The header shows if the shop is open or closed, based on its opening hours. Hours that run past midnight work too.
- A bottom sheet with item details, a Call button, and sold-out items shown greyed out.
- Proper screens for loading, no internet (with a retry button) and a wrong QR link.

## How it works

The QR link looks like `/r/old-school-tea?t=5`. `main.dart` takes `old-school-tea` as the shop id and `5` as the table number. If the path doesn't match, the app shows "Menu not found".

`MenuService.watch()` opens three Firestore listeners: one on the shop document and one each on its `categories` and `items` subcollections. Once all three have data, it joins them into a single `Restaurant` object and sends it down one stream. It sends `null` if the shop doesn't exist.

`MenuScreen` listens to that stream and redraws on every update.

The trickiest part was the category chips. When you scroll, the screen measures where each section is to find which one is at the top, and scrolls the chip bar so that chip is in the middle. When you tap a chip, the page scrolls to that section. While that scroll is running, the scroll check is paused so the chips don't jump around.

## Tech used

Flutter web, Dart, Cloud Firestore, Firebase Hosting, `google_fonts`, `url_launcher`.

## Firestore structure

```
restaurants/{restaurantId}
    name, tagline, logo, address, phone, opens, closes, currency

    categories/{categoryId}
        name, icon, sortOrder

    items/{itemId}
        name, desc, price, veg, available, tag, image, categoryId, sortOrder
```

Some details:

- `restaurantId` is the id in the URL. It can only use `a-z`, `0-9` and `-`.
- `opens` and `closes` use 24-hour time, like `"07:00"`.
- `currency` is `₹` if it isn't set.
- `icon` can be `tea`, `special`, `coffee`, `cold` or `snack`.
- `veg` and `available` are `true` if they aren't set.
- Each item points to its category through `categoryId`.
- Categories and items are shown in `sortOrder`.

## Project structure

```
lib/
  main.dart                  URL parsing
  models/menu.dart           Restaurant, MenuCategory, MenuItem
  services/menu_service.dart Firestore stream
  screens/                   menu screen and not-found screen
  widgets/                   header, sticky bar, item card, bottom sheet
  theme/                     colours and text styles
web/
  index.html                 loading animation shown before Flutter starts
firebase.json                Hosting: send every route to index.html
```

## Run it

You need Flutter 3.44 or newer.

```
flutter pub get
flutter run -d chrome
```

Then open `/r/old-school-tea?t=5` on the local address Flutter prints.

To use your own Firebase project:

1. Create a Firebase project and add a Firestore database.
2. Connect the app to it:
   ```
   npm install -g firebase-tools
   dart pub global activate flutterfire_cli
   firebase login
   flutterfire configure --platforms=web
   ```
3. Add a shop in Firestore using the structure above.
4. The app only reads data, so the rules just need to allow reads. The rules are not in this repo yet. For example:
   ```
   match /restaurants/{id} { allow read: if true; }
   match /restaurants/{id}/{document=**} { allow read: if true; }
   ```

To deploy:

```
flutter build web --release
firebase deploy --only hosting --project <your-project-id>
```

## Next steps

- An admin page with login, so the owner can change prices and mark items sold out
- Keep the Firestore rules in the repo
- Print the QR codes for all tables from one page
- A cart that sends the order on WhatsApp with the table number
- Tests

## Author

Sujith Surendran - [github.com/sujithkochumalil](https://github.com/sujithkochumalil)
