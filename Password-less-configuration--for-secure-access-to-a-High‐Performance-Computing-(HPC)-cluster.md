To set up SSH with your HPC so you don't have to use a password again, you'll typically need to generate an SSH key pair on your local machine, then add the public key to the ~/.ssh/authorized_keys file on your HPC. Here's a general guide on how to do it:

## STEP 1:

- Generate an SSH Key Pair: On your local machine, use ssh-keygen to generate a new SSH key pair.

- Command `ssh-keygen` should create  two files (It will ask you for the custom name string that you want to give both ):
   - cchmc_hpc    
   - cchmc_hpc.pub

## STEP2

- The .ssh directory is typically used to store your SSH configuration and your SSH key pairs.

- Copy and paste contents of your cchmc_hpc.pub to ~/.ssh/authorized_keys on your remote location (HPC in this case)

```
[sid1df@bmiclusterp2 ~]$ ls ~/.ssh/
authorized_keys  known_hosts
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```
## STEP3
- Update your local SSH configuration file (config) in your local .ssh directory.

SSH Without a Password: Once the public key is added to the HPC, you can SSH into your HPC without a password.

```
#On local system: 
nano ~/.ssh/config
```
-  paste following
```
Host cchmc_hpc
    HostName bmiclusterp.chmcres.cchmc.org
    User    sid1df
    IdentityFile ~/.ssh/cchmc_hpc
    IdentitiesOnly yes
    Port 22
    ServerAliveCountMax 10
    ServerAliveInterval 40
    StrictHostKeyChecking no
```

## Step 4:  Authenticating to Your Server Using SSH Keys

```
ssh cchmc_hpc
```

TLDR: You should keep your private key (cchmc_hpc) in your local .ssh directory (~/.ssh) and only copy the public key (cchmc_hpc.pub) to your HPC system's .ssh directory and add it to the authorized_keys file there.


To access the directory structure and edit files directly on your HPC system using Visual Studio Code's SSH extension, you'll need to follow these steps:



# Working VSCODE 

Install Visual Studio Code: If you haven't already, download and install Visual Studio Code from the official website: Visual Studio Code.
Install Remote - SSH Extension: Open Visual Studio Code and install the "Remote - SSH" extension. You can do this by clicking on the extensions icon on the sidebar (or press Ctrl+Shift+X), then search for "Remote - SSH" and install it.
Configure SSH Hosts: In Visual Studio Code, open the command palette (press Ctrl+Shift+P or Cmd+Shift+P on macOS) and type "Remote-SSH: Connect to Host...". Select this option, then choose "Configure SSH Hosts..." and follow the prompts to add a new SSH host.
Connect to HPC: After configuring the SSH host, you should see it listed in the "Remote - SSH" extension's dropdown menu. Click on the host you configured to connect to your HPC system. Visual Studio Code will open a new window connected to your HPC system.
Access Files and Directories: Once connected, you'll be able to navigate the directory structure of your HPC system directly within Visual Studio Code's file explorer. You can open files, create new ones, and edit them as you would on your local machine.
By following these steps, you'll be able to seamlessly work with files and directories on your HPC system using Visual Studio Code's SSH extension. Let me know if you encounter any issues or if you need further assistance!