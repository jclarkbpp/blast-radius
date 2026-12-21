```mermaid
flowchart LR
  A[Feature branch] --> B[Pull request]
  B --> C[CI: tests, lint, audit]
  B --> T[Terraform validation]
  B --> P[Preview deploy]
  C --> M[Merge to main]
  T --> M
  M --> D[CD: deploy]
  D --> S[Smoke test]
  S --> L[Live site]
  G[Grafana] -. monitors .-> L
  TF[Terraform apply, run locally] -. creates .-> L
```
