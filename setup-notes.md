# Detailed Setup Notes – Lab 01
These are full step-by-step notes used to build the environment described in the README.

> These notes are intentionally verbose and capture the full setup process.<br>
> The README provides the high-level overview and verification proof.

# Headless Debian VM on Virtualbox

## Base system hardening (user, sudo, firewall, SSH)
- create new user
```bash
su - root
useradd -m john22   # creating new user
passwd john22   # creating password for that user
usermod -s /bin/bash john22   # bash as default
```
- install sudo and add user into the sudo group
```bash
apt install sudo
usermod -aG sudo john22   # add user in sudo group
su - john22   # login as the new user
```
- update system
```bash
sudo apt update
sudo apt upgrade -y
sudo apt full-upgrade -y

sudo hostnamectl hostname debian-vm   # change hostname
sudo nano /etc/hosts   # should be like: 127.0.1.1   debian-vm
```
- install firewall
```bash
sudo apt install ufw
sudo ufw status   # firewall status and allowed ports

sudo ufw default deny incoming   # Set Defaults
sudo ufw default allow outgoing

sudo ufw enable   # enable firewall
sudo ufw reload   # reload rules if needed
```
- install ssh server
```bash
sudo apt install openssh-server
sudo systemctl status ssh   # checking if ssh is active
sudo systemctl enable ssh --now   # enable and start ssh service
sudo systemctl restart ssh   # if needed 

sudo ufw allow 22/tcp   # add ssh port in firewall
sudo ufw allow ssh   # or add the service
sudo ufw status

sudo ss -tulpn | grep ssh   # checking ports, filter for sshd process
```
- we need to allow Port Forwarding in Virtualbox:<br>
Virtualbox -> VM -> Settings -> Network -> NAT - Advanced -> Port Forwarding -> host port 22 and guest port 22

Note: Port forwarding is required because the VM uses NAT networking.

## Changing SSH port and connecting to VM using SSH keys (Xshell client)
- changing SSH port
```bash
sudo nano /etc/ssh/sshd_config
Port 2229   # add this line to change port
sudo systemctl restart ssh

sudo ufw allow 2229/tcp   # add new port in firewall
sudo ufw reload   # if needed
```
- we need to allow Port Forwarding in Virtualbox:<br>
Virtualbox -> VM -> Settings -> Network -> NAT - Advanced -> Port Forwarding -> host port 2229 and guest port 2229

- creating ssh key and adding public key to linux:
  - in windows cmd:
  ```bash
  ssh-keygen -t rsa -b 4096 -C "your-comment"
  ```
  - we find the public key in windows  %USERPROFILE%\.ssh\  and we copy the text
  - in linux:
  ```bash
  mkdir .ssh && nano .ssh/authorized_keys   # create dir and file and we add the public key text
  chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys   # change permissions 
  ```
- connect through SSH with the SSH key

## Connecting VS Code to linux VM
- install VS Code extension -> Remote - SSH 
  - Open the Command Palette (Ctrl + Shift + P), and chose Remote-SSH: Add New SSH Host
  - use cmd:
  ```bash
  ssh -p 2229 john22@localhost
  ```
  - save the config here: %USERPROFILE%\.ssh\config 

- connecting to VM from VS Code:
  - Command Palette: Remote-SSH: Connect to Host
  - pick the VM and use password

- now connecting to SSH from VS Code with ssh key:
  - if we created the key in Xshell, export from "User key manager", to %USERPROFILE%\.ssh\
  - in powershell (This avoids “unprotected private key file” errors):
  ```bash
  icacls C:\Users\<YOUR_USERNAME>\.ssh\id_rsa_4096 /inheritance:r
  icacls C:\Users\<YOUR_USERNAME>\.ssh\id_rsa_4096 /grant:r <YOUR_USERNAME>:F
  # replace <YOUR_USERNAME> with your windows user, ex: john22
  ```
  - go to C:\Users\<YOUR_USERNAME>\.ssh\config and edit:
  ```bash
  Host debian-vm
    HostName localhost
    User john22
    Port 2229
    IdentityFile C:/Users/<YOUR_USERNAME>/.ssh/id_rsa_4096
  ```

  - Command Palette: Remote-SSH: Connect to Host

- using ssh-agent on windows, so VS Code wont ask again for passphrase
  - in Powershell (as admin)
```bash
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add "$env:USERPROFILE\.ssh\id_rsa_4096"
ssh-add -l  (checks loaded keys)
```

## Creating venv for Python in linux
- in linux:
```bash
sudo apt install python3-venv -y
mkdir ~/project-1
cd ~/project-1
python3 -m venv venv
source venv/bin/activate   # activating venv, need to use it every time
deactivate   # to exit
```

- in VS Code it should activate the venv automatically, if not we have to:
  - go to extensions -> at SSH: VM-name -> install Python
  - Ctrl + Shift + P  -> Python: Select Interpreter -> /home/john22/project-1/venv/bin/python3

- If it fails to auto-activate, adding this to .vscode/settings.json is the standard way to force it:
```bash
{
    "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python3",
    "python.terminal.activateEnvironment": true
}
```

## Connecting with linux VM to GitHub account with SSH key
- in linux VM:
```bash
ssh-keygen -t ed25519 -C "your-comment"
eval "$(ssh-agent -s)"   # use ssh-agent to store the passphrase for ssh key
ssh-add ~/.ssh/id_ed25519
cat .ssh/id_ed25519.pub   # to see the public key
```

- we add it to GitHub: Settings -> SSH and GPG keys -> New SSH key

- testing connection to GitHub from linux vm
```bash
ssh -T git@github.com
```
- now configuring git on linux vm:
```bash
git config --global user.name strace1   # github username
git config --global user.email XXXXXXXX+strace1@users.noreply.github.com   # using GH noreplay email
git config list   # checking
```


## Publishing the lab to GitHub
This project was version-controlled and published to GitHub directly from VS Code connected to the Debian VM over SSH. Git operations were performed from the remote Linux environment using Git over SSH, simulating a real-world remote development workflow.

- creating the local Git repository
```bash
mkdir lab-01-debian-dev-environment
cd lab-01-debian-dev-environment/
git init   # initialize a new, empty Git repository in the current directory
```

- transferring project files from Windows to the Debian VM:
  - VS Code was connected to the VM using Remote-SSH
  - project files (README.md, setup-notes.md, screenshots/) were copied
    directly into the repository directory using VS Code's remote file explorer

- creating the repository on GitHub
  - navigated to GitHub -> New Repository
  - set repository name to `lab-01-debian-dev-environment`
  - did not initialize with README, license, or .gitignore (since I already have a local project)

- staging, committing, and pushing the project to GitHub
```bash
git status   # show the current state of the working directory (staged, unstaged, or untracked) 
git add .   # stage all files in the repository

git commit -m "Lab 01: Headless Debian remote dev environment with SSH, VS Code, Python venv"
    # save the staged files as a new commit with a descriptive message

git branch -M main   # rename the default branch to 'main' (modern Git standard)

git remote add origin git@github.com:strace1/lab-01-debian-dev-environment.git
    # link the local repository to the remote GitHub repository

git push -u origin main   # push the local commits to GitHub and links the local 'main' branch for future one-word "git push" commands
```
