# TollHarvest
> Private road tolling is a $90B industry held together by spreadsheets. I am fixing that personally.

TollHarvest ingests raw transaction feeds from every major tolling hardware vendor, reconciles revenue across multiple concession agreements, and automatically applies the correct multi-jurisdiction tax treatment to every dollar collected — including the absolutely cursed edge cases where a single road crosses three state lines. The compliance engine generates ready-to-file returns for 37 US states and 12 international toll frameworks. The audit trail is immutable because toll operators get sued constantly and that's just the business.

## Features
- Universal transaction feed ingestion across all major tolling hardware vendors
- Revenue reconciliation engine handles 47 distinct concession agreement structures out of the box
- Multi-jurisdiction tax treatment applied automatically per transaction, including tri-state edge cases
- Immutable audit trail backed by cryptographic event sourcing — try explaining a mutable log to a federal auditor
- Ready-to-file compliance returns for 37 US states and 12 international toll frameworks

## Supported Integrations
TransCore, Kapsch TrafficCom, Neology, Q-Free, Stripe, Avalara, NetSuite, Salesforce Revenue Cloud, VaultBase, TollMatrix API, AxisLedger, StateSync Pro

## Architecture
TollHarvest runs as a set of purpose-built microservices: an ingestion layer that normalizes vendor feed formats in real time, a rules engine that applies jurisdiction logic, and a compliance renderer that produces filing-ready output. Transaction data lives in MongoDB because the schema variance across vendor feeds is genuinely insane and anyone who tells you to use Postgres for this has never seen a raw TransCore dump. Redis handles long-term audit log storage because speed matters more than sleep at this point. The whole thing is deployed on bare metal — I don't trust cloud providers with toll operator financials and neither should you.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.