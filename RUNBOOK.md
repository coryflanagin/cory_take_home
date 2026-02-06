# Runbook — SupportEngineerChallenge

## Service overview
- **Service:** SupportEngineerChallenge.Api
- **Purpose:** Minimal task tracker (create + list tasks)
- **Data store:** SQLite (`app.db` in the API working directory)

## Common commands

**Run locally**
```bash
cd src/SupportEngineerChallenge.Api
dotnet run
```

**Run tests**
```bash
dotnet test
```

## Key endpoints
- `GET /api/tasks?userId={id}&limit={n}`
- `POST /api/tasks`

---

## Issue #1: "Create task fails with 500"

### How to diagnose in production

**Logs to check:**
- API console logs / application logs for `FormatException` or `System.FormatException`
- Look for stack traces pointing to `TaskEndpoints.cs` and `DateTime.Parse`
- Sample error: `System.FormatException: String '' was not recognized as a valid DateTime`

**Queries/metrics:**
- Monitor HTTP 500 error rate on `POST /api/tasks`
- Check if failures are intermittent (~35% failure rate indicates this bug)
- Correlate failures with requests missing or having empty `X-Client-Timestamp` header

**What to look at:**
- Request headers in failed requests — check if `X-Client-Timestamp` is missing or empty
- Browser DevTools Network tab — inspect failed POST requests
- Server logs at the time of failure

### How to verify the fix

1. Restart the API after deploying the fix
2. Hard refresh the browser (Ctrl+Shift+R) to clear cached JavaScript
3. Create 15-20 tasks rapidly via the UI
4. **Expected:** All requests return 201 Created (no 500 errors)
5. Run the new unit tests:
   ```bash
   dotnet test --filter "CreateTask_ShouldReturn201_WhenTimestampHeader"
   ```
6. Verify both tests pass:
   - `CreateTask_ShouldReturn201_WhenTimestampHeaderMissing`
   - `CreateTask_ShouldReturn201_WhenTimestampHeaderEmpty`

### Mitigation / rollback plan

**If fix causes regression:**
1. **Immediate rollback:** Revert the changes to `TaskEndpoints.cs` and `main.js`
   ```bash
   git revert <commit-hash>
   ```
2. **Redeploy** previous version

**Temporary mitigation (if rollback not possible):**
- Add error handling middleware to return a friendlier error message instead of 500
- Disable the UI "Add Task" button temporarily while investigating

---

## Issue #2: "Tasks list is slow"

### How to diagnose in production

**Logs to check:**
- Application performance logs / APM traces
- Database query logs — look for queries loading entire `Tasks` table
- Memory usage spikes during `GET /api/tasks` requests

**Queries/metrics:**
- Response time for `GET /api/tasks` endpoint (p50, p95, p99)
- Database query execution time
- Memory allocation during request handling
- Total row count in `Tasks` table:
  ```sql
  SELECT COUNT(*) FROM Tasks;
  ```

**What to look at:**
- Check `WHERE` clause 
- SQL queries being executed — should filter by `UserId` at database level
- Compare response times with different dataset sizes

**Reproducing the issue:**
```bash
# Measure response time
curl -o /dev/null -s -w "Time: %{time_total}s\n" "http://localhost:5088/api/tasks?userId=user-001&limit=50"
```

### How to verify the fix

1. Restart the API after deploying the fix
2. Run the response time test:
   ```bash
   for i in {1..5}; do curl -o /dev/null -s -w "Time: %{time_total}s\n" "http://localhost:5088/api/tasks?userId=user-001&limit=50"; done
   ```
3. **Expected:** Consistent fast response times (<100ms for 50 rows)
4. Check logs — should see parameterized query with `WHERE UserId = @p0`
5. Run existing tests:
   ```bash
   dotnet test --filter "ListTasks_ShouldReturnOnlyRequestedUser"
   ```

### Mitigation / rollback plan

**If fix causes regression:**
1. **Immediate rollback:** Revert changes to `TaskEndpoints.cs`
   ```bash
   git revert <commit-hash>
   ```
2. **Redeploy** previous version (slow but functional)

**Temporary mitigation:**
- Reduce `TasksPerUser` in `appsettings.json` to decrease dataset size
- Add caching layer (Redis/in-memory) for frequently accessed user task lists
- Add database index on `UserId` and `CreatedAt` columns

---

## Issue #3: "Duplicates / wrong order after refresh"

### How to diagnose in production

**Logs to check:**
- Browser console logs for JavaScript errors
- Network tab — compare API response vs rendered UI

**What to look at:**
- Browser DevTools Console — check `state.tasks.length` after multiple refreshes
- Compare API response (should return ~50 items) vs UI display (may show 100, 150, etc.)
- Check for duplicate task IDs in the UI

**Reproducing the issue:**
1. Open browser DevTools Console
2. Refresh the task list 3-4 times
3. Verify in the UI or run the following in console:
   ```javascript
   console.log("Total tasks in state:", state.tasks.length);
   console.log("Duplicate IDs:", state.tasks.map(t => t.id).filter((id, i, arr) => arr.indexOf(id) !== i));
   ```
4. **Bug present if:** `state.tasks.length` grows with each refresh, duplicate IDs exist

### How to verify the fix

1. Hard refresh the browser (Ctrl+Shift+R) to load updated JavaScript
2. Select a user and note the task count
3. Click "Refresh" 5 times
4. **Expected:** Task count remains constant (no duplicates)
5. Verify in DevTools Console:
   ```javascript
   state.tasks.length  // Should be ~50, not growing
   state.tasks.map(t => t.id).filter((id, i, arr) => arr.indexOf(id) !== i)  // Should return []
   ```
6. Change users back and forth — tasks should update correctly without accumulation

### Mitigation / rollback plan

**If fix causes regression:**
1. **Immediate rollback:** Revert changes to `main.js`
   ```bash
   git revert <commit-hash>
   ```
2. **Redeploy** previous version

**Temporary mitigation:**
- Add a "Clear & Refresh" button that resets `state.tasks = []` before fetching
- Disable the Refresh button and force page reload instead
- Add client-side deduplication logic as a safety net:
  ```javascript
  state.tasks = items.filter((item, index, self) =>
    index === self.findIndex(t => t.id === item.id)
  );
  ```

---

## General rollback procedure

1. Identify the commit hash of the last known good version
2. Create a rollback branch:
   ```bash
   git checkout -b rollback-<issue>
   git revert <bad-commit-hash>
   git push origin rollback-<issue>
   ```
3. Deploy the rollback branch to production
4. Monitor error rates and performance metrics
5. Communicate status to stakeholders

## Contacts

- **On-call:** [Team Slack Channel]
- **Escalation:** [Engineering Lead]
- **Database issues:** [DBA Team]
