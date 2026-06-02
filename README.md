# Securing LearningSteps Mini Project

This repository documents the second LearningSteps security phase: moving an existing FastAPI/PostgreSQL workload from plain HTTP toward a secure HTTPS deployment with Azure Key Vault managed TLS material and identity-based access through Managed Identity.

## Project Goal

The goal is to prove that LearningSteps can be reached through HTTPS, that the self-signed TLS certificate is managed outside the application repository in Azure Key Vault, and that the application host accesses the vault through its own Azure Managed Identity instead of hardcoded credentials.

## What Was Built

- Azure resource group for the mini project
- Virtual network with a public API subnet and a private DB subnet
- Public API VM with Nginx HTTPS termination
- Private PostgreSQL VM without public IP
- Azure Key Vault with a self-signed certificate
- System-assigned Managed Identity on the API VM
- Key Vault RBAC assignments for the API VM identity
- FastAPI application deployed behind Nginx
- End-to-end HTTPS validation with database persistence

## Architecture

```mermaid
flowchart LR
    Browser["Browser / Client"]
    Internet((Internet))

    subgraph Azure["Azure resource group: rg-learningsteps-secure"]
        subgraph VNet["VNet: vnet-learningsteps-secure (10.20.0.0/16)"]
            subgraph PublicSubnet["Public subnet: snet-public-api (10.20.1.0/24)"]
                ApiVm["vm-api-learningsteps-secure<br/>Nginx + FastAPI<br/>Managed Identity"]
            end

            subgraph PrivateSubnet["Private subnet: snet-private-db (10.20.2.0/24)"]
                DbVm["vm-db-learningsteps-secure<br/>PostgreSQL<br/>No public IP"]
            end
        end

        KeyVault["Key Vault: kv-learningsteps-mjn89<br/>Certificate: learningsteps-tls"]
    end

    Browser -->|HTTPS 443| Internet --> ApiVm
    ApiVm -->|Local proxy 127.0.0.1:8000| ApiVm
    ApiVm -->|PostgreSQL 5432| DbVm
    ApiVm -->|Managed Identity token| KeyVault
    KeyVault -->|TLS certificate secret| ApiVm
```

## Final Validation

The deployment was validated with:

```powershell
curl.exe -k https://$apiIp/entries
```

Expected successful result:

```json
{
  "entries": [
    {
      "work": "Secured LearningSteps with HTTPS",
      "struggle": "Connected self-signed TLS certificate from Azure Key Vault through Managed Identity",
      "intention": "Document the security evidence for the mini project"
    }
  ],
  "count": 1
}
```

## Documentation

- [Complete implementation guide](docs/operations/complete-implementation-guide.md)
- [Evidence checklist](docs/evidence/evidence-checklist.md)
- [Architecture notes](docs/architecture/architecture-notes.md)

## Security Notes

- The self-signed certificate is acceptable for this learning project, but not for public production use.
- The private certificate key is not stored in the repository.
- The DB VM has no public IP address.
- The API VM uses Managed Identity to access Key Vault.
- Key Vault access is granted through specific RBAC roles instead of broad subscription-level permissions.

