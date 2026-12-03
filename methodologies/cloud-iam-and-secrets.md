# Cloud IAM & Secrets Management Methodology

Reference notes distilled from **Day 03 (Complimentary)**, **Day 08 (Towel on the Sunbed)**, and **Day 09 (CryptoCabana)**.

---

## 1. AWS (Cognito & DynamoDB)

- Inspect client-side JS for Region, `IdentityPoolId`, and resource names.
- Check whether unauthenticated Cognito identities are enabled and what IAM permissions are attached to the guest role.
- Enforce least privilege with `dynamodb:LeadingKeys` conditions instead of broad `dynamodb:Scan`.

## 2. Azure (Service Principals & Key Vault)

- Authenticate with Service Principal credentials when auditing permissions:
  ```bash
  az login --service-principal -u "<APP_ID>" -p "<SECRET>" --tenant "<TENANT>"
  ```
- Audit Key Vault access policies and RBAC roles (`az keyvault list`, `az keyvault secret list`).
- **Secret Versioning:** Always check `az keyvault secret list-versions`—overwriting a secret does not remove or disable older versions.

---

[← Back to Index](../README.md)
