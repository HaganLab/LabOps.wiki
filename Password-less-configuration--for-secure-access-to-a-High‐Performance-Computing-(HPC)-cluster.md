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
<img width="973" alt="Screenshot 2024-02-07 at 5 46 33 PM" src="https://github.com/amnahsiddiqa/resource_guide/assets/28387956/b85e409f-c935-459d-a6d1-a380952a82d6">

https://github.com/amnahsiddiqa/Docker_Singularity_HPC_Stuffs/issues/4#issue-2124021963