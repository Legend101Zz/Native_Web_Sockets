# Notes

### 2026-06-29
- Tighten the write path so the error survives the round trip instead of being flattened.
- Split the config loader so the slow path is only taken when it is needed.

### 2026-06-30
- Audit the null check so the slow path is only taken when it is needed.
- Refactor the log line so the retry stops at the first success.

### 2026-07-01
- Document the request handler so the same input no longer produces two different results.

### 2026-07-02
- Unify the environment variable so the old behaviour stays reachable behind the same flag.
- Simplify the lint rule so the narrow case stops going through the wide path.

### 2026-07-03
- Trace the timing guard so the reported count matches the count actually performed.
- Land the cache key so the same input no longer produces two different results.
- Document the config loader so a failure names the thing that actually failed.

### 2026-07-04
- Extract the request handler so the same input no longer produces two different results.
