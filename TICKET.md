# Follow-up Ticket

**Title:** Add Database Index and Monitoring to Prevent Task API Performance Regression
**Priority:** P1 (High)
**Owner:** Backend Team

## Description

Following the incident on 2026-02-04 where three production issues were identified and fixed (intermittent 500 errors, slow task list, UI duplicates), we need to implement additional safeguards to prevent similar issues and improve system observability.

The immediate fixes addressed the symptoms, but we should add:
1. Database indexes to ensure query performance at scale
2. Monitoring and alerting to catch issues before customers report them
3. Additional test coverage for edge cases
4. Code quality improvements to prevent similar bugs

## Acceptance Criteria

### Database Performance
- [ ] Add composite index on `Tasks(UserId, CreatedAt)` to optimize the common query pattern
- [ ] Verify query execution plan uses the new index
- [ ] Benchmark query performance before/after index with 100k+ rows

### Monitoring & Alerting
- [ ] Add alerting for HTTP 500 error rate > 1% on any endpoint
- [ ] Add response time monitoring for `GET /api/tasks` (alert if p95 > 500ms)
- [ ] Add structured logging for all API requests (include headers, response time, status code)
- [ ] Create dashboard showing error rates, response times, and request volume

### Test Coverage
- [ ] Add test for malformed `X-Client-Timestamp` header (e.g., "not-a-date")
- [ ] Add test for very large `limit` parameter values
- [ ] Add test for non-existent `userId`
- [ ] Add frontend tests (Jest/Vitest) for state management in `main.js`
- [ ] Add integration test for concurrent task creation

### Code Quality
- [ ] Remove `X-Client-Timestamp` header requirement — use server-side `DateTime.UtcNow` only (simplifies API, removes client dependency)
- [ ] Remove dead code: the `Math.random()` logic in `main.js` that was causing the bug
- [ ] Add input validation middleware for all endpoints
- [ ] Consider adding API versioning for future breaking changes

## Notes / Context

### Relevant Code Areas
- `src/SupportEngineerChallenge.Api/Endpoints/TaskEndpoints.cs` — API endpoints
- `src/SupportEngineerChallenge.Api/wwwroot/main.js` — Frontend state management
- `src/SupportEngineerChallenge.Api/Data/AppDbContext.cs` — Database context (add index here)
- `tests/SupportEngineerChallenge.Tests/TaskApiTests.cs` — Unit tests

### Related Documentation
- `INCIDENT.md` — Full incident report with root cause analysis
- `RUNBOOK.md` — Diagnosis and verification procedures
- `artifacts/sample_api_log.txt` — Example error logs from the incident

### Suggested Index Migration

```csharp
// In AppDbContext.cs
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<TaskItem>()
        .HasIndex(t => new { t.UserId, t.CreatedAt })
        .HasDatabaseName("IX_Tasks_UserId_CreatedAt");
}
```

### Monitoring Recommendations
- Use Application Insights, Datadog, or similar APM tool
- Set up PagerDuty/Opsgenie alerts for critical thresholds
- Create weekly report of API performance metrics

## Definition of Done
- All acceptance criteria checked off
- Code reviewed and merged
- Deployed to staging and tested
- Deployed to production
- Monitoring dashboards verified working
- Documentation updated
