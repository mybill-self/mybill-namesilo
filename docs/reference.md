# NameSilo integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `namesilo`
- Class: `Modules\DomainProviders\Namesilo\NamesiloRegistrar`
- Installed path: `modules/domain_providers/namesilo/NamesiloRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `dns` — manage DNS records
- `pricing` — import TLD pricing

## Settings

- `api_key` (password), required — API Key. NameSilo account → API Manager. Generate a key and, if you limit it by IP, add this server's IP. Test mode uses the NameSilo sandbox, which needs a sandbox key from NameSilo support.
- `payment_id` (text) — Payment profile ID. Optional. A verified credit card profile to charge. Blank pays from your NameSilo account funds.
- `coupon` (text) — Coupon code. Optional. Applied to registrations, transfers and renewals.
- `portfolio` (text) — Portfolio. Optional. New domains go into this NameSilo portfolio.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
