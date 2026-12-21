# The Kitchen, Lekki: sample website

A one-page pitch sample for The Kitchen, a barbecue restaurant off Freedom Way, Lekki Phase 1, Lagos.
It's a single `index.html` with built-in CSS and a little vanilla JS. There's no build step: open the file in a browser or put it on any static host.

## Placeholders to replace

Placeholders on the page have a red dotted underline.

| What | Where in `index.html` |
| --- | --- |
| WhatsApp number | `WHATSAPP_NUMBER`, the one constant at the top of the `<script>` (currently `234XXXXXXXXXX`). Digits only, no `+`. The hero button and the form both use it. **Until it's a real number, WhatsApp will open but say the number is invalid.** Put your own number in to demo it. |
| Prices | `₦X` on the four menu cards |
| Rest of the menu | The "More on the menu" line |
| Street address, phone | "Find us" section |
| Opening hours | "Find us" section. The times are examples, tagged "to confirm". |
| Social links | Footer icons. They don't go anywhere yet. |
| Map | Searches for "Freedom Way, Lekki Phase 1". Change `q=` in the iframe and the "Open in Google Maps" link once the exact address is known. |

For a real launch, also delete the `preview` banner block and the `noindex` meta tag.

## Photos

All photos are **free stock photos from Unsplash**, loaded from `images.unsplash.com` (Unsplash+ photos come from a different domain). Each URL was loaded and each photo checked by eye. **Replace them with the restaurant's own photos**, and update the alt text to match.

| Where | Unsplash photo ID | Shows |
| --- | --- | --- |
| Hero | `photo-1599487488170-d11ec9c172f0` | Skewers smoking on an outdoor grill |
| Catfish | `photo-1665332195309-9d75071138f0` | Whole grilled fish with jollof rice (cropped to the fish) |
| Chicken | `photo-1592011432621-f7f576f44484` | Chicken wings on a grill |
| Turkey | `photo-1606728035253-49e8a23146de` | Whole roast turkey |
| Croaker | `photo-1665401015549-712c0dc5ef85` | Whole fish with lemon, tomato and onion |
| Why people come | `photo-1529563021893-cc83c992d75d` | Skewers over charcoal |

The fish photos show whole fish, but not confirmed catfish or croaker, and the turkey is roasted, not grilled. I didn't find free photos of those exact dishes.

## Assumptions

- **Business facts** come from a directory listing and may be out of date: location, open since 2016, team of 20 or more, the four grills and the free sides.
- **Dish descriptions, tagline and other copy** were written for the pitch. Check them with the owner, including "grilled whole" for the fish. There are no staff names, reviews or awards.
- **Free sides** are mentioned but not listed, because the listing doesn't say what they are.
- **Delivery** is offered in the form as an option. Confirm that the restaurant delivers.
- **The form** stores and sends nothing itself. It opens WhatsApp with the message typed in, and the customer presses send. It also shows the message on the page, with a link in case the new tab is blocked.
- "Add to order" on a menu card fills in the form. Items are optional when reserving a table. For delivery, the address goes in the notes.

## Design

- **Colours** come from the plate: plantain `#FFC72E`, pepper `#C4201B`, red onion `#3F1230`, onion pink `#FBE8EE`, and white.
- **Type:** Agbalumo, a display face by a Nigerian designer, set like Lagos sign-painting in the hero, with Hanken Grotesk for reading. Both are free from Google Fonts.

## Deploy

GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.

---
Sample design by Abdulmaleek.
