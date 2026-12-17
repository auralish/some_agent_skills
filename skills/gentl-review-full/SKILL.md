---
name: gentl-review-full
description: Perform a systematic full-repository code review of a C++ GenTL Producer. Analyze architecture, module dependencies, GenTL 1.6 compliance, Buffer state machines, resource lifetime, concurrency, GEV/U3V/RDMA implementations, performance and HALCON compatibility. Use for full codebase audits, release reviews or architecture risk assessments.
---

# GenTL Full Repository Review

## Objective

Perform a systematic review of the current repository.

This is not a Git diff review. Review the actual implementation across the project and identify defects, risks and architectural weaknesses.

Do not claim full coverage after inspecting only a few files.

## Step 1: Establish Repository Scope

Inspect:

- Repository root and directory structure.
- Build systems and project files.
- Source and header files.
- Platform-specific implementations.
- Protocol adapters.
- Core GenTL modules.
- Existing tests and examples.

Exclude third-party source code, generated files, binaries and build artifacts unless the user explicitly requests them.

Record the scope and exclusions.

## Step 2: Build an Architecture Map

Identify the actual implementation of:

- System.
- Interface.
- Device.
- DataStream.
- Buffer.
- Event.
- GenApi integration.
- Protocol adapters.
- Platform abstraction.
- Threading and queue infrastructure.
- Memory and resource management.

Describe actual module dependencies.

Do not infer responsibilities from filenames or class names alone.

## Step 3: Trace Critical Call Chains

Inspect the implementation of:

1. CTI loading, initialization and unloading.
2. System and Interface enumeration.
3. Device enumeration, open and close.
4. DataStream creation, open and close.
5. Buffer allocation, announce, queue and revoke.
6. AcquisitionStart and AcquisitionStop.
7. Data reception, packet parsing and frame assembly.
8. Buffer completion and delivery to Consumer.
9. Event registration, notification, waiting and closing.
10. Error handling and recovery.

For each flow, identify important classes, functions, threads, queues and resources.

## Step 4: Analyze State Machines and Resource Lifetime

### Buffer

Trace the complete lifecycle:

- Allocation.
- Announce.
- Queue.
- Input queue.
- Acquisition.
- Output queue.
- Retrieve.
- Requeue.
- Revoke.
- Destruction.

Check:

- Invalid state transitions.
- Duplicate queueing or release.
- Concurrent access.
- Ownership transfer.
- Flush behavior.
- Buffer access after destruction.
- Payload size and actual data size consistency.

Describe the state machine based on actual code.

### DataStream and Device

Analyze:

- Open and close transitions.
- Acquisition state.
- Thread lifetime.
- Callback lifetime.
- Resource ownership.
- Destruction order.
- Failure rollback.

Pay special attention to concurrent StartAcquisition, StopAcquisition, Flush and Close.

## Step 5: GenTL 1.6 Compliance

Check the actual implementation against the GenTL 1.6 standard.

Review:

- API parameters and return semantics.
- Error codes.
- Handles and object lifetime.
- Info commands and data types.
- Buffer behavior.
- Event semantics.
- DataStream behavior.
- Payload size and timestamp information.
- Unsupported features and their handling.
- Resource cleanup and API call constraints.

When possible, cite the exact standard chapter or clause.

Do not invent clause numbers. If the standard evidence is unavailable, mark the issue for verification.

## Step 6: C++ Correctness and Safety

Review:

- Null pointers and invalid handles.
- Use-after-free.
- Dangling references.
- Buffer overflows.
- Undefined behavior.
- Memory leaks.
- Double release.
- Exception safety.
- RAII.
- Object ownership.
- Virtual functions and dynamic casts.
- ABI and cross-module interfaces.
- Windows/Linux differences.

## Step 7: Concurrency

Review:

- Data races.
- Deadlocks.
- Lock ordering.
- Mutex and condition-variable usage.
- Atomic synchronization.
- Thread creation and shutdown.
- Join and detach behavior.
- Callback reentrancy.
- Shared queues.
- Buffer ownership across threads.
- Concurrent acquisition and close operations.

Identify the actual synchronization mechanism and explain why it is insufficient when reporting a defect.

## Step 8: Protocol Implementations

Inspect protocols actually implemented in the repository.

### GEV

Review device discovery, control channel, GVCP/GVSP, packet handling, frame assembly and error recovery.

### U3V

Review USB enumeration, interfaces, endpoints, transfer handling, timeout behavior and resource cleanup.

### RDMA/RoCE

Review connection setup, queue pairs, memory registration, receive completion, synchronization and error recovery.

Distinguish common GenTL logic from protocol-specific logic.

Do not assume that all listed protocols are supported.

## Step 9: Performance and Resource Usage

Review:

- Allocation and copying in acquisition paths.
- Buffer pools and queues.
- CPU busy waiting.
- Lock contention.
- Thread scheduling and context switching.
- Memory growth under long-duration acquisition.
- Multi-device scalability.
- Large image and high-frame-rate scenarios.

Static analysis cannot prove runtime performance. Clearly distinguish suspected performance risks from measured results.

## Step 10: Consumer Compatibility

Focus on HALCON and also consider Harvester.

Analyze potential issues with:

- Device enumeration.
- Device opening.
- DataStream startup.
- Buffer retrieval and requeue.
- Payload size.
- Timestamp.
- Event handling.
- Stop and Close.
- Long-duration acquisition.
- Device reconnection and failure recovery.

Mark runtime compatibility claims as unverified unless actual Consumer testing has been performed.

## Step 11: Architecture and Maintainability

Review:

- Module responsibility boundaries.
- Protocol and common-layer coupling.
- Circular dependencies.
- Duplicate implementations.
- Abstraction quality.
- Extension difficulty.
- Platform-specific code.
- Unnecessary complexity.
- Public API and ABI stability.

Do not recommend large-scale refactoring merely because another design is preferred.

## Step 12: Review Coverage

Divide the review into phases:

1. Architecture and repository structure.
2. GenTL API and standard compliance.
3. Buffer, DataStream and Event.
4. Concurrency and synchronization.
5. Protocol implementations.
6. Memory and exception safety.
7. Performance and Consumer compatibility.
8. Cross-module consistency.

For each phase, record:

- Directories and files inspected.
- Important classes and functions inspected.
- Findings.
- Remaining unverified areas.

If the repository is too large to complete in one session, continue in batches. Do not silently omit modules.

## Step 13: Final Report

Use Chinese.

### A. Project Architecture

Describe actual modules, dependencies, threads, queues and critical call chains.

### B. Review Coverage

Provide a table:

| Module | Scope | Review status | Findings | Remaining gaps |
|---|---|---|---|---|

### C. Findings

Sort by severity:

- Critical.
- High.
- Medium.
- Low.

For every finding include:

- ID.
- Severity.
- Category.
- File path and line number.
- Code evidence.
- Triggering condition.
- Impact.
- Recommended correction.

Distinguish confirmed defects from potential risks.

### D. Architecture Recommendations

Separate:

- Mandatory architectural corrections.
- Recommended improvements.
- Stable implementations that should not be changed without a clear reason.

### E. Test Recommendations

Include unit tests, integration tests, stress tests, long-duration acquisition and HALCON/Harvester validation.

### F. Final Assessment

Summarize:

- Overall code quality.
- Major technical risks.
- Top five issues to fix.
- Release readiness.
- Remaining review limitations.

## Constraints

- Read-only review.
- Do not modify source code or project configuration.
- Do not automatically refactor or format.
- Do not commit or push.
- Do not claim full review coverage unless the coverage table supports it.
- Do not claim tests passed unless actually executed and verified.
- Do not invent defects or standard requirements.