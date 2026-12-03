# Day 08 — Towel on the Sunbed

- **Domain:** Cloud Security (Azure)
- **Target:** Resort Azure Environment (Service Principal & Key Vault)
- **Objective:** Authenticate to Azure using discovered Service Principal credentials, enumerate accessible resources, and retrieve secrets from Azure Key Vault.

---

## Core Concepts

- **Azure Service Principals (SPN):** Non-human identities used by applications/automation to authenticate to Azure AD / Entra ID via `appId` (client ID), `password` (client secret), and `tenant`.
- **Azure Key Vault Enumeration:** If a Service Principal is granted excessive RBAC roles (e.g., `Key Vault Secrets User` or `Reader` + access policy `Get`/`List` on secrets), it can read sensitive configuration values stored in Key Vault.

---

## Methodology & Workflow

1. **Authenticate with Azure CLI:**
   ```bash
   az login --service-principal \
     -u "<APP_ID>" \
     -p "<CLIENT_SECRET>" \
     --tenant "<TENANT_ID>"
   ```
2. **Enumerate Subscriptions & Resources:**
   ```bash
   az account show
   az resource list -o table
   az keyvault list -o table
   ```
3. **Retrieve Key Vault Secrets:**
   ```bash
   az keyvault secret list --vault-name "<VAULT_NAME>" -o table
   az keyvault secret show --vault-name "<VAULT_NAME>" --name "<SECRET_NAME>"
   ```

---

## Defensive Takeaways

- Follow least-privilege RBAC for Service Principals; scope access to specific vaults and secrets rather than subscription-wide roles.
- Rotate Service Principal secrets regularly or prefer Managed Identities where possible.

---

[← Back to Index](../README.md)
