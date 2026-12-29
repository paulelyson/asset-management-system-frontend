---
paths:
  - "src/environments/**"
  - "angular.json"
---

# Environments

`src/environments/environment.ts` is the **production** file. `fileReplacements` in `angular.json` swaps in
`environment.development.ts` for the dev configuration.

| Key | Development | Production |
|---|---|---|
| `api_url` | `http://localhost:3001`, the CMS backend. Never `:3000`, which is AMS | `''`. There is no deploy target yet |

The dev port is pinned to **4201** in `angular.json`. The CMS backend's CORS allows only that origin, and AMS's
`cms_url` points at it, so changing it is a three-repo change.
