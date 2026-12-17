---
name: gentl-review-commit
description: Review the latest Git commit in a C++ GenTL Producer repository. Identify defects introduced by the commit, including C++ correctness, memory safety, concurrency, Buffer lifecycle, GenTL compliance, protocol behavior and Consumer compatibility. Use when reviewing the latest commit, recent changes, or a commit hash.
---

# GenTL Latest Commit Review

## Objective

Perform a strict code review of the latest Git commit.

The primary objective is to identify defects introduced by the commit, not to produce a general list of existing project problems.

## Step 1: Identify the Review Target

Run read-only Git commands to determine:

- Current branch.
- HEAD commit hash.
- HEAD commit message.
- Parent commit hash.
- Changed files.
- Commit diff and diff statistics.

Use the latest commit and its parent as the default comparison.

If the user explicitly provides a commit hash, review that commit instead.

If there is no valid parent commit, explain the limitation and do not assume a comparison range.

## Step 2: Understand the Changes

Inspect the complete diff.

For every meaningful change:

- Read the complete modified function.
- Read relevant class declarations.
- Inspect related header files.
- Trace important callers and callees.
- Inspect related state transitions.
- Inspect object ownership and lifetime.
- Check error and exception paths.

Do not restrict contextual inspection to changed lines. However, report only issues relevant to the requested commit review.

## Step 3: Review Checklist

### C++ Correctness

Check:

- Null pointers and invalid handles.
- Use-after-free and dangling references.
- Out-of-bounds access.
- Uninitialized variables.
- Undefined behavior.
- Incorrect type conversions.
- Incorrect virtual dispatch or object casting.
- Incorrect return values and error codes.

### Memory and Resource Management

Check:

- Object ownership.
- new/delete and malloc/free matching.
- RAII and exception safety.
- Double release and resource leaks.
- Resource cleanup on failure.
- Lifetime of buffers, threads, sockets, USB resources and RDMA resources.

### Concurrency

Check:

- Data races.
- Deadlocks.
- Lock ordering.
- Mutex and condition-variable usage.
- Atomic variable correctness.
- Thread shutdown and join behavior.
- Callback reentrancy.
- Concurrent StartAcquisition, StopAcquisition, Flush and Close.
- Access to destroyed objects.

### GenTL Semantics

Check relevant GenTL 1.6 behavior:

- Handle lifecycle.
- Module API semantics.
- Buffer Announce, Queue, Retrieve, Requeue and Revoke.
- Buffer state transitions.
- DataStream acquisition lifecycle.
- Flush behavior.
- Event registration and waiting.
- Payload size and timestamp information.
- Info command, InfoType and returned data length.
- Error codes and resource release semantics.

Use the project's available GenTL standard documentation when needed. Do not invent standard clauses.

### Protocol and Consumer Compatibility

Check relevant GEV, U3V and RDMA/RoCE changes.

Consider the impact on HALCON and Harvester.

Do not assume that a static code observation proves runtime incompatibility. Mark issues requiring runtime tests accordingly.

### Performance

Check:

- Unnecessary memory allocation or copying.
- Lock contention.
- Busy waiting.
- Excessive thread switching.
- Inefficient high-frequency acquisition paths.

## Step 4: Distinguish New and Existing Issues

Before reporting a finding:

1. Determine whether the problematic code was introduced or modified by the target commit.
2. If the issue existed before the commit, do not report it as a newly introduced defect.
3. If a changed line exposes an existing defect, explain the relationship.
4. If the evidence is insufficient, mark it as uncertain.

Do not report unrelated historical issues in the main findings list.

## Step 5: Severity

- Critical: Process crash, severe memory corruption, data corruption or core functionality unavailable.
- High: Acquisition failure, deadlock, serious race condition, resource leak or major compatibility failure.
- Medium: Confirmed logic error, boundary-condition error or measurable performance regression.
- Low: Minor defect or low-risk maintainability issue.

## Step 6: Output

Use Chinese.

### A. Commit Information

- Commit hash.
- Commit message.
- Parent commit.
- Changed files.
- Review scope.

### B. Overall Verdict

Choose one:

- Pass.
- Conditional Pass.
- Do Not Merge.

Explain the reason.

### C. Findings

Sort by severity.

For each finding, provide:

- ID.
- Severity.
- File path and line number.
- Problem description.
- Relevant code evidence.
- Triggering condition.
- Actual impact.
- Recommended fix.

Only report actionable findings.

### D. Unverified Risks

List issues that require runtime tests, logs or additional information.

### E. Recommended Actions

Separate mandatory fixes from optional improvements.

## Constraints

- Read-only review.
- Do not edit source files.
- Do not automatically format or refactor code.
- Do not commit or push.
- Do not claim tests passed unless actually executed.
- Do not invent findings to make the report look comprehensive.