# anotherme-apps

Canonical application catalog for [AnotherMe](https://github.com/MatousVavra/AnotherMe).

`apps.json` is the single catalog document Core reads from the store. It lists both the
first-party applications and community applications, each pinned by image digest:

```json
{
  "schema": 1,
  "apps": [
    {
      "id": "com.example.my-app",
      "version": "1.0.0",
      "title": "My app",
      "description": "One sentence on what it does.",
      "source_repository": "https://github.com/example/my-app",
      "image": "ghcr.io/example/my-app@sha256:<64 hex>",
      "digest": "sha256:<64 hex>",
      "permissions": ["llm"],
      "web": { "enabled": true, "path": "/" },
      "mcp": { "enabled": true, "path": "/mcp" },
      "health": { "live": "/health/live", "ready": "/health/ready" },
      "settings_schema": { "type": "object", "additionalProperties": false, "properties": {} },
      "requirements": { "memory_mb": 256, "cpu": 0.5, "pids": 64 }
    }
  ]
}
```

Every entry is a container application release pinned by image digest, not a tag:
Core refuses anything else, so an install always runs exactly the reviewed bytes.
`source_repository` points at the app's own repository, which is canonical for that
app's source. Core ships no local catalog; it refreshes this document from the official
URL on explicit request and caches the last good copy.

First-party entries use the reserved `io.anotherme.*` namespace and are maintained by the
AnotherMe owner in this same document. Community entries use their own reverse-DNS id.

To add or update an app: fork this repo, edit `apps.json`, and open a pull request. The
PR is the review gate - see `CONTRIBUTING.md` for what reviewers check. Users only ever
install releases listed here; pinning is the point of curation.
