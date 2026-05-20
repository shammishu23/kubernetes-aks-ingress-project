After vagrant up inside the vm install these:
a. Local Vagrant Setup:
    1. Install a Virtualization Provider:
    Steps:
        Go to VirtualBox official site
        Download Windows hosts version
        Install it (default settings are fine)
        Restart PC (important)

    2. Download & Install Vagrant
        •Go to the official Vagrant site
        •Download Windows installer
        Entity: Vagrant

        Steps:
        Run the .msi installer
        Click Next → Next → Install
        Restart your system after installation

    3. Verify Installation
       Open Command Prompt or PowerShell and run:
            vagrant --version

    4. Create First Vagrant VM
        mkdir my-vagrant-project
        cd my-vagrant-project
        vagrant init
        vagrant up

        What happens:
        vagrant init → creates a config file (Vagrantfile)
        vagrant up → downloads and starts a VM

    5. Use a Specific Box
        Instead of default, use a Linux box like Ubuntu:
            vagrant init ubuntu/jammy
            vagrant up

        Then connect:
            vagrant ssh

b. Kubectl Installation:        
    kubectl is the Kubernetes command-line tool used to deploy applications and inspect cluster resources.

    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl

    Add Kubernetes repository:
        curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
        echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

    Install kubectl:
        sudo apt-get update
        sudo snap install kubectl --classic

    Verify:
        kubectl version --client

c. Docker Installation:
    1. Remove old versions (if any):
        sudo apt-get remove -y docker docker-engine docker.io containerd runc

    2. Update packages:
        sudo apt-get update
        sudo apt-get install -y ca-certificates curl gnupg

    3. Add Docker GPG key:
        sudo install -m 0755 -d /etc/apt/keyrings
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
        sudo chmod a+r /etc/apt/keyrings/docker.gpg

    4. Add Docker repository:
        echo \
        "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
        $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
        sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    5. Install Docker:
        sudo apt-get update
        sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

    6. Verify Docker:
        sudo docker run hello-world

    Fix Permission (Important):
        sudo usermod -aG docker $USER

    Then exit and reconnect:
        exit
        vagrant ssh
    Now test: docker run hello-world (No sudo needed required now)

    Docker Compose: In modern Docker, you don’t install it separately it comes as a plugin.
    check version : docker compose version

d. Azure CLI Installation:
The Azure CLI (az) allows you to interact with Azure resources directly from your VM's terminal.

    1. Update & install dependencies:
        sudo apt-get update
        sudo apt-get install -y ca-certificates curl apt-transport-https lsb-release gnupg

    2. Add Microsoft GPG key:
        sudo mkdir -p /etc/apt/keyrings
        curl -sLS https://packages.microsoft.com/keys/microsoft.asc | \
          gpg --dearmor | sudo tee /etc/apt/keyrings/microsoft.gpg > /dev/null
        sudo chmod go+r /etc/apt/keyrings/microsoft.gpg

    3. Add Azure CLI repository:
        AZ_REPO=$(lsb_release -cs)
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | \
        sudo tee /etc/apt/sources.list.d/azure-cli.list

    4. Install Azure CLI:
        sudo apt-get update
        sudo apt-get install -y azure-cli

    5. Verify Installation:
        az version

e. AKS Connection Steps:
    1. Log in to your Azure Account:
        az login
    
    2. Set your Active Subscription (if you have multiple):
        az account set --subscription "Your-Subscription-Name-Or-ID"

    3. Download Cluster Credentials (kubeconfig):
        az aks get-credentials --resource-group aks-rg --name aks-cluster (replace the rg and cluster names with existing ones)

    4. Verify the Connection:
        kubectl get nodes    