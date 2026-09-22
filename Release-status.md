## Current: 3.0.0 (stable)

Released on **22 September 2026** – [download and release notes](https://github.com/phprs-cms/cms/releases/tag/v3.0.0).

The first stable release of phpRS 3. Installations on a 3.0.0 beta or release candidate are offered the update in **Settings → Backups and updates**; the database is migrated automatically.

**New since 3.0.0-rc.1:**

- The manual on [phprs.eu](https://phprs.eu/en/docs/) and in this wiki has screenshots, and was checked screen by screen against the administration.
- Article list: filter by language version.
- Media dialog in the editor: search by title, caption or file name.
- Numbers and file sizes follow the language of the administration.
- Ad network code waits for marketing-cookie consent, also with an external consent service.
- Translated access areas in the user form, unified button labels, remaining texts translated.

## Help wanted

- **Stripe** – the integration is tested against a local mock of the Stripe API. Reports from sites using it with real (or test-mode) keys are very welcome.
- **nginx** – the sample configuration `system/nginx.priklad.conf` needs confirmation on real servers.
- **Translations** – corrections from native speakers of English, German and Slovak help.

## Release history

| Version | Date | Highlights |
| --- | --- | --- |
| [3.0.0](https://github.com/phprs-cms/cms/releases/tag/v3.0.0) | 2026-09-22 | Stable release; manual with screenshots, language filter, media search |
| [3.0.0-rc.1](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-rc.1) | 2026-09-21 | Stripe subscriptions, contextual help |
| [3.0.0-beta.8](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.8) | 2026-09-21 | Import from WordPress, site export, complete manual in cs/en/de |
| [3.0.0-beta.7](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.7) | 2026-09-21 | Article template chosen as cards above the title, links in messages, fixes |
| [3.0.0-beta.6](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.6) | 2026-09-21 | Fix for pretty URLs on hosts that map subdomains outside the document root; Revenue screen |
| [3.0.0-beta.5](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.5) | 2026-09-21 | Passkeys as the second sign-in step |
| [3.0.0-beta.4](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.4) | 2026-09-21 | Three built-in templates, shared template CSS |
| [3.0.0-beta.3](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.3) | 2026-09-21 | Administrator password reset by e-mail, removal of obsolete files on update |
| [3.0.0-beta.2](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.2) | 2026-09-21 | Sample magazine, help links, self-deleting installer |
| [3.0.0-beta.1](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-beta.1) | 2026-09-21 | First public beta |

## After 3.0.0

- Passkeys as a full replacement for the password are planned for 3.1 (in 3.0 they are the second sign-in step).

Only the latest release is supported with security fixes – see [Security model](Security-model).
