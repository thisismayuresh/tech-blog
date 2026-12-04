---
title: "The Engineering of Instant Money: Inside UPI, NEFT, RTGS and the World's Real-Time Payment Rails"
date: 2026-12-02
cover: data:image/png;base64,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
description: "A systems-engineering deep dive into UPI, India's payment stack, the mechanics of clearing and settlement, API design, transaction limits, security, and real-time payment infrastructures around the world."
tags: payments, upi, neft, rtgs, imps, fintech, system-design, distributed-systems, banking, iso-20022, architecture
---

# The Engineering of Instant Money

*A systems-engineering deep dive into UPI, NEFT, RTGS, IMPS, payment APIs, settlement architecture, transaction limits, and real-time payment systems around the world.*

> A payment is not a button. It is a distributed protocol that asks several independently operated institutions to agree on one financially consequential fact: **value has moved from one account to another**.

When somebody scans a QR code at a tea stall and taps **Pay**, the phone is only the visible edge of a much larger machine. A payment application, one or more sponsor/payment-service-provider banks, an interbank switch, the payer's bank, the recipient's bank, core-banking ledgers, fraud controls, clearing processes, settlement accounts at the central bank, reconciliation systems, and dispute workflows may all be involved.

The interesting engineering problem is not merely moving a few bytes across a network. It is doing so while preserving money, preventing duplicate debits, surviving timeouts, authenticating the customer, routing to the correct institution, handling partial failures, and eventually reconciling every participant's books.

This article starts with UPI because it is one of the world's most visible high-volume account-to-account payment systems. It then zooms out to India's wider payment stack and compares UPI with instant-payment infrastructures in Brazil, the United States, Europe, the United Kingdom, Singapore, Australia, Thailand, and Mexico.

**Research cut-off:** 2 December 2026. Limits, circulars, and product features are time-sensitive. They are presented with their source and scope; a bank or payment app can impose a lower operational limit than the network-wide ceiling.

---

## 0. The most important distinction: a payment experience is not the same thing as settlement

Before discussing UPI APIs or QR codes, separate five concepts that are frequently collapsed into one word—*payment*.

| Layer | What it answers | Example |
|---|---|---|
| Customer experience | What does the customer tap, scan, or approve? | BHIM, a bank app, a third-party UPI app, a merchant checkout |
| Addressing / alias | How is the recipient identified? | `name@bank`, a mobile number, a PayID, a Pix key |
| Scheme / rules | What message formats, participant roles, and business rules apply? | UPI, SEPA Instant Credit Transfer, Pix rules |
| Clearing / switching | How are payment instructions routed, validated, and netted or exchanged? | NPCI's UPI switch; a real-time payment switch |
| Settlement | When and where do institutions' obligations become final? | RBI RTGS accounts, a central-bank settlement account, or a prefunded scheme ledger |

A sixth concept, **the bank ledger**, records the customer's deposit balance. It is normally the bank's core-banking system (CBS) or a connected account ledger—not the QR code and not the UPI app—that is authoritative for the deposit account.

A customer may see a successful payment and the recipient may see funds available before the banks' interbank obligations are finally settled with each other. That is possible because customer posting and interbank settlement are different events. This distinction is essential to understanding UPI.

### 0.1 Vocabulary for payment-system engineers

- **Payment rail:** The infrastructure through which payment instructions travel and are processed.
- **Scheme:** The rulebook defining participation, message semantics, responsibilities, exceptions, and service levels.
- **Switch:** A routing and transaction-processing component that receives instructions from participants and sends them to the appropriate participant.
- **PSP (Payment Service Provider):** A bank or authorised payment institution that provides payment services or connectivity. In UPI, the term is used in a specific ecosystem context.
- **TPAP (Third-Party Application Provider):** A UPI app provider that participates through a sponsor PSP bank. The app is not itself the bank holding the customer's deposit.
- **Issuer / remitter bank:** The payer's bank, which debits the payer's account.
- **Beneficiary bank:** The recipient's bank, which credits the recipient's account.
- **Acquirer:** The institution that enables a merchant to accept a payment and connects the merchant to the payment system.
- **Clearing:** The exchange, validation, calculation, and preparation of payment obligations between institutions.
- **Settlement:** The discharge of those obligations by transferring settlement assets, typically central-bank money between bank settlement accounts.
- **Gross settlement:** Each payment is settled individually, without netting it against other payments.
- **Net settlement:** Many payments are offset against one another and only each participant's net debit or credit is settled.
- **Finality:** The point at which a transfer is legally and operationally final under the applicable system rules.
- **Alias / proxy:** A human-friendly identifier that resolves to an account or payment address. A UPI ID is an example.
- **A2A:** Account-to-account payment.
- **P2P / P2M:** Person-to-person and person-to-merchant payment.
- **AFA / SCA:** Additional-factor or strong customer authentication; the precise regulatory meaning varies by jurisdiction.

One more nuance: **RTGS is both a type of settlement model and the name of India's specific RBI-operated system.** A system can offer an instant customer experience without performing gross central-bank settlement for every individual transaction.

---

# Part I — India's payment stack

## 1. UPI in one paragraph

The Unified Payments Interface (UPI) is an interoperable, real-time retail payment system developed and operated by the National Payments Corporation of India (NPCI). It allows customers of participating institutions to send and receive money using a UPI ID, account-linked identifier, mobile application, QR code, or other supported initiation method. It supports both person-to-person (P2P) and person-to-merchant (P2M) use cases.

UPI was launched in 2016 and is operated by NPCI, a regulated payment-system operator under the RBI framework. It builds on capabilities and experience from India's earlier immediate-payment infrastructure, including IMPS, but **UPI and IMPS are not the same product or protocol**. UPI adds a common interface, addressing, app interoperability, QR and intent flows, merchant functionality, and a broader scheme layer.

The RBI's 2026 Payment System Report describes UPI as India's most widely used fast-payment system. For calendar year 2025, it records 22,828 crore UPI transactions worth about ₹300 lakh crore, with an average ticket size of ₹1,313. NPCI's October 2026 statistics page reports approximately **25.467 billion transactions worth ₹31.53 lakh crore in that month**, across 758 live banks. Dividing the monthly volume by the seconds in October gives a rough monthly mean of about **9,500 transactions per second**. That arithmetic is not a published peak TPS figure and should not be mistaken for the busiest second or the design capacity of NPCI's switch.

Sources: [RBI Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813) · [NPCI UPI product statistics](https://www.npci.org.in/product/upi/product-statistics?financialYear=2026-27) · [PIB on UPI adoption and FY 2025–26 usage](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2286608&lang=2&reg=48)

## 2. Who are the participants in a UPI transaction?

A useful first approximation is that there are two customer-facing sides and a network in the middle. In reality, the roles can overlap—for example, a bank may be a PSP and an issuer bank, or a bank may provide connectivity for a third-party app.

| Participant | Responsibility |
|---|---|
| **Payer** | Person or organisation initiating the payment |
| **Payer UPI app** | Captures recipient, amount, context, and customer approval |
| **TPAP** | Provides a third-party UPI application under the scheme's sponsor-bank arrangement |
| **Payer PSP bank** | Provides regulated PSP connectivity for the app and participates in UPI |
| **Remitter / issuer bank** | Authenticates the payer's account instruction and posts the debit |
| **NPCI UPI switch** | Routes and processes messages between participating members under UPI rules |
| **Beneficiary / payee bank** | Receives the payment instruction and posts the credit to the recipient's account |
| **Payee PSP / app** | May provide recipient-facing UPI services, depending on the flow |
| **Acquirer bank** | Onboards and supports the merchant's acceptance setup |
| **Payment aggregator / gateway** | May provide merchant integration, checkout, routing, and reconciliation services under its regulated/contractual model |
| **Merchant** | Supplies goods or services and reconciles payment receipts against orders |
| **RBI** | Regulator and operator of relevant settlement infrastructure; UPI participant settlement is ultimately posted through RBI settlement accounts according to NPCI's settlement process |

### 2.1 NPCI is not the payer's bank

NPCI operates the UPI network and performs the scheme's switching, clearing, and settlement-agency functions. It does not ordinarily hold the consumer's UPI deposit balance. The payer's bank holds the account and is responsible for applying the debit to the customer's account; the beneficiary's bank applies the recipient credit.

The app is also not necessarily the bank. A third-party app can initiate a UPI payment by participating through a PSP bank. NPCI's FAQ explains that TPAPs are onboarded through a PSP bank, while a merchant typically enters the ecosystem through an acquiring bank.

Sources: [NPCI UPI FAQ](https://www.npci.org.in/what-we-do/upi/faqs) · [RBI Payment Systems Booklet](https://rbi.org.in/SCRIPTS/PublicationsView.aspx?id=20315)

## 3. A UPI ID is an address—not an account balance

A UPI ID, also called a Virtual Payment Address (VPA), is an address used to identify a payment destination. A typical example looks like:

```text
alex@bank
shopname@merchant
```

The suffix is a handle associated with a PSP or participant namespace. The VPA is mapped through UPI's addressing and participant infrastructure to the relevant PSP/bank and the account destination.

Think of the VPA as similar to an email address or DNS name in one narrow sense: it gives the payer a stable, human-friendly name to use instead of typing the recipient's complete bank account number and IFSC every time. It is **not** a wallet, a stored-value balance, a cryptographic public key, or proof that the named person is trustworthy.

### 3.1 A conceptual resolution path

The following is a logical view of recipient resolution. Exact message routing, directory ownership, and internal mapping structures are governed by NPCI's member specifications and are not all publicly exposed as an open API.

```mermaid
flowchart LR
    A[Customer enters recipient@handle] --> B[UPI app / PSP]
    B --> C[Validate-address request]
    C --> D[NPCI UPI network]
    D --> E[Resolve handle and route to payee PSP / bank]
    E --> F[Beneficiary bank validates destination]
    F --> G[Beneficiary display details returned]
    G --> H[App shows recipient information for payer review]
```

The payer should inspect the displayed beneficiary name before approving the transaction. The recipient's displayed name is a confirmation aid—not a fraud guarantee. A social engineer can still persuade a victim to pay a fraudster's correctly registered account.

### 3.2 Why aliases are valuable

Aliases make interbank transfers usable without teaching every consumer account-number formats, branch codes, and bank directories. A good alias directory must solve several hard problems:

- **Uniqueness:** Prevent two active destinations from ambiguously claiming the same address.
- **Ownership and verification:** Bind an alias to an eligible account under participant rules.
- **Lifecycle:** Handle account closure, mobile-number reassignment, customer changes, and deregistration.
- **Availability:** Make lookups fast enough that an address check does not dominate payment latency.
- **Privacy:** Expose only the data necessary to help the payer identify the payee.
- **Abuse controls:** Prevent arbitrary account enumeration and mass probing.

The addressing layer is not just a convenience feature. It is a high-value security and privacy boundary.

## 4. How UPI works: a P2P payment from tap to confirmation

Consider a customer sending ₹500 to a friend using a UPI ID.

### 4.1 End-to-end logical flow

```mermaid
sequenceDiagram
    autonumber
    actor P as Payer
    participant APP as UPI App / TPAP
    participant PSP as Payer PSP Bank
    participant NPCI as NPCI UPI Switch
    participant REM as Remitter / Issuer Bank
    participant BEN as Beneficiary Bank
    actor R as Recipient

    P->>APP: Enter VPA and ₹500
    APP->>PSP: Resolve / validate address
    PSP->>NPCI: Validate-address request
    NPCI->>BEN: Route destination validation
    BEN-->>NPCI: Destination validation result
    NPCI-->>PSP: Payee details / validation result
    PSP-->>APP: Show recipient name
    P->>APP: Confirm amount and approve
    APP->>PSP: Initiate payment request
    PSP->>NPCI: RequestPay (scheme message)
    NPCI->>REM: Route debit request
    REM->>REM: Validate account, limits, risk and UPI authentication
    REM->>REM: Debit payer account in bank ledger
    REM-->>NPCI: Debit result
    NPCI->>BEN: Route credit instruction
    BEN->>BEN: Validate and credit recipient account
    BEN-->>NPCI: Credit result
    NPCI-->>PSP: Transaction outcome
    PSP-->>APP: Final status / receipt
    APP-->>P: Show outcome
    BEN-->>R: Notify recipient / update balance view
```

This is a **conceptual participant flow**, not a byte-for-byte NPCI protocol trace. Some validation and authentication steps are implemented through distinct messages and participant-specific systems. The important architectural fact is that the payer's bank and beneficiary's bank are separate ledger owners, while NPCI coordinates interbank message routing.

### 4.2 The transaction's critical path

A production payment has a synchronous critical path: the user waits for an outcome. That path typically needs to establish all of the following:

1. The request has a valid scheme identity and participant route.
2. The payer is authorised to initiate it.
3. The payer account can be debited and has sufficient available funds.
4. The transaction satisfies the applicable per-transaction, daily, merchant-category, and risk controls.
5. The receiving participant can accept and post the credit.
6. The final status can be propagated back to the initiating channel.

The payment must not be reported as successful merely because the payer's app successfully sent an HTTP request or received a deep-link callback. The app needs a confirmed outcome from the payment system, and a merchant must independently verify the payment before fulfilling an order.

### 4.3 What happens if the response times out?

This is one of the most important distributed-systems cases.

Imagine the payer's bank debits ₹500, but the response is delayed or lost between the bank, NPCI, and the app. The app sees a timeout. The timeout does **not** prove that the debit failed. The payment could be:

- not received by the remitter bank;
- received but rejected;
- debited but response lost;
- debited and sent onward, with the beneficiary credit pending;
- completed successfully, with only the final response missing;
- eventually reversed after an exception process.

The client must represent an ambiguous result as **pending/unknown**, not blindly convert it into a failure and create a second payment. The correct recovery path is status enquiry, notification, bank-side reconciliation, or a controlled reversal—not a fresh uncorrelated debit.

This is why the payment system has dedicated status-check and reversal flows.

## 5. QR codes, deep links, and merchant payments

A UPI QR code is normally a machine-readable representation of payment initiation data. It is not the payment itself. Scanning it only pre-populates the destination and, for a dynamic QR, potentially the amount and merchant reference.

UPI merchant integrations commonly use one or more of these patterns:

- **Static QR:** Reusable merchant QR; the payer often enters the amount.
- **Dynamic QR:** Generated for a particular order or invoice; it can carry an order reference and amount.
- **Intent / app-to-app:** A checkout flow invokes an installed UPI app using a deep link or intent.
- **In-app payment:** The payment experience is embedded in a supported app or checkout flow.
- **Collect / request-to-pay:** A payee requests payment and the payer approves it. This must be distinguished from old P2P collect behaviour; NPCI discontinued UPI person-to-person collect requests effective 1 October 2025 under its anti-fraud change, while eligible merchant request flows are a separate matter. The change was reported as arising from NPCI's OC-220; see [Moneycontrol's report on the circular and effective date](https://www.moneycontrol.com/technology/npci-to-stop-upi-person-to-person-collect-requests-from-october-to-combat-fraud-article-13449038.html).

### 5.1 An illustrative UPI URI

A commonly seen URI shape is:

```text
upi://pay?pa=merchant@bank&pn=Example%20Store&am=125.00&cu=INR&tr=ORDER-2026-001&tn=Invoice%20123
```

| Parameter | Meaning |
|---|---|
| `pa` | Payee address / VPA |
| `pn` | Payee display name |
| `am` | Amount |
| `cu` | Currency, normally INR in domestic UPI |
| `tr` | Transaction or merchant reference |
| `tn` | Human-readable transaction note |

This is an **illustrative linking example**, not a promise that every current UPI app accepts every parameter, or that it represents the full current NPCI message schema. The public linking specification has evolved, and actual QR/deep-link support depends on the app, scheme version, merchant setup, and participant implementation.

### 5.2 The merchant should not trust the browser return URL

A robust merchant integration should behave roughly like this:

1. Create an order in the merchant's backend with a unique order ID.
2. Create a payment attempt with a unique merchant reference / transaction reference.
3. Request a QR/deep link through the merchant's acquirer, payment aggregator, or bank integration.
4. Display the QR or open the payer's UPI app.
5. Receive a customer-facing callback or app return only as a UX signal.
6. Ask the server-side payment provider for the authoritative transaction status, or receive an authenticated server-to-server notification and verify it.
7. Correlate the provider's transaction ID, merchant reference, amount, currency, and merchant account.
8. Make order fulfilment idempotent: one confirmed payment attempt must not fulfil the same order twice.
9. Reconcile orders against settlement reports and bank statements.

**Never fulfil a high-value order solely because a user returned to `success.html`.** A manipulated redirect, app closure, stale callback, or client-side message can lie. The backend must verify the payment state with the contracted provider/acquirer and maintain its own audit trail.

### 5.3 UPI is not a single public REST API

The phrase "UPI API" is overloaded. There are at least three distinct meanings:

1. **NPCI participant interfaces:** Scheme-controlled interfaces between NPCI and member banks/PSPs/acquirers. Access is governed by membership, certification, operating circulars, security controls, and technical specifications. They are not a generic public API where any developer creates an account and calls an unauthenticated endpoint.
2. **Bank/PSP APIs:** APIs exposed by a bank or PSP to its contracted app, merchant, aggregator, or technology partner. These are provider-specific and may wrap UPI functionality.
3. **Merchant payment-gateway APIs:** APIs exposed by an acquirer or payment aggregator to create orders, generate dynamic QR codes, receive webhooks, check status, refund, and reconcile. These are not necessarily the raw NPCI scheme interface.

An integration guide from one payment aggregator is not the UPI protocol. A developer must identify which layer they are integrating with before reasoning about authentication, idempotency, availability, or transaction state.

## 6. Publicly documented UPI API families and operational controls

NPCI does not publish every internal scheme-interface specification as an open developer API. However, operating circulars expose enough detail to understand the kinds of operations the ecosystem must perform.

| API / operation family | Purpose | Engineering significance |
|---|---|---|
| **Validate Address** | Validate a UPI address / destination and support payee lookup | Address resolution, anti-enumeration and beneficiary-display integrity |
| **Request Pay / Response Pay** | Initiate and respond to financial payment messages | The primary financial transaction path; includes debit/credit response handling |
| **Check Transaction Status** | Ask for the status of an earlier transaction | Resolves ambiguous outcomes; must be rate-limited to avoid retry storms |
| **Transaction Reversal** | Handle reversal of debit/credit legs in defined exception conditions | Compensating financial operation; not a casual retry |
| **List Account** | Retrieve accounts available for linking in an app | Account discovery and customer-controlled account selection |
| **List Keys / PSP Keys** | Retrieve public-key material used by participant systems | Key distribution, verification, and cryptographic trust lifecycle |
| **Balance Enquiry** | Retrieve account balance through UPI | Sensitive, high-volume non-financial call that needs rate and abuse controls |
| **Autopay Mandate Execution** | Execute an approved recurring mandate | Scheduled payment workflow, consent, retries, and mandate state |
| **List Verified Merchants** | Retrieve verified merchant/address entries | Merchant-category and higher-limit eligibility support |
| **Penny Drop** | Verify ownership/validity of an account through a small transaction | Must be used only in permitted, consented, and regulated contexts—not as an account-enumeration tool |

### 6.1 NPCI reduced response-time budgets in 2025

NPCI Operating Circular 214, dated 26 April 2025, reduced several UPI API response windows, effective 16 June 2025:

| API | Earlier response time | Revised response time |
|---|---:|---:|
| Request Pay / Response Pay (debit and credit) | 30 seconds | **15 seconds** |
| Check Transaction Status | 30 seconds | **10 seconds** |
| Transaction Reversal (debit and credit) | 30 seconds | **10 seconds** |
| Validate Address (pay / collect) | 15 seconds | **10 seconds** |

These are member-interface response-time requirements in the operating circular. They are not an end-to-end guarantee that every user sees a final result within exactly 10 or 15 seconds. The customer journey also includes app time, network latency, bank CBS processing, user authentication, and any downstream exception handling.

Source: [NPCI UPI OC-214 — Reduction in response time of UPI transactions (PDF)](https://www.npci.org.in/uploads/UPI_OC_No_214_FY_2025_26_Reduction_in_response_time_of_UPI_Transaction_5d6cd9efe8.pdf)

### 6.2 NPCI explicitly addressed excessive status polling

NPCI OC-215, also dated 26 April 2025, addressed high rates of repeated Check Transaction Status API calls and misuse of non-financial APIs. The circular tells PSP/acquiring banks to monitor and moderate API usage, avoid batch-processing non-financial APIs by converting files into high-TPS online requests, and limit repeated status enquiries for old transactions.

After the related response timers were revised, the first status enquiry should be initiated after approximately **45–60 seconds** from original transaction initiation/authentication. Members may initiate a maximum of **three** status-check API requests, preferably within two hours. Where the transaction ID is not present (U48) after the initial two-hour window, the participant is directed to use settlement files or a tightly constrained back-office enquiry path rather than endlessly polling the online switch.

This is an excellent real-world example of a payment network enforcing back-pressure at the protocol level. A status API is not a free infinite read. Repeated calls can overload the very service that participants need to recover from an outage.

Source: [NPCI UPI OC-215 — Streamlining Check Transaction usage and misuse of APIs (PDF)](https://www.npci.org.in/uploads/UPI_OC_No_215_FY_2025_26_Streamlining_the_initiation_of_Check_Transaction_in_UPI_and_misuse_of_AP_Is_1_0c8b540f4f.pdf)

### 6.3 Non-financial APIs need throttling too

NPCI OC-215A (21 May 2025) provides further frequency and usage guidelines. Examples include:

- Balance enquiry: no more than **50 per app per customer per rolling 24 hours**, and it should be customer-initiated.
- List Keys: once per PSP per rolling 24 hours, with a minimum page size of 1,000, during non-peak hours.
- List Account: no more than **25 per app per customer per rolling 24 hours**; retries after failure require customer consent.
- List verified merchants: once per PSP per rolling 24 hours, with large page sizes and non-peak scheduling.
- Autopay mandate execution: limited attempts/retries per mandate sequence and scheduled during non-peak hours.
- Penny Drop: constrained to regulatory-required use cases, explicit customer consent, and applicable data-protection requirements.

The circular identifies UPI peak periods as 10:00–13:00 and 17:00–21:30 for the purpose of restricting avoidable system-initiated traffic. The exact operational instructions should always be read in the current circular and member implementation guidance.

Source: [NPCI UPI OC-215A — Guidelines on usage of UPI APIs (PDF)](https://www.npci.org.in/uploads/UPI_OC_No_215_A_FY_2025_26_Guidelines_on_usage_of_UPI_AP_Is_51f4521ef0.pdf)

### 6.4 What this teaches a backend engineer

The lesson is broader than UPI:

- Read APIs can become a denial-of-service vector when polled without bounds.
- A non-financial operation can consume the same scarce network, switch, database, or participant capacity as a financial operation.
- A system must define caller quotas, rolling windows, backoff, priority queues, and system-initiated traffic policies.
- Retries must be tied to transaction state—not simply to a client-side timeout.
- A robust payment protocol treats observability and recovery endpoints as production-critical resources.

---

# Part II — UPI's clearing and settlement architecture

## 7. How can UPI be instant if the banks settle later?

This is the central architectural question.

Suppose a customer of Bank A pays a customer of Bank B ₹500. At the customer-experience layer, the payer's account is debited and the recipient's account is credited as part of the fast-payment transaction flow. But Bank A and Bank B do not necessarily transfer ₹500 of central-bank money to each other at that exact moment.

Instead, UPI's interbank obligations are aggregated and settled through a **net settlement mechanism**. NPCI calculates each member's net position from the transaction data and settlement adjustments. Participants with a net debit obligation must have sufficient funds in their RBI settlement account; members with net credit positions receive the corresponding settlement credit.

NPCI's published settlement-process document states that NPCI acts as clearing and settlement agency, calculates net debit/credit positions from acquiring and issuing transactions and adjustments, and instructs the credit/debit of members' settlement accounts maintained with RBI. Those settlement accounts are RTGS accounts of the participating banks.

### 7.1 A simplified ledger example

Assume three banks process the following customer payments within a settlement window:

| Payment | Payer bank | Payee bank | Amount |
|---|---|---|---:|
| 1 | Bank A | Bank B | ₹500 |
| 2 | Bank B | Bank C | ₹300 |
| 3 | Bank C | Bank A | ₹100 |
| 4 | Bank A | Bank C | ₹200 |

Gross transfers if each were settled individually would sum to ₹1,100. But the net position of each bank is:

- Bank A owes ₹700 and receives ₹100 → net debit ₹600.
- Bank B receives ₹500 and owes ₹300 → net credit ₹200.
- Bank C receives ₹500 and owes ₹100 → net credit ₹400.

The sum of net debits equals the sum of net credits: ₹600 = ₹200 + ₹400. Only the net settlement needs to be posted between member settlement accounts for this batch.

```mermaid
flowchart TD
    A[Bank A: net debit ₹600] -->|Settlement obligation| RBI[RBI settlement accounts]
    RBI -->|Net credit ₹200| B[Bank B]
    RBI -->|Net credit ₹400| C[Bank C]
```

This example is intentionally small and simplified. Real UPI settlement calculations use the NPCI settlement files, member positions, adjustments, and the applicable cycle and dispute rules.

### 7.2 Customer credit and interbank settlement are separate clocks

```mermaid
sequenceDiagram
    participant A as Bank A customer ledger
    participant N as NPCI UPI network
    participant B as Bank B customer ledger
    participant R as RBI settlement accounts

    A->>N: Successful payment instruction
    N->>B: Route credit instruction
    B->>B: Credit recipient account
    B-->>N: Credit response
    N-->>A: Transaction outcome
    Note over A,B: Customer-facing payment is completed
    Note over N,R: Interbank net obligations are calculated for a settlement cycle
    N->>R: Net debit / credit settlement instructions
    R-->>N: Settlement completed / positions updated
```

This is why saying "the UPI transaction is instant" and "the interbank settlement is deferred" is not a contradiction. The first statement describes the user-facing account posting flow; the second describes when member-bank obligations are settled in central-bank money.

### 7.3 UPI settlement cycles as of the article date

NPCI Circular OC-222, dated 12 September 2025 and effective 3 November 2025, segregated UPI's settlement cycles into:

- **Cycles 1–10:** AUTH transaction settlement only.
- **Cycles 11 and 12 (DC1 and DC2):** Dispute-related settlement only, processed twice daily.

The circular says that the previous structure had ten daily cycles with both AUTH and dispute settlements. The revised model keeps the existing AUTH cut-over and RTGS posting times, but moves dispute settlements into two separate cycles.

The published schedule is:

| Cycle | Transaction window | RTGS settlement posting |
|---|---|---:|
| 1 | 21:00–00:00 | 04:00 |
| 2 | 00:00–05:00 | 07:00 |
| 3 | 05:00–07:00 | 09:00 |
| 4 | 07:00–09:00 | 11:00 |
| 5 | 09:00–11:00 | 13:00 |
| 6 | 11:00–13:00 | 15:00 |
| 7 | 13:00–15:00 | 17:00 |
| 8 | 15:00–17:00 | 19:00 |
| 9 | 17:00–19:00 | 21:00 |
| 10 | 19:00–21:00 | 23:00 |
| DC1 | 00:00–16:00 (disputes) | 17:00 |
| DC2 | 16:00–00:00 (disputes) | 04:00 |

Times are the published cycle schedule and should be read with NPCI's operating circulars and participant calendars. A scheme operator can change its schedule through later circulars; always check the latest source when implementing settlement operations.

Source: [NPCI UPI OC-222 — Segregation of UPI settlement cycles for AUTH and dispute transactions (PDF)](https://www.npci.org.in/uploads/UPI_OC_No_222_FY_2025_26_Segregation_of_UPI_settlement_cycles_for_Auth_and_disputes_transactions_25534237a3.pdf)

### 7.4 Why net settlement is useful—and what it does not remove

Net settlement reduces the amount of central-bank liquidity that participants need to transfer compared with settling every retail payment gross. A bank's thousands or millions of incoming and outgoing retail payments can offset each other within a settlement period.

It does **not** eliminate settlement risk, liquidity risk, reconciliation work, or the need for robust participant controls. A participant with a large net debit position must fund it. The scheme and central bank must manage participant defaults and settlement finality under the applicable rules. Banks must reconcile the switch's settlement reports against their own financial records.

This separation of customer posting and interbank settlement is a key reason why UPI should not be described as a per-payment central-bank RTGS rail.

---

## 8. UPI system architecture: documented components versus engineering inference

A public article can explain the roles and message exchanges documented in NPCI and RBI sources. It cannot truthfully disclose NPCI's private production topology, internal database sharding strategy, exact server counts, specific load-balancer products, or physical data-centre arrangement when those details are not public.

The diagram below combines **documented logical roles** with a **reference architecture** showing how a high-volume payment network would commonly implement them. Dashed/inferred boxes are design patterns, not claims about NPCI's unpublished internals.

```mermaid
flowchart TB
    subgraph EDGE[Customer and merchant edge]
        PAYER[Payer / UPI app / TPAP]
        PAYEE[Payee / recipient]
        MERCHANT[Merchant checkout / QR / POS]
    end

    subgraph BANKS[Bank and PSP participants]
        PSP1[Payer PSP bank]
        ISSUER[Remitter / issuer bank]
        ACQ[Acquirer bank / PA]
        BENE[Beneficiary bank]
        CBS1[(Issuer core-banking ledger)]
        CBS2[(Beneficiary core-banking ledger)]
        PSP1 --> ISSUER
        ISSUER --> CBS1
        BENE --> CBS2
        ACQ --> BENE
    end

    subgraph NPCI[UPI network — scheme-level view]
        ENTRY[Participant connectivity / message ingress]
        SWITCH[UPI switch / routing]
        ADDRESS[Address and participant resolution]
        SCHEME[Transaction state / scheme controls]
        CLEAR[Clearing and settlement calculation]
        BACKOFFICE[Reconciliation / dispute operations]
        ENTRY --> SWITCH
        SWITCH <--> ADDRESS
        SWITCH <--> SCHEME
        CLEAR --> BACKOFFICE
    end

    subgraph RBI[RBI settlement layer]
        SETTLE[(Participant settlement accounts)]
        RTGS[RBI RTGS posting]
        SETTLE <--> RTGS
    end

    PAYER --> PSP1
    MERCHANT --> ACQ
    PSP1 <--> ENTRY
    ISSUER <--> SWITCH
    SWITCH <--> BENE
    CBS1 <--> ISSUER
    CBS2 <--> BENE
    SWITCH --> CLEAR
    CLEAR --> SETTLE
    PAYEE --- BENE
```

### 8.1 What is publicly grounded?

The following roles and responsibilities are documented:

- NPCI operates UPI and acts as the network's clearing and settlement agency.
- Member banks maintain settlement accounts with RBI.
- NPCI calculates net debit/credit positions and settlement files from network transaction data.
- Remitter and beneficiary banks perform the payer-side debit and recipient-side credit roles.
- TPAPs are onboarded through PSP banks; merchants are onboarded through acquirer banks.
- UPI operating circulars define message families, response times, status enquiries, reversals, and API usage controls.

Sources: [NPCI settlement process](https://www.npci.org.in/uploads/UPI_Settlement_Process_256f73e1df.pdf) · [NPCI UPI FAQ](https://www.npci.org.in/what-we-do/upi/faqs) · [RBI Payment Systems Booklet](https://rbi.org.in/SCRIPTS/PublicationsView.aspx?id=20315)

### 8.2 What is a reasonable reference architecture?

A large payment switch would commonly need several logical subsystems. The following are engineering design patterns, not published component names or a claim that NPCI uses exactly this topology.

| Logical subsystem | What it would do | Why it matters |
|---|---|---|
| Participant connectivity layer | Securely accepts participant messages, identifies the member, and enforces protocol rules | Prevents arbitrary public traffic from entering the financial switch |
| Message validation | Validates structure, signature/authentication material, required fields, timestamps, participant eligibility, and replay controls | Reject malformed, stale, or unauthorised instructions |
| Address / routing service | Resolves VPA handles and chooses participant routes | Maps user-friendly identifiers to reachable payment destinations |
| Transaction coordinator | Tracks the financial transaction's state and correlates request/response messages | Keeps a transaction coherent through timeouts and partial failures |
| Risk and fraud controls | Applies velocity rules, suspicious-pattern checks, merchant and device signals, and participant-level controls | Reduces fraud and limits abuse without overloading the critical path |
| Participant adapters | Normalises differences at bank connectivity boundaries | Allows a common scheme to communicate with heterogeneous banks |
| Clearing engine | Aggregates eligible payment obligations, calculates member net positions, and creates settlement outputs | Computes interbank obligations efficiently |
| Settlement and reporting | Creates settlement instructions, files, and participant reports | Supports final interbank posting and downstream accounting |
| Dispute / ODR back office | Handles exceptions, chargebacks, reversals, and customer grievances | Provides controlled correction after an uncertain or disputed payment |
| Observability and audit | Records message IDs, correlation IDs, timings, errors, and participant-level availability | Makes the system supportable and auditable |

A production design would also need capacity management, key lifecycle management, disaster recovery, security operations, participant certification, and regulatory reporting.

### 8.3 A bank's internal UPI stack is not the NPCI switch

A participating bank typically has its own responsibility boundary. It may have:

- Mobile/internet banking APIs and the UPI app-facing PSP layer.
- Device registration and customer authentication controls.
- UPI gateway or middleware that speaks the scheme participant protocol.
- Fraud engine, risk rules, sanctions/AML checks as applicable, and transaction velocity controls.
- Core-banking integration for account balance, debit, credit, holds, and reversals.
- A transaction journal and reconciliation store.
- Settlement-account monitoring and liquidity operations.

The issuer bank's CBS or account ledger is the system of record for the customer's deposit account. The UPI switch is a network participant, not a replacement for the bank's ledger.

### 8.4 Why the critical path must be carefully designed

The payment path is latency-sensitive and financially irreversible once finality has been reached. A reference design should therefore avoid unnecessary synchronous calls to non-critical systems. For example:

- Customer authentication and debit authorisation must be on the financial path.
- Sending an SMS, push notification, analytics event, or merchant email should normally be asynchronous after the authoritative transaction state is recorded.
- Fraud scoring that is mandatory for a transaction must have a clear timeout/fallback policy; it cannot be allowed to hang indefinitely.
- Reconciliation must not depend on a user-facing mobile session remaining open.
- Status enquiry must use correlation identifiers and constrained retry logic.

The network should preserve a durable, auditable transaction record before it tells a participant that the financial step has completed.

---

## 9. UPI transaction states and the exactly-once illusion

The phrase *exactly once* is attractive, but a distributed payment across multiple banks and a switch cannot be made exactly-once merely by choosing a messaging protocol or setting an HTTP timeout.

A request may be delivered more than once. A response may be delivered once, late, or not at all. The sender may crash after writing a debit but before recording that the response was received. The receiver may post a credit and then lose the acknowledgement. A switch may retry when an upstream participant is slow.

A reliable implementation uses a combination of:

- Unique transaction identifiers and participant correlation identifiers.
- Idempotent handling of duplicate instructions.
- Durable transaction journals.
- Explicit transaction state machines.
- Bounded retry and status-enquiry policies.
- Reversal / compensation workflows where supported.
- Reconciliation files and exception queues.

### 9.1 An illustrative transaction state machine

The following state names are explanatory—not a claim that these are the literal NPCI wire-status enumeration.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATING
    VALIDATING --> AUTH_PENDING
    VALIDATING --> FAILED
    AUTH_PENDING --> PROCESSING
    AUTH_PENDING --> FAILED
    PROCESSING --> SUCCESS
    PROCESSING --> PENDING
    PROCESSING --> FAILED
    PENDING --> SUCCESS
    PENDING --> FAILED
    PENDING --> REVERSAL_PENDING
    REVERSAL_PENDING --> REVERSED
    REVERSAL_PENDING --> SUCCESS
    SUCCESS --> DISPUTED
    DISPUTED --> RESOLVED
    FAILED --> [*]
    REVERSED --> [*]
    RESOLVED --> [*]
```

A practical state machine also needs to record *which participant has confirmed which leg*. For instance, a debit accepted by the issuer but with no beneficiary confirmation is not equivalent to a clean failure. A database column called `status = 'FAILED'` is not enough to model all exceptions.

### 9.2 Idempotency at each boundary

A merchant backend should associate each payment attempt with a unique idempotency key or provider reference. A PSP or bank should use the scheme transaction identifiers required by its integration. When an identical request is delivered again, the receiver should return the prior result rather than applying a second debit.

However, the uniqueness boundary matters. An idempotency key generated independently by a mobile app, a merchant server, and a payment aggregator is not automatically the same key. Each system needs a durable mapping among its own attempt ID, provider transaction ID, scheme reference, and order ID.

### 9.3 Reconciliation is not a fallback of last resort

Reconciliation is part of the payment architecture, not an afterthought. It answers questions that synchronous messaging cannot always answer:

- Was the transaction included in the settlement file?
- Was the payer debited but beneficiary not credited?
- Was an apparent timeout later confirmed as a success?
- Did the bank reverse the debit?
- Do the acquiring bank's receipts match the merchant's order ledger?
- Does the participant's net settlement amount match the central-bank settlement report?

A payment system is trustworthy not because every network packet arrives, but because every financial movement can be reconstructed and accounted for.

---

# Part III — UPI transaction limits, products, fees, and constraints

## 10. How much money can you send through UPI?

There is no single number that answers every UPI limit question. Limits vary by transaction category, P2P versus P2M, verified-merchant status, bank, app, customer risk profile, account age, and product variant.

The table below summarises the important public ceilings and examples available as of **2 December 2026**. It is not a promise that every bank or app will permit the maximum.

### 10.1 Standard UPI and high-value verified merchant categories

| Payment class | Common scheme ceiling | Important qualifications |
|---|---:|---|
| Ordinary P2P transfer | **₹1 lakh per transaction** | P2P remains under the extant standard limit; a bank may impose lower transaction or daily limits |
| Ordinary P2M merchant payment | **Typically ₹1 lakh per transaction** | Merchant category and verification can allow higher limits |
| Tax payments | **Up to ₹5 lakh per transaction** | Eligible tax merchant / category and participant compliance required |
| Hospitals and education services | **Up to ₹5 lakh per transaction** | Applicable merchant-category conditions and verification apply |
| IPO / RBI Retail Direct / government securities | **Up to ₹5 lakh per transaction** | Eligible use case, purpose code and participant conditions apply |
| Other specified verified-merchant categories | **₹2 lakh or ₹5 lakh per transaction**, depending on category | See category table below; member banks may set lower limits |

NPCI Circular OC-185B says that enhanced limits apply to merchants categorised as **Verified Merchant**, that the acquiring bank must ensure compliance with NPCI merchant guidelines, that banks can set lower internal limits, and that the P2P limit remains under the existing guidelines. NPCI OC-185A separately covers enhanced limits for tax payments and related categories.

Sources: [NPCI OC-185A (tax and other categories)](https://www.npci.org.in/uploads/UPI_OC_No_185_A_FY_24_25_Implementation_of_Rs_5_Lakh_limit_per_transaction_for_specific_categories_in_UPI_054c82bc8b.pdf) · [NPCI OC-185B (verified merchant limits)](https://www.npci.org.in/uploads/UPI_OC_No185_B_FY_2025_26_Addendum_to_OC_185_A_Implementation_of_higher_per_transaction_limit_for_specific_categories_in_UPI_ba517a0902.pdf) · [NPCI UPI FAQ](https://www.npci.org.in/what-we-do/upi/faqs)

**P2P and P2M are not governed by one immutable identical ceiling.** The RBI's June 2025 Payment Systems Report records the ordinary ₹1 lakh P2P ceiling and notes the framework under which NPCI can set or revise P2M limits for merchant categories. That is why this article labels ₹1 lakh as the common ordinary P2M baseline rather than claiming it is an unchangeable ceiling for every merchant type. A merchant-category exception must still satisfy the relevant NPCI circular, merchant verification, acquiring-bank controls, and the payer bank's own risk limits. See [RBI Payment Systems Report 2025](https://rbi.org.in/scriptS/PublicationsView.aspx?id=23436).

### 10.2 Examples of enhanced verified-merchant limits

NPCI's OC-185B table sets the following enhanced ceilings and 24-hour cumulative ceilings:

| Category | Merchant category / identifier | Per transaction | Cumulative ceiling in 24 hours |
|---|---|---:|---:|
| Capital market | MCC 6211 | ₹5 lakh | ₹10 lakh |
| Insurance | MCC 5960, 6300, 6529 | ₹5 lakh | ₹10 lakh |
| Government e-Marketplace EMD | MCC 9311 | ₹5 lakh | ₹10 lakh |
| Travel | MCC 4722 | ₹5 lakh | ₹10 lakh |
| Credit-card bill payments | MCC 5413 | ₹5 lakh | ₹6 lakh |
| Collections / debt collection | MCC 7322 | ₹5 lakh | ₹10 lakh |
| Business / merchant pre-approved cases | Payer MCC not 0000; purpose code 20 or 15 | ₹5 lakh | Not specified in this table |
| Jewellery | MCC 5944 | ₹2 lakh | ₹6 lakh |
| FX retail through BBPS | MCC 6012 with relevant purpose code | ₹5 lakh | ₹5 lakh |
| Digital account opening — term deposits | MCC 7410 | ₹5 lakh | ₹5 lakh |
| Digital account opening — initial funding | MCC 7409 | ₹2 lakh | ₹2 lakh |

The exact eligibility depends on correct MCC assignment, merchant verification, acquiring-member compliance, use-case and purpose-code rules. A merchant cannot simply declare itself a high-limit merchant by placing a category value in a QR code.

### 10.3 A bank or app may impose lower limits

The scheme's ceiling is not the amount every customer can necessarily send. Banks apply their own risk and operational policies, and apps may show additional controls.

For example, Google's current India help page states that Google Pay's ordinary UPI usage can be constrained to a total of ₹1 lakh from a single bank account over 24 hours, with a stated maximum of 20 successful payments in 24 hours and 150 in 30 days. It also describes temporary onboarding limits after a user adds a bank account. These are **provider-facing operational rules and bank controls described by that app**, not a universal NPCI transaction-count rule for every app in India.

Source: [Google Pay India — Standard UPI transaction limits](https://support.google.com/pay/india/answer/7359498?hl=en)

### 10.4 UPI Lite

UPI Lite is designed for small-value payments and reduces the need to authenticate every low-value transaction through the same online flow as standard UPI. The RBI increased the limit to:

- **₹1,000 per transaction**.
- **₹5,000 maximum balance / total limit** at a point in time.

The enhanced limits were announced on 9 October 2024 and reflected in RBI's December 2024 offline-payments framework amendment. Do not confuse UPI Lite with a standard bank-account UPI transfer; it is a separate product mode with its own stored-value / on-device operating model and limits.

Sources: [RBI notification on UPI Lite limits](https://www.rbi.org.in/scripts/FS_Notification.aspx?Id=12752) · [RBI press release, 9 October 2024](https://www.rbi.org.in/scripts/FS_PressRelease.aspx?prid=58852)

### 10.5 UPI 123Pay

UPI 123Pay extends UPI-style payments to feature-phone users through supported channels such as IVR and other feature-phone experiences. The RBI increased its per-transaction ceiling from ₹5,000 to **₹10,000** in October 2024. This expands access beyond smartphones, but supported flows and participant availability can vary.

Source: [RBI policy statement, 9 October 2024](https://www.rbi.org.in/scripts/FS_PressRelease.aspx?prid=58852)

### 10.6 UPI Circle and delegated payments

UPI Circle provides a delegation model: a primary user can authorise a secondary user to make payments from the primary user's account under configured limits and controls. NPCI's November 2025 announcement described full delegation with limits of up to ₹15,000 per month and a delegation duration of up to five years. Implementations should check the current app, issuer-bank and scheme rules rather than treating the maximum as automatically available to every user.

Source: [NPCI announcement on UPI Circle](https://www.npci.org.in/uploads/NBSL_Press_release_BHIM_Goes_Live_with_UPI_Circle_Full_Delegation_Enabling_Authorised_UPI_Payments_within_set_limits_7b308e643d.pdf)

### 10.7 UPI AutoPay and e-mandates

UPI AutoPay is not simply a scheduled script that repeats a payment without permission. It is a mandate system: a customer creates and authenticates a recurring authorisation, the mandate records parameters such as amount, frequency, validity and merchant, and later executions are checked against those parameters.

The RBI's 2026 e-mandate directions consolidate requirements around mandate registration, customer authentication, pre-debit notifications, transaction limits, and related controls. For certain categories—such as mutual fund subscriptions, insurance premiums, and credit-card bill payments—the RBI framework has allowed higher AFA-free recurring transaction thresholds of up to ₹1 lakh per transaction, subject to the applicable conditions. This is a recurring-payment rule, not the ordinary single-payment UPI cap.

Sources: [RBI Authentication / e-mandate framework](https://www.rbi.org.in/scripts/FS_Notification.aspx?Id=13374) · [RBI earlier e-mandate category-limit notification](https://www.rbi.org.in/scripts/FS_Notification.aspx?Id=12559)

### 10.8 A compact limit decision tree

When a payment fails because of an amount ceiling, the right question is not merely "What is the UPI limit?" It is:

1. Is this P2P or P2M?
2. Is it an ordinary merchant category or a special category?
3. Is the merchant verified and correctly categorised?
4. Is the requested amount under the scheme per-transaction cap?
5. Is the customer's 24-hour cumulative amount under the issuer-bank cap?
6. Has the customer reached a velocity/count cap?
7. Is the account newly linked or subject to a cooling-off period?
8. Does the bank apply a lower risk limit for that customer, device, channel, or time window?

That is why two people can try to send the same amount and see different outcomes.

## 11. UPI charges and merchant discount rate: do customers pay?

As of the article's research date, NPCI's FAQ dated **15 September 2026** describes a new MDR framework for select UPI person-to-merchant transactions, effective **15 October 2026**. Its scope is merchant-side acceptance economics—not a fee charged directly to the person scanning a QR code.

The NPCI FAQ states:

- P2P transfers remain free for payer and beneficiary.
- Customers are not to be charged a UPI platform fee by UPI app providers for a UPI payment.
- P2M transactions up to ₹2,000 have no MDR under the described framework.
- For covered P2M transactions above ₹2,000, the baseline MDR is **0.4%**.
- For transactions of ₹75,000 and above, the MDR is capped at **₹300 per transaction**.
- Specified sectors such as railways, telecom, insurance, and fuel have a flat ₹5 MDR for transactions above ₹2,000, according to the FAQ.
- Capital-market payments use a separate **0.02%** rate capped at ₹300.
- Merchants must not pass the MDR directly to consumers under the framework.
- The FAQ also describes continued zero-MDR treatment for qualifying P2PM small merchants receiving up to ₹1 lakh per month via UPI QR, subject to classification and eligibility rules.

This is a recent policy update and must not be mixed with older statements that *all* UPI merchant payments are permanently zero-MDR. Read the NPCI FAQ and confirm how a specific acquiring bank/aggregator applies the current category rules. MDR is a merchant acceptance cost and is not the same as a customer transaction limit.

Source: [NPCI — MDR on Select UPI P2M Transactions, FAQ dated 15 September 2026 (PDF)](https://www.npci.org.in/uploads/FA_Qs_Merchant_Discount_Rate_MDR_on_Select_UPI_P2_M_Transactions_58dba1d39e.pdf)

---

## 12. Authentication, keys, and security controls in UPI

Security is not one password. UPI combines device binding, bank-account linking, customer authentication, participant authentication, transaction controls, and network-level monitoring.

### 12.1 UPI PIN and account authentication

In the ordinary UPI flow, the customer approves a debit using a UPI PIN or another permitted authentication method. The PIN is not the same thing as an ATM PIN, and it must not be shared with a merchant, a caller, or a person claiming to help receive money.

A UPI app should not need a customer to enter a UPI PIN merely to receive money. Entering the PIN typically authorises a debit. This is a core anti-social-engineering rule.

### 12.2 Device binding

Device binding helps tie a UPI registration to a customer's handset/SIM and bank account registration. It reduces the usefulness of copying app data to a different device, but it does not eliminate SIM-swap, malware, remote-access scams, device compromise, or social engineering.

### 12.3 On-device biometrics and Aadhaar face authentication are different

NPCI's OC-226 (7 October 2025) introduced optional additional authentication methods:

- UIDAI Face Authentication as an additional option for **UPI PIN set/reset**, in place of card credentials or Aadhaar OTP.
- On-device biometric authentication—such as fingerprint or face recognition—as an optional alternative to UPI PIN for transaction authentication, initially for transactions up to ₹5,000, subject to device compatibility, security validations, consent, and implementation by the issuer/PSP/app.

These are distinct mechanisms. UIDAI face authentication for PIN setup/reset is not the same as the phone's local biometric sensor authorising every payment. The circular also directs security validations, including restrictions for rooted/jailbroken or unsupported devices.

Source: [NPCI OC-226 — Additional authentication methods in UPI (PDF)](https://www.npci.org.in/uploads/UPI_OC_226_Introduction_of_Additional_Authentication_methods_in_UPI_ec075a3a14.pdf)

### 12.4 RBI's 2025 authentication directions

The RBI issued the Authentication Mechanisms for Digital Payment Transactions Directions, 2025, with implementation by 1 April 2026. The directions strengthen requirements for digital-payment authentication, including two distinct factors for domestic digital payment transactions, with at least one factor dynamically created or proven, subject to the prescribed scope and exemptions.

The detailed requirements depend on transaction type and the regulatory direction; an app-specific biometric experience must still comply with the bank's and RBI's authentication obligations.

Source: [RBI — Authentication Mechanisms for Digital Payment Transactions Directions, 2025](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12898)

### 12.5 Cryptographic trust and HSMs

A participant-grade payment integration needs more than TLS. A typical regulated payment environment may use:

- Public-key certificates and mutual authentication between institutions.
- Controlled key provisioning and rotation.
- Hardware Security Modules (HSMs) for protecting sensitive cryptographic operations and key material.
- Message integrity and authenticity checks.
- Replay protection and timestamp/sequence controls.
- Restricted operator access and privileged-access monitoring.
- Tamper-evident audit trails.

These are standard payment-industry security patterns. Public NPCI circulars reveal selected key/API operations, but the full current cryptographic implementation details and production key hierarchy are not all publicly documented. Therefore, this article does not claim that every suggested control is implemented by NPCI in one particular way.

### 12.6 Fraud classes that survive encryption

Encryption protects data in transit; it does not stop a customer from being persuaded to approve a malicious payment. Important fraud classes include:

- **Wrong-recipient payment:** Payer approves a correctly routed payment to the wrong VPA.
- **Collect-request deception:** A fraudster tricks a victim into approving a request that debits the victim.
- **Remote-access scam:** A victim installs remote-control software and reveals the approval flow.
- **Screen-sharing / fake support:** A scammer watches the victim enter a PIN or approve a payment.
- **SIM swap / device takeover:** Attacker compromises the mobile identity channel.
- **Malicious QR:** A QR code directs the payer to an unexpected recipient or intent.
- **Merchant impersonation:** A fake merchant account uses a misleading display name or social context.
- **Account mule networks:** Fraud proceeds are quickly split across accounts to complicate recovery.

The user should always verify the payee name and amount, never share a PIN or OTP, and contact the bank immediately if a payment appears unauthorised. A transaction that has reached finality is not necessarily reversible merely because the payer changes their mind.

---

# Part IV — Other Indian payment systems

## 13. UPI vs IMPS vs NEFT vs RTGS

These are not simply four buttons for sending the same thing. They represent different operating models, use cases, and settlement characteristics.

| System | Operator | Availability | Processing model | Typical purpose / key limit |
|---|---|---|---|---|
| **UPI** | NPCI | 24×7 | Instant customer-facing retail payment; interbank net settlement in scheduled cycles | P2P/P2M; ordinarily up to ₹1 lakh per transaction, with category exceptions |
| **IMPS** | NPCI | 24×7 | Immediate retail transfer; member obligations later settled through applicable interbank settlement arrangements | Up to ₹5 lakh per transaction across most channels; SMS/IVR exceptions |
| **NEFT** | RBI | 24×7×365 | Half-hourly batches; near-real-time transfer; centralised settlement | RBI sets no upper amount ceiling; bank can impose its own cap |
| **RTGS** | RBI | 24×7×365 | Gross, continuous, transaction-by-transaction settlement | Customer transfer minimum ₹2 lakh; no RBI upper ceiling |

Sources: [RBI Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813) · [RBI RTGS FAQ updated 14 October 2026](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/FAQRTGS15102026.pdf) · [RBI NEFT FAQ updated 20 November 2026](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/FAQNEFT20112026.pdf) · [NPCI IMPS product overview](https://www.npci.org.in/what-we-do/imps/product-overview)

### 13.1 UPI

Best understood as an interoperable instant retail payment interface and scheme. It is particularly suited to mobile-first P2P and P2M payments, aliases, QR-based acceptance, and app integration. The visible customer transfer is immediate, while member-bank settlement is netted and posted in settlement cycles.

### 13.2 IMPS

IMPS is NPCI's Immediate Payment Service. It provides 24×7 immediate interbank transfers using mobile, internet-banking and other supported channels. It is commonly used where a sender wants a direct bank transfer without the richer UPI app/QR layer. The RBI's 2026 report lists a ₹5 lakh transaction ceiling except for SMS and IVR channels.

IMPS is not simply "UPI without QR." It is a separate fast-payment product with its own addressing, initiation channels, operating procedures, and interfaces. UPI built on earlier instant-payment experience and IMPS infrastructure, but UPI has distinct scheme logic and APIs.

### 13.3 NEFT

NEFT is a nationwide centralised electronic funds-transfer system owned and operated by RBI. It is available 24×7×365 and processes instructions in half-hourly batches. It is often a good choice for account-to-account transfers when the amount is higher than an ordinary UPI limit or when the sender wants a conventional bank transfer using account number and IFSC.

The RBI does **not** set an upper amount ceiling for NEFT, though an individual bank can set its own limit based on risk policy. NEFT should not be described as a transaction-by-transaction gross system: the transactions are processed in half-hourly batches.

The RBI's November 2026 FAQ describes NEFT as near-real-time and confirms round-the-clock operation. A customer should still account for the batch schedule, receiving-bank processing, beneficiary details, and return/exception handling.

### 13.4 RTGS

RTGS stands for **Real Time Gross Settlement**. It processes instructions continuously and settles each eligible transfer individually, without netting. Because the settlement takes place in RBI's books, the payment is final and irrevocable under the RTGS rules.

As of RBI's FAQ updated 14 October 2026:

- Availability: 24×7×365.
- Minimum customer transaction: ₹2,00,000.
- Upper amount limit: no RBI-set ceiling.
- Settlement: gross, individually, in real time.

RTGS is designed for high-value transfers and for settlement finality—not for scanning a QR code for a ₹40 cup of tea. Banks may still set lower limits or channel-specific controls.

### 13.5 Quick choice guide

| Situation | Rail to consider | Why |
|---|---|---|
| Pay a person or merchant using an app/QR | UPI | Convenient alias, QR, intent and real-time customer experience |
| Send an instant bank transfer without a UPI app | IMPS | 24×7 fast transfer, up to ₹5 lakh under the RBI-reported network cap |
| Transfer a larger sum where batch processing is acceptable | NEFT | No RBI-set upper limit; half-hourly batch processing |
| Send at least ₹2 lakh and want gross settlement finality | RTGS | Individual, real-time settlement in RBI books |
| Pay recurring salaries, EMIs, dividends, or subsidies in bulk | NACH | Bulk credit/debit and mandate-driven workflows |
| Pay utility, telecom, DTH, or other billers | Bharat Connect / BBPS | Interoperable bill-payment ecosystem |
| Withdraw or deposit cash through a local business correspondent | AePS | Aadhaar-authenticated assisted banking / micro-ATM flow |

---

## 14. Other Indian rails and instruments that are not direct UPI substitutes

### 14.1 NACH — National Automated Clearing House

NACH is NPCI's platform for bulk and repetitive payments. It supports recurring debits and credits, including loan EMIs, insurance premiums, mutual fund contributions, utility payments, salaries, pensions, scholarships, and government subsidy disbursements. It is designed for files, mandates, and high-volume batch processing—not an interactive payer-to-payee transfer experience.

The engineering problem is different from UPI: a corporate submits a batch of validated instructions, mandates authorise recurring debits where relevant, exception returns must be handled, and the originator reconciles the batch. NACH is therefore closer to a bulk clearing mechanism than an instant mobile-payment app.

Source: [RBI Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813)

### 14.2 Bharat Connect / BBPS

The Bharat Bill Payment System (BBPS), now marketed as Bharat Connect, is an interoperable bill-payment ecosystem. It connects billers and customer-facing operating units so consumers can pay many categories of bills through participating channels. It is not the same as UPI P2P transfer: the key abstraction is a biller, a bill fetch, a bill reference, and a payment/confirmation lifecycle.

A UPI payment can be used as a funding instrument in a bill-payment journey, but BBPS is the bill-payment interoperability layer.

### 14.3 AePS — Aadhaar Enabled Payment System

AePS is a bank-led assisted-payment model that supports services such as cash withdrawal, cash deposit, balance enquiry, mini statement, and certain transfers at micro-ATM or business-correspondent points using Aadhaar-based authentication. Its purpose and user experience differ substantially from UPI mobile payments. It is particularly important to assisted banking and financial inclusion.

Source: [RBI Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813)

### 14.4 Cards and card networks

A card payment uses a different chain of participants: merchant, acquirer, card network, issuer, and sometimes a gateway/processor. Authorisation, clearing, settlement, chargebacks, tokenisation, card-not-present controls, and merchant-category rules differ from a direct UPI account-to-account transfer.

RuPay is India's domestic card network; Visa and Mastercard are international schemes. A card may be linked to a bank deposit account or credit line, but the card-network payment flow is not the same as a UPI debit instruction. A RuPay credit card linked to UPI, for example, uses a credit product and has its own merchant and fee rules.

### 14.5 PPIs and wallets

A prepaid payment instrument (PPI) is stored value issued by an authorised provider. A UPI-linked bank account normally pays from a deposit account; a wallet payment pays from stored value. RBI enabled full-KYC PPI holders to make and receive UPI payments through third-party UPI applications under its 27 December 2024 directions. This does not mean every wallet or every PPI can be freely linked in every app; eligibility and issuer requirements apply.

Source: [RBI — UPI access for PPIs through third-party apps, 27 December 2024](https://rbi.org.in/Scripts/RTGS_Notification.aspx?Id=12756)

### 14.6 NETC FASTag and NCMC

NETC FASTag supports interoperable electronic toll collection, while the National Common Mobility Card (NCMC) supports transit and mobility use cases. They solve specialised acceptance and clearing problems. They can use bank accounts, cards, or prepaid value underneath, but they are not general-purpose P2P rails.

---

# Part V — How other countries move money instantly

## 15. A fair comparison requires comparing the correct layer

Countries use different combinations of:

- a retail payment **scheme**;
- a centralised or distributed **switch**;
- an **alias directory** or proxy service;
- a **settlement platform**;
- banks' customer-facing apps;
- and sometimes a separate wallet or closed-loop app.

For example, Singapore's PayNow is a customer-facing instant payment service and proxy layer built on FAST. Australia's PayID is an alias service, Osko is a payment experience/service, and NPP is the underlying fast-payment infrastructure. Europe's SCT Inst is a scheme rulebook, while TIPS is a settlement platform. Comparing these as if each were exactly the same category as UPI leads to bad architecture conclusions.

The key comparison is often **where final settlement happens and how participant liquidity is managed**.

## 16. Brazil — Pix

Pix, launched by Banco Central do Brasil (BCB), is one of the closest international comparisons to UPI in terms of universal mobile-first account-to-account payments, QR acceptance, and simple alias addressing.

### 16.1 Architecture: DICT and SPI

Pix has two particularly important pieces:

- **DICT (Directory of Transactional Account Identifiers):** The directory that maps a Pix key—such as CPF/CNPJ, mobile number, email, or a random key—to the relevant transactional account information.
- **SPI (Instant Payment System):** The settlement infrastructure through which instant Pix transactions are settled in central-bank money.

The BCB operates the core Pix infrastructure and establishes rules. Participants connect through the regulated financial-system network, and the Pix ecosystem supports direct and indirect participants.

```mermaid
flowchart LR
    U[Customer / Pix app] --> PSP[Participant institution]
    PSP --> DICT[DICT: alias lookup]
    DICT --> PSP
    PSP --> SPI[SPI: instant settlement]
    SPI --> RPSP[Receiving participant]
    RPSP --> R[Recipient account]
```

### 16.2 Pix differs from UPI settlement

A critical distinction: the BCB describes SPI as a centralised real-time gross settlement system in which Pix transfers are final and irrevocable. Participant settlement accounts are maintained in the central-bank settlement environment, and the payment is settled individually through SPI.

UPI, by contrast, can provide immediate customer account posting while its interbank member obligations are settled in net settlement cycles. The customer experience may feel similar; the interbank settlement topology is not.

### 16.3 APIs and QR integration

BCB publishes API standards and technical documentation for Pix. The **API Pix** model allows a receiving participant to create charges and dynamic QR payloads for merchants and billing providers. The **DICT API** supports key registration and lookup operations, with security controls such as mutual TLS described in the technical documentation.

This provides a more publicly visible developer documentation surface than a generic public UPI member interface. Merchant developers still generally integrate through a participant bank or provider rather than connecting directly to central-bank infrastructure.

### 16.4 Limits

Pix does not have one simple universal consumer cap that applies identically to every person and bank. Participants can apply transaction and time-of-day limits, with additional fraud-prevention rules and customer-configurable controls. A bank's Pix limit may be lower than the broad system capability.

Sources: [Banco Central do Brasil — Central Bank's role in Pix](https://www.bcb.gov.br/en/financialstability/pixcentralbanksrole) · [BCB — SPI](https://www.bcb.gov.br/en/financialstability/spi_en?ano=2026) · [BCB — Pix](https://www.bcb.gov.br/en/financialstability/pix_en) · [DICT API documentation](https://www.bcb.gov.br/estabilidadefinanceira/pix/API-DICT.html) · [BCB Pix API repository](https://github.com/bacen/pix-api)

---

## 17. United States — FedNow and The Clearing House RTP

The United States does not have one national instant-payment system analogous to a single UPI scheme. It has multiple rails and operators, including **FedNow**, operated by the Federal Reserve, and **RTP**, operated by The Clearing House (TCH). They coexist with ACH, Fedwire, and card networks.

### 17.1 FedNow

FedNow is the Federal Reserve's instant payment service for participating banks and credit unions. It supports payments at any time of day, every day of the year, and uses ISO 20022 financial messages. It provides a central-bank-operated fast-payment service and makes funds available to the receiving customer through the participant institution.

In September 2025, the Federal Reserve announced that the network transaction limit for customer credit transfers would rise from USD 1 million to **USD 10 million**, effective in November 2025. Participant financial institutions can set lower limits based on their own risk policies and business needs. Therefore, USD 10 million is a network ceiling, not a guarantee that every customer can send that amount.

### 17.2 RTP — The Clearing House

RTP is a private-sector instant-payment network operated by The Clearing House. RTP settles between participants through ledger positions maintained by the network, backed by funds in a joint prefunded account at the Federal Reserve Bank of New York. The Federal Reserve's published order concerning interest on RTP joint account balances explains this prefunded account model and describes RTP transfers as final and irrevocable.

The network transaction limit was raised to **USD 10 million** effective 9 February 2025. Individual participants may apply lower limits.

### 17.3 The architectural difference

FedNow and RTP both provide instant payment services, but their settlement models and operators differ:

| Feature | FedNow | RTP |
|---|---|---|
| Operator | Federal Reserve | The Clearing House |
| Ownership model | Central-bank-operated service | Private-sector network |
| Customer transfer messaging | ISO 20022 | ISO 20022-based scheme messaging |
| Settlement structure | Federal Reserve central-bank settlement service | Network ledger positions backed by a prefunded joint Fed account |
| Network per-transaction ceiling at research date | USD 10 million | USD 10 million |
| Participant lower limits | Yes | Yes |

The United States is a useful example of multiple instant networks coexisting. A system architect should not assume that one jurisdiction will choose a single national switch or a single settlement ledger.

Sources: [Federal Reserve — About FedNow](https://www.frbservices.org/financial-services/fednow-service/about-fednow-service/) · [Federal Reserve — FedNow limit increase](https://www.frbservices.org/news/press-releases/090525-fednow-transaction-limit-increase/) · [The Clearing House — RTP limit increase](https://www.theclearinghouse.org/payment-systems/Articles/2024/12/Higher_10_Million_RTP_Network_Transaction_Limit_Empowers_New_Uses_12-04-2024) · [Federal Reserve — Order concerning interest on RTP joint account balances (PDF)](https://www.federalreserve.gov/paymentsystems/files/interest_on_rtp_joint_balances.pdf) · [TCH RTP document library](https://www.theclearinghouse.org/payment-systems/rtp/document-library)

---

## 18. European Union / Euro area — SEPA Instant and TIPS

Europe's instant payments ecosystem must be understood as at least two layers:

- **SEPA Instant Credit Transfer (SCT Inst):** A payment scheme/rulebook maintained by the European Payments Council.
- **TIPS (TARGET Instant Payment Settlement):** A Eurosystem settlement platform that settles instant payments in central-bank money.

A bank's instant-payment service can participate in SCT Inst and reach counterparties through an eligible clearing and settlement mechanism such as TIPS or another compatible mechanism. Therefore, SCT Inst and TIPS are not synonyms.

### 18.1 Instant Payments Regulation

The EU's Instant Payments Regulation was adopted on 13 March 2024. It requires payment service providers offering ordinary euro credit transfers to also offer instant credit transfers under the applicable implementation timetable. Charges for instant credit transfers cannot exceed the charges for corresponding ordinary transfers, and providers must offer a free Verification of Payee service for both ordinary and instant transfers.

The regulation is also important for payee verification. Before a transfer, the payer can receive a match, close-match, or no-match type of result for the entered beneficiary details, allowing the user to identify likely mistakes or impersonation.

The regulation's time-to-availability requirement is designed around making funds available to the beneficiary within **10 seconds** for covered instant transfers.

### 18.2 TIPS settlement

The ECB describes TIPS as a Eurosystem platform for settlement of instant payments in central-bank money on a 24/7/365 basis. It provides final and irrevocable settlement in real time and supports settlement in euro, Swedish krona, and Danish krone. Eligible payment-service providers and ACHs can hold dedicated cash accounts in TIPS or reach the platform through an eligible participant/instructing party.

### 18.3 Why this architecture matters

The EU model combines regulatory obligations, scheme rules, interoperability, and central-bank settlement. The Instant Payments Regulation accelerates reachability; SCT Inst defines the payment scheme; TIPS provides a central-bank settlement service. This is an instructive contrast with UPI's NPCI-operated switch and net settlement cycles.

Sources: [European Central Bank — Instant Payments Regulation](https://www.ecb.europa.eu/paym/retail/instant_payments/html/instant_payments_regulation.ht.html) · [EUR-Lex — Regulation (EU) 2024/886](https://eur-lex.europa.eu/eli/reg/2024/886/oj/eng) · [European Central Bank — What is TIPS?](https://www.ecb.europa.eu/paym/target/tips/html/index.en.html) · [European Payments Council — SCT Inst](https://www.europeanpaymentscouncil.eu/what-we-do/epc-payment-schemes/sepa-instant-credit-transfer-sct-inst/sepa-instant-credit-transfer)

---

## 19. United Kingdom — Faster Payments Service (FPS)

The UK's Faster Payments Service (FPS) is a real-time retail payment system for account-to-account transfers. It supports online banking, mobile banking, standing orders, and other bank services.

Pay.UK states that the maximum individual FPS payment limit is **£1 million**, while financial institutions can set lower limits for particular customers, channels, or risk profiles. Payments are often available almost immediately when both institutions are directly reachable, though a payment can take longer in some cases. A sent payment generally cannot simply be cancelled, though recovery processes exist.

The UK also has **Confirmation of Payee (CoP)**, which checks the name associated with the destination account against the payer's entered details. This is a useful anti-misdirection control, but—as with UPI payee confirmation—it does not prove that the commercial purpose or person requesting payment is honest.

The UK's other important rails include Bacs for bulk/batch payments and CHAPS for high-value sterling payments settled through the Bank of England's RTGS infrastructure.

Sources: [Pay.UK — Faster Payments transaction limits](https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/transaction-limits/) · [Pay.UK — How Faster Payments work](https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/how-faster-payments-work/)

---

## 20. Singapore — FAST, PayNow, and MEPS+

Singapore's **FAST (Fast and Secure Transfers)** is the instant interbank transfer infrastructure. **PayNow** adds an easy proxy-address layer on top of FAST.

PayNow allows a person or business to send and receive Singapore-dollar funds instantly, 24/7, using identifiers such as mobile number, NRIC/FIN, Unique Entity Number (UEN), or PayNow QR code, without having to enter the recipient's bank account number. The Monetary Authority of Singapore describes PayNow as being built on FAST and as complementary to GIRO for scheduled/recurring payments.

The distinction is similar to the distinction between a UPI alias and a UPI payment rail: PayNow is the familiar customer-facing alias-based service, while FAST is the underlying transfer infrastructure.

For high-value interbank settlement, Singapore also operates **MEPS+**, the Monetary Authority's real-time gross settlement system for Singapore-dollar payments and securities-related settlement. FAST and MEPS+ serve different payment needs.

In 2026, MAS and the Association of Banks in Singapore published PayNow Generation 2 reports describing an implementation roadmap to improve interoperability and business/government payment experiences. Cross-border linkages also connect PayNow with selected foreign instant-payment systems, including India's UPI.

Sources: [MAS — PayNow](https://www.mas.gov.sg/development/e-payments/paynow) · [MAS — Payments and settlement systems](https://www.mas.gov.sg/development/payment-systems) · [ABS — PayNow](https://www.abs.org.sg/consumer-banking/pay-now)

---

## 21. Australia — New Payments Platform, PayID, Osko, and PayTo

Australia's **New Payments Platform (NPP)** launched in 2018. It is a 24/7 fast-payment infrastructure using ISO 20022. Australian Payments Plus describes a distributed architecture of **Payment Access Gateways** that route and exchange messages between each other.

The NPP is not one customer app. It supports multiple services:

- **PayID:** An alias layer that can map a mobile number, email address, ABN, or organisational identifier to a bank account.
- **Osko:** A payment service/overlay that provides a fast account-to-account payment experience over NPP.
- **PayTo:** A service for digitally authorising payment agreements, including recurring and business payment arrangements.
- **NPP:** The underlying infrastructure and message-exchange platform.

### 21.1 Settlement

The Reserve Bank of Australia's Fast Settlement Service (FSS) settles NPP payments in real time in central-bank money between participating financial institutions' Exchange Settlement Accounts. Australian Payments Plus says there is no NPP-wide transaction ceiling; individual financial institutions may impose their own customer/payment limits.

This is a major contrast with UPI's scheduled net settlement cycles: NPP payments are individually settled through the RBA's FSS.

Sources: [Australian Payments Plus — NPP FAQs](https://www.auspayplus.com.au/solutions/npp-resources-faqs) · [Reserve Bank of Australia — Fast Settlement Service](https://www.rba.gov.au/payments-and-infrastructure/fast-settlement-service/)

---

## 22. Thailand — PromptPay

PromptPay is Thailand's national proxy-payment service, launched in 2016. It allows users to transfer money using registered identifiers such as a mobile number or national ID instead of manually entering a full bank account number. It is also used for government disbursements, merchant payments, and other digital-payment use cases.

A key architectural insight is that PromptPay's easy-to-use addressing layer is not the same thing as the central-bank large-value settlement system. Thailand's payment ecosystem includes National ITMX-operated retail payment infrastructure and BAHTNET, the Bank of Thailand's RTGS system. The detailed historical implementation model is described in a World Bank fast-payments case study; current deployment details should be checked against current Bank of Thailand and scheme documents.

The Bank of Thailand's public consumer information describes the registered-identifier model and fee tiers, while noting that many banks have waived digital transfer fees in practice. Do not assume one fee schedule universally applies to every channel or bank.

Sources: [Bank of Thailand — PromptPay](https://www.bot.or.th/en/financial-innovation/digital-finance/digital-payment/promptpay.html) · [Bank of Thailand — payment systems, including BAHTNET](https://www.bot.or.th/en/our-roles/payment-systems/Payment-systems.html) · [World Bank — Thailand PromptPay case study](https://fastpayments.worldbank.org/sites/default/files/2021-09/World_Bank_FPS_Thailand_PromptPay_Case_Study.pdf)

---

## 23. Mexico — SPEI

Mexico's **Sistema de Pagos Electrónicos Interbancarios (SPEI)** is operated by Banco de México. Banco de México describes SPEI as a real-time settlement system operating 24/7. It allows participants and indirect participants to send electronic transfers between accounts at different financial institutions in Mexican pesos.

The public flow is conceptually straightforward:

1. The sender instructs the transfer in their bank's app or website.
2. The sending institution validates and processes the instruction.
3. Banco de México receives, validates, verifies, and routes the order to the receiving institution.
4. The receiving institution verifies the order and credits the beneficiary.
5. The recipient can consult the electronic payment receipt (CEP) where applicable.

SPEI is a useful comparison because it is a central-bank-operated RTGS payment system. It differs from UPI's combination of a retail payment switch, alias addressing, and deferred net settlement between members.

Sources: [Banco de México — SPEI information](https://www.banxico.org.mx/servicios/spei_-informacion-banco-mex.html) · [Banco de México — SPEI technical information](https://www.banxico.org.mx/sistemas-de-pago/spei.html)

---

## 24. International comparison matrix

The table intentionally compares each country's *relevant layer* rather than pretending that all product names refer to the same thing.

| Jurisdiction | Retail instant payment service / rail | Alias or addressing service | Settlement model (high-level) | Publicly stated limit at research date |
|---|---|---|---|---|
| India | UPI | VPA / UPI ID, QR | Customer-facing instant posting; interbank net settlement through NPCI cycles and RBI RTGS settlement accounts | Ordinary P2P commonly ₹1 lakh; category-specific verified merchant caps up to ₹5 lakh |
| Brazil | Pix | DICT keys: CPF/CNPJ, phone, email, random key | SPI real-time gross settlement in central-bank money | No single universal consumer limit; participant risk limits apply |
| United States | FedNow | Bank/account routing; service-dependent addressing | Federal Reserve instant settlement service | USD 10m network cap; bank may set lower limit |
| United States | RTP | Participant routing and service rules | Prefunded network ledger backed by joint Fed account | USD 10m network cap; bank may set lower limit |
| Euro area / EU | SCT Inst scheme; TIPS and other mechanisms | IBAN plus Verification of Payee | TIPS settles in central-bank money 24/7; other compatible mechanisms also exist | Regulatory timing requirement: availability within 10 seconds; scheme limits depend on current rules and providers |
| United Kingdom | Faster Payments Service | Account number/sort code; Confirmation of Payee | UK retail interbank infrastructure; separate RTGS/CHAPS for high value | £1m FPS maximum; participant may set lower |
| Singapore | FAST with PayNow | Mobile, NRIC/FIN, UEN, QR | FAST retail instant transfers; MEPS+ for high-value RTGS | FAST participant/customer limits apply; bank-specific |
| Australia | NPP | PayID: phone, email, ABN, organisation ID | Individual real-time settlement in central-bank money through RBA FSS | No NPP-wide ceiling stated by AP+; banks set limits |
| Thailand | PromptPay ecosystem | Mobile / national ID / registered proxy | Retail switching and settlement arrangements; BAHTNET provides RTGS for high-value/final interbank settlement | Provider and transfer-type limits apply |
| Mexico | SPEI | Mainly account/CLABE-based destination information | Banco de México real-time settlement | Bank/customer limits may apply; SPEI's system design is 24/7 RTGS |

The most important conclusion is that **“instant” is a customer-visible latency property, not a complete description of the settlement model**. Two services can both display a successful payment in seconds and still have very different liquidity, settlement-finality, and participant-risk architectures.

---

# Part VI — Cross-border payments and interoperability

## 25. UPI beyond India

UPI is primarily a domestic INR payment system, but cross-border acceptance and remittance linkages have expanded. The RBI's 2026 Payment System Report identifies UPI QR acceptance/payment linkages in countries including Bhutan, France, Mauritius, Nepal, Qatar, Singapore, Sri Lanka, and the UAE, subject to the relevant corridor, bank, acquirer, and merchant arrangements. Availability in a country does not mean every merchant or every bank there accepts UPI.

### 25.1 UPI–PayNow linkage

The UPI–PayNow linkage between India and Singapore was launched in February 2023. It connects India's UPI ecosystem with Singapore's PayNow system for eligible cross-border person-to-person remittances. The important architectural idea is a **payment-system linkage**: the domestic systems remain governed by their own operators and rules, while a cross-border arrangement connects the participants and routes the eligible value transfer.

Cross-border transfers add complexities that domestic QR payments largely avoid:

- Foreign exchange conversion and exchange-rate disclosure.
- Sender/beneficiary eligibility and transaction purpose.
- AML/CFT and sanctions screening.
- Different operating hours, cut-offs, and exception procedures.
- Currency settlement and correspondent or prefunded liquidity.
- Cross-border consumer protection and dispute handling.
- Different participant identifiers and data-protection regimes.

### 25.2 Project Nexus

Project Nexus is a multilateral initiative to connect domestic instant-payment systems to make cross-border payments more efficient. The basic idea is to build a common interlinking layer rather than requiring each domestic system to negotiate a bespoke one-off connection with every other system. The implementation and participating jurisdictions evolve; the RBI report discusses Nexus in the context of India's cross-border payment strategy.

Source: [RBI Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813)

---

# Part VII — Designing a payment system like an engineer

## 26. Reference architecture for a high-volume instant-payment platform

The following is a reference design for an instant-payment system. It is deliberately technology-neutral. It illustrates the engineering concerns that any national or large-scale payment network must address; it is not a claim that UPI's proprietary internal deployment uses these exact services.

```mermaid
flowchart TB
    subgraph ClientLayer[Customer and merchant clients]
        Mobile[Mobile banking / TPAP]
        Web[Internet banking / merchant checkout]
        QR[QR / NFC / feature-phone channel]
    end

    subgraph ParticipantLayer[Participant institutions]
        API[Participant gateway]
        Auth[Customer authentication and device binding]
        Risk[Risk / fraud / limits engine]
        Core[Core banking / account ledger]
        Journal[Durable transaction journal]
        API --> Auth --> Risk --> Core
        Core --> Journal
    end

    subgraph NetworkLayer[Payment network / switch]
        Ingress[Authenticated message ingress]
        Validate[Schema, signature, replay and participant validation]
        Resolve[Address / alias resolution]
        Route[Routing and transaction coordinator]
        State[(Durable transaction state)]
        Rate[Rate limits / circuit breakers / participant health]
        Ingress --> Validate --> Rate --> Route
        Route <--> Resolve
        Route <--> State
    end

    subgraph OpsLayer[Operational and settlement services]
        Queue[Exception and retry queues]
        Clearing[Clearing / net-position engine]
        Settlement[Settlement interface]
        Recon[Reconciliation and dispute platform]
        Audit[Audit, metrics, tracing, security operations]
        Queue --> Recon
        Clearing --> Settlement
        Settlement --> Recon
        Route --> Audit
        State --> Audit
    end

    Mobile --> API
    Web --> API
    QR --> API
    API <--> Ingress
    Route <--> API
    Journal --> Recon
```

### 26.1 Ingress and participant trust

A payment network should not expose the financial switch as an unrestricted public internet endpoint. It needs to authenticate participants, validate message formats, enforce scheme rules, and protect against replay. Connectivity design may include private or restricted networks, participant certificates, mutual TLS, signed messages, network segmentation, and strict ingress controls.

The public interface and network edge must be treated as a hostile boundary even when the sender is a trusted member. A trusted bank can still send malformed, duplicated, misconfigured, or abusive traffic.

### 26.2 Routing and address resolution

A routing layer needs to resolve the destination institution and route to the correct participant. It must handle:

- Alias lookups and bank/participant routing.
- Account/IFSC-based destination routes where supported.
- Participant availability and maintenance state.
- Participant-level throttling and circuit breakers.
- Scheme-version compatibility.
- Failover without accidentally creating duplicate financial instructions.

Address lookup and payment initiation should be separate logical operations. A valid alias lookup is not an authorisation to debit the payer.

### 26.3 The transaction coordinator

The transaction coordinator maintains correlation between the original instruction and its replies. It records the participant that owns each financial action and the last reliable state known to the system.

A payment coordinator must answer questions like:

- Has this transaction already been processed?
- Is this a retry or a new payment?
- Has the payer-side debit been confirmed?
- Has the beneficiary-side credit been confirmed?
- Is the result final, pending, or unknown?
- Is a reversal appropriate under the rulebook?
- Which settlement cycle should include the transaction?

### 26.4 Durable journal and financial integrity

A payment journal should be append-oriented and auditable. It should preserve the original instruction, participant responses, state transitions, correlation references, and subsequent reversals/adjustments. It should not overwrite history by mutating a single `status` field and discarding the prior state.

A common design pattern is to write the financially relevant state transition and an outbound event into a transactional outbox. A worker later publishes the event to downstream systems. This avoids the classic dual-write problem where the database commits but the message broker publish fails, or vice versa.

### 26.5 Clearing and settlement are batch-sensitive systems

The clearing engine must group eligible transactions by participant, settlement window, and rule-defined categories; calculate net positions; identify exceptions; produce settlement files; and make reports available to participants. It needs reproducible calculations so that a disputed position can be re-derived from source records.

A settlement system must also monitor participants' liquidity. If a participant cannot fund its net debit obligation, the scheme must follow its rules for that condition; it cannot silently assume money exists.

### 26.6 Observability for a financial protocol

A national payment network needs more than average latency dashboards. Relevant metrics include:

- End-to-end success rate segmented by issuer, acquirer, PSP, app, merchant category, and transaction type.
- p50/p95/p99 latency for address validation, request/response, status check, and reversal.
- Participant timeout, decline, and technical-decline rates.
- Unknown/pending transaction counts and age distributions.
- Duplicate instruction and idempotency-hit rates.
- Reversal volume and unresolved exception ageing.
- Settlement cycle completion, net debit/credit, and participant liquidity status.
- API polling and rate-limit rejection volume.
- Merchant reconciliation mismatches.
- Fraud loss and false-positive/false-negative measurements.

The system should preserve correlation IDs from client/app to PSP, switch, issuer bank, beneficiary bank, clearing file, and merchant order. Without correlation, incident response becomes guesswork.

---

## 27. The hard distributed-systems problems inside instant payments

### 27.1 Partial failure

A network timeout is not a transaction outcome. It is a failure to learn the outcome within a deadline. The bank may have committed the debit even when the caller received no response.

**Design rule:** Model `UNKNOWN` or `PENDING` explicitly. Do not map every timeout to `FAILED`.

### 27.2 Duplicate delivery

Message brokers, network clients, and financial gateways often retry. A message may be delivered more than once even when the sender intended one action.

**Design rule:** Make transaction processing idempotent at each participant boundary using stable transaction identifiers and durable deduplication records.

### 27.3 Exactly-once processing

Exactly-once semantics across independently operated banks are not achieved by a single database transaction. Each institution has its own ledger and failure modes.

**Design rule:** Use at-least-once delivery with idempotent application, explicit state transitions, controlled compensation, and reconciliation.

### 27.4 Atomicity across two bank ledgers

There is no ordinary ACID transaction spanning two unrelated banks' CBS databases and the payment switch. The protocol coordinates a sequence of actions and defines what happens if one leg fails.

**Design rule:** Document the financial state machine, participant responsibilities, timeout semantics, and reversal rules. Do not pretend that a cross-bank transaction is one distributed SQL commit.

### 27.5 Liquidity and settlement risk

A net settlement participant can accumulate an obligation larger than expected. It must fund the relevant settlement account at the correct time.

**Design rule:** Forecast net positions, alert before thresholds, manage prefunding/credit facilities where permitted, and treat settlement funding as a first-class treasury system.

### 27.6 Fraud and availability trade-offs

A payment network must be fast but cannot ignore fraud. Stronger controls add latency and friction; weaker controls may increase losses. A risk engine may need device, account, merchant, beneficiary, velocity, and behavioural signals.

**Design rule:** Apply risk controls at clearly defined layers. Keep non-critical enrichment asynchronous; define fail-open versus fail-closed policies explicitly for mandatory security checks.

### 27.7 Retry storms and thundering herds

During an outage, thousands of clients may repeatedly poll status or retry payment initiation. This can overwhelm the remaining healthy infrastructure and convert a local failure into a system-wide failure.

**Design rule:** Use exponential backoff with jitter where allowed, participant-aware rate limits, circuit breakers, load shedding, queues, and bounded status-enquiry policies. Follow the scheme's actual retry instructions rather than inventing your own retry schedule.

### 27.8 Hot keys and alias-directory traffic

A popular merchant QR or a large recipient may concentrate lookups and payments. A naive design can create hot partitions in directory or transaction storage.

**Design rule:** Cache safe non-sensitive routing metadata, partition by stable identifiers, and keep cache invalidation / alias lifecycle correct. A stale directory entry must not route funds to an old recipient.

### 27.9 Disaster recovery and consistency

A payment switch requires geographically separated recovery capability, data replication, tested failover, and clearly defined recovery-point/recovery-time objectives. But financial transaction failover must avoid a split-brain condition where both sites believe they are the sole processor for a transaction.

**Design rule:** Make leader/fencing rules, durable event replication, idempotency, and recovery procedures explicit. A multi-region design is only as safe as its consistency and reconciliation design.

---

## 28. What can go wrong? Failure scenarios and recovery thinking

| Scenario | What the user might see | What a robust system must do |
|---|---|---|
| Payer bank timed out before debit | Payment failed or pending | Check transaction status; ensure no debit was committed |
| Payer bank debited; beneficiary bank unavailable | Pending | Keep correlation state; retry/resolve under scheme rules; reverse if required |
| Beneficiary credited; response lost | Payer sees pending | Confirm via status/reconciliation; never blindly debit again |
| Duplicate RequestPay | Duplicate attempt | Deduplicate by transaction identity and idempotency rules |
| QR has wrong recipient | Payment succeeds to wrong person | Show beneficiary confirmation; allow user to inspect before approval; handle dispute/reporting |
| Merchant callback lost | Order appears unpaid to merchant | Server-side status check and settlement reconciliation |
| Merchant callback delivered twice | Two fulfilment events | Idempotent order fulfilment |
| Settlement file mismatch | Participant books disagree | Exception queue, back-office reports, adjustments and dispute process |
| Participant lacks settlement funds | Settlement exception | Liquidity escalation and rulebook-defined handling |
| API polling storm | Elevated latency and timeouts | Rate limit, backoff, queue system calls, block misuse |

### 28.1 Reversal, refund, chargeback, and dispute are not synonyms

- **Reversal:** A compensating action to undo or correct a payment leg under defined technical/business conditions.
- **Refund:** A merchant or payee returns money after a successful payment, often as a new credit transaction linked to the original purchase.
- **Chargeback / dispute:** A formal process to contest a transaction or reconcile a disputed financial outcome under scheme rules.
- **Failed transaction compensation:** A participant may be obligated to restore funds under applicable RBI/NPCI rules and timelines when a debit occurs without the corresponding credit.

The right path depends on the reason for the complaint. A customer who paid the wrong person is not in the same situation as a customer whose account was debited but whose intended recipient was never credited.

---

# Part VIII — A compact engineering comparison of settlement models

## 29. Gross settlement, deferred net settlement, and prefunded network ledgers

These are three concepts that explain much of the global landscape.

### 29.1 Real-Time Gross Settlement (RTGS)

Every payment is settled individually in central-bank money, as it is processed. The payer institution's settlement account is debited and the receiver institution's is credited. This minimises interbank credit exposure from unsettled payments but requires participants to manage liquidity continuously.

Examples: India's RTGS for eligible customer transfers, Mexico's SPEI, Eurosystem TIPS, Australia's FSS, and central-bank settlement services such as FedNow.

### 29.2 Deferred Net Settlement (DNS)

Payments are accumulated over a cycle, offset against each other, and settled in net. The scheme must manage participant exposures and settlement obligations. This can be liquidity-efficient but requires strong clearing, risk management, and settlement controls.

UPI's interbank settlement architecture uses NPCI-calculated net positions, with settlement through member banks' RBI accounts. Other national systems also use deferred-net models for retail payment schemes.

### 29.3 Prefunded network ledger

A network maintains participant ledger positions backed by funds placed in a central-bank account or other settlement arrangement. Transfers update positions in the network ledger, and those positions are backed by prefunded assets.

The Clearing House's RTP is an example: its network ledger positions are backed by a joint prefunded balance account at the Federal Reserve Bank of New York.

### 29.4 Why no model is automatically best

| Dimension | RTGS | Deferred net | Prefunded network ledger |
|---|---|---|---|
| Interbank settlement timing | Per payment | At defined cycles | Network ledger updates against prefunded balance |
| Liquidity demand | Continuous, transaction-by-transaction | Concentrated around settlement cycles | Prefund requirement and participant position management |
| Settlement risk | Low after individual final settlement; liquidity still matters | Requires management of net obligations and participant default exposure | Depends on prefunding, governance, ledger integrity and account structure |
| Retail experience | Can be instant | Can also be instant at customer layer | Can be instant |
| Engineering challenge | Liquidity and high-availability gross processing | Netting, clearing, settlement files, reconciliation, risk controls | Ledger consistency, prefunding, participant exposure and reconciliation |

---

# Part IX — Frequently asked questions

## 30. Is UPI a wallet?

No. Ordinary UPI payments are generally instructions to debit a linked bank account and credit a recipient's bank account. Certain PPI/wallet balances can participate in UPI under specific RBI rules, but that does not make UPI itself a wallet.

## 31. Is UPI the same as IMPS?

No. Both are NPCI-operated fast-payment products and they share historical and infrastructure lineage, but they have distinct scheme features, addressing, app integration, and operating rules. The RBI treats IMPS as a separate fast-payment system in its payment-system reporting.

## 32. If UPI is instant, why does a pending transaction exist?

Because the request, debit, credit, network response, and app notification are separate events across independent systems. A timeout can occur after one financial leg succeeds. Pending is a necessary state for resolving uncertain outcomes safely.

## 33. Why does UPI have a ₹1 lakh ordinary limit if a bank transfer can be much larger?

UPI is optimised for retail use and uses common scheme and risk limits. Higher-value payments may qualify for verified merchant categories, or the sender can use IMPS (up to the applicable cap), NEFT, or RTGS. Banks may set additional lower limits.

## 34. Why is RTGS minimum ₹2 lakh?

RTGS is designed for large-value transfers and gross settlement. RBI's current customer RTGS FAQ sets ₹2 lakh as the minimum and no upper ceiling. A bank may still impose channel or risk restrictions.

## 35. Is NEFT slower than UPI?

In customer experience, NEFT is batch-based with half-hourly processing, while UPI is designed for an immediate retail payment flow. RBI describes NEFT as near-real-time and 24×7, but it is not transaction-by-transaction gross real-time processing like RTGS.

## 36. Can a UPI payment be cancelled after pressing Pay?

Generally, a successfully initiated payment cannot simply be stopped by the payer. If the transaction is pending or failed, use the app/bank's status and complaint process. If money reached the wrong recipient, contact the bank promptly; recovery is not guaranteed.

## 37. Can I receive money by entering my UPI PIN?

No. Do not enter your UPI PIN to receive money. A UPI PIN is used to authorise a debit or certain account actions. Treat any caller or merchant telling you to enter your PIN to receive a refund/prize/payment as suspicious.

## 38. Does a UPI success screen prove that a merchant received the money?

A success screen should reflect the authoritative transaction status returned through the payment chain, but a merchant must still reconcile the transaction against its acquirer/provider records. For online orders, the merchant backend should verify status server-to-server and match amount and order reference. Never rely exclusively on a screenshot supplied by the customer.

## 39. Is Pix technically the same as UPI?

No. Both offer mobile-friendly account-to-account payments and aliases/QR, but their settlement architecture differs. Pix uses SPI for real-time gross settlement in central-bank money; UPI uses NPCI clearing and net settlement cycles for interbank obligations.

## 40. Are FedNow and RTP the same?

No. FedNow is operated by the Federal Reserve. RTP is operated by The Clearing House and uses a prefunded joint account model at the Federal Reserve to back its network ledger positions. Both provide instant payment capabilities but have different operators and settlement structures.

## 41. Is UPI based on blockchain?

No public evidence indicates that UPI is a blockchain-based payment network. It is a participant-based, centrally coordinated payment system with bank ledgers, a scheme switch, clearing, and settlement processes. A distributed database or multiple participant institutions do not automatically mean blockchain.

---

# Part X — The engineer's mental model

## 42. The whole payment can be pictured as three interlocking state machines

A useful way to remember the architecture is to separate three state machines:

1. **Customer payment state:** What does the user see—created, awaiting authentication, pending, successful, failed, or reversed?
2. **Participant financial state:** What happened in the payer's and beneficiary's bank ledgers—debit, credit, reversal, adjustment?
3. **Interbank settlement state:** What net or gross obligation exists between participants, and has it been settled in central-bank money or a prefunded settlement arrangement?

These three state machines are connected, but they are not identical. A UPI payment may be successful at the customer level while the participant's net obligation is still waiting for the next settlement cycle. A pending UI may coexist with a debit at one bank because the remote credit confirmation is unavailable. A settlement report may later resolve an uncertain transaction.

```mermaid
flowchart TB
    C[Customer state machine] <--> F[Participant financial state machine]
    F <--> S[Interbank settlement state machine]
    C --> UX[App / merchant status]
    F --> LEDGER[Bank CBS ledgers]
    S --> CB[Central-bank settlement accounts]
```

## 43. If you are building a payment product, remember these rules

- Never assume a timeout means a payment failed.
- Never assume an app callback is the bank's final financial truth.
- Never retry a debit without transaction correlation and idempotency.
- Never use a status endpoint as an unlimited polling loop.
- Never confuse a VPA, QR payload, or PayID with a bank account balance.
- Never confuse merchant MDR with a customer fee or transaction cap.
- Never confuse instant customer availability with final interbank settlement.
- Always reconcile the merchant's order ledger, provider's transaction report, participant records, and settlement output.
- Make every state transition auditable.
- Design for participant outages, late responses, duplicates, reversals, settlement exceptions, and fraud from the beginning.

The visible act of tapping **Pay** is a small moment. The engineering behind it is a carefully governed, multi-institution protocol that protects the integrity of money while moving at internet speed.

---

# Further reading and primary references

The references below prioritise central banks, NPCI, payment-system operators, and scheme bodies. Product help pages are used only for app-specific limit examples. The exact operating circular in force should always take precedence over an older explainer page.

## India — UPI, NEFT, RTGS, IMPS and regulation

1. [NPCI — UPI product statistics](https://www.npci.org.in/product/upi/product-statistics?financialYear=2026-27)
2. [NPCI — UPI FAQs](https://www.npci.org.in/what-we-do/upi/faqs)
3. [NPCI — UPI Settlement Process](https://www.npci.org.in/uploads/UPI_Settlement_Process_256f73e1df.pdf)
4. [NPCI — OC-222: UPI AUTH and dispute settlement-cycle segregation](https://www.npci.org.in/uploads/UPI_OC_No_222_FY_2025_26_Segregation_of_UPI_settlement_cycles_for_Auth_and_disputes_transactions_25534237a3.pdf)
5. [NPCI — OC-214: UPI API response-time revision](https://www.npci.org.in/uploads/UPI_OC_No_214_FY_2025_26_Reduction_in_response_time_of_UPI_Transaction_5d6cd9efe8.pdf)
6. [NPCI — OC-215: Check Transaction Status API usage and misuse controls](https://www.npci.org.in/uploads/UPI_OC_No_215_FY_2025_26_Streamlining_the_initiation_of_Check_Transaction_in_UPI_and_misuse_of_AP_Is_1_0c8b540f4f.pdf)
7. [NPCI — OC-215A: UPI API usage guidelines](https://www.npci.org.in/uploads/UPI_OC_No_215_A_FY_2025_26_Guidelines_on_usage_of_UPI_AP_Is_51f4521ef0.pdf)
8. [NPCI — OC-226: Additional UPI authentication methods](https://www.npci.org.in/uploads/UPI_OC_226_Introduction_of_Additional_Authentication_methods_in_UPI_ec075a3a14.pdf)
9. [NPCI — OC-185A: ₹5 lakh limit for specific UPI categories](https://www.npci.org.in/uploads/UPI_OC_No_185_A_FY_24_25_Implementation_of_Rs_5_Lakh_limit_per_transaction_for_specific_categories_in_UPI_054c82bc8b.pdf)
10. [NPCI — OC-185B: Higher limits for verified merchant categories](https://www.npci.org.in/uploads/UPI_OC_No185_B_FY_2025_26_Addendum_to_OC_185_A_Implementation_of_higher_per_transaction_limit_for_specific_categories_in_UPI_ba517a0902.pdf)
11. [NPCI — MDR on select UPI P2M transactions, 15 September 2026](https://www.npci.org.in/uploads/FA_Qs_Merchant_Discount_Rate_MDR_on_Select_UPI_P2_M_Transactions_58dba1d39e.pdf)
12. [RBI — Payment System Report 2026](https://www.rbi.org.in/Scripts/PublicationsView.aspx?id=23813)
13. [RBI — Payment Systems Booklet](https://rbi.org.in/SCRIPTS/PublicationsView.aspx?id=20315)
14. [RBI — RTGS FAQ, updated 14 October 2026](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/FAQRTGS15102026.pdf)
15. [RBI — NEFT FAQ, updated 20 November 2026](https://www.rbi.org.in/commonman/Upload/English/FAQs/PDFs/FAQNEFT20112026.pdf)
16. [RBI — UPI access for full-KYC PPIs via third-party apps, 27 December 2024](https://rbi.org.in/Scripts/RTGS_Notification.aspx?Id=12756)
17. [RBI — UPI Lite limit update](https://www.rbi.org.in/scripts/FS_Notification.aspx?Id=12752)
18. [RBI — Authentication Mechanisms for Digital Payment Transactions Directions, 2025](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12898)
19. [NPCI — IMPS product overview](https://www.npci.org.in/what-we-do/imps/product-overview)
20. [Google Pay India — UPI transaction limits](https://support.google.com/pay/india/answer/7359498?hl=en)
21. [PIB — UPI adoption statistics and government update](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2286608&lang=2&reg=48)
22. [RBI — Payment Systems Report 2025 (P2P/P2M limit-setting context)](https://rbi.org.in/scriptS/PublicationsView.aspx?id=23436)
23. [Moneycontrol — NPCI OC-220 and discontinuation of P2P collect requests from 1 October 2025](https://www.moneycontrol.com/technology/npci-to-stop-upi-person-to-person-collect-requests-from-october-to-combat-fraud-article-13449038.html)

## International instant-payment systems

24. [Banco Central do Brasil — Pix and the Central Bank's role](https://www.bcb.gov.br/en/financialstability/pixcentralbanksrole)
25. [Banco Central do Brasil — SPI](https://www.bcb.gov.br/en/financialstability/spi_en?ano=2026)
26. [Banco Central do Brasil — Pix](https://www.bcb.gov.br/en/financialstability/pix_en)
27. [BCB — DICT API documentation](https://www.bcb.gov.br/estabilidadefinanceira/pix/API-DICT.html)
28. [BCB — Pix API repository](https://github.com/bacen/pix-api)
29. [Federal Reserve — FedNow Service](https://www.frbservices.org/financial-services/fednow-service/about-fednow-service/)
30. [Federal Reserve — FedNow network limit increase](https://www.frbservices.org/news/press-releases/090525-fednow-transaction-limit-increase/)
31. [The Clearing House — RTP $10 million transaction limit](https://www.theclearinghouse.org/payment-systems/Articles/2024/12/Higher_10_Million_RTP_Network_Transaction_Limit_Empowers_New_Uses_12-04-2024)
32. [Federal Reserve — RTP joint account balances](https://www.federalreserve.gov/paymentsystems/files/interest_on_rtp_joint_balances.pdf)
33. [The Clearing House — RTP document library](https://www.theclearinghouse.org/payment-systems/rtp/document-library)
34. [European Central Bank — Instant Payments Regulation](https://www.ecb.europa.eu/paym/retail/instant_payments/html/instant_payments_regulation.ht.html)
35. [EUR-Lex — Regulation (EU) 2024/886](https://eur-lex.europa.eu/eli/reg/2024/886/oj/eng)
36. [European Central Bank — TIPS](https://www.ecb.europa.eu/paym/target/tips/html/index.en.html)
37. [European Payments Council — SEPA Instant Credit Transfer](https://www.europeanpaymentscouncil.eu/what-we-do/epc-payment-schemes/sepa-instant-credit-transfer-sct-inst/sepa-instant-credit-transfer)
38. [Pay.UK — Faster Payments limits](https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/transaction-limits/)
39. [Pay.UK — How Faster Payments work](https://www.wearepay.uk/what-we-do/payment-systems/faster-payment-system/how-faster-payments-work/)
40. [Monetary Authority of Singapore — PayNow](https://www.mas.gov.sg/development/e-payments/paynow)
41. [Association of Banks in Singapore — PayNow](https://www.abs.org.sg/consumer-banking/pay-now)
42. [Australian Payments Plus — NPP FAQs](https://www.auspayplus.com.au/solutions/npp-resources-faqs)
43. [Reserve Bank of Australia — Fast Settlement Service](https://www.rba.gov.au/payments-and-infrastructure/fast-settlement-service/)
44. [Bank of Thailand — PromptPay](https://www.bot.or.th/en/financial-innovation/digital-finance/digital-payment/promptpay.html)
45. [Bank of Thailand — payment systems, including BAHTNET](https://www.bot.or.th/en/our-roles/payment-systems/Payment-systems.html)
46. [World Bank — Thailand PromptPay case study](https://fastpayments.worldbank.org/sites/default/files/2021-09/World_Bank_FPS_Thailand_PromptPay_Case_Study.pdf)
47. [Banco de México — SPEI information](https://www.banxico.org.mx/servicios/spei_-informacion-banco-mex.html)

---

## Research and interpretation notes

1. **Public facts vs design inference:** Operator, participant roles, published limits, scheme circulars, and settlement schedule statements are drawn from the primary sources linked above. The reference architecture diagrams and many component-level design suggestions are engineering interpretations based on those documented responsibilities, not disclosures of any operator's private production topology.
2. **Limits are layered:** A scheme ceiling is not the same as the customer's bank limit, app limit, risk limit, rolling cumulative cap, merchant category limit, or onboarding cooling-off limit. Where an app page is cited, its rules are clearly labelled as that provider's description.
3. **Instant does not always mean gross settlement:** UPI, Pix, FedNow, RTP, TIPS, and NPP can all deliver fast customer experiences, but their settlement models differ. Read the settlement column rather than comparing app screenshots.
4. **Circulars change:** NPCI and RBI publish operating directions over time. When implementing a live payment product, read the current circulars and technical specifications, not only this article.
5. **No secrets or internal topology are assumed:** A national payment network may use clusters, replication, HSMs, dedicated networks, active-active processing, or other controls, but exact deployment facts should not be asserted without an authoritative public source.

*End of article.*
