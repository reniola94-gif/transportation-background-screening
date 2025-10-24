# Transportation Background Screening

Verification platform for transportation background screening companies. Manages employment history checks, driving record verification, drug testing coordination, and comprehensive reporting.

## What This Does

Screenings initiate with applicant and employer principals linked together. Employment verification tracks multiple past positions with years of service and verification status. Driving record checks capture license information, violation counts, and accident history with clean/flagged status. Drug test results store test types and outcomes with cryptographic lab verification hashes.

Each screening progresses through stages - employment checks, driving records, drug tests - before final completion. The four-map structure keeps screening metadata separate from detailed verification results. Timestamps on every action create an audit trail for compliance requirements. Pretty straightforward implementation that should cover most use cases for transportation hiring workflows.
