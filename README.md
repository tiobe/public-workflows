# public-workflows

Reusable GitHub Actions workflows (`on: workflow_call`) for TIOBE repositories.

This repository is **public** so that its workflows can be called from any TIOBE
repository — private or public — without cross-repo Actions access configuration.

Rules for contributing here, in decreasing order of importance:

- **Everything in this repository is world-readable.** Never commit credentials,
  tokens, internal hostnames or URLs, or anything else that should not be public.
  Secrets must always be passed in by the calling repository
  (`secrets: inherit` or explicit `secrets:` mappings) and referenced only via
  `${{ secrets.* }}`.
- Workflows here must only use the `workflow_call` trigger. They execute in the
  **calling** repository's context, with the caller's permissions and secrets —
  this repository itself has no secrets and runs nothing on its own.
