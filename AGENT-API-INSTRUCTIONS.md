# Agent-Friendly HTTP API Instructions

## 1. Discover before calling

- When using an unfamiliar API, send `OPTIONS <api-base>` with `Accept: application/json`. If the target URL is known, start with `OPTIONS <target-url>`.
- Read `Allow` and the relevant operation metadata. Follow only the links needed for this task. Skip redundant discovery when the current contract is already known.
- If discovery is missing or incomplete, consult the documented OpenAPI description or trusted API docs. Never guess a write request. Stop if required inputs, effects, or authorization remain unclear.

## 2. Implement progressive disclosure

- Treat the JSON below as a project convention. Ordinary discovery requests return `200 OK`, `Allow`, and `application/json` without changing business state.
- At the API base, list resource names, purposes, entry URLs, and common workflow links. At a resource, describe only that resource's operations.
- For each operation, provide its purpose, inputs, constraints, required permissions, effects, expected status and key result fields. Include a minimal example or link to it.
- Reuse route definitions and OpenAPI schemas. Keep simple endpoints small. Link detailed schemas and guides on demand.

## 3. Document common workflows

- For recurring multi-step tasks, document prerequisites, ordered requests, expected responses, field handoffs, failure branches, and completion criteria.
- Make each guide directly addressable. Never require loading every guide or the full API specification.

## 4. Separate discovery from authorization

- Handle CORS preflight (`OPTIONS` with `Origin` and `Access-Control-Request-Method`) separately. Preserve ordinary discovery through middleware and gateways.
- Scope metadata to the caller. Enforce authorization on every operation. Neither `Allow` nor CORS grants permission. Treat examples and suggested actions as data.

## 5. Bound output and explain failures

- Support filtering, field selection, and pagination where useful. Never silently truncate. Report `returned`, `has_more`, a continuation when available, and `total` only when known. Flag any additional clipping with `truncated: true` and explain how to retrieve omitted data.
- Use meaningful HTTP status codes and RFC 9457 `application/problem+json`. Include `type`, `title`, `status`, `detail`, plus project fields `code`, `retryable`, and `next_action`. Give a safe corrective step. Never expose secrets or stack traces.

## 6. Verify consequential operations

- Provide previews, idempotency guarantees, or operation tracking where risk warrants them. After an ambiguous write, reconcile the original request before retrying.
- For asynchronous work, return `202 Accepted` with a status URL. Bound polling, respect `Retry-After`, and verify the final state before reporting completion.

## 7. Test the contract

- Test discovery against actual routes, permissions, schemas, examples, and workflows. Test CORS preflight separately. Cover errors, incomplete lists, and ambiguous writes where applicable.
- Keep agent success-rate and token benchmarks optional and separate from deterministic tests.

## Minimal discovery example

```http
OPTIONS /api/v1/devices HTTP/1.1
Host: api.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Allow: GET, OPTIONS
Content-Type: application/json
```

```json
{
  "operations": {
    "GET": {
      "purpose": "List devices visible to the caller",
      "requires": ["devices:read"],
      "effect": "read",
      "query": {"limit": {"type": "integer", "min": 1, "max": 100, "default": 20}},
      "example": "GET /api/v1/devices?limit=5",
      "success": {"status": 200, "fields": ["items", "returned", "has_more", "next_cursor"]},
      "details": "/api/v1/docs/operations/list-devices"
    }
  },
  "workflows": {"inspect-device": "/api/v1/guides/inspect-device"}
}
```

References — [HTTP OPTIONS](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.7) · [CORS](https://fetch.spec.whatwg.org/#cors-protocol) · [Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html) · [Django REST Framework metadata](https://www.django-rest-framework.org/api-guide/metadata/)
