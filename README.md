# Security audit: pocoproject/poco

Date: 2026-12-02 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 2 issue(s): 2 high.

## Findings

### 1. [HIGH] Missing NULL check after allocation

**CWE-476** | `dependencies/pcre2/src/pcre2_maketables.c` line 77

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
uint8_t *yield = (uint8_t *)malloc(TABLES_LENGTH);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 2. [HIGH] Missing NULL check after allocation

**CWE-476** | `dependencies/pcre2/src/pcre2_maketables.c` line 85

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
malloc(TABLES_LENGTH));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---
