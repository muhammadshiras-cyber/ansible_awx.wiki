Ansible AWX integrates with GitHub by syncing projects from GitHub repositories using credentials configured in AWX for authentication. This enables automated playbook updates and execution from version control

## * Prerequisites

AWX installed and accessible (via Docker or Kubernetes).​

GitHub repository ready

For private repos: GitHub PAT (Personal Access Token) or SSH deploy key.

## Step 1: Create GitHub Credential

Navigate to Credentials → Add → Source Control.

    Name: GitHub Cred

    Organization: Select your org

    Credential Type: GitHub Personal Access Token

    Username: Your GitHub username

    Token Key: Paste PAT (generate at GitHub Settings → Developer settings → Personal access tokens → Fine-grained or Classic, with repo scope).​​
    Alternatively, for SSH: Use Source Control type with private key pasted in SSH Private Key 

## Step 2: Create Project

Go to Projects → Add.

    Name: Netbox Project

    Organization: Same as credential

    SCM Type: Git

    SCM URL: https://github.com/muhammadshiras-cyber/netbox.git (or git@github.com:muhammadshiras-cyber/netbox.git for SSH)

    SCM Credential: Select your GitHub Cred

    SCM Branch: main (or default branch)

    SCM Update Options: Check Clean and Update on Launch for freshness.​​
    Click Create.​

## Step 3: Sync and Verify

Click Sync on the project page. AWX will clone/pull the repo using your credential.​

    Success shows "Last Job Status: Successful" with SCM Revision updated.​

    Logs confirm auth and clone (e.g., no "Invalid username or token").