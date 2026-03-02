# PayZapp Search · PWA Prototype

A fully interactive UX prototype of PayZapp's Universal Search — built as a Progressive Web App (PWA) for team review on mobile.

## Screens & Flows

| Screen | Description |
|--------|-------------|
| **Home** | Full PayZapp homepage with search button in the nav |
| **Pre-Search** | Search bar focused, shows recent searches + popular categories + cashpoint offers |
| **During Search** | Live suggestions with merchant logos, contact avatars, match highlighting |
| **Post-Search** | 6 variants selectable via tab bar |

## Post-Search Variants

| Tab | Name | Description |
|-----|------|-------------|
| V1 | Strong Top Match | Elevated card for top result, filled CTAs |
| V2 | Soft Top Match | Subtle top result pill, ghost CTAs |
| V3 | Group-First | Clean grouped sections |
| V4 | Blended Fallback | Flat blended list, no section headers |
| V5 | Group-First + Subtext | Full subtext shown (Phase 2 preview) |
| V6 | Category Chips | Horizontal filter chips to slice by UPI / Offers / Bills |

## Smart Search Scenarios

Try these keyword chips at the top of the post-search screen:

- **Send Money** → Shows recent contacts with avatars + "Repeat" CTA
- **Check Balance** → Shows all 4 linked bank accounts (HDFC, IDFC, Kotak, Bank of Baroda)
- **Recharge** → Airtel personalized entry first (due in 3 days), then generic
- **Electricity / BESCOM** → Electricity Offer with ₹21 cashpoints + BESCOM bill
- **Cash Points** → All offers sorted by cashpoints, with ₹N pts badges per row
- **Flower Aura** → Specific offer with "Avail Now" CTA
- **Offers** → Generic offers list (Zapp, Debit, Credit, UPI, Myntra, Swiggy...)

## Deploy to Netlify

1. Extract the zip
2. Drag the `payzapp-pwa` folder to [netlify.com/drop](https://app.netlify.com/drop)
3. Or: connect to GitHub and push the folder contents as a repo

## Install as PWA on iPhone / Android

1. Open the deployed Netlify URL in Safari (iPhone) or Chrome (Android)
2. Tap **Share → Add to Home Screen** (iOS) or the install banner (Android)
3. Opens fullscreen, no browser chrome — feels like a real app
