# Complete Implementation Guide

This guide documents the exact working path used to secure LearningSteps with HTTPS, Azure Key Vault, and Managed Identity.

It is written so the project can be repeated from scratch.

## 1. What You Are Building

You are securing an existing FastAPI/PostgreSQL LearningSteps application.

The final system looks like this:

```text
Browser
  -> HTTPS 443
API VM
  -> Nginx TLS termination
  -> FastAPI on 127.0.0.1:8000
  -> Managed Identity access to Key Vault
Key Vault
  -> self-signed TLS certificate
Private DB VM
  -> PostgreSQL on 10.20.2.4:5432
```

The important idea:

- Key Vault stores the certificate.
- Managed Identity gives the API VM an Azure identity.
- RBAC gives that identity permission to read from Key Vault.
- Nginx uses the certificate for HTTPS.
- FastAPI handles the application API.
- PostgreSQL stays private.

## 2. Prerequisites

You need:

- Azure subscription with permission to create resources
- Azure CLI installed
- PowerShell
- Public GitHub repository containing the LearningSteps app

Verify Azure CLI:

```powershell
az --version
az login
az account show
```

Why:

- `az --version` proves the CLI is installed.
- `az login` authenticates you.
- `az account show` confirms the active subscription.

## 3. Repository Structure for GitHub

Use a clean mini-project repository structure:

```text
cs-2-securing-learningsteps-mini/
|-- README.md
|-- .gitignore
|-- Project-Info/
|   `-- Mini-Project Securing Learningsteps.md
|-- docs/
|   |-- architecture/
|   |   `-- architecture-notes.md
|   |-- evidence/
|   |   `-- evidence-checklist.md
|   `-- operations/
|       `-- complete-implementation-guide.md
`-- Project-Dev/
```

Why:

- `README.md` explains the project to employers.
- `docs/architecture` explains the system.
- `docs/operations` explains how to rebuild it.
- `docs/evidence` explains what proves the project is complete.
- `Project-Info` keeps the original assignment separate from your own implementation docs.

## 4. Set Variables

Use consistent names:

```powershell
$rg="rg-learningsteps-secure"
$loc="westeurope"
$suffix="mjn89"
$vnet="vnet-learningsteps-secure"
$apiSubnet="snet-public-api"
$dbSubnet="snet-private-db"
$apiNsg="nsg-api-learningsteps-secure"
$dbNsg="nsg-db-learningsteps-secure"
$apiVm="vm-api-learningsteps-secure"
$dbVm="vm-db-learningsteps-secure"
$apiPip="pip-api-learningsteps-secure"
$adminUser="azureuser"
$kv="kv-learningsteps-mjn89"
$certName="learningsteps-tls"
```

Why:

- Variables reduce typing errors.
- Names make screenshots and documentation easier to understand.
- The suffix helps with globally unique Azure names.

## 5. Create the Resource Group

```powershell
az group create --name $rg --location $loc
```

Expected result:

```text
provisioningState: Succeeded
```

Why:

The resource group is the container for all resources in this mini project.

## 6. Create the Network

Create the VNet and public API subnet:

```powershell
az network vnet create `
  --resource-group $rg `
  --name $vnet `
  --location $loc `
  --address-prefix 10.20.0.0/16 `
  --subnet-name $apiSubnet `
  --subnet-prefixes 10.20.1.0/24
```

Create the private DB subnet:

```powershell
az network vnet subnet create `
  --resource-group $rg `
  --vnet-name $vnet `
  --name $dbSubnet `
  --address-prefixes 10.20.2.0/24
```

Why:

- The public subnet contains the API VM.
- The private subnet contains PostgreSQL.
- Separate subnets make network rules easier to reason about.

## 7. Create API Network Security Rules

Create API NSG:

```powershell
az network nsg create `
  --resource-group $rg `
  --name $apiNsg `
  --location $loc
```

Allow HTTPS:

```powershell
az network nsg rule create `
  --resource-group $rg `
  --nsg-name $apiNsg `
  --name allow-https-internet `
  --priority 100 `
  --access Allow `
  --protocol Tcp `
  --direction Inbound `
  --source-address-prefixes Internet `
  --source-port-ranges "*" `
  --destination-address-prefixes "*" `
  --destination-port-ranges 443
```

Allow SSH only from your public IP:

```powershell
$myIp=(Invoke-RestMethod -Uri "https://api.ipify.org")

az network nsg rule create `
  --resource-group $rg `
  --nsg-name $apiNsg `
  --name allow-ssh-admin `
  --priority 110 `
  --access Allow `
  --protocol Tcp `
  --direction Inbound `
  --source-address-prefixes "$myIp/32" `
  --source-port-ranges "*" `
  --destination-address-prefixes "*" `
  --destination-port-ranges 22
```

Attach the NSG to the API subnet:

```powershell
az network vnet subnet update `
  --resource-group $rg `
  --vnet-name $vnet `
  --name $apiSubnet `
  --network-security-group $apiNsg
```

Why:

- Public users only need HTTPS.
- SSH should not be open to the whole internet.

## 8. Create DB Network Security Rules

Create DB NSG:

```powershell
az network nsg create `
  --resource-group $rg `
  --name $dbNsg `
  --location $loc
```

Allow PostgreSQL only from the API subnet:

```powershell
az network nsg rule create `
  --resource-group $rg `
  --nsg-name $dbNsg `
  --name allow-postgres-from-api-subnet `
  --priority 100 `
  --access Allow `
  --protocol Tcp `
  --direction Inbound `
  --source-address-prefixes 10.20.1.0/24 `
  --source-port-ranges "*" `
  --destination-address-prefixes "*" `
  --destination-port-ranges 5432
```

Attach the NSG to the DB subnet:

```powershell
az network vnet subnet update `
  --resource-group $rg `
  --vnet-name $vnet `
  --name $dbSubnet `
  --network-security-group $dbNsg
```

Why:

PostgreSQL should not accept traffic from the internet. The only allowed source is the API subnet.

## 9. Create the Virtual Machines

Create a static public IP for the API VM:

```powershell
az network public-ip create `
  --resource-group $rg `
  --name $apiPip `
  --location $loc `
  --sku Standard `
  --allocation-method Static
```

Create the API VM:

```powershell
az vm create `
  --resource-group $rg `
  --name $apiVm `
  --location $loc `
  --image Ubuntu2204 `
  --size Standard_D2s_v3 `
  --admin-username $adminUser `
  --generate-ssh-keys `
  --vnet-name $vnet `
  --subnet $apiSubnet `
  --public-ip-address $apiPip
```

Create the DB VM without public IP:

```powershell
az vm create --resource-group $rg --name $dbVm --location $loc --image Ubuntu2204 --size Standard_D2s_v3 --admin-username $adminUser --generate-ssh-keys --vnet-name $vnet --subnet $dbSubnet --public-ip-address '""'
```

Why:

- The API VM is public because users need to reach the application.
- The DB VM is private because the database should not be reachable from the internet.

Troubleshooting:

If `Standard_B1s` or `Standard_B1ms` fails with `SkuNotAvailable`, check allowed sizes. In this build, `Standard_D2s_v3` worked and was allowed by Azure policy.

## 10. Enable Managed Identity on the API VM

```powershell
az vm identity assign `
  --resource-group $rg `
  --name $apiVm
```

Store the principal ID:

```powershell
$apiPrincipalId = az vm identity show `
  --resource-group $rg `
  --name $apiVm `
  --query principalId `
  --output tsv
```

Why:

This gives the API VM an Azure identity. The identity alone does not grant permissions. Permissions are assigned later through RBAC.

## 11. Create Key Vault and Assign RBAC Roles

Create the Key Vault:

```powershell
az keyvault create `
  --resource-group $rg `
  --name $kv `
  --location $loc `
  --enable-rbac-authorization true
```

Store the Key Vault resource ID:

```powershell
$kvId = az keyvault show `
  --resource-group $rg `
  --name $kv `
  --query id `
  --output tsv
```

Give yourself admin rights on this vault:

```powershell
$myObjectId = az ad signed-in-user show --query id --output tsv

az role assignment create `
  --assignee $myObjectId `
  --role "Key Vault Administrator" `
  --scope $kvId
```

Give the API VM permission to read secrets:

```powershell
az role assignment create `
  --assignee $apiPrincipalId `
  --role "Key Vault Secrets User" `
  --scope $kvId
```

Give the API VM permission to read certificates:

```powershell
az role assignment create `
  --assignee $apiPrincipalId `
  --role "Key Vault Certificate User" `
  --scope $kvId
```

Why:

- Key Vault stores the certificate.
- Managed Identity identifies the VM.
- RBAC grants the VM access to the vault.

## 12. Create a Self-Signed Certificate in Key Vault

Create a certificate policy:

```powershell
$policyPath="$env:TEMP\learningsteps-cert-policy.json"

az keyvault certificate get-default-policy `
  | ConvertFrom-Json `
  | ForEach-Object {
      $_.issuerParameters.name = "Self"
      $_.x509CertificateProperties.subject = "CN=learningsteps-secure"
      $_.x509CertificateProperties.validityInMonths = 12
      $_
    } `
  | ConvertTo-Json -Depth 20 `
  | Set-Content -Path $policyPath -Encoding ascii
```

Create the certificate:

```powershell
az keyvault certificate create `
  --vault-name $kv `
  --name $certName `
  --policy "@$policyPath"
```

Verify:

```powershell
az keyvault certificate show `
  --vault-name $kv `
  --name $certName `
  --query "{name:name, enabled:attributes.enabled, subject:policy.x509CertificateProperties.subject}" `
  --output table
```

Expected:

```text
learningsteps-tls  True  CN=learningsteps-secure
```

Why:

The certificate and private key are generated and managed by Key Vault instead of being created inside the repository.

## 13. Install PostgreSQL on the DB VM

Generate a DB password locally:

```powershell
$dbPassword = [Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

Do not print or commit this value.

Install PostgreSQL:

```powershell
az vm run-command invoke `
  --resource-group $rg `
  --name $dbVm `
  --command-id RunShellScript `
  --scripts "sudo apt-get update -y" "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y postgresql postgresql-contrib" "sudo systemctl enable --now postgresql" "sudo systemctl is-active postgresql"
```

Configure PostgreSQL to listen for the API subnet:

```powershell
$dbConfigScriptPath="$env:TEMP\configure-postgres-learningsteps.sh"

@'
set -e
PGVER=$(ls /etc/postgresql | head -n1)
CONF="/etc/postgresql/$PGVER/main/postgresql.conf"
HBA="/etc/postgresql/$PGVER/main/pg_hba.conf"

sudo sed -i "s|^#\?listen_addresses =.*|listen_addresses = '*'|" "$CONF"

grep -q "host learningsteps swb_app 10.20.1.0/24 scram-sha-256" "$HBA" || \
  echo "host learningsteps swb_app 10.20.1.0/24 scram-sha-256" | sudo tee -a "$HBA"

sudo systemctl restart postgresql
sudo systemctl is-active postgresql
'@ | Set-Content -Path $dbConfigScriptPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $dbVm `
  --command-id RunShellScript `
  --scripts "@$dbConfigScriptPath"
```

Create DB and user:

```powershell
$dbInitScriptPath="$env:TEMP\init-learningsteps-db.sh"

@"
set -e
sudo -u postgres psql -c "CREATE DATABASE learningsteps;" || true
sudo -u postgres psql -c "CREATE USER swb_app WITH PASSWORD '$dbPassword';" || true
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE learningsteps TO swb_app;"
"@ | Set-Content -Path $dbInitScriptPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $dbVm `
  --command-id RunShellScript `
  --scripts "@$dbInitScriptPath"
```

Why:

The app needs a PostgreSQL database, but the DB remains private and reachable only from the API network path.

## 14. Prepare API VM Tools

```powershell
az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "sudo apt-get update -y" "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y nginx python3-venv python3-pip git postgresql-client jq curl"
```

Why:

- `nginx` terminates HTTPS.
- `python3-venv` and `python3-pip` run the FastAPI app.
- `git` clones the app repository.
- `jq` parses Azure metadata and Key Vault JSON responses.
- `curl` validates endpoints.

## 15. Test Managed Identity and Key Vault Access

Test Managed Identity token:

```powershell
$miTestPath="$env:TEMP\mi-test.sh"

@'
set -e
TOKEN=$(curl -s -H Metadata:true "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net" | jq -r .access_token)

if [ -n "$TOKEN" ] && [ "$TOKEN" != "null" ]; then
  echo "managed-identity-token-ok"
else
  echo "managed-identity-token-missing"
  exit 1
fi
'@ | Set-Content -Path $miTestPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$miTestPath"
```

Expected:

```text
managed-identity-token-ok
```

Test Key Vault secret access:

```powershell
$kvTestPath="$env:TEMP\kv-test.sh"

@'
set -e
TOKEN=$(curl -s -H Metadata:true "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net" | jq -r .access_token)

RESULT=$(curl -s -H "Authorization: Bearer $TOKEN" "https://__KV_NAME__.vault.azure.net/secrets/__CERT_NAME__?api-version=7.4" | jq -r '.id // .error.code')

echo "$RESULT"
'@ `
  | ForEach-Object { $_.Replace("__KV_NAME__", $kv).Replace("__CERT_NAME__", $certName) } `
  | Set-Content -Path $kvTestPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$kvTestPath"
```

Expected:

```text
https://kv-learningsteps-mjn89.vault.azure.net/secrets/learningsteps-tls/...
```

Why:

This proves the API VM can use Managed Identity to access the certificate secret in Key Vault.

## 16. Install the Key Vault Certificate on the API VM

```powershell
$tlsScriptPath="$env:TEMP\install-learningsteps-tls.sh"

@'
set -e

sudo mkdir -p /etc/learningsteps/tls
sudo chmod 700 /etc/learningsteps/tls

TOKEN=$(curl -s -H Metadata:true "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net" | jq -r .access_token)

SECRET_VALUE=$(curl -s -H "Authorization: Bearer $TOKEN" "https://__KV_NAME__.vault.azure.net/secrets/__CERT_NAME__?api-version=7.4" | jq -r .value)

test -n "$SECRET_VALUE"
test "$SECRET_VALUE" != "null"

echo "$SECRET_VALUE" | base64 -d | sudo tee /etc/learningsteps/tls/learningsteps.pfx >/dev/null

sudo openssl pkcs12 \
  -in /etc/learningsteps/tls/learningsteps.pfx \
  -nocerts \
  -nodes \
  -passin pass: \
  -out /etc/learningsteps/tls/learningsteps.key

sudo openssl pkcs12 \
  -in /etc/learningsteps/tls/learningsteps.pfx \
  -clcerts \
  -nokeys \
  -passin pass: \
  -out /etc/learningsteps/tls/learningsteps.crt

sudo chmod 600 /etc/learningsteps/tls/learningsteps.key
sudo chmod 644 /etc/learningsteps/tls/learningsteps.crt

sudo openssl x509 -in /etc/learningsteps/tls/learningsteps.crt -noout -subject
'@ `
  | ForEach-Object { $_.Replace("__KV_NAME__", $kv).Replace("__CERT_NAME__", $certName) } `
  | Set-Content -Path $tlsScriptPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$tlsScriptPath"
```

Expected:

```text
subject=CN = learningsteps-secure
```

Why:

Nginx needs certificate and private key files. The source of those files is Key Vault, accessed through Managed Identity.

## 17. Configure Nginx HTTPS Test Page

```powershell
$nginxTlsTestPath="$env:TEMP\nginx-learningsteps-tls-test.sh"

@'
set -e

sudo tee /etc/nginx/sites-available/learningsteps >/dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate /etc/learningsteps/tls/learningsteps.crt;
    ssl_certificate_key /etc/learningsteps/tls/learningsteps.key;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;

    location / {
        return 200 "LearningSteps HTTPS OK\n";
        add_header Content-Type text/plain;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/learningsteps /etc/nginx/sites-enabled/learningsteps
sudo rm -f /etc/nginx/sites-enabled/default

sudo nginx -t
sudo systemctl reload nginx
sudo systemctl is-active nginx
'@ | Set-Content -Path $nginxTlsTestPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$nginxTlsTestPath"
```

Get the public IP:

```powershell
$apiIp = az network public-ip show `
  --resource-group $rg `
  --name $apiPip `
  --query ipAddress `
  --output tsv
```

Test HTTPS:

```powershell
curl.exe -k https://$apiIp
```

Expected:

```text
LearningSteps HTTPS OK
```

If the request times out, allow `443` on the auto-created VM NIC NSG:

```powershell
$apiNicNsg="vm-api-learningsteps-secureNSG"

az network nsg rule create `
  --resource-group $rg `
  --nsg-name $apiNicNsg `
  --name allow-https-internet `
  --priority 100 `
  --access Allow `
  --protocol Tcp `
  --direction Inbound `
  --source-address-prefixes Internet `
  --source-port-ranges "*" `
  --destination-address-prefixes "*" `
  --destination-port-ranges 443
```

Why:

Azure can apply an NSG at the subnet and NIC level. The effective path must allow HTTPS.

## 18. Deploy the FastAPI App

Set app deployment values:

```powershell
$repoUrl="https://github.com/marc-j-noethen/learningsteps-azure-2tier.git"
$sessionSecret = [Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }))
$adminPassword = Read-Host "Admin password for LearningSteps"
```

Generate admin hash locally:

```powershell
Set-Location 'C:\Users\lukas\Desktop\Workspace\Github-Path\cs-projects\cs-1-project-LearningSteps-Origins\app'
python .\api\tools\generate_password_hash.py $adminPassword
$adminHash = Read-Host "Paste generated admin password hash"
```

Set DB URL:

```powershell
$databaseUrl="postgresql://swb_app:$dbPassword@10.20.2.4:5432/learningsteps"
```

Deploy:

```powershell
$deployAppPath="$env:TEMP\deploy-learningsteps-app-v2.sh"

@'
set -e

APP_DIR="/opt/learningsteps"

if [ ! -d "$APP_DIR/.git" ]; then
  sudo git clone "__REPO_URL__" "$APP_DIR"
fi

cd "$APP_DIR"
sudo python3 -m venv venv
sudo "$APP_DIR/venv/bin/pip" install --upgrade pip
sudo "$APP_DIR/venv/bin/pip" install -r api/requirements.txt

sudo tee "$APP_DIR/.env" >/dev/null <<'EOF'
APP_ENV=production
SWB_APP_NAME=LearningSteps Secure
DATABASE_URL=__DATABASE_URL__
SWB_ADMIN_USERNAME=swb-admin
SWB_ADMIN_PASSWORD_HASH=__ADMIN_HASH__
SESSION_SECRET=__SESSION_SECRET__
SWB_ALLOWED_HOSTS=<api-public-ip>,localhost,127.0.0.1
SWB_SESSION_HTTPS_ONLY=true
SWB_SEED_DEMO_DATA=true
SWB_ENABLE_DOCS=false
SWB_MAX_REQUEST_SIZE=65536
SWB_LOGIN_RATE_LIMIT=5
SWB_WRITE_RATE_LIMIT=45
EOF

sudo tee /etc/systemd/system/learningsteps-api.service >/dev/null <<'EOF'
[Unit]
Description=LearningSteps FastAPI service
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/learningsteps/api
EnvironmentFile=/opt/learningsteps/.env
ExecStart=/opt/learningsteps/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now learningsteps-api
sudo systemctl restart learningsteps-api
sleep 3
sudo systemctl is-active learningsteps-api
sudo journalctl -u learningsteps-api -n 30 --no-pager
'@ `
  | ForEach-Object {
      $_.Replace("__REPO_URL__", $repoUrl).
        Replace("__DATABASE_URL__", $databaseUrl).
        Replace("__ADMIN_HASH__", $adminHash).
        Replace("__SESSION_SECRET__", $sessionSecret)
    } `
  | Set-Content -Path $deployAppPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$deployAppPath"
```

Expected:

```text
active
Uvicorn running on http://127.0.0.1:8000
```

Why:

FastAPI runs locally only. Nginx is the public HTTPS entry point.

## 19. Configure Nginx as Reverse Proxy

```powershell
$nginxProxyPath="$env:TEMP\nginx-learningsteps-proxy.sh"

@'
set -e

sudo tee /etc/nginx/sites-available/learningsteps >/dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate /etc/learningsteps/tls/learningsteps.crt;
    ssl_certificate_key /etc/learningsteps/tls/learningsteps.key;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF

sudo nginx -t
sudo systemctl reload nginx
curl -k -s -o /dev/null -w "%{http_code}\n" https://127.0.0.1/
'@ | Set-Content -Path $nginxProxyPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $apiVm `
  --command-id RunShellScript `
  --scripts "@$nginxProxyPath"
```

Expected:

```text
200
```

## 20. Create the Correct Application Schema

The app expects this table:

```sql
entries (
  id TEXT PRIMARY KEY,
  data JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL
)
```

Create it:

```powershell
$fixSchemaPath="$env:TEMP\fix-learningsteps-schema-final.sh"

@'
set -e
sudo -u postgres psql -d learningsteps <<'SQL'
DROP TABLE IF EXISTS entries;

CREATE TABLE entries (
    id TEXT PRIMARY KEY,
    data JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);

GRANT ALL PRIVILEGES ON TABLE entries TO swb_app;
SQL
'@ | Set-Content -Path $fixSchemaPath -Encoding ascii

az vm run-command invoke `
  --resource-group $rg `
  --name $dbVm `
  --command-id RunShellScript `
  --scripts "@$fixSchemaPath"
```

Why:

The first table shape with `title` and `content` was incorrect for this GitHub app. The correct schema came from reading `api/repositories/postgres_repository.py`.

## 21. Validate the Application

Create a JSON test file:

```powershell
$entryJson="$env:TEMP\learningsteps-entry.json"

@'
{
  "work": "Secured LearningSteps with HTTPS",
  "struggle": "Connected self-signed TLS certificate from Azure Key Vault through Managed Identity",
  "intention": "Document the security evidence for the mini project"
}
'@ | Set-Content -Path $entryJson -Encoding ascii
```

Create an entry:

```powershell
curl.exe -k -X POST "https://$apiIp/entries" `
  -H "Content-Type: application/json" `
  --data-binary "@$entryJson"
```

Read entries:

```powershell
curl.exe -k "https://$apiIp/entries"
```

Expected:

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

## 22. Common Problems and Fixes

### VM size unavailable

Error:

```text
SkuNotAvailable
```

Fix:

Use an allowed and available VM size. In this build, `Standard_D2s_v3` worked.

### VM size blocked by policy

Error:

```text
RequestDisallowedByPolicy
Allowed virtual machine size SKUs
```

Fix:

Use one of the allowed SKUs listed in the error output.

### PowerShell quoting breaks Linux commands

Symptoms:

```text
Unterminated quoted string
jq is not recognized
curl: no URL specified
```

Fix:

Use local `.sh` script files and pass them with:

```powershell
--scripts "@$scriptPath"
```

### HTTPS works locally but not externally

Symptom:

```text
curl: Failed to connect to <public-ip> port 443
```

Fix:

Check the VM NIC NSG and add an inbound HTTPS rule.

### App connects to 127.0.0.1 instead of DB VM

Symptom:

```text
Connect call failed ('127.0.0.1', 5432)
```

Fix:

Update `DATABASE_URL` to:

```text
postgresql://swb_app:<password>@10.20.2.4:5432/learningsteps
```

### Wrong database schema

Symptoms:

```text
relation "entries" does not exist
column "data" does not exist
column "updated_at" does not exist
```

Fix:

Read the repository code and create the table expected by the app.

## 23. What to Explain to an Employer

Use this summary:

```text
I secured an existing FastAPI/PostgreSQL LearningSteps workload by adding HTTPS with a self-signed certificate managed in Azure Key Vault. The API VM uses a system-assigned Managed Identity and RBAC roles to retrieve the certificate without hardcoded credentials. Nginx terminates TLS and proxies to FastAPI locally, while PostgreSQL runs on a private VM without public exposure. I validated the deployment with HTTPS requests and database persistence through the /entries API.
```

## 24. Cleanup

When the project no longer needs to run:

```powershell
az group delete --name $rg --yes
```

Warning:

This deletes all resources in the resource group.
