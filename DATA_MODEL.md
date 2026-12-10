# Data Model — Initial Logical Design

## 1. Modeling principles
- UUID primary keys.
- Foreign keys and database constraints.
- UTC timestamps.
- `NUMERIC(12,2)` or a reviewed precision for INR values; use Python `Decimal`.
- Store applied rate/rule snapshots on finalized bills.
- Preserve history; use status/void/correction records instead of destructive deletion.
- Include `community_id` on community-scoped records for future isolation.
- Add indexes based on real query patterns and explain plans.

## 2. Core entities
| Entity | Purpose |
|---|---|
| communities | Residential community / tenant boundary |
| buildings | Buildings within a community |
| flats | Units within buildings |
| profiles | User profile linked to identity provider subject |
| community_memberships | User's community role and status |
| flat_ownerships | Effective-dated ownership history |
| ownership_claims | Pending owner verification |
| ownership_transfers | Approved transfer workflow |
| registration_links | Hashed, scoped, expiring onboarding tokens |
| occupancies | Tenant occupancy history |
| manager_assignments | Time-bounded manager appointments |
| maintenance_rates | Effective-dated maintenance rates |
| water_rate_rules | Approved water calculation configuration |
| water_readings | Meter readings by flat and period |
| bills | Periodic bill header |
| bill_line_items | Maintenance/water/adjustment snapshots |
| payments | Immutable payment transactions |
| receipts | Receipt snapshot/number linked to payment |
| expenses | Incurred/paid expense records |
| expense_attachments | Private object references |
| notices | Published notices and audience scope |
| notice_reads | Read tracking |
| audit_logs | Sensitive action history |
| copilot_sessions | Optional conversation metadata with retention controls |
| copilot_tool_events | Tool request, authorization outcome and execution reference |

## 3. Key relationships
```mermaid
erDiagram
  COMMUNITIES ||--o{ BUILDINGS : contains
  BUILDINGS ||--o{ FLATS : contains
  COMMUNITIES ||--o{ COMMUNITY_MEMBERSHIPS : has
  PROFILES ||--o{ COMMUNITY_MEMBERSHIPS : joins
  FLATS ||--o{ FLAT_OWNERSHIPS : ownership_history
  PROFILES ||--o{ FLAT_OWNERSHIPS : owns
  FLATS ||--o{ OCCUPANCIES : occupancy_history
  FLATS ||--o{ WATER_READINGS : readings
  FLATS ||--o{ BILLS : billed
  BILLS ||--o{ BILL_LINE_ITEMS : contains
  BILLS ||--o{ PAYMENTS : receives
  PAYMENTS ||--|| RECEIPTS : produces
  COMMUNITIES ||--o{ EXPENSES : incurs
  COMMUNITIES ||--o{ NOTICES : publishes
  PROFILES ||--o{ AUDIT_LOGS : acts
```

## 4. Constraints to implement
- Unique building code within community.
- Unique flat number within building.
- One reading per flat per billing period unless an audited correction workflow is used.
- One bill per flat/period unless controlled reissue.
- Positive payment/expense amounts.
- Payment must reference a valid bill in the same community.
- Receipt number unique within agreed scope.
- No overlapping ownership periods unless co-ownership policy permits it.
- At most one active occupancy per flat unless co-tenancy is approved.
- At most one active manager appointment per community unless policy says otherwise.

## 5. Open schema decisions
- Ownership shares and multiple co-owners.
- Whether a user can belong to multiple communities.
- Exact billing-period key and fiscal-year conventions.
- Water-reading units and meter rollover.
- Receipt numbering scope and format.
- Retention period for audit and copilot records.
