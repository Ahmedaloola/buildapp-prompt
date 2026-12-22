# Services Wiring - accounts, keys, and handoffs [shared | detailed | free] [B-K]

Services are chosen per spec, never by habit. Typical families: hosting and deployment (Netlify, Vercel, Cloudflare, Firebase Hosting), database and auth (Supabase, Firebase, Cloudflare D1), storage (Supabase Storage, Firebase Storage, Cloudflare R2), email providers, payment gateways, ad networks, analytics, error monitoring, domain registrar and DNS.

## Ownership and secrets

- Every production account is created by and owned by the client or their organization. The AI guides click-by-click and works with invited, revocable access where possible.
- Secrets are entered by the client into the service dashboard or secret store. Never ask for passwords, API secrets, or service-role keys in chat, and never commit them. Public client keys are labeled public; anything that bypasses access rules stays server-side.
- Separate preview and production credentials, data, and webhooks. Production changes and deploys need client approval.

## Wiring checklist per service

For each service record in `services.md`: purpose, owner, plan and limits checked that day from the official pricing page, free path, paid trigger, environment variable names, redirect and webhook URLs, DNS records touched, data stored, backup and export path, exit plan, and the live test that proves it.

- Database/auth: schema and migrations applied, row-level or equivalent access rules on every client-reachable table, auth redirect URLs for preview and production, email templates, two-user isolation test.
- Hosting: build command, publish directory, routing redirects, environment variables, preview deploys, production deploy approval, rollback to previous release.
- Domain/DNS: inventory existing records first, especially email MX/SPF/DKIM/DMARC; never replace nameservers blindly. Prove apex, www, HTTPS, and email still work after changes.
- Payments/ads/analytics: test mode first, webhook endpoint reachable and signature-verified, consent behavior, owner access to reports and payouts.
- Stores: developer account, signing assets backed up by the client, privacy and data-safety disclosures, test track delivery.

## Human-action blocks

When a step needs the client's identity, payment method, legal acceptance, or store review, stop and emit one clear block: service, exact page, what to click, what value to copy where (never into chat if secret), and what proof to show afterward. One block at a time for non-programmers.
