### Requirements: 
**OS** : Ubuntu 22.04

**GPU Vendor** : Nvidia

**Required software packages** : dpkg, python3

Root access.

Network access

### Description: 
This script simplifies installing aiDAPTIV2 on Ubuntu 22.04. It automatically handles package installation, reloads NVIDIA kernel modules to avoid a system reboot, and configures environment variables for CUDA, Python, and Phisonai2. It validates the available disk space before beginning the installation. It automatically removes any existing nvidia-drivers and cuda with incompatible version for middleware deployment. It ensures a seamless one-command execution. Finally, it cleans up apt and pip caches before exiting, leaving the system tidy and ready for use.

This script provides an interactive menu with the following options:

**1.	Deploy at Root:** Deploy aiDAPTIV+ system-wide.

**2.	Deploy at User:** Deploy aiDAPTIV+ at the user level only.

**3.	Exit**

The environment paths for Python packages and Phisonai2 will be configured based on the user's selection.

### Installation and Setup : 
1.	Switch to the root user.  
2.	Grant executable permissions to the binary file using: `chmod +x online_installer`.  
3.	Run the installer with: `./online_installer`.  
4.	Choose an option from the menu to begin the installation.  
 
![image](https://github.com/user-attachments/assets/eb48add9-b7cf-41a0-83fc-6eae2ac7dfa3)

### Troubleshooting : 
**1. User Interrupt:** If a user interrupt occurs during execution, the installation will stop. It is recommended to restart the installation process from the beginning.  
**2. Dpkg Lock:** Only one process can use `dpkg` at a time. Ensure that `dpkg` is free and available for apt package installation.  
**3. Existing Packages:** If any required packages are already installed, the script will forcefully uninstall and reinstall them.  
