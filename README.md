# RHP Press

**WordPress, rebuilt as a Rust program. No PHP on the server.**

RHP Press is the content management system behind [RHP Guard](https://github.com/rhpguard/rhpguard). Your WordPress site — content, media, URLs, look, SEO — runs as a single compiled Rust program. There is no PHP interpreter, no Zend Engine and no virtual machine on the server, so an uploaded `.php` file has nothing to run it, and flaws in PHP itself (such as CVE-2026-109618/109619) have nothing to hit.

It comes with its own lightweight dashboard, written from scratch in Rust: every save is a version you can restore with one click, and the Live Guard watches every change.

Created by **Sebastian Markowski** ([@seboszka](https://github.com/seboszka)).

This repository is a product card. The source code is not public at this time.

## Measured, not promised

The same business site (WordPress + Divi), the same server, each version limited to 2 CPU cores — 5 Dec 2026:

| | WordPress (PHP 8.5) | RHP Press |
|---|---|---|
| Preparing one page | about 250 ms | under 1 ms |
| 64 visitors at once: pages per second | 2.9 | 63,600 |
| 64 visitors at once: 99% of answers within | 9.1 s | 2 ms |
| Pages identical to the original | — | 179 of 180, byte for byte |

Measured on the server without network and HTTPS. Full log: [STATUS.md](https://github.com/rhpguard/rhpguard/blob/main/STATUS.md).

## What's inside

| Module | Status |
|---|---|
| WordPress 7.1 with plugins, compiled to Rust — the same wp-admin and block editor | works |
| New RHP Press dashboard: posts, pages, media, menus, settings, users | works |
| Version history with one-click restore, trash, scheduled posts, password-protected pages | works |
| Media library with JPEG, PNG and WebP thumbnails byte-identical to WordPress; upload quarantine | works |
| SEO: titles, descriptions, canonical, noindex, sitemap — read from Yoast, SEOPress or Rank Math | works |
| Contact forms (Contact Form 7 compatible) with spam protection and mail delivery | works |
| Comments with moderation, redirects (301/302/410), privacy tools (GDPR export and erase) | works |
| Live Guard: event log, e-mail alerts and an "Undo" button | works |
| Mandatory two-factor login for administrators (TOTP + backup codes) | works |
| Daily backups with checksums, restore in the dashboard, WordPress export (WXR) | works |
| Built-in modules: Google Analytics, site verification (Google, Bing, Yandex, Pinterest) | works |
| Divi pages: native rendering and a block editor in the dashboard | works |
| Page cache: visitor pages ready before the request, about 0.4 ms | works |
| Full cut-over from WordPress, with the Guard watching the old tables | works |
| Catalogue of verified plugins | on the way |
| AI site designer (optional) | on the way |

## Why Rust

- **Nothing to inject into.** The program does not rewrite its own code. New plugins and updates go through a scan and a rebuild on our side, never straight onto the server.
- **Limits on every request.** Time and memory are counted per request; one malicious request cannot take the whole server down.
- **Parity you can check.** Every URL is compared with the original WordPress on PHP before the switch.

## Links

- Product page: [rhpguard.io/rhp-press](https://rhpguard.io/rhp-press)
- PHP in Rust — the engine: [rhpguard.io/php-in-rust](https://rhpguard.io/php-in-rust) · [three approaches compared](https://rhpguard.io/blog/php-in-rust-three-approaches)
- Demo: [rhpguard.io/demo](https://rhpguard.io/demo) · Pricing: [rhpguard.io/pricing](https://rhpguard.io/pricing)
- Audit, migration and security: [rhpguard/rhpguard](https://github.com/rhpguard/rhpguard)
- FAQ: [FAQ.md](FAQ.md) · Report a vulnerability: [SECURITY.md](https://github.com/rhpguard/rhpguard/blob/main/SECURITY.md)

Contact: **help@rhpguard.io**

## License

RHP Press software is the property of ATRUOS sp. z o.o. All rights reserved. See [LICENSE](LICENSE).
