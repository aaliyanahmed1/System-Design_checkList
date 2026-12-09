# Communications, payments, and commercial operations

Messaging and money flows combine technical state with provider rules and legal obligations. The guidance here is an engineering checklist; consent, tax, and payment compliance requirements depend on jurisdiction and business model and need appropriate specialist review.

## Transactional email

Transactional email delivers information tied to a user action or service relationship, such as a receipt or reset link. It still needs deliverability, privacy, and abuse controls. **Apply and check:** verify sender domains, version templates, avoid putting secrets in subject lines, track bounces and failures, and make retries idempotent so an event does not send many copies.

**Mechanism and example:** A password-reset event creates a message with a one-time link, hands it to an email provider, and later receives delivery or bounce information. Provider acceptance is not proof the recipient read it. Use verified sending domains and authentication records, limit sensitive content in subject and preview text, and track template version. Define retry and duplicate behavior so a temporary provider error does not send many confusing reset emails or leave a user without a recovery path.

## SMS delivery

SMS delivery sends messages through carriers and a provider; a provider accepting a request is not proof the recipient received it. Consent and opt-out obligations vary by message type and region. **Apply and check:** record consent source and purpose, honor withdrawal, handle delivery callbacks and duplicates, respect local time rules where applicable, and provide a fallback when delivery fails.

**Mechanism and example:** An application sends a message request to a gateway, which submits it through carrier networks; callbacks may report queued, sent, delivered, failed, or unknown states. Those states are not interchangeable. Consent must match purpose and jurisdiction, and opt-out status must be checked before sending. Store a message ID and attempt history, deduplicate retries, and test invalid numbers, provider delay, repeated callbacks, and delivery after a user withdraws consent.

## Payment processing

Payment processing moves or authorizes money through a provider. Payment state is asynchronous and may later be reversed, so a successful browser redirect is not sufficient proof of settlement. **Apply and check:** use provider-hosted sensitive-data entry where possible, verify server-side state, use idempotency keys, record exact amount and currency, and reconcile provider records with internal orders.

**Mechanism and example:** A checkout UI can collect payment details through a provider-hosted component while the application creates an order and later learns whether payment succeeded. A browser redirect can be forged or missed, so entitlement should be driven by verified server-side state. Use exact amount and currency, an idempotency key, and a state machine for pending, authorized, captured, failed, and reversed states as applicable. Reconcile provider records daily or on a justified schedule.

## Payment webhooks

Payment webhooks notify an application about provider-side events such as completed payment or refund. Events may repeat or arrive out of order. **Apply and check:** verify the raw payload signature and freshness, store event IDs durably, process effects idempotently, and fetch authoritative provider state when order matters. Test duplicate and delayed events before live use.

**Mechanism and example:** A provider may deliver `payment_succeeded` twice, or `refund_created` before the local system has processed the earlier payment event. Verify the signature over raw bytes, store the event ID, acknowledge only after durable acceptance, and fetch current provider state when event order matters. Local transaction boundaries should prevent double entitlement or refund. Present a sequence diagram for normal, duplicate, delayed, and invalid-signature deliveries.

## Subscriptions and billing

A subscription grants an entitlement over a period, usually based on invoices and renewal state. Billing and access can diverge during grace periods, retries, proration, and cancellation. **Apply and check:** model each state explicitly, define when access begins and ends, use exact currency arithmetic, and test failed renewal, plan change, cancellation, and refund flows.

**Mechanism and example:** A subscription is more than a `paid=true` flag: trial, active, past-due, grace, canceled, and expired states may grant different access. Plan upgrades, downgrades, proration, invoice failure, tax, and cancellation timing. Provider events can arrive late, so reconcile with authoritative invoices. Build a state-transition table with triggers, entitlement effect, customer message, and test case, then test transitions around billing-period and time-zone boundaries.

## Refunds and chargebacks

A refund returns money by provider action; a chargeback is a dispute initiated through the payment network. Both may happen after the original purchase and must affect entitlements and accounting. **Apply and check:** record immutable reversal events, prevent duplicate refunds, reconcile provider status, and define the customer-support and evidence process.

**Mechanism and example:** A partial refund of one item should not necessarily cancel an entire subscription, while a full chargeback may require immediate access review and evidence collection. Keep the original charge immutable and record a separate reversal amount and reason. Provider state may change after initial notification. Test duplicate refund requests, failed provider reversal, partial amounts, and reconciliation so the internal ledger matches the external payment record.

## PCI compliance

PCI DSS is a security standard for environments that store, process, or transmit payment-card data. Scope depends on the exact integration; using hosted payment entry can reduce direct card-data exposure but does not remove every responsibility. **Apply and check:** map card-data flows, keep card data out of application logs and storage, and confirm the applicable requirements with a qualified assessor and the current standard.

**Mechanism and example:** The payment-card data environment includes systems that store, process, or transmit cardholder data and sometimes systems that can affect those systems' security. Using a hosted checkout can reduce direct exposure, but scope depends on integration details and the applicable PCI DSS validation path. Diagram whether card numbers touch the application, logs, analytics, or support tools, and seek a qualified assessment rather than claiming compliance from a framework or provider badge alone.

## Sales tax/VAT

Sales tax and value-added tax rules depend on the product, seller location, customer location, nexus, and exemptions. A fixed global rate is rarely safe. **Apply and check:** record tax jurisdiction and calculation evidence on invoices, version rates or provider responses, handle refunds and exemptions, and obtain qualified tax advice for the markets served.

**Mechanism and example:** A digital product sold across regions may have different tax treatment based on seller nexus, buyer location, customer status, and product category. Tax calculation at checkout must match invoice and refund records later. Store the inputs and versioned result of a qualified tax service or reviewed rule set, not just a percentage. Test exempt customers, cross-border sales, partial refunds, and rate changes; legal interpretation belongs with a qualified adviser.

## Customer data privacy

Customer privacy covers why personal data is collected, who can access it, how long it remains, and how it can be exported or deleted. Payment and messaging providers create additional data copies. **Apply and check:** map each processor and data flow, minimize stored details, enforce access and retention, and test a verified request across primary and provider systems where required.

**Mechanism and example:** A customer record may be copied into CRM, email, SMS, payment, analytics, and backup systems. Each processor needs a purpose, access control, retention period, and deletion or export path. Data minimization reduces both exposure and operational work. A final project can include a data-flow diagram and request lifecycle test using synthetic data, while explicitly distinguishing technical evidence from a legal conclusion about compliance.

## Applied case: subscription renewal and notification

A monthly renewal is attempted by a payment provider. The application learns the outcome from an authenticated webhook, stores the event ID for deduplication, and reconciles the subscription against the provider's authoritative invoice. A successful renewal extends entitlement; a failed payment may begin a documented grace period and trigger a transactional email or SMS only where consent and product rules allow it. A browser redirect is not the source of truth for payment state.

The paper should include a state-transition table for active, past-due, grace, canceled, and expired states, plus exact currency and time-zone rules. Test duplicate and out-of-order webhooks, partial refunds, provider outage, failed message delivery, and a customer's withdrawal of SMS consent. Keep card details outside the application wherever possible and assess the real payment-data scope under the current [PCI DSS materials](https://www.pcisecuritystandards.org/document_library/). This is a technical design example, not a substitute for legal, tax, or PCI assessment.

## Further reading

- [PCI Security Standards Council document library](https://www.pcisecuritystandards.org/document_library/) for current PCI DSS materials.
- [OWASP Webhook Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Webhook_Security_Cheat_Sheet.html) for signature, replay, and idempotency controls.
- [Twilio Messaging Policy](https://www.twilio.com/en-us/legal/messaging-policy) for an example provider's consent rules.
- [EU GDPR text](https://eur-lex.europa.eu/eli/reg/2016/679) for applicable personal-data obligations.
