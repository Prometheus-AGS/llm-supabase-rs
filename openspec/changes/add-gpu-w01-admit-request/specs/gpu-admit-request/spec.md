## ADDED Requirements

### Requirement: Carry UAR placement decisions through the gateway and reserve one lease

The W01 owner SHALL satisfy the following contract. Add a disabled-by-default remote placement option, grant evaluator, admission errors, stable request identity, lifecycle events, atomic hold and lease journal.

#### Scenario: A01 R01

- **GIVEN** a locally eligible request
- **WHEN** submitted
- **THEN** local output completes and no rental appears.
- **AND** Record zero network calls and zero holds. Force local exhaustion with cloud forbidden and require a readable refusal.

#### Scenario: A02 R01, R08

- **GIVEN** missing consent, expired permission, restricted data, an unapproved region or an excessive quote
- **WHEN** dispatch is attempted
- **THEN** it fails before upload or create.
- **AND** Compare outbound capture, ledger and provider inventory. Change only the invalid field and expect the permitted synthetic case. Revoke a previously valid grant immediately before create, activation and dispatch in separate fixtures. At each point refuse the next effect, disclose no further input and independently reconcile any rental already created.

#### Scenario: A03 R02, R07

- **GIVEN** two simultaneous compatible jobs
- **WHEN** cold
- **THEN** one allocation and two distinct results appear.
- **AND** One external create and one hold. A different trust domain must never coalesce. Four waiting slots fill, then the next request is refused.

#### Scenario: A10 R08

- **GIVEN** 100 units and a 60-unit hold
- **WHEN** the 45-unit final receipt arrives twice
- **THEN** available, held and spent are 55, 0 and 45.
- **AND** One settlement in the independent journal. Inject a corrected invoice and require a linked adjustment. Race two 60-unit holds and accept only one.
