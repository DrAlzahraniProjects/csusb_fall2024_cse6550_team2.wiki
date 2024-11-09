 
1. [Installation](#installation)  
2. [Configuration](#configuration)  
3. [Implementation](#implementation)  
4. [Usage](#usage)  
5. [Troubleshooting](#troubleshooting)

---

## **1. Installation**

1. Download and Install Mamba:
* For users on Linux or macOS, you can use the following command to install Mamba:

```bash
FROM curl -L https://github.com/mamba-org/mamba/releases/download/0.25.0/micromamba-linux-$(uname -m).sh | bash
```
* For Windows users, you can download the executable from the Mamba releases page:
```bash
FROM https://github.com/conda-forge/miniforge#mambaforge
```
Download the Mambaforge installer for Windows from the [official Miniforge GitHub repository](https://github.com/conda-forge/miniforge#mambaforge).
![image](https://github.com/user-attachments/assets/b33b4ba2-68cf-4669-8770-73342c93ad97)

Run the installer executable.

You might get a popup from Microsoft Defender SmartScreen like the one below, saying it prevented an unrecognized app from starting. If so, click More info.
![{48AF575A-6D58-425F-9189-CBDF9B1EED1E}](https://github.com/user-attachments/assets/509b2bea-ed3f-4b2e-9d94-4dfd673bd92a)


Then click the “Run anyway” button.

![{F1006305-5E09-491A-9470-DADDEF44FA96}](https://github.com/user-attachments/assets/96fcf095-edba-4b30-8a46-965cde05791d)



Follow the on-screen instructions in the setup window.

![{1FCCB345-DBF2-4EFB-B67E-1EBF41FF5938}](https://github.com/user-attachments/assets/ebf7aae6-9c09-4e3a-ac1f-52da3198d4e1)


Click the Next > button in the setup window.

![{EA0D2CF3-2F49-45BB-BFFC-5F47996A4BD4}](https://github.com/user-attachments/assets/b1097102-204b-44c3-bd34-a98d497e08a3)

Click the I Agree button to accept the license agreement.

![{16B2A5AE-527F-46F1-BE87-0F119B0826AD}](https://github.com/user-attachments/assets/37667c07-7eac-4540-8f37-4422a5f2c9fe)


Select Just Me for the installation type and click the Next > button.

![{51D047C3-A89B-452E-A5BD-16077AF393FD}](https://github.com/user-attachments/assets/afdbbbe3-3fd6-4157-a552-916cdc9f8405)


Stick with the default install location and click the Next > button.

![{CF127450-37FE-4D89-A19A-A7B3CA2D9DCC}](https://github.com/user-attachments/assets/74498e3b-d17c-4df9-b98f-6cc4c0c4207b)


Check the box to clear the package cache upon completion under installation options and click the Install button to start the installation process.

![{A2F9B444-57CB-4FA6-A724-B03E690C354A}](https://github.com/user-attachments/assets/63fd3362-0c81-4eca-b24d-87a59b21d96e)


Wait for the installation process to complete, then click the Next > button.

![{EE8FA7BC-CF4F-4D03-8E39-D27FF23D85A9}](https://github.com/user-attachments/assets/9d3cbf83-2308-4462-8ad3-d75cad3cb8f2)


Finally, click the Finish button to close the setup window.

![{2CA8BA6F-D898-4DC1-BBAE-517AF2919CA2}](https://github.com/user-attachments/assets/5cba0327-4279-49a1-8f0c-018aead0cd54)


* Add to PATH: After installation, ensure that the directory containing the Mamba executable is added to your system's PATH environment variable. This allows you to run Mamba commands directly from the terminal.

### Access the Miniforge Prompt
On Windows, we use Mamba through the Miniforge Prompt. It is a dedicated command-line interface for interacting with conda environments.

Type “Miniforge Prompt” into the Windows search bar and click Open.
![{75C58C5A-7546-4779-B857-F8A799A0C99C}](https://github.com/user-attachments/assets/179f5544-2988-4851-872d-44ce9f867a9d)


A new command prompt will open at the location of your Windows user folder.

![{F36EB477-6545-4605-9531-68AF1BA07C32}](https://github.com/user-attachments/assets/37afe1ad-07e5-4238-81ec-d162325d4b28)


Alternatively, you can activate the Miniforge Prompt from any regular command prompt with the following command:
```bash
%USERPROFILE%\mambaforge\Scripts\activate
```bash

![{11408CE1-3642-4305-9FE7-266858E95AFC}](https://github.com/user-attachments/assets/9529db4e-3077-4485-b7c0-37300f56e243)

The text in front of the current directory path indicates the name of the current conda environment.

![{FA7A6DD1-2A4A-418F-9A01-9372CAA058D0}](https://github.com/user-attachments/assets/71b74d94-aa86-4f44-90a5-51023153a927)

We can get a list of the available conda environments and their locations using the following command:
```bash
mamba env list
```
![{51660BC4-9B03-43E2-AA37-A2B657CF0CA2}](https://github.com/user-attachments/assets/8dcfadb5-0f4f-492f-89ed-aee615e6b202)

The only one listed is “base.” If we go to the associated directory path in File Explorer, we’ll see the contents for the Mambaforge installation. Mambaforge will store any conda environments we create in the “envs” folder.
![image](https://github.com/user-attachments/assets/dd747f4a-db97-415c-ac97-2d12f2eb4d88)


***
Follow the instructions provided during the installation.

## **2. Configuration**

Listing Installed Packages
* To view the packages installed in your current environment, you can use the command:

```bash
RUN mamba list
```

This command will display a list of all installed packages along with their versions and build information.


## **3. Implementation**

Creating a New Environment
* To create a new environment with Mamba, use the following command: -We can create new Python environments using the mamba create command. The following command will create one called pytorch-env with Python 3.10:

```bash
RUN mamba create --name "pytorch-env" python=3.10
```

![{FB4D24B8-C22E-407B-8CDC-31C71BEF7644}](https://github.com/user-attachments/assets/d0b745b8-f3a7-45eb-b47c-aedab06ac770)

* Replace myenv with your desired environment name, and adjust the Python version as needed. This command initializes a new environment with the specified Python version.

### Activating an Environment
* To activate the newly created environment, run:
```bash
RUN mamba activate myenv
```
* When an environment is activated, all Mamba commands will apply to that environment.
Listing Environments
* To view all the environments you have created, use:
```bash
RUN mamba env list
```
This command will list all existing environments along with their paths.
Removing an Environment
* If you need to delete an environment, you can do so with:
```bash
RUN mamba env remove -n myenv
```
* This command will completely remove the specified environment and all its packages.


## **4. Usage**
Usage of packages in this environment.
Installing Packages
* To install a package in your current environment, use:

```bash
mamba install package_name
```
![{CA866292-C900-4531-8CCC-7EE3C4F8044B}](https://github.com/user-attachments/assets/e9e8cdec-800f-4ccb-881d-eed390249469)

Updating Packages
To update a package to its latest version, you can use:
```bash
mamba update package_name
```bash
For example, to update NumPy, run:
```bash
mamba update numpy
```
Removing Packages
To remove a package from your environment, use:
```bash
mamba remove package_name
```
![{B486FF37-7E7C-4989-9FB9-E303D20CB1E2}](https://github.com/user-attachments/assets/cb9513ee-dd75-4919-ab26-5768e6044f8c)
This command will uninstall the specified package.


## **5. Troubleshooting**

If you encounter issues while using Mamba, consider the following troubleshooting steps:

* Check Network Connectivity: Ensure you have a stable internet connection, as Mamba requires access to package repositories.
* Update Mamba: If you experience slow performance or errors, try updating Mamba to the latest version:
```bash
  mamba update mamba
```
* Clear Cache: If you suspect caching issues, you can clear the cache with:
```bash
  mamba clean --all
```

## Advanced Troubleshooting

### Package Compatibility Issues:

1. Problem: Conflicting versions between Mamba-installed packages and system dependencies.


> Solution: Use ``` mamba create -n <env_name> <package=version> ``` to specify compatible versions. Run mamba info for details.
Environment Conflicts:

2. Problem: Errors when switching environments.

> Solution: Clear caches with ``` mamba clean --all ``` and restart Mamba. For persistent issues, try ``` mamba env remove -n <env_name> ``` before re-creating.

### Permissions Errors on macOS/Linux:

3. Problem: Restricted permissions during installation.

> Solution: Use ```sudo mamba``` for installations requiring elevated permissions.


For more troubleshooting tips, visit the [Mamba documentation](https://mamba.readthedocs.io/).