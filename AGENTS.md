# Project instructions

This is the flagship portfolio project “End-to-End GitOps Cloud Platform on AWS EKS.”
Preserve its existing work, architecture, and learning stages. Do not access or modify
the separate `platform-demo-app` repository.

## Working approach

- Handle one focused, production-relevant task at a time.
- Inspect relevant files before editing. Keep changes scoped and avoid unrelated
  refactoring or repeated checks.
- Before editing, briefly explain the intended changes.
- After editing, run relevant local validation or tests, then show the exact diff
  and results.
- Do not commit, push, reset, revert, delete files, or change Git history without
  explicit approval.

## Infrastructure and sensitive data

- Never run `terraform apply`, `terraform destroy`, or provision or delete AWS
  resources without explicit approval.
- Treat commands that could be destructive, costly, or affect AWS as requiring
  explicit approval before running.
- Do not print, expose, or commit secrets, credentials, tokens, or Terraform state.
  Avoid reading state and credential files; redact sensitive values from command
  output.
- Prefer local, read-only inspection and validation where possible.
