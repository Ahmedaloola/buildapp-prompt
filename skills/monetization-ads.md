# Monetization and Ads - how the client earns [shared | detailed | free] [B-K]

Ask early how the product earns, because it changes architecture, store policy, tax, and legal duties. Models: completely free with cost controls, ads, one-time purchase, subscription, freemium, usage-based, marketplace commission and payouts, physical commerce, donations, enterprise seats. Combine only with a reason.

## Payments and subscriptions

- Platform rules first, verified from official sources on the day: web gateways, Apple in-app purchase, Google Play Billing, physical goods, and marketplace payouts are different regimes with regional exceptions. Never route around store payment policy.
- Complete lifecycle: checkout, server-side verification, signed webhooks, idempotent processing, entitlement grant and sync, renewal, failed payment recovery, upgrade/downgrade, cancellation timing, refund and chargeback, receipts, purchase restore, reconciliation report.
- Test mode proof: success, failure, duplicate webhook, cancellation, refund. Live proof only with explicit approval of a named small amount.
- Record who is merchant of record, who handles tax and invoices, currencies, payout account owner, and dispute owner. Research tax duties from official sources for the client's country; never invent rates.

## Ads

- Ads fit content and free tools with real traffic; they are not a default. Ask placement, frequency, formats (banner, native, interstitial, rewarded), ad-free paid tier, and audience age.
- Publisher account owned by the client; eligibility and policy approval are not guaranteed by adding code. Original useful content, privacy pages, consent where required, ads.txt/app-ads.txt, and invalid-traffic rules are part of the build.
- Placement must not cause accidental clicks, layout shift, or blocked core actions. Test ads in development, graceful no-fill fallback, emergency off switch, revenue reporting access for the owner.
- Verify: test ad renders, consent refusal is respected, core journey still works with ads blocked or unfilled.

## Economics gate

Before building the money layer, show a simple table: revenue source, variable cost per user, platform and gateway fees, free-tier limits, approximate break-even, and what happens when a subscription cancels or an ad account is rejected. If the numbers cannot work, say so before building.
