# anotherme-apps

Community application index for [AnotherMe](https://github.com/MatousVavra/AnotherMe).

`apps.json` is the same catalog document Core validates at startup:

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
An entry's `id` is its reverse-DNS identity and must not use the first-party
`io.anotherme.*` namespace (first-party apps ship in Core's bundled catalog).
`source_repository` points at the app's own repository.

To add or update an app: fork this repo, edit `apps.json`, and open a pull
request. The PR is the review gate - see `CONTRIBUTING.md` for what reviewers
check. Users only ever install releases listed here; pinning is the point of
curation.
