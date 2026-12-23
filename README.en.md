<div align="center">

<img src="docs/images/logo.png" width="76" alt="DLH logo" />

# DLH · Du Liang Heng

**Make confusing relay pricing easier to compare.**

Skip the manual rate calculations and compare the effective price of the same model across relay services.

An AI API relay price comparison, key management, and check-in tool

**Free to use · Windows desktop · Local-first · 简体中文 / English**

[简体中文](README.md) · [English](README.en.md)

[Download](https://github.com/zzyzzy2357/MWB/releases) · [User guide](docs/README-enduser.txt) · [Feedback](https://github.com/zzyzzy2357/MWB/issues)

</div>

## What DLH helps you do

### Compare prices on a consistent basis

Relay services may combine panel prices, group multipliers, recharge ratios, billing units, and currencies. DLH converts available quotes to an effective RMB price and places offers for the same model side by side. You can also switch the display to USD. Token, per-request, image, and video pricing are handled according to their supported billing types, so a low multiplier does not hide the final cost.

- Compare models across sites and available groups.
- Review input, output, and other supported billing items.
- Use published provider prices as a reference for relay quotes.
- Keep the last successful quotes visible when a fetch fails.

Quotes depend on each site's interfaces, account access, billing rules, and fetch time. DLH organizes the information, but cannot guarantee that every site can be fetched or replace checking the terms before use.

### Handle common tasks in one place

For compatible relay services, DLH brings common account-related tasks into one desktop app, reducing the need to jump between site dashboards.

- Manage API keys by viewing, creating, copying, and deleting them, with CC Switch import support.
- Check in with one click, selecting whole groups or individual sites, and optionally schedule daily check-ins.
- Open sign-in and registration pages in the app.
- Review balances, sign-in state, fetch status, and site details.

Availability depends on the site's interfaces, permissions, and your sign-in state. Key creation, check-in, and sign-in connect directly to the corresponding site.

### Local-first management for your own data

DLH manages your personal relay sites locally. Site settings, saved quotes, and app preferences stay on your computer. You do not need to send your site list or account details to a DLH-operated centralized account service. Saved cookies and access tokens are encrypted with Windows DPAPI for the current Windows user.

Network features still contact sites you add, official-price and exchange-rate sources, the community catalog, and update services as needed. Uploading to the public catalog is an explicit action and submits only the selected site's public information, without local accounts, passwords, keys, or balances. Exports that include sensitive data may contain readable credentials and should be protected. Site submissions first go to the [DLH-Site-Inbox temporary repository](https://github.com/zzyzzy2357/DLH-Site-Inbox) for maintainer review, then approved entries are published to the [formal DLH-Site catalog](https://github.com/zzyzzy2357/DLH-Site). Login, registration, and clipboard-target URLs are published for the app to use, although they are hidden from ordinary site details.

### Share useful discoveries and find community sites

Community members can share relay services worth exploring, helping others spend less time searching and trying sites one by one. The optional public catalog can be fetched in one step. Sites are organized into groups such as community-benefit, public, and sign-in required. When provided by an entry, site descriptions, usage rules, and related promotions or benefits are available too.

Catalog freshness depends on community submissions and maintenance. Inclusion is not an endorsement by the DLH author. Verify the site, its rules, and pricing yourself, and avoid providing sensitive credentials to unfamiliar services.

## Getting started

1. Download the Windows x64 version from [GitHub Releases](https://github.com/zzyzzy2357/MWB/releases), extract the complete app folder, and run `DLH.exe`. Keep the companion runtime files in the same folder.
2. Add your own relay sites or fetch sites shared by the community. The app does not bundle a site list.
3. Sign in within the app when a site requires it, then use price comparison, key management, and check-in as needed.

**Requirements** are Windows 10 or 11 x64 and Microsoft Edge WebView2 Runtime. Install the runtime if DLH reports that it is missing.

## Privacy and scope

- Your site data is stored locally. Windows DPAPI-protected credentials can only be decrypted by the current Windows user.
- Price fetching, sign-in, key creation, and check-in connect directly to the corresponding sites. Catalog and update features contact their respective online services.
- Do not expose API keys, cookies, passwords, account details, or your full database in public issues or screenshots.
- Quotes and catalog entries can change or become outdated. Check the site's terms and test with a small amount first.

Report compatibility, pricing, or interface issues through [GitHub Issues](https://github.com/zzyzzy2357/MWB/issues). Include the DLH version and reproduction steps, and redact sensitive information first.

> To protect personal site information, this README currently omits interface screenshots that may show site names or addresses.

DLH is free to use. It does not provide relay services or process recharges. See [LICENSE](LICENSE) for the project's custom free-use terms.
