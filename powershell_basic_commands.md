# PowerShell Basic Commands – Beginner to Practical Guide

PowerShell is a command-line shell and scripting language used to manage Windows, automate tasks, configure systems, manage processes, work with files, and administer infrastructure.

Unlike traditional CMD, PowerShell works with .NET objects rather than just text output.

## 1. Navigation and directory commands

| Command | Description | Example |
|---|---|---|
| `pwd` | Display current directory | `pwd` |
| `ls` | List files and folders | `ls` |
| `dir` | List directory contents | `dir` |
| `Get-Location` | Get current location | `Get-Location` |
| `Set-Location` | Change directory | `cd C:\Users` |
| `cd ..` | Move one directory up | `cd ..` |
| `cd \` | Move to drive root | `cd \` |
| `mkdir` | Create directory | `mkdir Projects` |
| `tree` | Display directory structure | `tree` |
| `Clear-Host` | Clear terminal | `Clear-Host` |
| `cls` | Clear terminal | `cls` |

## 2. File management commands

| Command | Description | Example |
|---|---|---|
| `New-Item` | Create file/folder | `New-Item file.txt -ItemType File` |
| `Get-Item` | Get item information | `Get-Item file.txt` |
| `Get-ChildItem` | List files and folders | `Get-ChildItem` |
| `Copy-Item` | Copy files | `Copy-Item a.txt b.txt` |
| `Move-Item` | Move files | `Move-Item a.txt C:\Temp` |
| `Rename-Item` | Rename file | `Rename-Item a.txt b.txt` |
| `Remove-Item` | Delete file/folder | `Remove-Item a.txt` |
| `Test-Path` | Check whether path exists | `Test-Path C:\Temp` |
| `Get-Content` | Read file contents | `Get-Content file.txt` |
| `Set-Content` | Overwrite file contents | `Set-Content file.txt "Hello"` |
| `Add-Content` | Append file contents | `Add-Content file.txt "World"` |
| `Clear-Content` | Clear file contents | `Clear-Content file.txt` |

## 3. System information commands

| Command | Description |
|---|---|
| `hostname` | Display computer name |
| `whoami` | Display current logged-in user |
| `Get-ComputerInfo` | Detailed system information |
| `Get-Date` | Display current date and time |
| `Get-Culture` | Display system culture |
| `Get-TimeZone` | Display system timezone |
| `Get-Process` | List running processes |
| `Get-Service` | List Windows services |
| `systeminfo` | Display Windows system information |
| `$PSVersionTable` | Display PowerShell version |

Examples:

```powershell
hostname
whoami
Get-Date
Get-ComputerInfo
$PSVersionTable
```

## 4. Process management

| Command | Description | Example |
|---|---|---|
| `Get-Process` | List running processes | `Get-Process` |
| `Get-Process notepad` | Find specific process | `Get-Process notepad` |
| `Start-Process` | Start an application | `Start-Process notepad` |
| `Stop-Process` | Terminate a process | `Stop-Process -Name notepad` |
| `Wait-Process` | Wait for process to exit | `Wait-Process -Name notepad` |
| `Get-Process \| Sort-Object CPU` | Sort by CPU | `Get-Process \| Sort-Object CPU -Descending` |

Find processes consuming the most memory:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id, WorkingSet64
```

## 5. Networking commands

| Command | Description | Example |
|---|---|---|
| `ipconfig` | Display IP configuration | `ipconfig` |
| `ipconfig /all` | Detailed network configuration | `ipconfig /all` |
| `ping` | Test connectivity | `ping google.com` |
| `tracert` | Trace network route | `tracert google.com` |
| `nslookup` | DNS lookup | `nslookup google.com` |
| `Test-NetConnection` | Test network connectivity and ports | `Test-NetConnection google.com -Port 443` |
| `Get-NetIPAddress` | Display IP addresses | `Get-NetIPAddress` |
| `Get-NetRoute` | Display routing table | `Get-NetRoute` |
| `Get-NetTCPConnection` | Display TCP connections | `Get-NetTCPConnection` |
| `Resolve-DnsName` | Resolve DNS records | `Resolve-DnsName google.com` |
| `Get-NetAdapter` | Display network adapters | `Get-NetAdapter` |

Check whether a server's port is reachable:

```powershell
Test-NetConnection google.com -Port 443
```

Look for:

```text
TcpTestSucceeded : True
```

## 6. Service management

Windows services are background processes that run independently of user applications.

| Command | Description |
|---|---|
| `Get-Service` | List all services |
| `Get-Service -Name Spooler` | Find specific service |
| `Start-Service Spooler` | Start service |
| `Stop-Service Spooler` | Stop service |
| `Restart-Service Spooler` | Restart service |
| `Set-Service` | Configure service properties |

Example:

```powershell
# Check service status
Get-Service -Name Spooler

# Restart service (requires appropriate permissions)
Restart-Service -Name Spooler
```

## 7. Environment variables

| Command | Description |
|---|---|
| `$env:PATH` | Display PATH |
| `$env:USERNAME` | Current username |
| `$env:COMPUTERNAME` | Computer name |
| `$env:TEMP` | Temporary directory |
| `Get-ChildItem Env:` | List environment variables |
| `$env:MY_VAR = "Hello"` | Set environment variable for current session |

Example:

```powershell
# Read PATH
$env:PATH

# Set environment variable
$env:APP_ENV = "development"

# Read it
$env:APP_ENV
```

## 8. Filtering, sorting and pipelines

One of PowerShell's most powerful features is the pipeline (`|`). It passes objects from one command to another.

| Command | Description | Example |
|---|---|---|
| `Where-Object` | Filter objects | `Get-Process \| Where-Object CPU -gt 100` |
| `Select-Object` | Select properties | `Get-Process \| Select-Object Name, Id` |
| `Sort-Object` | Sort output | `Get-Process \| Sort-Object CPU -Descending` |
| `Measure-Object` | Calculate statistics | `Get-Process \| Measure-Object` |
| `Group-Object` | Group objects | `Get-Process \| Group-Object ProcessName` |
| `Format-Table` | Display as table | `Get-Process \| Format-Table` |
| `Format-List` | Display as list | `Get-Process \| Format-List` |
| `Tee-Object` | Save output while passing it onward | `Get-Process \| Tee-Object output.txt` |

Find processes using more than 100 MB RAM:

```powershell
Get-Process |
    Where-Object { $_.WorkingSet64 -gt 100MB } |
    Select-Object Name, Id, WorkingSet64 |
    Sort-Object WorkingSet64 -Descending
```

## 9. Help and command discovery

| Command | Description |
|---|---|
| `Get-Help` | Get command documentation |
| `Get-Command` | Discover available commands |
| `Get-Command *process*` | Search process-related commands |
| `Get-Alias` | List aliases |
| `Get-Alias ls` | Find alias definition |
| `Get-Member` | Inspect object properties and methods |
| `Update-Help` | Update help documentation |

Examples:

```powershell
Get-Help Get-Process -Full
Get-Command *network*
Get-Process | Get-Member
```

`Get-Member` is particularly important because PowerShell operates on objects.

## 10. Execution and scripting basics

| Command | Description |
|---|---|
| `Write-Output` | Print output |
| `Write-Host` | Write directly to console |
| `Read-Host` | Read user input |
| `Set-ExecutionPolicy` | Configure script execution policy |
| `Invoke-Command` | Execute commands remotely |
| `Invoke-WebRequest` | Make HTTP requests |
| `Start-Job` | Start background job |
| `Get-Job` | List jobs |
| `Receive-Job` | Retrieve job output |

Example:

```powershell
$name = Read-Host "Enter your name"
Write-Output "Hello, $name"
```

## 11. CMD vs PowerShell – Important differences

| Task | CMD | PowerShell |
|---|---|---|
| List files | `dir` | `Get-ChildItem` |
| Change directory | `cd` | `Set-Location` |
| Delete file | `del` | `Remove-Item` |
| Copy file | `copy` | `Copy-Item` |
| Read file | `type` | `Get-Content` |
| Processes | `tasklist` | `Get-Process` |
| Kill process | `taskkill` | `Stop-Process` |
| Clear terminal | `cls` | `Clear-Host` |
| Network config | `ipconfig` | `Get-NetIPConfiguration` |

Many CMD commands and aliases such as `dir`, `cd`, `ls`, and `cat` also work in PowerShell.

## 12. Practical exercises

Run these exercises in your PowerShell terminal.

### Exercise 1: Create a project directory

```powershell
mkdir PowerShell-Lab
cd PowerShell-Lab
```

### Exercise 2: Create three files

```powershell
New-Item app.txt, config.txt, log.txt -ItemType File
```

### Exercise 3: Write and read content

```powershell
Set-Content app.txt "Hello PowerShell"
Get-Content app.txt
```

### Exercise 4: Copy and rename a file

```powershell
Copy-Item app.txt backup.txt
Rename-Item backup.txt app-backup.txt
```

### Exercise 5: Find the top 5 memory-consuming processes

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5 Name, Id, WorkingSet64
```

### Exercise 6: Check network connectivity

```powershell
Test-NetConnection google.com -Port 443
```

### Exercise 7: Find running services

```powershell
Get-Service | Where-Object Status -eq Running
```

### Exercise 8: Search for all TXT files

```powershell
Get-ChildItem -Filter *.txt
```

## 13. Recommended learning sequence

For infrastructure, platform engineering and SRE roles, learn PowerShell in this order:

1. **Basics:** Navigation, files, directories, variables.
2. **System administration:** Processes, services, users, permissions.
3. **Networking:** IP, DNS, TCP, ports, firewall.
4. **PowerShell scripting:** Variables, loops, conditions, functions, error handling.
5. **Automation:** Scheduled tasks, background jobs, REST APIs.
6. **Cloud and DevOps:** Azure PowerShell (`Az` module), Windows administration, CI/CD automation.

**Recommendation:** Learn both PowerShell and Bash. PowerShell is especially useful for Windows and Azure administration, while Bash is essential for Linux-based infrastructure.
