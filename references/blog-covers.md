# Blog covers

Draft rules for sanctum.so/blog covers, written from the first covers made with the brand system (Sanctum Wallet launch, SANC burns, Upbit and Bithumb listing, December 2026) and Shina's revised listing cover. Status: proposal, not yet in the Figma READ ME. Everything here sits under the READ ME and the Complete Style Guide; if they disagree, they win.

## 1. Pick the expression by post type

| Post | Expression | Right-hand visual |
| --- | --- | --- |
| Product launch or feature | Core | App phone mockup |
| Listing or partnership | Core | Venue logo cards; the token icon sits with the headline (section 5) |
| Token, supply or treasury numbers for holders | Trust | One chart or table, number-first headline |
| Same numbers as a community moment | Fun | Stat card template |
| Community, campaign or event | Fun | Any Sanctum Fun template |

If two rows fit, use the READ ME rule: capital decisions are Trust, community moments are Fun, everything else is Core.

## 2. Format

- Export 2400 × 1350 PNG (16:9). Lay out on the 1920 × 1080 grid and export at 1.25x.
- File: `apps/landing/public/blog/<slug>.png` in `sanctum-s-frontend`, referenced as `image: /blog/<slug>.png` in the post frontmatter.
- One cover per post. Covers in the same batch use different backgrounds or templates, so they do not read as one image repeated.

## 3. It has to work small

The same file is used three ways:

| Where | Rendered size | What it does to the cover |
| --- | --- | --- |
| Blog index card | about 313 × 176 px at desktop, `object-cover` in a 16:9 box | Everything is about 13% of full size |
| Post page header | up to 1200 px wide | Full detail visible |
| X and link previews | `summary_large_image`, 1.91:1 | About 3.5% cropped from top and bottom |

Rules that follow:

- Headline at least 90 px on the 1080 grid, at most 2 lines, about 30 characters per line.
- At most one subline, at 64 px or more on the 2400 frame (about 51 on the 1080 grid), only when it adds a fact the headline lacks (for listings: the trading currencies). No other small print.
- Keep the top and bottom 4% clear of anything important.
- Before confirming, preview the cover at 313 × 176 next to the existing index cards.

## 4. Core cover

- Background: one of sky gradient (`2325:9243` with the lockup removed), solid sky `#6DC4FE`, or solid blue `#006BFF`.
- Logo: lockup top left at x 96, y 88, 340 wide on the 1080 grid. Match the variant to the ground: Full colour, Background=Light (`257:7028`) on white and the sky gradient; Full colour, Background=Dark (`257:7039`: white cloud face in a sky-blue cloud frame, white wordmark) on Sanctum blue `#006BFF`; Mono white (`257:7059`) only on solid sky, where a sky frame would disappear.
- Headline: bottom left at x 96, Instrument Sans Medium, sentence case, closing full stop, ink `#111111` on light grounds and white on blue. Example: "Introducing the Sanctum Wallet."
- Right half (from x about 1150): the visual from section 1.
  - **Phone mockup**: approved app screens from the app Figma file (`Zs5asdZqTDtZsuRmcmqwV8`; Home `27998:174354`, Security `27998:174639`), exported at 3x, in a dark bezel with a soft shadow. Two phones max, the main one in front.
  - **Logo cards**: for partner and venue logos only. Listings follow section 5.

## 5. Listings and SANC graphics

Reference: Shina's `SANC exchange listing` frame (`2515:7653`, December 2026). Measurements are on the 2400 × 1350 frame.

- **Two columns, split at x 1450.** Left is what is listed and the claim. Right is where it trades. Margins are 120 on every side, so the card column ends at x 2276.
- **The token is the subject, so it sits with the headline, not in a card.** Token icon 261 px at x 161, y 450, directly above the headline. Use the token's own icon (SANC: the mint's on-chain metadata image), never the Sanctum lockup in its place.
- **The Sanctum lockup is the corner mark.** Top left at x 120, y 110, 439 wide, the Full colour, Background=Dark variant (white cloud face in a sky-blue frame, white wordmark). It is the one primary mark; nothing else repeats it.
- **Headline** (`Listing headline`): x 120, top at y 767, Instrument Sans Medium 124, line height 125, tracking −1.5%, white, 2 lines, sentence case, closing full stop. Pattern: "SANC is listed on Upbit and Bithumb."
- **Subline** (`Trading currencies`): Regular 64, white, under the headline, ending at y 1143. It names the quote currencies: "Trade it in KRW, BTC and USDT."
- **Venue cards** (`<Venue> listing`): white, 826 × 284, radius 43, 57 apart, at x 1450, stacked and centred on the left column's content. The logo is 484 × 131, centred, from the venue's own logo file. Only third-party marks go in cards.
- **More venues:** 2 cards is the reference. For 3, keep the width and drop the height to about 220. For 4 or more, use a 2 × 2 grid or move to a Trust table.

The same pattern covers new exchange listings, new trading pairs, SANC or INF integrations (lending markets, perps) and partner LST listings. Swap the token icon and the cards; keep the grid.

Before publishing, check every market on the cover is live on the venue's own market API that day. Never show a scheduled pair as listed.

## 6. Trust cover

Built like the investor-deck cover (`146:7798`):

- White canvas. Small label top left (Medium 26, for example "SANC supply · November 2026"), blue wordmark (`243:7925`, Colour=Blue), then the headline.
- Headline leads with the number. Medium 82, black. Example: "270M SANC burned, 27% of total supply."
- Right half: one chart or table drawn with the dataviz rules (blue data, lilac accent, gold only as a third colour), with a source and date line under it.

## 7. Fun cover

- Start from a Sanctum Fun component and edit only its text properties. Pick by job: Forecast for launches and quotes, Stat card for one number, Outline for guides and listings, Contour for one-to-three-word titles, River for announcements.
- SemiBold only, never Bold. Headline 4 words or fewer.

## 8. Assets that need a home in the Figma file

- **Partner logo library**: each partner logo with its source and the date it was saved. The first batch used Upbit's logo file (Wikimedia, uploaded by Upbit) and Bithumb's BI kit (bithumbcorp.com/bithumb_logo_en.zip). Never redraw or recolour a partner logo.
- **Token icons**: SANC and each LST, from the mint's on-chain metadata.
- **Approved app screens**: screens must match what has shipped. Check small print too: the Security screen says "All transactions require at least 2 keys", which is only true once two-key protection is switched on.

## 9. Layer names agents rely on

Agents swap text by layer name. Name layers by role, as the listing frame does (`Listing headline`, `Trading currencies`, `SANC · token icon`, `Upbit listing`), never after their sample text (some Fun templates currently use "Quote" or "DATs, ETFs, & Sanctum"), and keep the names stable across templates.
