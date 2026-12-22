# Digital card demo

A one-page demo of a web-based digital business card. A visitor types a business name, picks a business type, colours and photos, sees the card live, and prepares an order to send on WhatsApp.

## Open it

Open `index.html` in a browser. There is nothing to install or build. Fonts and the QR code library are built in, so it also works offline.

## Set your WhatsApp number

In `index.html`, find this line near the start of the main script:

```js
const SELLER={whatsapp:"",currency:"Rs"};
```

Put your number between the first quotes, digits only, with the country code. Example: `923001234567`. Until you do, WhatsApp asks the visitor to choose a contact.

The card options are in `PLANS`, just below it.

## Show only the card

Add `#card` to the end of the page address to open straight into the full-screen customer view with the opening animation.

## Put it online with GitHub Pages

1. Open **Settings**, then **Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then **Save**.

## Good to know

- The businesses, contact details and product prices are samples.
- Call, Message and Directions on the card are previews.
- The page takes no payments and stores no orders. Photos stay in the visitor's browser.

## Built in

Fonts: Onest, DM Serif Display, Italiana, Anton and Fredoka (SIL Open Font License). QR codes: qrcode-generator by Kazuhiko Arase (MIT License).
