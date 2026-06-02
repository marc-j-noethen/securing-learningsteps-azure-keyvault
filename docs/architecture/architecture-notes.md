# Architecture Notes

## Objective

Secure the LearningSteps application by adding HTTPS, external certificate management, and identity-based access to Azure Key Vault.

## Main Components

| Component | Name | Purpose |
| --- | --- | --- |
| Resource group | `rg-learningsteps-secure` | Logical container for all mini-project resources |
| VNet | `vnet-learningsteps-secure` | Network boundary for the API and DB tiers |
| API subnet | `snet-public-api` | Hosts the public API VM |
| DB subnet | `snet-private-db` | Hosts the private PostgreSQL VM |
| API VM | `vm-api-learningsteps-secure` | Runs Nginx and FastAPI |
| DB VM | `vm-db-learningsteps-secure` | Runs PostgreSQL without public IP |
| Key Vault | `kv-learningsteps-mjn89` | Stores the self-signed TLS certificate |
| Certificate | `learningsteps-tls` | TLS material used by Nginx |

## Data Flow

1. A browser connects to the API VM over HTTPS on port `443`.
2. Nginx terminates TLS using the certificate retrieved from Azure Key Vault.
3. Nginx proxies the request to FastAPI on `127.0.0.1:8000`.
4. FastAPI connects to PostgreSQL on the private DB VM at `10.20.2.4:5432`.
5. The API VM uses its system-assigned Managed Identity to request a token from Azure Instance Metadata Service.
6. The API VM uses that token to read the certificate secret from Key Vault.

## Security Boundaries

| Boundary | Allowed Path | Security Decision |
| --- | --- | --- |
| Internet to API VM | TCP `443` | Only HTTPS is exposed publicly |
| Admin to API VM | TCP `22` from admin `/32` | SSH is restricted to the current admin IP |
| API subnet to DB subnet | TCP `5432` | PostgreSQL only accepts traffic from the API subnet |
| Internet to DB VM | None | DB VM has no public IP |
| API VM to Key Vault | Managed Identity + RBAC | No hardcoded vault credentials |

## Important Design Decisions

### VM + Nginx instead of Azure App Service

Azure App Service provides default HTTPS for `*.azurewebsites.net`, but that would use the platform certificate and not the self-signed certificate required by this mini project. A VM with Nginx made the TLS certificate flow explicit:

```text
Key Vault certificate -> VM Managed Identity -> local PFX/CRT/KEY -> Nginx HTTPS
```

### RBAC instead of Key Vault Access Policies

The Key Vault was created with:

```powershell
--enable-rbac-authorization true
```

This aligns with the assignment requirement to show role assignments such as `Key Vault Secrets User` and `Key Vault Certificate User`.

### Private DB VM

The database VM was created without a public IP. This keeps PostgreSQL away from direct internet exposure and makes the API VM the only intended path into the data tier.

