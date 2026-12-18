<div align="center">

# 🔑 Umbraco License Validator

**Is this Umbraco license key valid for that domain? Find out in five seconds, right in your browser.**

[![Deploy](https://github.com/NicoM77/UmbracoLicenseValidator/actions/workflows/deploy.yml/badge.svg)](https://github.com/NicoM77/UmbracoLicenseValidator/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178c6?logo=typescript&logoColor=white)
![No backend](https://img.shields.io/badge/backend-none-2bc37c)
![Umbraco UI](https://img.shields.io/badge/Umbraco%20UI-2.3-3544b1)

### [→ Open the validator](https://nicom77.github.io/UmbracoLicenseValidator/)

<img src="docs/screenshot.jpg" alt="The validator: product picker, license key and domain fields, and a result card" width="640">

</div>

---

## ✨ Why

You have a key for Umbraco Forms, Commerce, Deploy, Engage, UI Builder or Workflow
and want to know whether it covers a site, *before* you deploy and find out from a
warning in the backoffice. Umbraco runs a public licensing service for exactly that
question, but no page to ask it from. This is that page.

## 🚀 How to use it

1. **Pick the product** the key was issued for.
2. **Paste the key.**
3. **Enter the domain.** A full URL is fine: the scheme, port and path are stripped,
   and the page shows you the hostname it will check.
4. Hit **Check license** (or <kbd>Enter</kbd>, or <kbd>Ctrl</kbd>+<kbd>Enter</kbd> in the key field).

You get a plain-language verdict:

| Result | Meaning |
| --- | --- |
| ✅ **License is valid** | The key covers this product on this domain. Expiry, tier, licensed domains and features are listed below it. |
| ⛔ **Domain is not covered** | A genuine key, but for other domains. |
| ⌛ **License has expired** | The term has run out. Renew it with Umbraco. |
| ❓ **Key not recognised** | No license of this product under that key. The domain was not checked at all. |
| 🔒 **License is blocked** | The key exists but was blocked, usually over billing. |

## 🔐 Your key stays between you and Umbraco

- The page posts **directly from your browser** to
  `https://license-validation.umbraco.com/api/ValidateLicense`, Umbraco's own service,
  the same one your Umbraco site calls.
- **No backend.** Nothing is logged, stored, or put in a URL.
- **No CDN, no trackers.** Script, styles, the Umbraco UI Library and the Lato fonts are
  bundled at build time and served from this origin.
- **Enforced, not promised.** A `Content-Security-Policy` allows exactly one external
  host under `connect-src`, so the browser blocks a request anywhere else.

## 🧪 What we learned about the endpoint

Umbraco mentions this endpoint only in passing, as a way to validate licenses on
servers without outbound internet access. There is no published schema, status list
or product list. Everything below was established by probing the live service.

<details>
<summary><b>Supported products</b></summary>

An unknown product answers `InvalidUnrecognizedProductId`, a known one answers
`InvalidUnrecognizedLicenseKey`. These seven ids pass that test; around fifty other
plausible ids do not.

| ProductId | Product |
| --- | --- |
| `Umbraco.Forms` | Umbraco Forms |
| `Umbraco.Commerce` | Umbraco Commerce |
| `Umbraco.Deploy` | Umbraco Deploy |
| `Umbraco.Deploy.OnPrem` | Umbraco Deploy, on-premise |
| `Umbraco.Engage` | Umbraco Engage |
| `Umbraco.UIBuilder` | Umbraco UI Builder |
| `Umbraco.Workflow` | Umbraco Workflow |

Ids match case-insensitively, but the `Umbraco.` prefix is required: a bare `Forms`
is rejected. **Umbraco Cloud is not covered**: its licensing runs on an environment
id, not on a key and domain.

</details>

<details>
<summary><b>Behaviour worth knowing</b></summary>

- **Every outcome is HTTP 200.** The verdict lives in the `result` field. Branching on
  the status code will tell you a rejected key was accepted.
- **Product first, then key, then domain.** `InvalidUnrecognizedLicenseKey` says nothing
  about your domain, because it was never examined.
- **`result` is an open string.** Umbraco has shipped values its own client did not know,
  so an unknown value is shown verbatim instead of being forced into a familiar case.
- **`failureReason` quotes your key back.** It is rendered as text, never as markup, and
  the raw-response panel warns you before you share a screenshot.
- **A licensed domain covers more than itself** (`localhost`, subdomains, local dev
  variants), but the rules differ per product and Umbraco's own pages disagree on the
  details. Check the licensing page for your product.

</details>

## 🛠️ Run it locally

Requires Node.js 18 or newer.

```bash
npm install
npm run build
npm run serve     # → http://localhost:3000
```

ES modules need a real origin, so opening `index.html` from disk will not work.
`npm run watch` rebuilds the script on change.

## 🧩 How it is built

Plain TypeScript, no framework. [esbuild](https://esbuild.github.io/) bundles the app
with the [Umbraco UI Library](https://uui.umbraco.com/) web components it uses, plus the
Umbraco design tokens and Lato fonts. `tsc` typechecks and emits nothing.

Components are imported one by one instead of through the `@umbraco-ui/uui` barrel,
which would bundle all eighty of them: about 100 KB instead of 360 KB.

| File | Role |
| --- | --- |
| [`index.html`](index.html) | The page and the form |
| [`src/main.ts`](src/main.ts) | Wiring and rendering |
| [`src/api.ts`](src/api.ts) | The call to Umbraco |
| [`src/verdict.ts`](src/verdict.ts) | Turning a status into a readable verdict |
| [`src/products.ts`](src/products.ts) | The product catalogue |
| [`src/domain.ts`](src/domain.ts) | Reducing input to a bare hostname |
| [`src/components.ts`](src/components.ts) | The UI Library elements to bundle |
| [`src/styles.css`](src/styles.css) | Layout, on top of the UUI design tokens |

Every push to `main` is built by GitHub Actions and published to GitHub Pages, so the
repository holds source only.

## 🤝 Contributing

Found a product id that works but is missing, or a `result` value the page does not
know? Open an issue or a pull request, ideally with the (redacted) raw response.

## 📄 Licence

MIT, see [LICENSE](LICENSE).

Not affiliated with or endorsed by Umbraco HQ. "Umbraco" is a trademark of Umbraco A/S.
