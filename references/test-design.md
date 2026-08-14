# Test Design Reference

Use this reference when drafting, reviewing, or publishing Azure DevOps Test Plans, suites, and manual test cases.

## Source Precedence

When sources conflict, prefer:

1. the user's latest explicit direction
2. confirmed requirements and acceptance criteria
3. current product documentation
4. existing approved test cases
5. observed behaviour, clearly labeled as observation rather than requirement

Do not invent business rules to fill gaps. Record material gaps as open questions or assumptions.

## Plan Template

Define:

- `Name`: concise product area or workflow boundary
- `Objective`: behaviour and risk the plan validates
- `Project`: confirmed Azure DevOps project
- `Iteration`: required publication target
- `Area`: optional ownership path
- `In scope` and `Out of scope`
- `Environment`: intended execution target
- `Entry criteria`: build, configuration, roles, and test data required
- `Exit criteria`: acceptable completion and failure thresholds
- `Sources`: requirement IDs and documentation links
- `Risks and assumptions`

Keep a plan coherent enough to execute and report independently. Split it when ownership, release cadence, environment, or workflow is materially different.

## Suite Design

Prefer static suites grouped by one stable dimension:

- lifecycle stage: Create, Manage, Review, Approve, Archive
- capability: Scheduling, Access Control, Versioning
- role: Reporter, Action Officer, Approver
- test level: Smoke, Regression, Negative, Integration

Avoid suites containing only one trivial case or mixing unrelated product areas.

## Test Case Template

Every execution-ready case should include:

- `Title`: `<area> - <observable behaviour>`
- `Priority`: numeric Azure DevOps priority
- `Purpose`: optional one-sentence risk statement
- `Role`
- `Preconditions`
- `Test data`
- numbered steps with one action and one observable expected result per row
- `Final state`
- `Cleanup`
- `Traceability`: requirement/work item ID and source link
- configuration or feature-flag dependencies

Use deterministic values and name disposable data predictably, for example `AUTOTEST-<date>-<case>`.

## Step Quality

Write steps so a tester unfamiliar with the feature can reproduce them.

Good step:

`Enter the ID POL-001 and submit|Submission is prevented and the duplicate-ID validation message is displayed.`

Weak step:

`Test duplicate IDs|Works correctly.`

For MCP publication, format steps as:

```text
1. First action|First expected result
2. Second action|Second expected result
```

Avoid using `|` inside the action or expected-result text because it is the field delimiter.

## Coverage Heuristics

For each significant capability, consider:

- happy path
- required-field and boundary validation
- role and permission enforcement
- workflow-state transitions and invalid transitions
- delegated and returned work
- integrations and related-item links
- access control and data visibility
- notifications and scheduled behaviour
- attachments or external links
- action history and system audit trail
- cancellation, archive, restore, or cleanup where applicable

Prioritize by user harm, compliance exposure, data integrity, permission risk, and frequency of use. Do not inflate the suite with cosmetic permutations that add little risk coverage.

## Review Checklist

Before requesting publication approval, verify:

- every case has a unique, searchable title
- every step has an observable expected result
- roles and preconditions are explicit
- destructive or externally visible actions are identified
- requirement links are confirmed rather than guessed
- duplicate or overlapping cases are reconciled
- case counts and estimated execution effort are stated
- unknown configuration is surfaced
