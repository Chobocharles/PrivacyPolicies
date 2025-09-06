# Comp Cache — Privacy Policy

**Last updated:** September 6, 2025

> **TL;DR:** Comp Cache runs entirely in your browser. Your saved listings are stored **locally**. CSV files are generated **on your device**. We do **not** collect, transmit, or sell personal data.

## What Comp Cache does
Comp Cache helps you capture key details from Zillow listing pages you visit and export those details as a CSV for your own analysis.

## Data we collect
**None.** Comp Cache does not send any data to our servers. No analytics, no tracking pixels, no ads, no telemetry.

## Data stored on your device
- **Saved comps** in `chrome.storage.local`:
  - address, price, beds, baths, square footage, listing URL, timestamp.
- **Exported CSV files** that you explicitly save via your browser’s download dialog.

You can delete saved comps in the extension UI at any time, or remove the extension to delete its local storage. CSV files you exported remain on your disk until you delete them.

## Permissions (and why)
- **Tabs** — to detect the active tab you clicked and message its content script to scrape the listing you’re viewing.  
- **Storage** — to store your saved comps (locally in your browser profile).  
- **Downloads** — to generate and save a CSV when you request it.  
- **Site access: `https://www.zillow.com/*`** — to read the same public listing details you see on Zillow pages.

## Third parties
None in this version.  
If we add optional “Pro” features later (e.g., license verification or payments), we may call a payment/licensing API **only** to validate your license key. We’ll update this policy before enabling such features and link to the third party’s privacy policy.

## Children’s privacy
Comp Cache is not directed to children under 13 and should not be used by them.

## Changes to this policy
We may update this policy as the product evolves. Material changes will be reflected here with a new “Last updated” date.

## Contact
Questions or requests: **shinraholdingsllc@gmail.com**

---

**Developer:** Shinra Group Holdings  
**Note:** Comp Cache works with Zillow pages you visit. It is **not affiliated with or endorsed by Zillow**.
