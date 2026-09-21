## Current: 3.0.0-rc.1 (release candidate)

Released on **21 September 2026** – [download and change log](https://github.com/phprs-cms/cms/releases/tag/v3.0.0-rc.1).

The release candidate is feature-complete for 3.0.0. Unless testing finds a problem, 3.0.0 will be the same code with the version number changed. Keep backups and please report anything that goes wrong in [Issues](https://github.com/phprs-cms/cms/issues).

**New in rc.1** (compared with beta.8):

- **Subscriptions through Stripe** – hosted Checkout and customer portal, a signed webhook (`/platba/stripe`) that turns on and renews reader subscriptions, an idempotent payment log; only subscriptions created by the site itself are accepted. No libraries; keys are stored as secrets and are not part of the site export. See [Payments with Stripe](Payments-with-Stripe).
- **Contextual help** – a button next to every screen title offers the related pages of the manual.
- **Settings → Readers and payments** – its own tab instead of a collapsed section.
- Revenue and Readers screens show the payment state; the GDPR tool lists payments and anonymises them on erasure.

Existing installations update from the administration (**Settings → Backups and updates**); the database is migrated automatically.

## Help wanted for testing

- **Stripe in test mode** – the integration is tested against a local mock of the Stripe API. Reports from sites trying it with Stripe test keys are very welcome.
- **nginx** – the sample configuration `system/nginx.priklad.conf` needs confirmation on real servers.
- **Translations** – the administration and the manual are in Czech, English and German (Slovak administration too); corrections from native speakers help.

## Release history

| Version | Date | Highlights |
| --- | --- | --- |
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

- Screenshots in the manual (localised for each language).
- Passkeys as a full replacement for the password are planned for 3.1 (in 3.0 they are the second sign-in step).

Only the latest release is supported with security fixes – see [Security model](Security-model).
