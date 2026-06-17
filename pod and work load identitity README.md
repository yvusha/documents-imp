work load identity

Azure Workload Identity is the modern replacement for AAD Pod Identity in AKS.

Instead of using MIC/NMI pods and AzureIdentityBinding, Workload Identity uses:

How Token Flow Works

When pod starts:

AKS injects a projected service account token.
Application requests Azure token.
Azure AD validates OIDC token.
Azure AD issues Managed Identity access token.
Pod accesses Azure services.

AKS Workload Identity Architecture
Step 1: Enable OIDC Issuer on AKS
az aks update \
  --resource-group my-rg \
  --name my-aks \
  --enable-oidc-issuer \
  --enable-workload-identity

Verify:

az aks show \
  --resource-group my-rg \
  --name my-aks \
  --query oidcIssuerProfile.issuerUrl

This generates an OIDC URL such as:

https://eastus.oic.prod-aks.azure.com/xxxxxx
Step 2: Create User Assigned Managed Identity
az identity create \
  --resource-group my-rg \
  --name aks-workload-id

Get:

clientId
principalId
Step 3: Create Federated Credential

This is the key step.

az identity federated-credential create \
  --name aks-federation \
  --identity-name aks-workload-id \
  --resource-group my-rg \
  --issuer <OIDC_ISSUER_URL> \
  --subject system:serviceaccount:default:app-sa

Here:

default      = namespace
app-sa       = service account

Azure now trusts tokens issued by that AKS service account.

Step 4: Create Kubernetes Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  annotations:
    azure.workload.identity/client-id: <managed-identity-client-id>

Apply:

kubectl apply -f serviceaccount.yaml
Step 5: Update Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
spec:
  template:
    metadata:
      labels:
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: app-sa
      containers:
      - name: app
        image: myimage

Apply:

kubectl apply -f deployment.yaml
How Token Flow Works

When pod starts:

AKS injects a projected service account token.
Application requests Azure token.
Azure AD validates OIDC token.
Azure AD issues Managed Identity access token.
Pod accesses Azure services.
Pod
 ↓
Service Account Token
 ↓
AKS OIDC Issuer
 ↓
Azure AD
 ↓
Managed Identity Token
 ↓
Key Vault / Storage / SQL
Accessing Azure Key Vault Example

Grant Key Vault permissions to the Managed Identity.













Pod identity

In Azure Kubernetes Service (AKS), AAD Pod Identity (now largely replaced by Workload Identity) was used to allow a pod to access Azure resources without storing secrets, client IDs, or passwords inside the pod.

MSI config:-
-------------------

kubectl apply -f https://raw.githubusercontent.com/Azure/aad-pod-identity/master/deploy/infra/deployment-rbac.yaml with pod files

kubectl apply -f aadpodidentity.yaml
kubectl apply -f aadpodidentitybinding.yaml


kubectl get pods --show-labels
kubectl get pod

kubectl describe pod <pod_name> -n <namespace>
