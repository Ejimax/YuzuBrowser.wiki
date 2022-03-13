# Berry Browser filter syntax

Berry Browser supports most of uBlock Origin filter syntax.

---

## Supported

These filters are not in uBlock Origin filter syntax, but are supported in Berry Browser.

- Entity in `$denyallow`
  - Example: `$denyallow=google.*,domain=example.com`
- Path in static extended filters
  - `*` and `^` are supported
  - Example: `example.com/path^##p`
- AdGuard CSS rules

---

## Not supported

These filters are in uBlock Origin filter syntax, but are not supported in Berry Browser.

### Static network filtering

- `!#include`
- `$cname`
- `$header`
- `$inline-script`
- `$inline-font`
- `$csp`
- `$removeparam`

### Static extended filtering

- Action operators
- Procedural cosmetic filters
- HTML filters
- Response header filtering

### Dynamic filtering

- Type-based rules
