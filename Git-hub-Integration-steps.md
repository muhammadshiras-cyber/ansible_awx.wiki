### * Login to your Git hub
### * Create a new repository
<img width="1600" height="907" alt="image" src="https://github.com/user-attachments/assets/f45496b5-fe25-4aff-a0ec-4343f76ec6d6" />

### * Give name (netbox)
### * Seclect as private

<img width="1068" height="776" alt="image" src="https://github.com/user-attachments/assets/d4f81dce-63f8-4e67-9fa5-ef8568765fcc" />


### * Try to clone the new repository to local machine workspace using  Visual Studio Code
copy recopository url from github(ssh)

<img width="1237" height="157" alt="image" src="https://github.com/user-attachments/assets/274a7d54-c87c-4dea-a6d3-9f0b6517b177" />

### Open terminal in VS Code

<img width="1043" height="305" alt="image" src="https://github.com/user-attachments/assets/252f575a-c4ce-48ec-9d96-36959f34a017" />

The error shows a public repository access failure during clone (git@github.com:packetstopurpose/netbox.git), indicating SSH key authentication issues rather than HTTPS/PAT problems. Generate and configure SSH keys specifically for AWX-to-GitHub access to resolve this.​

### Generate SSH Key Pair (on AWX host or local machine)


# Create deploy key for repo (no passphrase for automation)
ssh-keygen -t ed25519 -C "awx@netbox" -f ~/.ssh/id_ed25519_netbox -N ""

# Display keys
cat ~/.ssh/id_ed25519_netbox.pub  # PUBLIC key (copy this)
cat ~/.ssh/id_ed25519_netbox      # PRIVATE key (for AWX)

## Add Public Key to GitHub Repository

    Go to GitHub → packetstopurpose/netbox → Settings → Deploy keys → Add deploy key.

    Title: "AWX Automation"

    Key: Paste the public key content (starts with ssh-ed25519).

    Check Allow write access if pushing changes (optional).

    Add key.

## Try again for cloning repository
<img width="977" height="147" alt="image" src="https://github.com/user-attachments/assets/17211fe0-b947-4769-a34a-f0b125e72e8d" />

Add new inventory yaml file in VScode workspace

## Post addition check the status of GitHub
>> Git status
>>git add .
>> git commit -m "Netbox Inventory File"
>>git push origin main

## Go and refresh the gitgub repository dashboard for the changes
   We should see the inventory file



## Configure SSH Credential in AWX

Credentials → Add → Source Control (or Machine for broader use):

    Name: GitHub SSH Deploy Key

    Organization: Your org (e.g., Netbox-Infra)

    Credential Type: Source Control using SSH

    SSH Private Key: Paste private key content (entire -----BEGIN...-----END...-----)

    SSH Certificate / Username: Leave blank

    Save.
<img width="1618" height="815" alt="image" src="https://github.com/user-attachments/assets/c02d2d56-0da0-45d6-a6f5-2db26a4a3575" />

## Update Project with SSH URL

Projects → Edit your project:

    SCM URL: git@github.com:packetstopurpose/netbox.git (SSH format)

    SCM Credential: Select "GitHub SSH Deploy Key"

    SCM Branch: main

    Save → Sync.

<img width="1602" height="752" alt="image" src="https://github.com/user-attachments/assets/c7af412c-629a-4ee8-b55a-ebbaee29e354" />

Source control URL
<img width="1305" height="542" alt="image" src="https://github.com/user-attachments/assets/64fe01ad-3b28-4489-9de6-7805d1595f80" />

<img width="1626" height="532" alt="image" src="https://github.com/user-attachments/assets/fd10e5ec-0b81-442a-9b4e-50eaa95d3d57" />
<img width="1616" height="500" alt="image" src="https://github.com/user-attachments/assets/7071d59e-4ac4-4546-8f4b-dc9721d23e46" />


## AWX Project Sync Flow

text
1. AWX Project → SSH Credential → Private Key
2. SSH URL: git@github.com:packetstopurpose/netbox.git
3. GitHub Deploy Key validates → Clone succeeds
4. Playbooks available in Job Templates

Sync should now show "Successful" with SCM Revision updated. Use this SSH credential across all projects targeting GitHub repos.

