# Troubleshooting

## Vagrantfile error while vagrant up

Issue: 
PS C:\WINDOWS\system32> vagrant up 
A Vagrant environment or target machine is required to run this command. Run vagrant init to create a new Vagrant environment. Or, get an ID of a target machine from vagrant global-status to run this command on. A final option is to change to a directory with a Vagrantfile and to try again.
 PS C:\WINDOWS\system32>

Fix:
That folder doesn’t have a Vagrantfile, so Vagrant doesn’t know what VM to start.

Vagrant works like this:
    Each project folder = 1 environment
    It must have a Vagrantfile
No file → no environment → error

Command:
    1. Create a project folder
        mkdir C:\vagrant-test
        cd C:\vagrant-test
    2. Initialize Vagrant
        vagrant init ubuntu/jammy
    This creates a file called Vagrantfile (this is required)
    3. Start the VM
        vagrant up
    4. Connect to it
        vagrant ssh

----------------------------------
## Kubernetes Repository 404 Error

Issue:
Repository returned 404 error while installing kubectl.

Fix:
Installed kubectl using snap package manager.

Command:
sudo snap install kubectl --classic

-----------------------------------
### Docker Permission Issue
Resolved using:
sudo usermod -aG docker $USER

-----------------------------------
### Namespace Deployment Issue
Added namespace field in all YAML manifests.