# Communications, payments, and commercial operations

Messaging and money flows combine technical state with provider rules and legal obligations. The guidance here is an engineering checklist; consent, tax, and payment compliance requirements depend on jurisdiction and business model and need appropriate specialist review.

## Transactional email

Transactional email delivers information tied to a user action or service relationship, such as a receipt or reset link. It still needs deliverability, privacy, and abuse controls. **Apply and check:** verify sender domains, version templates, avoid putting secrets in subject lines, track bounces and failures, and make retries idempotent so an event does not send many copies.

## SMS delivery

SMS delivery sends messages through carriers and a provider; a provider accepting a request is not proof the recipient received it. Consent and opt-out obligations vary by message type and region. **Apply and check:** record consent source and purpose, honor withdrawal, handle delivery callbacks and duplicates, respect local time rules where applicable, and provide a fallback when delivery fails.

## Payment processing

Payment processing moves or authorizes money through a provider. Payment state is asynchronous and may later be reversed, so a successful browser redirect is not sufficient proof of settlement. **Apply and check:** use provider-hosted sensitive-data entry where possible, verify server-side state, use idempotency keys, record exact amount and currency, and reconcile provider records with internal orders.

## Payment webhooks

Payment webhooks notify an application about provider-side events such as completed payment or refund. Events may repeat or arrive out of order. **Apply and check:** verify the raw payload signature and freshness, store event IDs durably, process effects idempotently, and fetch authoritative provider state when order matters. Test duplicate and delayed events before live use.

## Subscriptions and billing

A subscription grants an entitlement over a period, usually based on invoices and renewal state. Billing and access can diverge during grace periods, retries, proration, and cancellation. **Apply and check:** model each state explicitly, define when access begins and ends, use exact currency arithmetic, and test failed renewal, plan change, cancellation, and refund flows.

## Refunds and chargebacks

A refund returns money by provider action; a chargeback is a dispute initiated through the payment network. Both may happen after the original purchase and must affect entitlements and accounting. **Apply and check:** record immutable reversal events, prevent duplicate refunds, reconcile provider status, and define the customer-support and evidence process.

## PCI compliance

PCI DSS is a security standard for environments that store, process, or transmit payment-card data. Scope depends on the exact integration; using hosted payment entry can reduce direct card-data exposure but does not remove every responsibility. **Apply and check:** map card-data flows, keep card data out of application logs and storage, and confirm the applicable requirements with a qualified assessor and the current standard.

## Sales tax/VAT

Sales tax and value-added tax rules depend on the product, seller location, customer location, nexus, and exemptions. A fixed global rate is rarely safe. **Apply and check:** record tax jurisdiction and calculation evidence on invoices, version rates or provider responses, handle refunds and exemptions, and obtain qualified tax advice for the markets served.

## Customer data privacy

Customer privacy covers why personal data is collected, who can access it, how long it remains, and how it can be exported or deleted. Payment and messaging providers create additional data copies. **Apply and check:** map each processor and data flow, minimize stored details, enforce access and retention, and test a verified request across primary and provider systems where required.

## Further reading

- [PCI Security Standards Council document library](https://www.pcisecuritystandards.org/document_library/) for current PCI DSS materials.
- [OWASP Webhook Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Webhook_Security_Cheat_Sheet.html) for signature, replay, and idempotency controls.
- [Twilio Messaging Policy](https://www.twilio.com/en-us/legal/messaging-policy) for an example provider's consent rules.
- [EU GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679) for applicable personal-data obligations.
