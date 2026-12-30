<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Feedback and Abuse Reports for HostBill: One HostBill module for customer feedback and phishing, malware, spam or network abuse reports"></p>

# Feedback and Abuse Reports for HostBill

**English** · [Tiếng Việt](README.vi.md)

Hosting companies receive abuse reports by email, chat and phone. This module gives them one form with seven report types, in the client area or embedded on another website, and one list in HostBill where staff work through the reports. Each report gets a public ID that the sender can use to look up its status.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/feedback_abuse_module_hostbill-en.pptx), [PDF](docs/presentation/feedback_abuse_module_hostbill-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the module does: Seven report types; Attachments; Embed anywhere; Rate limit; Staff notice; Two languages"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Submit → Check → Handle → Close"></p>

## Report types

| Type | Form |
| --- | --- |
| `feedback` | General feedback |
| `phishing` | Phishing |
| `malware` | Malware |
| `botnet` | Botnet or C2 server |
| `spam` | Spam |
| `domain_abuse` | Domain abuse |
| `network_abuse` | Network abuse, for anything else |

Every form has the same seven fields: full name, phone (optional), email, URL or domain, report type, report text and attachments (optional, several files).

## What ships

```text
feedback_abuse/
├── class.feedback_abuse.php            main module class
├── install.sql                         6 tables
├── admin/                              controller and templates for staff
├── user/                               public form controller and template
├── widgets/, widget_templates/         client-area widget and iframe form
├── orm/                                report, attachment, note, rate, token, audit
├── lib/                                submission, file store, embed tokens, rate limiter
├── api/                                routes and route cache
├── cron/                               daily clean-up
└── event/                              observer event methods
```

## Install

1. Copy the folder into `includes/modules/Other/feedback_abuse/`.
2. HostBill Admin → **Settings → Modules → Feedback & Abuse Reports** → **Install**.
3. Set:
   - **Notify admin email**, comma-separated recipients for new reports.
   - **Embed HMAC secret**, long random string, used for 3rd-party embeds.
   - **Storage path**, absolute path on disk; created if missing.
4. Place the **Widget_feedback_form** widget on the desired client pages
   (Admin → Settings → Client Portal → Widgets).

> The `install.sql` is idempotent (`CREATE TABLE IF NOT EXISTS`). Re-running
> the install is safe.

## Embedding on a 3rd-party site

1. In HostBill admin: **Extras → Feedback & Abuse → Embed Tokens → Issue**.
2. Provide the 3rd-party origin (e.g. `widget.example.com`) and a label.
3. Save the **secret** (shown exactly once).
4. Drop this iframe into the 3rd-party page:

```html
<iframe src="https://your-hostbill.example.com/?cmd=feedback_abuse_form&embed=1&token=<TOKEN_ID>.<HMAC>&origin=widget.example.com"
        style="width:100%; border:0;" scrolling="no"></iframe>
```

Where `<HMAC>` is computed as
```
hmac-sha256(METHOD + "\n" + PATH + "\n" + BODY, EMBED_HMAC_SECRET + ":" + TOKEN_SECRET)
```
Reference PHP implementation lives in
`lib/class.embed_token.php::computeHmac()`.  A reference JS client is
included in the embed template (the iframe is self-contained, the
3rd-party site does not need to call the API directly).

The form auto-resizes the iframe via `postMessage`.

## Public API

`POST /api/feedback_abuse/submit`

```http
POST /api/feedback_abuse/submit HTTP/1.1
Content-Type: multipart/form-data; boundary=…
X-Embed-Token: <token_id>.<hmac>
X-Embed-Origin: widget.example.com

--…
Content-Disposition: form-data; name="type"

phishing
--…
Content-Disposition: form-data; name="full_name"

Nguyen Van A
…
```

Returns:
```json
{ "ok": true, "public_id": "ABCDEFGHJKLMNPQRSTUVW234", "id": 42, "message": "report_submitted" }
```

| Endpoint | Method | Description |
|---|---|---|
| `/api/feedback_abuse/submit`         | POST | Submit a new report (multipart) |
| `/api/feedback_abuse/status/{id}`    | GET  | Look up status by public_id |
| `/api/feedback_abuse/types`          | GET  | List enabled report types |
| `/api/feedback_abuse/{any}`          | OPTIONS | CORS preflight for embedded forms |

HostBill User API route metadata is cached in `api/feedback_abuse_apiroutes.json`.
The PHP route class also carries `@route` docblocks so the cache can be regenerated in `DEV_ENV`.

## Security

See [SECURITY.md](SECURITY.md). Highlights:

- All inputs are validated; HTML / SQL / LDAP injection are mitigated
  (prepared statements + escape on render).
- Uploads are content-addressed (sha256) and extension-allowlisted.
- File storage is `.htaccess`-protected (`Require all denied`).
- Rate-limit is per-IP per-hour (default 10, configurable).
- CSRF tokens are issued per session.
- Embed tokens are HMAC-signed with a parent secret; revocation is
  immediate via the admin UI.
- The 3rd-party form posts to the same HostBill origin via the
  embedded iframe; cross-origin access is gated by the HMAC.

## Cron

Runs daily (HostBill auto-dispatches). Operations:

1. Trim rate-limit cache older than 24 h.
2. Purge attachment files orphaned by report deletion.
3. Auto-close `new` reports older than `auto_close_after_days` (default 30).
4. Mark expired embed tokens as revoked (audit visibility).

## Localization

Two built-in languages: **English** + **Vietnamese**.
Embed visitor language is auto-detected from `Accept-Language`.
The widget can be force-set via the `language_default` config.

## Changelog

| Version | Date | Change |
|---|---|---|
| 1.0.2 | 2026-06-11 | Fixed admin report-list/CSV filters on PHP 8 by avoiding old Illuminate local-scope `count(null)` behavior. Fixed client-area controller class naming for HostBill loader compatibility. |
| 1.0.1 | 2026-06-11 | Fixed HostBill User API route visibility by replacing malformed route cache metadata and adding `@route` docblocks. Hardened `getLang()` access to avoid stale-deploy fatals. |
| 1.0.0 | 2026-06-11 | Initial release. 7 report types, embed widget, JSON API, admin dashboard, audit log. |

## License

Dual licence, see [LICENSE](LICENSE): MIT for internal use by the licensee, and a separate commercial agreement for redistribution, sub-licensing or inclusion in a resold HostBill product. Contact: sales@photuesoftware.com. Third-party notices are in [NOTICE](NOTICE).

## Project documents

[License](LICENSE) · [Notices](NOTICE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
