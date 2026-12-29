---
paths:
  - "src/environments/**"
  - "angular.json"
  - "nginx.conf"
  - "Dockerfile"
---

# Environments

`src/environments/environment.ts` is the **production** file. `fileReplacements` in `angular.json` swaps in
`environment.development.ts` for the dev configuration.

| Key | Development | Production |
|---|---|---|
| `api_url` | `http://localhost:3000` | `''`, on purpose. nginx serves the app and proxies `/api/` to the backend, so requests are same-origin |
| `cms_url` | `http://localhost:4201` | `''`, **still to be filled in**. Until it is, Register goes to this app's own `/register`, which redirects to `/borrow` |
| `school_name`, `logo_url` | set | set. Both go into the PDF report |

`nginx.conf` proxies to `http://nestjs-api:3000`, the backend's container name. The Docker commands are in
the comments at the top of the `Dockerfile`.
