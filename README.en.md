<div align="center">

<img src="docs/images/logo.png" width="84" alt="MWB logo" />

# MWB · Du Liang Heng

**One standard. Clear prices across relay services.**

See at a glance where the same model costs less.

An AI API relay price-comparison and key-management tool

**Free to use · Windows desktop · Local data · Light and dark themes**

[简体中文](README.md) · [English](README.en.md) · [Bilingual webpage (click to switch)](https://zzyzzy2357.github.io/MWB/)

[Download](https://github.com/zzyzzy2357/MWB/releases) · [Getting started](#getting-started) · [Feedback](https://github.com/zzyzzy2357/MWB/issues) · [Support the project](#support-the-project)

</div>

## Why “Du Liang Heng”?

The idea for this project came from the story of Qin Shi Huang unifying weights and measures.

When comparing AI API relay services, I kept running into the same problem: the same model might be priced using a base rate, a group multiplier, and a recharge ratio. Add different currencies and billing units—per million tokens, per request, or per second—and a low-looking multiplier does not tell you what you will actually pay.

I wanted to build one consistent measuring stick for these different pricing rules. That is the idea behind **Du Liang Heng**—the Chinese term for weights and measures.

The goal is simple: spend less time switching between sites and recalculating rates, and make the prices easier to compare before choosing a service.

## Screenshots

![MWB light theme with public sites and model comparisons](docs/images/overview-light.png)

<details>
<summary>View the dark theme</summary>

![MWB dark theme with public sites and model comparisons](docs/images/overview-dark.png)

</details>

*Screenshots use an isolated sample of public sites. They do not show personal favorites, accounts, balances, or API keys. Prices are illustrative snapshots, not live quotes or endorsements of any provider.*

## What you can do with MWB

### Compare prices across sites

- Convert quotes to a consistent RMB basis, with an option to display USD; input and output prices are shown separately.
- Compare offers and groups for the same model across compatible sites.
- View different billing types—including token, request, image, and video pricing—in their respective units.
- See official reference prices, price ratios, and the USD/CNY exchange rate, with source information where available.
- Models priced above the comparable official price are hidden by default; this can be changed in Settings.

**MWB also checks a site's own displayed recharge price.** When units and billing conditions match, the site's displayed recharge price takes precedence and is cross-checked against MWB's calculation. A difference greater than **5%** is flagged in red. The quote remains visible for reference but is excluded from lowest-price recommendations.

**Runtime metrics are used only when a site publishes them.** If a model catalog or public pricing endpoint reports cache-hit rate, token throughput (tok/s), or call success rate, MWB saves the values and labels them as site-reported in quote details. Missing metrics remain unknown. MWB does not send extra requests to measure success rates or infer them from cache prices or multipliers. Models with a site-reported call success rate of at least **90%** are prioritized within the same sub-series; other models remain available, and the actual lowest price is still calculated separately.

### Find models by family and series

Browse models from Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Kimi, GLM, and others, as well as image, video, and niche models.

Models are grouped by category, provider, and sub-series. Series can be collapsed independently: the first two regular series are expanded by default, later ones are collapsed, and niche models start collapsed. Series with more than 10 models have their own pagination. Search updates as you type, and sorting stays within each series.

### Manage your own sites and API keys

| Feature | What it does |
| --- | --- |
| Site categories | Organize favorites, public sites, login-required sites, marketplace/aggregator sites, and sites awaiting confirmation |
| Instant search | Search site names and URLs; model search is available separately |
| Right-click actions | Enter multi-select to update, favorite, check in, recategorize, clear login state, or remove selected sites |
| Built-in login window | Sign in to a site to use its session, or try an anonymous model-catalog fetch |
| Key management | View, create, copy, and delete keys on compatible sites; import into CC Switch |
| Check-in and balance | Configure check-ins for compatible sites and view balance or low-balance alerts |
| Import and export | Import site bundles or CSV files, and export your own site data |

MWB supports New-API, One-API, Sub2API, Coco model plazas, and some model marketplaces / aggregator APIs. Availability depends on each site's interfaces, permissions, and verification requirements.

## Getting started

1. **Download and extract.** Get the Windows x64 version from [Releases](https://github.com/zzyzzy2357/MWB/releases), extract the entire folder, and run MWB.exe. Keep the companion files in place; do not copy out only the executable.
2. **Add sites.** Enter a site address yourself, or choose “Fetch public site library” and confirm the subscription source before importing. The recommended source is prefilled and can be changed.
3. **Sign in if needed.** Public catalogs may be fetched anonymously. For private catalogs, sign in through the site's entry in the sidebar.
4. **Compare quotes.** Open “One-click comparison” and browse by provider, series, or model search. Select “Details” to inspect offers and groups.
5. **Recalculate or refresh.** “Start comparison” recalculates the sort order from saved quotes. “Refresh” fetches sites that have not yet updated successfully today in the background.

**Requirements:** Windows 10 or 11, x64, and Microsoft Edge WebView2 Runtime. Install the runtime if MWB reports that it is missing.

> **MWB does not bundle a site list.** Add sites yourself or explicitly subscribe to an external public catalog. The catalog is optional, and inclusion does not imply endorsement by the author.

## When data is refreshed

MWB shows locally saved quotes first, then checks in the background which sites have not updated successfully today.

- **Already updated today:** The saved result is kept without another routine fetch that day.
- **Not yet updated today:** The site is queued for a background fetch; a site you manually request is prioritized.
- **Fetch failure:** The last successful quote remains visible with its last-successful-fetch time.
- **Automatic retries:** Failed and not-yet-updated sites are retried until they complete or the failure and not-updated counts remain unchanged for three consecutive rounds.

Each site page shows its **last successful fetch time**. Today's data is marked green; older data is marked red with a warning that it may be stale. “Today” follows local midnight on your computer. Official prices and the exchange rate are also synchronized daily; if a sync fails, the last successful values are retained.

“Awaiting confirmation” is separate from “Login required”: it means MWB has not yet established whether the site's catalog is publicly accessible.

## Privacy and data

- Site settings and account details are stored locally. Sensitive fields such as saved passwords, cookies, and access tokens are protected with Windows DPAPI for the current user.
- Network features contact sites you add, as well as official-price, exchange-rate, catalog-subscription, and update sources. Sign-in, key creation, and check-in actions communicate with the corresponding site.
- “Share a site to the public catalog” is an explicit action and shares only the site address—not accounts, passwords, cookies, balances, or keys.
- Exports let you choose whether to include sensitive information. **An export containing sensitive information may include credentials in plain text; do not share it publicly.**

For bug reports, include the app version and steps to reproduce, and redact sensitive details from screenshots. Never post API keys, cookies, account details, or your full database in a public issue.

## Support the project

**MWB is currently free to use.** This does not mean API calls through relay services are free; usage charges are set by the respective providers.

If MWB has saved you time comparing prices or organizing sites, you are welcome to make a voluntary contribution to support ongoing maintenance and compatibility work. Contributions are optional and do not affect access to any feature.

<div align="center">
<img src="docs/images/donate-en.png" width="340" alt="Optional contribution QR code" />
<p>Thank you for your support and thoughtful feedback.</p>
</div>

## Feedback and responsible use

Report incorrect prices, unsupported sites, or interface issues through [GitHub Issues](https://github.com/zzyzzy2357/MWB/issues). For pricing issues, include the model, group, billing unit, and the price displayed by the site when possible.

MWB organizes and compares prices; it does not provide relay services or process recharges. Quotes can vary with fetch time, account permissions, promotions, tier rules, and exchange rates. The lowest displayed quote is not a guarantee of service quality or model authenticity. Verify the terms and test with a small amount before relying on a provider.

This project uses a custom free-to-use license. Personal and commercial use of the software is free; redistribution is subject to the [LICENSE](LICENSE).
