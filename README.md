# Digital card demo

A web page where people make a digital business card for their own business, watch it open, and order it on WhatsApp.

**Live page:** https://demo-visting-card.vercel.app/

## Change your settings

You only need one file: `settings.js`.

1. Open [`settings.js`](settings.js) and press the pencil icon.
2. Change the words between the quotes.
3. Press **Commit changes**. The live page updates by itself.

| Setting | What it is |
|---|---|
| `brand` | Your business name, shown at the top |
| `whatsapp` | Your WhatsApp number with country code, such as `923001234567` |
| `currency` | The sign shown before prices |
| `business` | The sample card people see first |
| `colours` | The colours people see first |
| `site` | Your website address, used in shared card links |

This repository is public, so use your business number.

## Make a card for a client

1. Open the live page and type the client's business name.
2. Choose the colours and fill in the details.
3. Press **Copy card link** and send it to the client.

The link opens their card in full screen with the opening animation. The card details are inside the link, so do not put private details in it. Uploaded photos are not included.

## Good to know

- The ready-made businesses, contact details and prices are samples.
- Call, Message, Directions and ordering on the card are previews.
- The page takes no payments and stores no orders. Photos stay in the visitor's browser.
- To use it without the internet, download the files and open `index.html`.

## Built in

Fonts: Onest, DM Serif Display, Italiana, Anton and Fredoka (SIL Open Font License). QR codes: qrcode-generator by Kazuhiko Arase (MIT License).
