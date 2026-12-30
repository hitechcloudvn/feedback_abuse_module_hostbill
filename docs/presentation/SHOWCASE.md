<p align="center"><img src="images/banner-en.png" alt="Feedback and Abuse Reports for HostBill"></p>

# Feedback and Abuse Reports for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

One HostBill module for customer feedback and phishing, malware, spam or network abuse reports.

Download: [PowerPoint](feedback_abuse_module_hostbill-en.pptx) · [PDF](feedback_abuse_module_hostbill-en.pdf)

## Abuse mail without a queue

| Before | With this project |
| --- | --- |
| Reports arrive without a URL or a contact | The form asks for the fields staff need |
| Nobody knows who is handling a report | Reports, notes and changes are kept in HostBill |
| The sender never hears what happened | A public ID shows the current status |

## What the module does

<img src="images/features-en.png" alt="Seven report types; Attachments; Embed anywhere; Rate limit; Staff notice; Two languages">

## Life of a report

<img src="images/flow-en.png" alt="Submit → Check → Handle → Close">

## Main folders

| Part | What it does |
| --- | --- |
| admin/, user/ | Screens for staff and the public form |
| widgets/ | Client-area widget and iframe template |
| api/ | Submit, status and list of types |
| lib/ | Submission, file store, tokens, rate limiter |
| cron/ | Daily clean-up and auto-close |
| install.sql | Six tables, safe to run again |

## Set it up

1. Copy the module to includes/modules/Other/
2. Install it in Settings, Modules
3. Set the notice address, the HMAC secret and the storage path
4. Place the feedback form widget in the client portal

```bash
cp -r feedback_abuse_module_hostbill \
  <hostbill>/includes/modules/Other/feedback_abuse

# install it: HostBill Admin, Settings, Modules

curl https://<hostbill>/api/feedback_abuse/types

curl -X POST https://<hostbill>/api/feedback_abuse/submit \
  -H "X-Embed-Token: <token_id>.<hmac>" \
  -H "X-Embed-Origin: widget.example.com" \
  -F type=phishing -F full_name="..." -F email="..."
```

## Before you publish the form

- **Keep files outside the web root.** The .htaccess guard does nothing on nginx
- **No malware scan.** Files are limited by type, not scanned for viruses
- **Redistribution needs a contract.** Internal use is MIT, reselling needs a separate agreement

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](feedback_abuse_module_hostbill-en.pdf)
