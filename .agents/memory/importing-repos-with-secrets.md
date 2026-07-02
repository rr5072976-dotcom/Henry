---
name: Importing external repos with leaked secrets
description: How to handle importing code from a GitHub repo that contains hardcoded OAuth client secrets or credential files
---

When a user asks to import/port code from an external repo (e.g. a cloned GitHub project) that contains hardcoded OAuth client_id/client_secret, API keys, or serialized credential/token files (e.g. `credentials.json`, `token.json`):

- Never copy the hardcoded secret values or the credential/token files into the new codebase, even into placeholder/example content.
- Replace hardcoded secrets with an empty runtime input (e.g. a blank textarea/form field) so the user supplies their own credentials at runtime, stored server-side (file-based or DB), rather than committed to source.
- Keep everything else about the original app's functionality/behavior/UI as a faithful port.

**Why:** the source repo had a real, working Google OAuth client_secret and project-scoped credentials.json checked into a file (`home.tsx` `PREFILLED_CREDENTIALS`), which would have been silently re-leaked into the new project if ported verbatim.

**How to apply:** when porting, grep the source for likely secret patterns (`client_secret`, `apiKey`, `token`, `.json` credential dumps) before writing any new file, and confirm after the fact with a repo-wide grep for the leaked value/prefix (e.g. `GOCSPX`) to ensure it never landed in the new code.
