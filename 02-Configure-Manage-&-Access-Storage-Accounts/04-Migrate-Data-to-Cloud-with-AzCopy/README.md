# Migrating Data to Azure Blob Storage Using AzCopy

## Overview

In this AZ-104 lab, I used AzCopy to migrate and synchronize data from my local macOS environment to Azure Blob Storage. I configured an Azure Storage Account with hierarchical namespace enabled, authenticated using Microsoft Entra ID, and created a reusable Bash script to automate data synchronization.

I adapted the original Windows-based lab to a macOS environment using Homebrew, Terminal, and shell scripting.

## Lab Objectives

- Configure an Azure Storage Account and blob container.
- Install and configure AzCopy on macOS.
- Authenticate using Microsoft Entra ID.
- Migrate local files to Azure Blob Storage.
- Synchronize newly created or modified files.
- Implement a reusable synchronization script.
- Configure scheduled data synchronization using cron.

## Resource Configuration

| Configuration | Value |
| --- | --- |
| Operating System | macOS |
| Storage Account | whizstoragemendez |
| Region | East US |
| Performance | Standard |
| Redundancy | Geo-redundant storage (GRS) |
| Hierarchical Namespace | Enabled |
| Container | democontainer |
| Data Transfer Tool | AzCopy |
| Authentication | Microsoft Entra ID |
| Scripting Language | Bash |
| Task Scheduler | Cron |

## Implementation

### 1. Create an Azure Storage Account

I created an Azure Storage Account in East US with Standard performance, Geo-redundant storage, and hierarchical namespace enabled.

I then created a blob container named `democontainer` to store the migrated data.


### 2. Install AzCopy on macOS

I installed AzCopy using the Homebrew package manager instead of downloading the Windows executable.

```bash
brew install azcopy
```

I verified the installation:

```bash
azcopy --version
```



### 3. Create Local Sample Data

I created a local directory named `azcopy-lab` containing sample text files to simulate data stored on local infrastructure.

```bash
mkdir -p ~/Desktop/azcopy-lab
cd ~/Desktop/azcopy-lab
```

The sample files represented data that needed to be migrated to Azure Blob Storage.



### 4. Authenticate Using Microsoft Entra ID

I authenticated AzCopy using the following command:

```bash
azcopy login
```

I completed device code authentication through a web browser using my Azure lab credentials.

This allowed AzCopy to access the storage account using my authenticated identity.


### 5. Migrate Data to Azure Blob Storage

I executed the AzCopy copy command to transfer the contents of my local directory to the Azure blob container.

```bash
azcopy copy "$HOME/Desktop/azcopy-lab/*" \
"https://whizstoragemendez.blob.core.windows.net/democontainer" \
--recursive=true
```

I verified that the files were successfully uploaded by navigating to the container in the Azure portal.


### 6. Synchronize Newly Created Data

To test incremental synchronization, I created an additional file in the local directory.

```bash
echo "new dataset sync test" > ~/Desktop/azcopy-lab/file4.txt
```

I then executed the AzCopy sync command:

```bash
azcopy sync "$HOME/Desktop/azcopy-lab" \
"https://whizstoragemendez.blob.core.windows.net/democontainer" \
--recursive=true
```

AzCopy compared the local directory with the destination container and successfully transferred the newly created file without retransferring unchanged files.

The synchronization completed with zero failed transfers.

### 7. Create a Bash Automation Script

Instead of creating a Windows batch file, I created a Bash script using the Nano text editor.

```bash
nano ~/azcopy-sync.sh
```

The script contained the following configuration:

```bash
#!/bin/bash

/opt/homebrew/bin/azcopy sync \
"$HOME/Desktop/azcopy-lab" \
"https://whizstoragemendez.blob.core.windows.net/democontainer" \
--recursive=true --delete-destination=false
```

I assigned execution permissions to the script:

```bash
chmod +x ~/azcopy-sync.sh
```

I then executed the script manually:

```bash
~/azcopy-sync.sh
```

The script provides a reusable method for synchronizing local data with Azure Blob Storage without manually entering the full AzCopy command.



### 8. Test the Automation Script

I created another sample file to test the script.

```bash
echo "Testing automated synchronization" > ~/Desktop/azcopy-lab/file5.txt
```

I executed the script again to synchronize the newly created file with the destination container.


### 9. Schedule Data Synchronization Using Cron

As a macOS alternative to Windows Task Scheduler, the synchronization script can be scheduled using cron.

```bash
crontab -e
```

The following cron entry schedules the script to execute every five minutes and redirects its output to a log file.

```bash
*/5 * * * * /bin/bash "$HOME/azcopy-sync.sh" >> "$HOME/azcopy-sync.log" 2>&1
```

The scheduled configuration can be verified using:

```bash
crontab -l
```

Scheduled execution requires valid Azure authentication and access to the local source directory.

## Security Considerations

- Used Microsoft Entra ID for authentication.
- Avoided hardcoding credentials in the automation script.
- Used HTTPS for data transfers.
- Disabled automatic destination deletion to prevent unintended data loss.
- Used GRS to provide geographic redundancy.

## Skills Demonstrated

- Azure Blob Storage
- Azure Storage Account administration
- Microsoft Entra ID authentication
- Cloud data migration
- Incremental data synchronization
- macOS command-line administration
- Bash scripting
- Task scheduling with cron
- File permission management
- Troubleshooting and deployment validation

## Key Takeaways

This lab demonstrated how organizations can migrate locally stored data to Azure Blob Storage and maintain synchronization through automation. By implementing AzCopy within a reusable Bash script, I reduced the need for repetitive manual commands and established a foundation for scheduled cloud data transfers.

Adapting the original Windows-based lab to macOS also strengthened my cross-platform administration, scripting, and troubleshooting skills.
