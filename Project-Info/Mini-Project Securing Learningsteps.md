In this phase of the **LearningSteps** project, your objective is to migrate your application from a standard HTTP deployment to a secure, production-ready HTTPS environment. This involves securing data in transit and ensuring that sensitive elements of your security configuration are not stored within the application itself.

<aside>
📌

You are welcome to tackle this challenge on your own. If you prefer a guided approach, you can start by completing the following exercises:

1.  https://learn.microsoft.com/en-us/azure/key-vault/general/quick-create-portal
2.  https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_16_UsingAzureKeyVaultForManagedIdentities.html
</aside>

## Objectives

- **Transport security:** Ensure that the application can only be accessed via a secure HTTPS connection.
- **Key Vault-managed secrets:** Centralise the management of secrets and certificates required for secure communication in a dedicated vault.

## **Key Vault-managed secrets**

To achieve a secret-free configuration, you must decide what to move to your Key Vault.

### Required

- **SSL/TLS certificate:** For this phase, you must use a **self-signed certificate**. This certificate and its associated private key should be managed by the vault to enable HTTPS.

### Optional

If you wish to further secure the application, consider managing the following as well:

- **Database connection strings**
- **API keys:** All third-party secrets used by the application.

## 2. Requirements

### A. Endpoint security (HTTPS)

Your application must be accessible via a secure connection using SSL/TLS.

- **Self-signed certificate:** Generate and use a self-signed certificate. This avoids the complexity of a public certificate authority whilst demonstrating the HTTPS handshake.
- **Success criterion:** Calling the `https://` version of your website indicates a secure connection. *Note: When using self-signed certificates, a ‘security warning’ is to be expected and is acceptable.*

### B. Managing external secrets and certificates

Sensitive data must be decoupled from your application code and local configuration files.

- **Requirement:** Set up a vault to store your security resources. Your application should retrieve these resources from the vault at runtime.
- **Success criterion:** No sensitive certificates or private keys are present in your source code; these are managed externally in the vault.

### C. Identity-based access

Access to the vault must be via the application’s own service identity.

- **Requirement:** Implement a mechanism (e.g. **Managed Identity**) whereby the web application is granted specific permissions to access the vault based on its own identity.
- **Success criterion:** The application successfully retrieves assets from the vault without using a hard-coded secret or an API key for authentication.

## 3. Review and Submission

Provide evidence of the following:

1. **HTTPS access:** A screenshot of your browser accessing the application via a `https://` URL.
2. **Vault configuration:** Evidence that your security resources (certificates or keys) are stored in your managed Vault.
3. **Identity & access:** Evidence that the application identity has been granted ‘Secret User’ or ‘Certificate User’ permissions for the Vault.
