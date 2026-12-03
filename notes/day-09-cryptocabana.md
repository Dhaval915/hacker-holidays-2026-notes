# Day 09 — CryptoCabana

- **Domain:** Cloud Security (Azure) / Secrets Management
- **Target:** Azure Key Vault Secret Versioning
- **Objective:** Recover redacted or overwritten secrets by enumerating historical versions of Azure Key Vault secrets.

---

## Core Concepts

- **Secret Versioning in Cloud Vaults:** Updating a secret in Azure Key Vault creates a **new version** while retaining **previous versions** unless explicitly disabled or purged.
- **Incomplete Redaction:** Simply overwriting a secret with `"REDACTED"` or a placeholder value does not erase the sensitive data from older secret versions.

---

## Methodology & Workflow

1. **List Secrets in the Target Vault:**
   ```bash
   az keyvault secret list --vault-name "<VAULT_NAME>" -o table
   ```
2. **Inspect Current Secret Value:**
   - Observe if the latest value is redacted, rotated, or only contains a partial shard.
3. **Enumerate Secret Version History:**
   ```bash
   az keyvault secret list-versions \
     --vault-name "<VAULT_NAME>" \
     --name "<SECRET_NAME>" \
     -o table
   ```
4. **Fetch Older Versions:**
   ```bash
   az keyvault secret show --id "https://<VAULT_NAME>.vault.azure.net/secrets/<SECRET_NAME>/<VERSION_ID>"
   ```
   - Combine recovered shards or decode the historical secret value to obtain the complete flag.

---

## Defensive Takeaways

- When a secret is leaked or retired, **revoke/rotate** the underlying credential and **disable** older Key Vault secret versions (`az keyvault secret set-attributes --enabled false`).
- Never rely on overwriting a secret value as a substitute for credential revocation.

---

[← Back to Index](../README.md)
