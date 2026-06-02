# Screenshot Evidence

This folder contains visual evidence for the Securing LearningSteps mini project.

| File | Evidence type | What it proves |
| --- | --- | --- |
| `2026-06-02_10h50_25.png` | HTTPS smoke test | Nginx served `LearningSteps HTTPS OK` over HTTPS |
| `2026-06-02_11h20_55.png` | HTTPS application access | FastAPI Swagger UI is reachable over `https://<api-public-ip>/docs` |
| `2026-06-02_11h21_02.png` | HTTPS + DB persistence | `/entries` returns a persisted entry over HTTPS |
| `2026-06-02_11h21_34.png` | Key Vault certificate list | Certificate `learningsteps-tls` exists and is enabled |
| `2026-06-02_11h21_43.png` | Key Vault certificate version | The current certificate version is enabled and valid until 2027-06-02 |
| `2026-06-02_11h22_33.png` | Managed Identity | System-assigned identity is enabled on `vm-api-learningsteps-secure` |
| `2026-06-02_11h23_29.png` | Key Vault RBAC | VM managed identity has `Key Vault Secrets User` |
| `2026-06-02_11h23_36.png` | Key Vault RBAC | VM managed identity has `Key Vault Certificate User` |
| `2026-06-02_11h38_04.png` | Private DB VM | `vm-db-learningsteps-secure` has no public IP and uses private IP `10.20.2.4` |
