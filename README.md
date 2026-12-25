# NameSilo for MyBill

NameSilo registrar: register, transfer, renew, nameservers, lock, EPP codes, free WHOIS privacy, contacts, DNS and TLD prices, paid from your NameSilo account funds or a verified card.

This is the official NameSilo domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- NameSilo website: https://www.namesilo.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **NameSilo** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the NameSilo credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Payment profile ID | text | No |
| Coupon code | text | No |
| Portfolio | text | No |

- **API Key** — NameSilo account → API Manager. Generate a key and, if you limit it by IP, add this server's IP. Test mode uses the NameSilo sandbox, which needs a sandbox key from NameSilo support.
- **Payment profile ID** — Optional. A verified credit card profile to charge. Blank pays from your NameSilo account funds.
- **Coupon code** — Optional. Applied to registrations, transfers and renewals.
- **Portfolio** — Optional. New domains go into this NameSilo portfolio.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-namesilo/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
