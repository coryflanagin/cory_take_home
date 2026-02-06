# Incident Summary

**Title:** Task Creation Failures, Slow List Performance, and UI Duplicate Display
**Date:** 2026-02-04
**Severity:** P1 (High) — Core functionality impacted, data integrity concerns

## Impact

- **Who was impacted:** All users of the Task Tracker application
- **Symptoms observed:**
  - ~35% of task creation attempts failed with HTTP 500 errors
  - Task list loading was slower than expected for all users (loading 60k rows into memory)
  - Users reported seeing duplicate tasks and incorrect ordering after clicking Refresh
  - Customer confusion and perception of data corruption/loss

## Detection

- **How we learned:** Customer support reports via three separate tickets:
  1. "Sometimes creating a task fails with a 500"
  2. "The tasks list is slow for some users"
  3. "We've seen tasks appear duplicated or out of order after refresh"
- **Supporting evidence:** Stack trace in `artifacts/sample_api_log.txt` showing `System.FormatException` on `DateTime.Parse`

## Timeline (UTC)
I would fill in these times as appropriate. For log related times, using Datadog or similar tool after locating customer issues in the logs. 

- **TBD** — First customer report received (500 errors on task creation)
- **TBD** — Second report received (slow task list)
- **TBD** — Third report received (duplicates after refresh)
- **TBD** — On-call engineer begins investigation
- **TBD** — Root cause identified for all three issues
- **TBD** — Fixes implemented and deployed
- **TBD** — Verification complete, incident resolved

## Root Cause

### Issue #1: Intermittent 500 Errors on Task Creation
- **What happened:** The `POST /api/tasks` endpoint required an `X-Client-Timestamp` header to parse as a DateTime
- **Why it failed:** The frontend JavaScript (`main.js`) randomly sent an empty string for this header ~35% of the time (`Math.random() > 0.35`)
- **Technical cause:** `DateTime.Parse("")` throws `System.FormatException`, which was unhandled, resulting in HTTP 500

### Issue #2: Slow Task List
- **What happened:** The `GET /api/tasks` endpoint loaded the entire Tasks table (60,000 rows) into memory before filtering
- **Why it was slow:** Code used `ToListAsync()` first, then applied `.Where()` filter in C# memory instead of pushing the filter to the database
- **Technical cause:** Inefficient query pattern — should filter at database level, not in-memory

### Issue #3: Duplicates and Wrong Order After Refresh
- **What happened:** Each time the user clicked Refresh, tasks accumulated in the UI instead of being replaced
- **Why it happened:** The JavaScript code used `state.tasks.concat(items)` which appended new results to existing state
- **Technical cause:** Should have been `state.tasks = items` (replace) not `state.tasks = state.tasks.concat(items)` (append)

## Mitigation / Resolution

### Immediate Fixes Applied:

**Issue #1 (500 errors):**
- Backend (`TaskEndpoints.cs`): Added null/empty check with fallback to `DateTime.UtcNow`
  ```csharp
  var createdAt = string.IsNullOrWhiteSpace(clientTimestamp)
      ? DateTime.UtcNow
      : DateTime.TryParse(clientTimestamp, out var parsed) ? parsed : DateTime.UtcNow;
  ```
- Frontend (`main.js`): Always send valid timestamp instead of randomly sending empty string

**Issue #2 (slow list):**
- Refactored query to filter at database level:
  ```csharp
  var filtered = await db.Tasks
      .AsNoTracking()
      .Where(t => t.UserId == userId)
      .OrderByDescending(t => t.CreatedAt)
      .Take(limit)
      .ToListAsync();
  ```

**Issue #3 (duplicates):**
- Changed `state.tasks = state.tasks.concat(items)` to `state.tasks = items`

## Verification

- **Issue #1:** Created 20+ tasks rapidly — all returned 201 Created (no 500 errors)
- **Issue #1:** Added and ran two new unit tests:
  - `CreateTask_ShouldReturn201_WhenTimestampHeaderMissing` — PASSED
  - `CreateTask_ShouldReturn201_WhenTimestampHeaderEmpty` — PASSED
- **Issue #2:** Response times measured at 80-135ms (acceptable for 50 rows)
- **Issue #2:** Existing test `ListTasks_ShouldReturnOnlyRequestedUser` — PASSED
- **Issue #3:** Clicked Refresh 5+ times — task count remained constant at ~50, no duplicates
- **Issue #3:** Verified `state.tasks.length` in browser console does not grow with refreshes

## Follow-ups / Action Items

- [ ] Add database index on `Tasks(UserId, CreatedAt)` for better query performance at scale
- [ ] Add integration tests for edge cases (malformed timestamps, concurrent requests)
- [ ] Consider removing `X-Client-Timestamp` header requirement entirely — use server time only
- [ ] Add frontend unit tests (Jest/Vitest) to catch state management bugs
- [ ] Implement request logging/tracing for faster incident diagnosis
- [ ] Add monitoring/alerting for HTTP 500 error rate spikes
- [ ] Review other endpoints for similar in-memory filtering anti-patterns
- [ ] Document the incident in team knowledge base for future reference
