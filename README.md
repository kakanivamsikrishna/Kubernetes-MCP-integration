# Kubernetes MCP Server – AWS EC2 & Claude Desktop Integration

## 📌 Project Overview

This project demonstrates how to integrate a **Kubernetes MCP Server with Claude Desktop** to manage Kubernetes clusters using AI-assisted operations.

The implementation uses AWS EC2 to install Kubernetes management tools, Kops to provision a Kubernetes cluster, and Kubernetes RBAC to configure secure authentication and authorization.

Claude Desktop connects to the Kubernetes cluster through the Kubernetes MCP Server using a dedicated ServiceAccount and kubeconfig file.

Initially, Claude has read-only access to the Kubernetes cluster. Later, write permissions are granted only to a dedicated demo namespace using Kubernetes RBAC.

## 🛠️ Technologies Used

| Category                | Technologies          |
| ----------------------- | --------------------- |
| Cloud Platform          | AWS                   |
| Compute                 | EC2                   |
| Operating System        | Amazon Linux          |
| Cluster Management      | Kops                  |
| Container Orchestration | Kubernetes            |
| Kubernetes CLI          | kubectl               |
| Authentication          | ServiceAccount        |
| Authorization           | Kubernetes RBAC       |
| Storage                 | AWS S3                |
| MCP Server              | Kubernetes MCP Server |
| AI Assistant            | Claude Desktop        |
| Runtime                 | Node.js               |
| Local Environment       | Windows PowerShell    |

---

# 🚀 Implementation Steps

## Step 1: Launch an AWS EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to EC2 and launch a new instance.
3. Select Amazon Linux as the operating system.
4. Choose the `c7i-flex.large` instance type.
5. Allocate an EBS volume of 20 GB.
6. Attach an IAM instance role with the required AWS permissions.
7. Configure the security group to allow SSH access from your IP address.

Once the instance is running, connect using SSH.

**Important:** Perform the Kubernetes setup using the `ec2-user` account. Avoid using root so that kubeconfig and Kops configuration files belong to the correct user.

## Step 2: Verify IAM Permissions

Check the IAM identity associated with the EC2 instance:

```bash
aws sts get-caller-identity
```

This command displays the AWS account and identity associated with the instance.

Ensure that the attached IAM role has the necessary permissions to provision EC2, networking, IAM and related resources through Kops.

## Step 3: Install kubectl

Download the latest stable kubectl binary:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Make it executable:

```bash
chmod +x kubectl
```

Move it to the system binary directory:

```bash
sudo mv kubectl /usr/local/bin/kubectl
```

Verify installation:

```bash
kubectl version --client
```

## Step 4: Install Kops

Download the latest Kops Linux AMD64 binary:

```bash
curl -Lo kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
```

Make it executable:

```bash
chmod +x kops
```

Move the binary:

```bash
sudo mv kops /usr/local/bin/kops
```

Verify installation:

```bash
kops version
```

**Note:** Run the Kops commands as `ec2-user`, not root.

## Step 5: Configure Kops State Store

Kops uses an S3 bucket to store Kubernetes cluster configuration and state information.

Create an S3 bucket before proceeding.

Export the bucket as the Kops state store:

```bash
export KOPS_STATE_STORE=s3://vamsi-bucket-k8s-s3
```

Verify the configuration:

```bash
echo $KOPS_STATE_STORE
```

Check S3 access:

```bash
aws s3 ls
```

Make sure the EC2 IAM role has the required S3 permissions.

## Step 6: Create a Kubernetes Cluster Using Kops

Execute the following command:

```bash
kops create cluster \
  --name vamsi.k8s.local \
  --zones us-east-2a,us-east-2b \
  --master-count 1 \
  --master-size m7i-flex.large \
  --master-volume-size 30 \
  --node-count 2 \
  --node-size c7i-flex.large \
  --node-volume-size 25 \
  --image ami-03a112ae6a20795ec
```

### Cluster Configuration

| Component              | Configuration          |
| ---------------------- | ---------------------- |
| Cluster Name           | vamsi.k8s.local        |
| Availability Zones     | us-east-2a, us-east-2b |
| Control Plane Count    | 1                      |
| Control Plane Instance | m7i-flex.large         |
| Control Plane Storage  | 30 GB                  |
| Worker Node Count      | 2                      |
| Worker Instance        | c7i-flex.large         |
| Worker Storage         | 25 GB                  |

**Note:** Verify that the selected AMI is compatible with your Kops version, Kubernetes version and AWS region. Also verify that the selected instance types are supported.

## Step 7: Deploy the Kubernetes Cluster

Execute:

```bash
kops update cluster --name vamsi.k8s.local --yes --admin
```

This provisions the infrastructure and configures administrative kubeconfig access.

Wait for the cluster to become ready.

Verify cluster information:

```bash
kubectl cluster-info
```

Check the nodes:

```bash
kubectl get nodes
```

Make sure the nodes reach the `Ready` state before proceeding.

---

# 🔐 PART 2: KUBERNETES RBAC CONFIGURATION

## Step 8: Create Kubernetes RBAC Manifest

Create a file named:

```text
permission.yaml
```

Add the following configuration:

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: mcp

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: claude-mcp
  namespace: mcp

---
apiVersion: v1
kind: Secret
metadata:
  name: claude-mcp-token
  namespace: mcp
  annotations:
    kubernetes.io/service-account.name: claude-mcp
type: kubernetes.io/service-account-token

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: claude-mcp-role
rules:
  - apiGroups:
      - ""
    resources:
      - namespaces
      - pods
      - services
      - configmaps
      - nodes
      - persistentvolumes
    verbs:
      - get
      - list
      - watch

  - apiGroups:
      - metrics.k8s.io
    resources:
      - pods
      - nodes
    verbs:
      - get
      - list
      - watch

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: claude-mcp-binding
subjects:
  - kind: ServiceAccount
    name: claude-mcp
    namespace: mcp
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: claude-mcp-rolebinding
subjects:
  - kind: ServiceAccount
    name: claude-mcp
    namespace: mcp
roleRef:
  kind: ClusterRole
  name: claude-mcp-role
  apiGroup: rbac.authorization.k8s.io
```

### Manifest Explanation

| Kubernetes Resource | Purpose                                          |
| ------------------- | ------------------------------------------------ |
| Namespace           | Creates a dedicated MCP namespace                |
| ServiceAccount      | Creates an identity for Claude                   |
| Secret              | Stores the ServiceAccount token                  |
| ClusterRole         | Defines read-only cluster permissions            |
| ClusterRoleBinding  | Connects the ServiceAccount with the ClusterRole |

The built-in `view` ClusterRole provides additional read-only permissions.

The custom ClusterRole allows read access to selected Kubernetes resources and metrics.

## Step 9: Apply the Manifest

Execute:

```bash
kubectl apply -f permission.yaml
```

Verify the resources:

```bash
kubectl get namespaces

kubectl get serviceaccounts -n mcp

kubectl get secrets -n mcp

kubectl get clusterroles | grep claude-mcp

kubectl get clusterrolebindings | grep claude-mcp
```

## Step 10: Export the Kops Kubeconfig

Execute:

```bash
kops export kubeconfig vamsi.k8s.local --admin
```

This exports the administrative kubeconfig for the Kubernetes cluster.

## Step 11: Generate a Dedicated Kubeconfig for Claude

Create a separate kubeconfig file:

```bash
F=~/claude-kubeconfig.yaml
```

Export the current Kubernetes configuration:

```bash
kubectl config view --minify --flatten --raw > $F
```

Set secure file permissions:

```bash
chmod 600 $F
```

Get the current context:

```bash
CTX=$(kubectl config current-context)
```

Get the existing username:

```bash
OLD=$(kubectl --kubeconfig $F config view -o jsonpath='{.users[0].name}')
```

Retrieve the ServiceAccount token:

```bash
TOKEN=$(kubectl -n mcp get secret claude-mcp-token -o jsonpath='{.data.token}' | base64 -d)
```

Configure the new ServiceAccount credentials:

```bash
kubectl --kubeconfig $F config set-credentials claude-mcp --token="$TOKEN"
```

Update the context:

```bash
kubectl --kubeconfig $F config set-context "$CTX" --user=claude-mcp
```

Remove the old administrative user:

```bash
kubectl --kubeconfig $F config delete-user "$OLD"
```

The new kubeconfig now uses the dedicated `claude-mcp` ServiceAccount instead of the original administrative credentials.

## Step 12: Test Kubernetes Authentication and Permissions

Check whether Claude can access Kubernetes nodes:

```bash
kubectl --kubeconfig $F get nodes
```

Check whether Claude can delete pods:

```bash
kubectl --kubeconfig $F auth can-i delete pods
```

Check whether Claude can access Secrets:

```bash
kubectl --kubeconfig $F auth can-i get secrets
```

### Expected Results

| Command     | Expected Result           |
| ----------- | ------------------------- |
| Get nodes   | Displays Kubernetes nodes |
| Delete pods | no                        |
| Get secrets | no                        |

The objective is to configure read-only access for Claude initially.

**Security Note:** The manually created ServiceAccount token Secret contains a long-lived credential. Protect it carefully. Never expose the token in GitHub or public repositories.

---

# 💻 PART 3: CONNECT KUBERNETES MCP TO WINDOWS

## Step 13: Copy Kubeconfig to Your Windows Laptop

The Kubernetes MCP Server will run locally through Claude Desktop. Therefore, copy the kubeconfig file from EC2 to your Windows machine.

Open Windows PowerShell.

Create the destination directory:

```powershell
mkdir $HOME\k8s-mcp -Force
```

Copy the kubeconfig file:

```powershell
scp -i "$env:USERPROFILE\.ssh\Vamsi-Key.pem" ec2-user@<PUBLIC_IP>:/home/ec2-user/claude-kubeconfig.yaml "$HOME\k8s-mcp\"
```

Replace `<PUBLIC_IP>` with your EC2 public IP address.

Verify the file:

```powershell
ls $HOME\k8s-mcp
```

Expected file:

```text
claude-kubeconfig.yaml
```

**Important Security Considerations:**

- Treat this file like a password.
- It contains a Kubernetes authentication token.
- Never upload it to GitHub.
- Never share the token in public channels.
- Restrict access to the file.
- Rotate the token if it is compromised.

## Step 14: Verify Kubernetes API Connectivity from Windows

Open Windows PowerShell.

Set the kubeconfig location:

```powershell
$F = "$HOME\k8s-mcp\claude-kubeconfig.yaml"
```

Extract the Kubernetes API server:

```powershell
$SERVER = ((Select-String 'server:' $F).Line -split '\s+')[-1]
```

Extract the ServiceAccount token:

```powershell
$TOKEN = ((Select-String 'token:' $F).Line -split '\s+')[-1]
```

Test connectivity:

```powershell
curl.exe -sk --max-time 10 -o NUL -w "%{http_code}" -H "Authorization: Bearer $TOKEN" "$SERVER/api/v1/nodes"
```

### Understanding HTTP Responses

| HTTP Code | Meaning                                    |
| --------- | ------------------------------------------ |
| 200       | Authentication and access are successful   |
| 401       | Invalid or missing authentication token    |
| 403       | Authenticated but insufficient permissions |
| 000       | Network connectivity problem or timeout    |

A successful response of `200` confirms that the API endpoint is reachable and the token has access to the requested resource.

**Note:** The `-k` option skips TLS certificate verification. Use proper CA verification for production environments.

---

# 🔌 PART 4: KUBERNETES MCP SERVER CONFIGURATION

## Step 15: Create the MCP Configuration File

Open Windows PowerShell.

Create the configuration file:

```powershell
@"
kubeconfig = '$HOME\k8s-mcp\claude-kubeconfig.yaml'
read_only = true
toolsets = ["core", "config"]
"@ | Set-Content -Encoding ascii "$HOME\k8s-mcp\config.toml"
```

Verify the file:

```powershell
Get-Content "$HOME\k8s-mcp\config.toml"
```

### Configuration Explanation

| Configuration | Description                                    |
| ------------- | ---------------------------------------------- |
| kubeconfig    | Path to the Kubernetes configuration           |
| read_only     | Enables or disables write tools                |
| toolsets      | Specifies available Kubernetes tool categories |

Initially, we use:

```toml
read_only = true
```

This ensures Claude starts with read-only access.

## Step 16: Install Node.js on Windows

Install Node.js LTS using Windows Package Manager:

```powershell
winget install OpenJS.NodeJS.LTS
```

Verify installation:

```powershell
node -v

npm -v
```

Restart PowerShell if the commands are not recognized immediately after installation.

## Step 17: Configure Kubernetes MCP in Claude Desktop

Open Claude Desktop.

Navigate to:

```text
Settings → Developer → Edit Config
```

Open `claude_desktop_config.json`.

Add the following configuration:

```json
{
  "mcpServers": {
    "kubernetes": {
      "command": "cmd",
      "args": [
        "/c",
        "npx",
        "-y",
        "kubernetes-mcp-server@0.2.0",
        "--config",
        "C:\\Users\\<WINDOWS_USERNAME>\\k8s-mcp\\config.toml"
      ]
    }
  }
}
```

Replace `<WINDOWS_USERNAME>` with your actual Windows username.

If the configuration file already contains other MCP servers, retain them and add the Kubernetes MCP entry inside the existing `mcpServers` object.

Save the configuration.

## Step 18: Restart Claude Desktop

1. Completely quit Claude Desktop.
2. On Windows, right-click the system tray icon and select Quit.
3. Open Claude Desktop again.
4. Click the `+` icon near the chat box.
5. Open Connectors.
6. Verify that Kubernetes MCP is connected.

Claude should now be able to communicate with your Kubernetes cluster through the Kubernetes MCP Server.

---

# 🔐 PART 5: ENABLE LIMITED WRITE ACCESS

## Step 19: Create a Demo Namespace

Initially, Claude has read-only permissions.

To test deployment operations, create a separate namespace:

```bash
kubectl create namespace demo
```

Verify:

```bash
kubectl get namespaces
```

## Step 20: Create a RoleBinding for the Demo Namespace

Execute:

```bash
kubectl create rolebinding claude-mcp-edit \
  --clusterrole=edit \
  --serviceaccount=mcp:claude-mcp \
  -n demo
```

**Important:** The namespace must be `demo`, not `mcp`.

The RoleBinding grants the existing `claude-mcp` ServiceAccount the built-in `edit` ClusterRole permissions only within the demo namespace.

## Step 21: Verify Namespace-Level Permissions

Check whether Claude can create deployments in the demo namespace:

```bash
kubectl auth can-i create deployments -n demo --as=system:serviceaccount:mcp:claude-mcp
```

Check whether Claude can create deployments in the default namespace:

```bash
kubectl auth can-i create deployments -n default --as=system:serviceaccount:mcp:claude-mcp
```

### Expected Results

```text
yes
no
```

This confirms that Claude has deployment creation permissions in the demo namespace but not in the default namespace.

The account executing these checks must have permission to impersonate the ServiceAccount.

## Step 22: Enable Write Operations in Kubernetes MCP

Open the configuration file on Windows:

```powershell
notepad "$HOME\k8s-mcp\config.toml"
```

Change:

```toml
read_only = true
```

To:

```toml
read_only = false
```

Save the file.

Completely quit Claude Desktop and reopen it.

Now Claude can access the write tools exposed by Kubernetes MCP, subject to Kubernetes RBAC permissions.

**Important Security Considerations:**

- Keep write permissions disabled unless required.
- Use a dedicated namespace for testing.
- Avoid granting cluster-admin permissions.
- Review operations before approving destructive changes.
- Kubernetes RBAC remains the actual authorization control.

---

# 🧪 FINAL VERIFICATION

After completing the implementation, verify the following:

### AWS and Kops

- [ ] EC2 instance created with the required configuration.
- [ ] IAM role attached.
- [ ] kubectl installed.
- [ ] Kops installed.
- [ ] S3 state store configured.
- [ ] Kubernetes cluster created successfully.
- [ ] Kubernetes nodes are Ready.

### Kubernetes RBAC

- [ ] MCP namespace created.
- [ ] ServiceAccount created.
- [ ] ServiceAccount token Secret created.
- [ ] ClusterRole configured.
- [ ] ClusterRoleBindings created.
- [ ] Dedicated kubeconfig generated.
- [ ] Read-only access verified.

### Windows and Claude Desktop

- [ ] Kubeconfig copied to Windows.
- [ ] API connectivity verified.
- [ ] Node.js installed.
- [ ] config.toml created.
- [ ] Kubernetes MCP configured in Claude Desktop.
- [ ] Claude Desktop restarted.
- [ ] Kubernetes connector verified.

### Write Access

- [ ] Demo namespace created.
- [ ] Namespace-specific RoleBinding created.
- [ ] Deployment creation permission verified.
- [ ] Write operations enabled when required.

---

# 🏗️ PROJECT ARCHITECTURE

```text
                 WINDOWS LAPTOP
                       |
                       |
                 Claude Desktop
                       |
                       |
              Kubernetes MCP Server
                       |
                       |
                  config.toml
                       |
                       |
              claude-kubeconfig.yaml
                       |
                       |
                ServiceAccount Token
                       |
                       |
                Kubernetes API
                       |
                       |
                 AWS EC2 / Kops
                       |
               +-------+-------+
               |               |
          Control Plane    Worker Nodes
               |               |
               +-------+-------+
                       |
                Kubernetes RBAC
                       |
              +--------+--------+
              |                 |
           MCP Namespace     Demo Namespace
              |                 |
         Read Permissions   Edit Permissions
```

## 📚 Key Learnings

Through this project, I gained hands-on experience with:

1. Provisioning Kubernetes infrastructure on AWS using Kops.
2. Configuring AWS IAM roles and S3 state storage.
3. Installing and configuring kubectl and Kops.
4. Creating Kubernetes ServiceAccounts and authentication tokens.
5. Implementing Kubernetes RBAC using ClusterRoles and RoleBindings.
6. Generating a dedicated kubeconfig for AI-assisted Kubernetes management.
7. Connecting a remote Kubernetes cluster to Claude Desktop.
8. Integrating Kubernetes MCP Server using Node.js and npx.
9. Implementing read-only and namespace-specific write permissions.
10. Applying security best practices for Kubernetes authentication and authorization.

---

# 👨‍💻 Author

**Vamsi Krishna**

GitHub: [https://github.com/kakanivamsikrishna](https://github.com/kakanivamsikrishna)

⭐ If you find this project useful, feel free to explore the implementation and try building your own Kubernetes MCP integration.
