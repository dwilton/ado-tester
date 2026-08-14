# Test Execution and Evidence Reference

Use this reference when executing approved manual cases with Computer Use or preparing an execution report.

## Preflight

Confirm before the first state-changing action:

- exact environment and tenant
- build or version under test when available
- authenticated browser session
- required test roles and how role switching will occur
- starting state and disposable test data
- expected notifications or external integrations
- cleanup method
- whether results should be recorded in Azure DevOps
- whether defect creation is approved

If credentials must be entered or changed, follow the Computer Use skill's authentication and confirmation rules. Never request credentials in chat.

## Execution Loop

For each case:

1. Read the complete case and validate its preconditions.
2. Record the start time, environment, role, and test-data identifier.
3. Perform one documented action.
4. Re-read the current UI state.
5. Compare the observed result with the expected result.
6. Capture evidence at critical completion points and at the first mismatch.
7. Stop the case when continuing would corrupt evidence, compound side effects, or invalidate later steps.
8. Assign a result using the definitions below.
9. Perform documented cleanup when safe.

Do not rely on stale element identifiers. Re-inspect the application after navigation, submission, dialogs, and workflow transitions.

## Result Definitions

- `Passed`: every expected result was observed and the final state is correct.
- `Failed`: at least one expected result contradicted observed product behaviour.
- `Blocked`: execution could not determine product correctness because a precondition, environment, permission, dependency, or configuration was unavailable.
- `Not Run`: execution did not start.

Do not mark an environmental error as a product failure. Do not mark a partial execution as Passed.

## Evidence

Capture enough evidence to reproduce and diagnose without collecting unrelated sensitive data:

- case ID and title
- timestamp and environment
- role used
- test-data identifier
- failing step number
- expected result
- actual result
- screenshot or other evidence reference
- relevant record, task, or workflow ID

Prefer a screenshot of the smallest useful UI region when possible. Avoid exposing credentials, personal data, unrelated records, or secrets.

## Defect Handoff

When defect creation is approved, include:

- concise defect title
- environment and build
- preconditions and role
- minimal reproduction steps
- expected and actual results
- evidence references
- affected test case and requirement IDs
- severity impact stated as evidence; do not invent priority policy

Check for an existing matching defect before creating another. Link the defect or record its ID in the execution report when possible.

## Run Summary

Report:

- plan and suite
- environment and build
- Passed, Failed, Blocked, and Not Run counts
- failed cases and defect IDs
- blocked cases and unblock requirements
- cleanup status
- coverage limitations and recommended reruns

If Azure DevOps manual-result write operations are unavailable, either record outcomes through the authorized Azure DevOps UI or provide this summary for the user to review and enter.
