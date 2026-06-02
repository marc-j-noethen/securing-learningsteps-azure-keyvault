# Evidence Checklist

Use this checklist to collect screenshots for the project submission and GitHub portfolio documentation.

## Required Evidence

### 1. HTTPS Access

Open one of these URLs in the browser:

```text
https://<api-public-ip>/docs
```

or:

```text
https://<api-public-ip>/entries
```

Expected result:

- Browser reaches the application over `https://`.
- A self-signed certificate warning may appear. This is acceptable for the assignment.
- After accepting the warning, the FastAPI Swagger UI or JSON API response is visible.

Screenshot target:

```text
Browser showing HTTPS access to LearningSteps
```

Captured evidence:

- `Screenshots/2026-06-02_11h20_55.png` shows the FastAPI Swagger UI over `https://<api-public-ip>/docs`.
- `Screenshots/2026-06-02_11h21_02.png` shows the `/entries` endpoint over HTTPS with a persisted database entry.
- `Screenshots/2026-06-02_10h50_25.png` shows the earlier Nginx HTTPS smoke test response `LearningSteps HTTPS OK`.

### 2. Key Vault Certificate

Azure Portal path:

```text
Key Vaults -> kv-learningsteps-mjn89 -> Certificates -> learningsteps-tls
```

Screenshot target:

```text
Certificate learningsteps-tls exists in Key Vault
```

Captured evidence:

- `Screenshots/2026-06-02_11h21_34.png` shows the Key Vault certificate list with `learningsteps-tls` enabled.
- `Screenshots/2026-06-02_11h21_43.png` shows the current certificate version, status, activation date, and expiration date.

### 3. Managed Identity

Azure Portal path:

```text
Virtual machines -> vm-api-learningsteps-secure -> Identity
```

Screenshot target:

```text
System assigned identity is On
```

Captured evidence:

- `Screenshots/2026-06-02_11h22_33.png` shows the system-assigned Managed Identity enabled for `vm-api-learningsteps-secure`.

### 4. Key Vault Role Assignments

Azure Portal path:

```text
Key Vaults -> kv-learningsteps-mjn89 -> Access control (IAM) -> Role assignments
```

Screenshot target:

```text
vm-api-learningsteps-secure identity has Key Vault Secrets User and Key Vault Certificate User
```

Captured evidence:

- `Screenshots/2026-06-02_11h23_29.png` shows the `Key Vault Secrets User` role assignment for the API VM managed identity.
- `Screenshots/2026-06-02_11h23_36.png` shows the `Key Vault Certificate User` role assignment for the API VM managed identity.

### 5. Private Database VM

Azure Portal path:

```text
Virtual machines -> vm-db-learningsteps-secure -> Overview
```

Screenshot target:

```text
DB VM has no public IP
```

Captured evidence:

- `Screenshots/2026-06-02_11h38_04.png` shows `vm-db-learningsteps-secure` with no public IP address and private IP `10.20.2.4` in the private DB subnet.

## Optional CLI Evidence

HTTPS validation:

```powershell
curl.exe -k https://$apiIp/entries
```

Expected result:

```json
{"entries":[...],"count":1}
```

Managed Identity token test:

```text
managed-identity-token-ok
```

Key Vault access test:

```text
https://kv-learningsteps-mjn89.vault.azure.net/secrets/learningsteps-tls/...
```

## Screenshot Inventory

| File | Evidence type | What it proves |
| --- | --- | --- |
| `Screenshots/2026-06-02_10h50_25.png` | HTTPS smoke test | Nginx served a response over HTTPS with the Key Vault certificate installed |
| `Screenshots/2026-06-02_11h20_55.png` | HTTPS application access | FastAPI Swagger UI is reachable through `https://<api-public-ip>/docs` |
| `Screenshots/2026-06-02_11h21_02.png` | HTTPS + database persistence | `/entries` returns the persisted test entry through HTTPS |
| `Screenshots/2026-06-02_11h21_34.png` | Key Vault certificate | `learningsteps-tls` exists and is enabled in Key Vault |
| `Screenshots/2026-06-02_11h21_43.png` | Certificate version | Current certificate version is enabled and has activation/expiration metadata |
| `Screenshots/2026-06-02_11h22_33.png` | Managed Identity | API VM system-assigned Managed Identity is enabled |
| `Screenshots/2026-06-02_11h23_29.png` | Vault RBAC | API VM identity has `Key Vault Secrets User` |
| `Screenshots/2026-06-02_11h23_36.png` | Vault RBAC | API VM identity has `Key Vault Certificate User` |
| `Screenshots/2026-06-02_11h38_04.png` | Private DB VM | DB VM has no public IP and uses private IP `10.20.2.4` |
