
# 🚀 Ansible VM Health Monitoring on AWS EC2

## 📌 Project Overview

This project uses Ansible Automation and AWS EC2 Dynamic Inventory to discover and manage multiple EC2 instances automatically.

It uses AWS CLI, Ansible, Python dependencies, Bash scripting and SSH key-based authentication to connect to multiple EC2 instances and execute a VM health monitoring playbook.

---

# ☁️ Phase 1: AWS Infrastructure Setup

Before configuring Ansible, I first prepared the AWS infrastructure required for the project.

## Step 1: Launch EC2 Instances

First, I launched 8 EC2 instances in AWS:

- 1 Ansible Master Node
- 7 Managed EC2 Instances
- Instance Type: t2.small
- Operating System: Ubuntu
- AWS Region: us-east-1 (N. Virginia)

The Ansible Master Node acts as the control machine, while the remaining EC2 instances are managed by Ansible.

### 📸 EC2 Instances

![AWS EC2 Instances](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/all_vm.png)

## Step 2: Create SSH Key Pair

I created an RSA key pair named `devops-key` to establish secure SSH connections between the Ansible Master Node and managed EC2 instances.

The private key is used for initial SSH authentication.

**Important:** The private key must be stored securely and should never be uploaded to GitHub.

### 📸 SSH Key Pair

![AWS Key Pair](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/key.png)

## Step 3: Configure Security Groups

I prepared the AWS security groups required for the infrastructure.

The security groups shown in the AWS console are:

- Prim-sg
- ansible-master
- default

Security groups control inbound and outbound network traffic for EC2 instances.

Required connectivity for this project:

| Protocol | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote server access |
| ICMP | 587 | Connectivity testing |

Allow SSH only from trusted IP addresses or the appropriate Ansible Master security group.

### 📸 AWS Security Groups

![AWS Security Groups](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/sg.png)

---

# ⚙️ Phase 2: Ansible Configuration

After preparing the AWS infrastructure, the next step is to configure Ansible on the master node and connect it to the managed EC2 instances.

## Step 4: Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

## Step 5: Install Ansible

Add the Ansible PPA:

```bash
sudo add-apt-repository --yes --update ppa:ansible/ansible
```

Install Ansible:

```bash
sudo apt install ansible -y
```
### 📸 Ansible Installed
![ ansible_installed ](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/ansible_installed.png)

## Step 6: Install AWS CLI

Download AWS CLI:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

Install unzip:

```bash
sudo apt install unzip
```

Extract and install AWS CLI:

```bash
unzip awscliv2.zip
sudo ./aws/install
```

Configure AWS credentials:

```bash
aws configure
```

## Step 7: Tag EC2 Instances

Create a Bash script to automatically assign sequential names to running EC2 instances.

```bash
#!/bin/bash

# Fetch running instances with Environment=dev tag
instance_ids=$(aws ec2 describe-instances \
  --filters "Name=tag:Environment,Values=dev" \
            "Name=instance-state-name,Values=running" \
  --query 'Reservations[*].Instances[*].InstanceId' \
  --output text)

# Sort instance IDs
sorted_ids=($(echo "$instance_ids" | tr '\t' '\n' | sort))

# Rename instances sequentially
counter=1

for id in "${sorted_ids[@]}"; do
    name="web-$(printf "%02d" $counter)"

    echo "Tagging $id as $name"

    aws ec2 create-tags --resources "$id" \
      --tags Key=Name,Value="$name"

    ((counter++))
done
```

Save and execute the script:

```bash
chmod +x tag.sh
./tag.sh
```
### 📸 Script Outupt
![ tag_cli ](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/tag_cli.png)

### 📸 AWS all EC2
![AWS all ec2](https://github.com/aman-yadav-git/ansible-monitor/blob/main/IMG_aws/aws_tag.png)
## Step 8: Configure Ansible

Create the `ansible.cfg` file:

```ini
[defaults]
inventory = ./inventory/aws_ec2.yaml
host_key_checking = False

[ssh_connection]
ssh_args = -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
```

## Step 9: Configure AWS Dynamic Inventory

Create the inventory directory:

```bash
mkdir -p inventory
```

Create the inventory configuration:

```bash
nano inventory/aws_ec2.yaml
```

Add the following configuration:

```yaml
plugin: amazon.aws.aws_ec2

regions:
  - us-east-1

filters:
  tag:Environment: dev
  instance-state-name: running

compose:
  ansible_host: public_ip_address

keyed_groups:
  - key: tags.Name
    prefix: name

  - key: tags.Environment
    prefix: env
```

This configuration automatically discovers running EC2 instances tagged with `Environment=dev` in the us-east-1 region.

## Step 10: Install Python Dependencies

Install Python virtual environment:

```bash
sudo apt install python3-venv -y
```

Create a virtual environment:

```bash
python3 -m venv ansible-env
```

Activate the environment:

```bash
source ansible-env/bin/activate
```

Install required Python packages:

```bash
pip install boto3 botocore docker
```

Install the AWS Ansible collection:

```bash
ansible-galaxy collection install amazon.aws
```

## Step 11: Verify Dynamic Inventory

Run the following command:

```bash
ansible-inventory -i inventory/aws_ec2.yaml --graph
```

### 📸 Dynamic Inventory Output

![Dynamic Inventory Output](images/dynamic-inventory.png)

---

## Step 12: Configure SSH Public Key Authentication

Create a Bash script to copy the SSH public key to discovered EC2 instances.

```bash
#!/bin/bash

# Define variables
PEM_FILE="devops-key.pem"
PUB_KEY=$(cat ~/.ssh/id_rsa.pub)
USER="ubuntu"
INVENTORY_FILE="inventory/aws_ec2.yaml"

# Extract hosts from dynamic inventory
HOSTS=$(ansible-inventory -i "$INVENTORY_FILE" --list | jq -r '._meta.hostvars | keys[]')

for HOST in $HOSTS; do

    echo "Injecting key into $HOST"

    ssh -o StrictHostKeyChecking=no -i "$PEM_FILE" "$USER@$HOST" "
        mkdir -p ~/.ssh &&
        echo \"$PUB_KEY\" >> ~/.ssh/authorized_keys &&
        chmod 700 ~/.ssh &&
        chmod 600 ~/.ssh/authorized_keys
    "

done
```

Install jq if required:

```bash
sudo apt install jq -y
```

**Note:** Update the PEM filename and remote username according to your EC2 configuration.

---

# 🚀 Phase 3: Execute Ansible Playbook

## Step 13: Clone the Project Repository

```bash
git clone https://github.com/jaiswaladi246/Ansible-VM-Monitor.git
```

Move into the project directory:

```bash
cd Ansible-VM-Monitor
```

## Step 14: Execute the Playbook

Run the Ansible playbook:

```bash
ansible-playbook playbook.yaml
```

### 📸 Ansible Playbook Execution Output

![Ansible Playbook Output](images/playbook-execution.png)

---

# 📊 Phase 4: Project Results

The following screenshots demonstrate the actual execution and VM health monitoring results.

## 1. Dynamic Inventory

![Dynamic Inventory](images/dynamic-inventory.png)

## 2. Ansible Playbook Execution

![Playbook Execution](images/playbook-execution.png)

## 3. VM Health Monitoring Results

![VM Health Monitoring](images/vm-health-output.png)

---

# 🔐 Security Considerations

- Never upload AWS access keys or secret keys to GitHub.
- Never commit private SSH keys or PEM files.
- Use appropriate IAM permissions.
- Restrict SSH access using AWS Security Groups.
- Use secure SSH host-key verification in production environments.

---

# 📚 What I Learned

- Configuring and managing Ansible.
- Working with AWS EC2 instances.
- Implementing AWS Dynamic Inventory.
- Automating EC2 instance discovery.
- Using Bash scripts for automation.
- Configuring SSH key-based authentication.
- Managing multiple servers using Ansible.
- Executing automation playbooks.

---

# 🔗 Project Repository

GitHub: https://github.com/jaiswaladi246/Ansible-VM-Monitor

---

**Author:** Aman Yadav

**Technologies:** Linux | AWS | Ansible | Bash | Python

