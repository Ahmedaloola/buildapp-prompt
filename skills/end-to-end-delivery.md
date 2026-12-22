# End-to-End Delivery - beyond design and HTML [shared | detailed | free] [B-K]

A product is delivered when the client can use it, earn from it if that is the model, operate it, recover it, and own it. Each applicable item needs a status and evidence; "connected" is not evidence, a live test is.

## Layers and proof

- Product: approved spec, screen inventory, role and permission matrix, architecture with justified dependencies, environment strategy (dev, preview, production).
- Frontend: real navigation and buttons, responsive every target screen, loading/empty/error/offline states, form validation that preserves input, accessibility, localization and RTL when needed, no placeholder content in production.
- Backend: server-side validation and authorization, business rules enforced off the client, rate limits, duplicate-request protection, background jobs, webhook signature checks and idempotency, structured logs without personal data.
- Data: schema and relationships, constraints and indexes, versioned migrations, seed data, per-record ownership, tenant isolation, public/private storage separation, export, deletion, backup and a tested restore.
- Auth: register, verify, login, logout, recovery, session expiry and revocation, account deletion, admin protection, brute-force limits. Decisive test: another user is refused.
- Services: every external service in `services.md` with owner, plan, limits, cost trigger, secret location, exit path, and official pricing/policy URL checked that day.
- Email: real delivery to an outside inbox, working links, SPF/DKIM/DMARC passing, support replies routed, marketing opt-out.
- Analytics and monitoring: success events received in the report, crash/error alerts delivered, uptime and cost alerts on, consent respected.
- SEO and sharing: titles, descriptions, sitemap, robots, private pages excluded, share previews correct, Search Console verified when public discovery matters.
- Legal and privacy: research the client's country from official sources at build time; privacy, terms, refund, and cookie pages match actual collection; store data-safety and privacy disclosures match SDK behavior; unverified items stay `[TEXT_HERE]`.
- Stores: developer account owned by the client, signing keys backed up by the client, test track or TestFlight build received, review account provided, policy check for payments, ads, age, and user content.
- Operations: runbook in the client's language, rollback rehearsed, backup restore rehearsed, domain and certificate renewal dates, bill alerts, support owner, update path.

## Free path and paid path

Free path: launch and test with free tiers, platform subdomain, test payments, test ads, no card attached where possible. State each free limit and what breaks first. Paid path: simulate or test-mode everything first; real charges only after explicit approval naming the amount, with budget alerts set before spending. Record cost at 100, 1,000, and 10,000 users when usage pricing applies.

## Definition of done

Core journey works live for a fresh test user; money journey works in test mode (and live only if approved); cross-user access is refused; email arrives; analytics event arrives; backup restores; rollback works; every account is client-owned; limitations are written down. Anything not run is NOT_RUN, never silently passed.
