<!--
Sync Impact Report:
Version change: N/A → 1.0.0 (initial constitution)
Modified principles: N/A (new)
Added sections: Core Principles, Data Integrity & Transactions, Development Workflow, Governance
Removed sections: N/A
Templates requiring updates:
  ✅ plan-template.md - Constitution Check section updated with principle-specific gates
  ⚠️ spec-template.md - Verified: generic template, no changes needed (aligns with any constitution)
  ⚠️ tasks-template.md - Verified: generic template, no changes needed (aligns with any constitution)
Follow-up TODOs: None
-->

# AlugueI Constitution

## Core Principles

### I. Reservation Reliability (NON-NEGOTIABLE)
**MUST**: Never allow double-booking. All reservation operations MUST use database-level transaction isolation (at minimum SERIALIZABLE for critical paths) and optimistic/pessimistic locking as appropriate. Reservation conflicts MUST be detected atomically and rejected with clear error messages. All reservation state changes MUST be logged for auditability.

**Rationale**: Double-booking destroys user trust and business viability. Database transactions and proper locking are the only mechanisms that guarantee atomicity across concurrent requests.

### II. Test-First for Critical Paths (NON-NEGOTIABLE)
**MUST**: All reservation logic, availability checks, and conflict detection MUST have tests written before implementation. Tests MUST cover concurrent reservation scenarios, edge cases (overlapping dates, boundary conditions), and failure modes. Integration tests MUST verify transaction isolation behavior.

**Rationale**: Reservation reliability cannot be verified manually at scale. Automated tests are the only way to ensure correctness under concurrent load and edge cases.

### III. Data Integrity & Auditability
**MUST**: All reservation state changes MUST be timestamped and associated with the acting user. Critical operations (create, modify, cancel reservations) MUST be logged with sufficient context for debugging and audit. Database constraints MUST enforce referential integrity and business rules (e.g., check-in date < check-out date).

**Rationale**: When reservation issues occur, we need complete audit trails to diagnose and resolve disputes. Database constraints prevent invalid states that application code might miss.

### IV. User Role Separation
**MUST**: Locadores (property owners), Locatários (renters), and Gestores (managers) MUST have distinct permissions and access patterns. Role-based authorization MUST be enforced at the controller and model levels. Property approval workflows MUST be explicit and traceable.

**Rationale**: Clear role separation prevents unauthorized actions and ensures proper business process flow (e.g., properties must be approved before listing).

### V. Simplicity & Maintainability
**SHOULD**: Prefer Rails conventions over custom abstractions. Use ActiveRecord callbacks and validations judiciously—complex business logic belongs in service objects. Keep controllers thin, models focused, and views simple. Avoid premature optimization; measure before optimizing.

**Rationale**: Rails conventions reduce cognitive load and maintenance burden. Service objects make complex reservation logic testable and reusable.

## Data Integrity & Transactions

### Reservation Operations
- **MUST** use database transactions for all reservation create/update/delete operations
- **MUST** use SELECT FOR UPDATE or optimistic locking for availability checks
- **MUST** validate date ranges (check-in < check-out, no overlaps) at both application and database levels
- **SHOULD** use database-level CHECK constraints for date validation where possible

### Concurrency Control
- **MUST** handle ReservationConflictError gracefully with user-friendly messages
- **MUST** log all reservation conflicts for monitoring and analysis
- **SHOULD** implement retry logic with exponential backoff for transient conflicts

## Development Workflow

### Code Review Requirements
- **MUST** verify reservation logic changes include tests covering concurrent scenarios
- **MUST** verify transaction boundaries are correct for reservation operations
- **SHOULD** review for proper error handling and user feedback

### Testing Gates
- **MUST** pass all reservation-related tests before merging
- **MUST** run integration tests that simulate concurrent reservation attempts
- **SHOULD** verify performance under load for availability queries

### Deployment Approval
- Reservation logic changes **MUST** be reviewed by at least one senior developer
- Database migrations affecting reservation tables **MUST** be tested in staging with production-like load
- **SHOULD** monitor reservation conflict rates after deployment

## Governance

This constitution supersedes all other development practices. Amendments require:
1. Documentation of the proposed change and rationale
2. Review and approval from the project lead
3. Update to this document with version increment
4. Propagation of changes to dependent templates and documentation

All pull requests and code reviews **MUST** verify compliance with these principles, especially Principle I (Reservation Reliability). Complexity in reservation logic **MUST** be justified with performance or correctness requirements.

Use `.specify/templates/` for feature planning and specification templates that reference this constitution.

**Version**: 1.0.0 | **Ratified**: 2025-01-27 | **Last Amended**: 2025-01-27
