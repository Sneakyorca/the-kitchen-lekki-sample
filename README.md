# The Kitchen, Lekki: sample website

A one-page pitch sample for The Kitchen, a barbecue restaurant off Freedom Way, Lekki Phase 1, Lagos.
It's a single `index.html` with built-in CSS and a little vanilla JS. There's no build step: open the file in a browser or put it on any static host.

## Still to confirm

Unknown details are left out or replaced with a neutral line, so nothing on the page is invented. The one visible placeholder, the phone number, has a red dotted underline.

| What | Now | Where in `index.html` |
| --- | --- | --- |
| WhatsApp number | The designer's own, `2349132999117`, so the sample can be tried for real | `WHATSAPP_NUMBER`, the one constant at the top of the `<script>`. Every WhatsApp link and the order docket use it. Swap in the restaurant's number at launch (digits only, no `+`). |
| Prices | "Price on request" | The four menu cards |
| Rest of the menu | "Ask on WhatsApp what else is available today" | The "More on the menu" line |
| Street address | Area only: off Freedom Way, Lekki Phase 1 | "Find us" section |
| Phone | `+234 XXX XXX XXXX` | "Find us" section |
| Opening hours | "Ask on WhatsApp" | "Find us" section |
| Social links | Hidden | Footer. Add the real links, then remove `hidden` from the list. |
| Map | Searches for "Freedom Way, Lekki Phase 1" | Change `q=` in the iframe and the "Open in Google Maps" link once the exact address is known. |

The preview notice at the top lists what is still a placeholder, so update it when any of these change. For a real launch, delete the `preview` banner block and the `noindex` meta tag.

## Photos

All photos are **free stock photos from Unsplash**, loaded from `images.unsplash.com` (Unsplash+ photos come from a different domain). Each URL was loaded and each photo checked by eye. **Replace them with the restaurant's own photos**, and update the alt text to match.

| Where | Unsplash photo ID | Shows |
| --- | --- | --- |
| Hero | `photo-1599487488170-d11ec9c172f0` | Skewers smoking on an outdoor grill |
| Catfish | `photo-1665332195309-9d75071138f0` | Whole grilled fish with jollof rice (cropped to the fish) |
| Chicken | `photo-1592011432621-f7f576f44484` | Chicken wings on a grill |
| Turkey | `photo-1532550907401-a500c9a57435` | Grilled fillets with vegetables and lemon |
| Croaker | `photo-1665401015549-712c0dc5ef85` | Whole fish with lemon, tomato and onion |
| Why people come | `photo-1529563021893-cc83c992d75d` | Skewers over charcoal |

The fish photos show whole fish, but not confirmed catfish or croaker, and the turkey photo shows grilled fillets that may not be turkey. I didn't find free photos of those exact dishes.

## Assumptions

- **Business facts** come from a directory listing and may be out of date: location, open since 2016, team of 20 or more, the four grills and the free sides.
- **Dish descriptions, tagline and other copy** were written for the pitch. Check them with the owner, including "grilled whole" for the fish. There are no staff names, reviews or awards.
- **Free sides** are mentioned but not listed, because the listing doesn't say what they are.
- **Delivery** is offered in the form as an option. Confirm that the restaurant delivers.
- **The form** stores and sends nothing itself. It opens WhatsApp with the message typed in, and the customer presses send. It also shows the message on the page, with a link in case the new tab is blocked.
- "Add to order" on a menu card fills in the order docket. Items are optional when reserving a table. Delivery orders have a required delivery address. The number of people is asked only for table reservations.

## Design

- **Idea:** the page is a table with an order docket lying on it. On desktop the paper docket stays beside the page and fills in as dishes are added, including a "Sides, on the house ₦0" line. On phones it sits in the page, with a bar at the bottom to jump to it.
- **Colours:** banana leaf `#DCE8C4` and `#C6D7A6`, olive ink `#20291A`, moss `#4C5A3C`, white paper, and ember `#C2410C` for main buttons, errors and placeholder marks.
- **Type:** Anek Latin from Google Fonts, one family. Headings use its wide cut, everything else the normal width. The name is 52px at most, section headings 28px, text 16px.
- **Layout:** made to differ from the other samples (First Link, Freshlook, Gadiel, Matel Cakes, Ultra Tresses), which share a split hero and a photo mosaic. This one has a full-width grill photo under the docket and a list-style menu like a food delivery app.

## Deploy

GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.

---
Sample design by Abdulmaleek.
