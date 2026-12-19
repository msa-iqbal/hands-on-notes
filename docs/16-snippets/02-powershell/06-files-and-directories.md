# PowerShell Files and Directories

PowerShell provides commands and .NET capabilities for creating, reading, writing, copying, moving, renaming, searching, and deleting files and directories.

File and directory operations are essential for system administration, automation, application deployment, backup management, log processing, and configuration management.

PowerShell uses a provider-based architecture, so many filesystem commands work with both traditional filesystem paths and other PowerShell providers.

# 🗁 Understanding Filesystem Commands

PowerShell provides several commands for working with files and directories.

| Command | Purpose |
|---|---|
| `Get-Location` | Displays the current location |
| `Set-Location` | Changes the current location |
| `Get-ChildItem` | Lists files and directories |
| `New-Item` | Creates files and directories |
| `Get-Item` | Retrieves an item |
| `Test-Path` | Checks whether a path exists |
| `Copy-Item` | Copies files and directories |
| `Move-Item` | Moves files and directories |
| `Rename-Item` | Renames files and directories |
| `Remove-Item` | Deletes files and directories |
| `Get-Content` | Reads file content |
| `Set-Content` | Replaces file content |
| `Add-Content` | Appends file content |
| `Clear-Content` | Removes file content without deleting the file |
| `Out-File` | Writes command output to a file |
| `Resolve-Path` | Resolves a path to its full path |
| `Join-Path` | Combines path components |

# 🗁 Current Working Directory

Use `Get-Location` to display the current PowerShell location.

```powershell
Get-Location
```

**Change the current directory:**

```powershell
Set-Location "C:\Users\Administrator\Documents"
```

**Navigate to the parent directory:**

```powershell
Set-Location ..
```

**Navigate to the filesystem root:**

```powershell
Set-Location C:\
```

**Return to the previous location:**

```powershell
Set-Location -
```

**Display the current directory:**

```powershell
(Get-Location).Path
```

Aliases:

```powershell
pwd
cd C:\Windows
```

`pwd` is an alias for `Get-Location`, while `cd` is an alias for `Set-Location`.

# 🗁 Listing Files and Directories

Use `Get-ChildItem` to list files and directories.

```powershell
Get-ChildItem
```

**List a specific directory:**

```powershell
Get-ChildItem -Path "C:\Windows"
```

**List files only:**

```powershell
Get-ChildItem -File
```

**List directories only:**

```powershell
Get-ChildItem -Directory
```

**Include hidden items:**

```powershell
Get-ChildItem -Force
```

**List files with detailed properties:**

```powershell
Get-ChildItem |
    Format-Table Name, Length, LastWriteTime, Attributes
```

**List items recursively:**

```powershell
Get-ChildItem -Path "C:\Projects" -Recurse
```

**List only files recursively:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse
```

**List only directories recursively:**

```powershell
Get-ChildItem -Path "C:\Projects" -Directory -Recurse
```

**Use the common alias:**

```powershell
ls
dir
```

Both `ls` and `dir` are aliases for `Get-ChildItem` in standard PowerShell environments.

# 🗁 Filtering Directory Contents

Use `-Filter`, `-Include`, `-Exclude`, and `Where-Object` to narrow search results.

**Find text files:**

```powershell
Get-ChildItem -Path "C:\Projects" -Filter "*.txt"
```

**Find PowerShell scripts:**

```powershell
Get-ChildItem -Path "C:\Scripts" -Filter "*.ps1"
```

**Find files larger than 10 MB:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Where-Object {
        $_.Length -gt 10MB
    }
```

**Find files modified within the last seven days:**

```powershell
$cutoffDate = (Get-Date).AddDays(-7)

Get-ChildItem -Path "C:\Logs" -File -Recurse |
    Where-Object {
        $_.LastWriteTime -ge $cutoffDate
    }
```

**Find files with a specific extension:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse |
    Where-Object {
        $_.Extension -eq ".ps1"
    }
```

**Exclude temporary files:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Where-Object {
        $_.Extension -ne ".tmp"
    }
```

# 🗁 Creating Directories

Use `New-Item` with `-ItemType Directory`.

```powershell
New-Item -Path "C:\Projects\MyApplication" -ItemType Directory
```

**Create a directory using the current location:**

```powershell
New-Item -Path ".\Projects" -ItemType Directory
```

**Create nested directories:**

```powershell
New-Item `
    -Path "C:\Projects\MyApplication\Logs" `
    -ItemType Directory `
    -Force
```

The `-Force` parameter allows the command to create missing parent directories and avoids errors when the target directory already exists.

**Create multiple directories:**

```powershell
$directories = @(
    "C:\Projects\Frontend"
    "C:\Projects\Backend"
    "C:\Projects\Documentation"
)

foreach ($directory in $directories) {
    New-Item -Path $directory -ItemType Directory -Force
}
```

**Create a directory only if it does not exist:**

```powershell
$directory = "C:\Projects\MyApplication"

if (-not (Test-Path -LiteralPath $directory -PathType Container)) {
    New-Item -Path $directory -ItemType Directory -Force
}
```

# 🗁 Creating Files

Use `New-Item` with `-ItemType File`.

**Create an empty file:**

```powershell
New-Item -Path "C:\Projects\notes.txt" -ItemType File
```

**Create a file with content:**

```powershell
New-Item `
    -Path "C:\Projects\notes.txt" `
    -ItemType File `
    -Value "PowerShell file management"
```

**Create multiple files:**

```powershell
$files = @(
    "README.md"
    "config.json"
    "app.ps1"
)

foreach ($file in $files) {
    New-Item `
        -Path "C:\Projects\MyApplication\$file" `
        -ItemType File `
        -Force
}
```

**Create a file only if it does not exist:**

```powershell
$file = "C:\Projects\notes.txt"

if (-not (Test-Path -LiteralPath $file -PathType Leaf)) {
    New-Item -Path $file -ItemType File
}
```

# 🗁 Checking Path Existence

Use `Test-Path` to determine whether a file or directory exists.

**Check a path:**

```powershell
Test-Path "C:\Windows"
```

**Check whether a file exists:**

```powershell
Test-Path "C:\Windows\win.ini" -PathType Leaf
```

**Check whether a directory exists:**

```powershell
Test-Path "C:\Windows" -PathType Container
```

**Use a conditional statement:**

```powershell
$file = "C:\Projects\config.json"

if (Test-Path -LiteralPath $file -PathType Leaf) {
    Write-Output "File exists."
}
else {
    Write-Output "File does not exist."
}
```

**Check multiple paths:**

```powershell
$paths = @(
    "C:\Windows"
    "C:\Program Files"
    "C:\Temp"
)

foreach ($path in $paths) {
    if (Test-Path -LiteralPath $path) {
        Write-Output "Found: $path"
    }
    else {
        Write-Output "Missing: $path"
    }
}
```

`-PathType Leaf` checks for a file-like item, while `-PathType Container` checks for a directory-like item.

# 🗁 Retrieving File and Directory Information

Use `Get-Item` to retrieve an item's properties.

```powershell
Get-Item "C:\Windows\win.ini"
```

**Retrieve a directory:**

```powershell
Get-Item "C:\Windows"
```

**Get the file name:**

```powershell
$file = Get-Item "C:\Windows\win.ini"

$file.Name
```

**Get the full path:**

```powershell
$file.FullName
```

**Get the file extension:**

```powershell
$file.Extension
```

**Get the file size:**

```powershell
$file.Length
```

**Get file timestamps:**

```powershell
$file.CreationTime
$file.LastWriteTime
$file.LastAccessTime
```

**Get file attributes:**

```powershell
$file.Attributes
```

**Display selected properties:**

```powershell
Get-Item "C:\Windows\win.ini" |
    Select-Object Name, FullName, Extension, Length, CreationTime, LastWriteTime, Attributes
```

# 🗁 Reading File Content

Use `Get-Content` to read a file.

```powershell
Get-Content "C:\Projects\notes.txt"
```

**Read the first lines:**

```powershell
Get-Content "C:\Projects\notes.txt" -TotalCount 5
```

**Read the last lines:**

```powershell
Get-Content "C:\Projects\notes.txt" -Tail 10
```

**Read a specific line by index:**

```powershell
$lines = Get-Content "C:\Projects\notes.txt"

$lines[0]
$lines[1]
```

PowerShell array indexing starts at zero.

**Read the entire file as one string:**

```powershell
$content = Get-Content "C:\Projects\notes.txt" -Raw

$content
```

Without `-Raw`, `Get-Content` normally returns an array of lines. With `-Raw`, it returns the file content as one string.

**Read a file using a variable:**

```powershell
$filePath = "C:\Projects\notes.txt"

$content = Get-Content -LiteralPath $filePath

$content
```

# 🗁 Writing File Content

Use `Set-Content` to create or replace file content.

```powershell
Set-Content `
    -Path "C:\Projects\notes.txt" `
    -Value "Welcome to PowerShell"
```

**Write multiple lines:**

```powershell
$content = @(
    "PowerShell"
    "File Management"
    "Automation"
)

Set-Content `
    -Path "C:\Projects\notes.txt" `
    -Value $content
```

**Write content using a variable:**

```powershell
$message = "System maintenance completed."

Set-Content `
    -Path "C:\Projects\status.txt" `
    -Value $message
```

**Write UTF-8 content:**

```powershell
Set-Content `
    -Path "C:\Projects\notes.txt" `
    -Value "PowerShell documentation" `
    -Encoding utf8
```

Encoding behavior differs between Windows PowerShell 5.1 and PowerShell 7. In particular, UTF-8 output defaults and the meaning of `utf8` differ. Specify the encoding explicitly when file compatibility matters.

# 🗁 Appending File Content

Use `Add-Content` to append data without replacing existing content.

```powershell
Add-Content `
    -Path "C:\Projects\notes.txt" `
    -Value "New line added."
```

**Append multiple lines:**

```powershell
$messages = @(
    "Application started."
    "Configuration loaded."
    "Application ready."
)

Add-Content `
    -Path "C:\Projects\application.log" `
    -Value $messages
```

**Append a timestamped log entry:**

```powershell
$timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

$message = "[$timestamp] Application started."

Add-Content `
    -Path "C:\Projects\application.log" `
    -Value $message
```

**Append command output:**

```powershell
Get-Service |
    Select-Object Name, Status |
    Out-String |
    Add-Content "C:\Projects\services.log"
```

# 🗁 Clearing File Content

Use `Clear-Content` to remove a file's contents while keeping the file itself.

```powershell
Clear-Content "C:\Projects\notes.txt"
```

**Clear multiple files:**

```powershell
$files = @(
    "C:\Projects\app.log"
    "C:\Projects\error.log"
)

foreach ($file in $files) {
    if (Test-Path -LiteralPath $file -PathType Leaf) {
        Clear-Content -LiteralPath $file
    }
}
```

**Clear a log file conditionally:**

```powershell
$logFile = "C:\Projects\application.log"

if (Test-Path -LiteralPath $logFile -PathType Leaf) {
    Clear-Content -LiteralPath $logFile
}
```

`Clear-Content` does not delete the file. Use `Remove-Item` when the file itself must be removed.

# 🗁 Copying Files

Use `Copy-Item` to copy files.

```powershell
Copy-Item `
    -Path "C:\Projects\notes.txt" `
    -Destination "C:\Backup\notes.txt"
```

**Copy a file into a directory:**

```powershell
Copy-Item `
    -Path "C:\Projects\notes.txt" `
    -Destination "C:\Backup"
```

**Copy multiple files:**

```powershell
Copy-Item `
    -Path "C:\Projects\*.txt" `
    -Destination "C:\Backup"
```

**Copy files recursively:**

```powershell
Copy-Item `
    -Path "C:\Projects" `
    -Destination "C:\Backup\Projects" `
    -Recurse
```

**Copy hidden files and directories:**

```powershell
Get-ChildItem -Path "C:\Projects" -Force |
    Copy-Item -Destination "C:\Backup" -Recurse -Force
```

**Overwrite existing files:**

```powershell
Copy-Item `
    -Path "C:\Projects\config.json" `
    -Destination "C:\Backup\config.json" `
    -Force
```

The `-Force` parameter can overwrite existing destination files, subject to permissions and filesystem restrictions. It does not bypass access controls.

# 🗁 Moving Files and Directories

Use `Move-Item` to move files or directories.

```powershell
Move-Item `
    -Path "C:\Projects\notes.txt" `
    -Destination "C:\Backup\notes.txt"
```

**Move a file into another directory:**

```powershell
Move-Item `
    -Path "C:\Projects\report.pdf" `
    -Destination "C:\Documents"
```

**Move multiple files:**

```powershell
Move-Item `
    -Path "C:\Projects\*.log" `
    -Destination "C:\Archive"
```

**Move a directory:**

```powershell
Move-Item `
    -Path "C:\Projects\OldApplication" `
    -Destination "C:\Archive"
```

**Move and overwrite an existing destination:**

```powershell
Move-Item `
    -Path "C:\Projects\config.json" `
    -Destination "C:\Backup\config.json" `
    -Force
```

Moving across different filesystems may involve copying and deleting rather than a single filesystem rename operation.

# 🗁 Renaming Files and Directories

Use `Rename-Item` to rename an item.

**Rename a file:**

```powershell
Rename-Item `
    -Path "C:\Projects\old-name.txt" `
    -NewName "new-name.txt"
```

**Rename a directory:**

```powershell
Rename-Item `
    -Path "C:\Projects\OldFolder" `
    -NewName "NewFolder"
```

**Rename files using a pattern:**

```powershell
Get-ChildItem -Path "C:\Projects" -Filter "*.txt" |
    ForEach-Object {
        $newName = $_.BaseName + "-backup" + $_.Extension

        Rename-Item `
            -LiteralPath $_.FullName `
            -NewName $newName
    }
```

**Add a prefix to filenames:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    ForEach-Object {
        Rename-Item `
            -LiteralPath $_.FullName `
            -NewName "archive-$($_.Name)"
    }
```

Test bulk renaming logic against sample files before running it on important data.

# 🗁 Deleting Files

Use `Remove-Item` to delete files.

```powershell
Remove-Item "C:\Projects\notes.txt"
```

**Delete multiple files:**

```powershell
Remove-Item "C:\Projects\*.tmp"
```

**Delete a file using a variable:**

```powershell
$file = "C:\Projects\temporary.txt"

Remove-Item -LiteralPath $file
```

**Delete files forcefully:**

```powershell
Remove-Item `
    -Path "C:\Projects\hidden.txt" `
    -Force
```

The `-Force` parameter allows removal of certain hidden or read-only items, subject to permissions and filesystem restrictions.

**Delete files after confirmation:**

```powershell
Remove-Item `
    -Path "C:\Projects\notes.txt" `
    -Confirm
```

**Delete files with a prompt:**

```powershell
Remove-Item `
    -Path "C:\Projects\*.tmp" `
    -WhatIf
```

`-WhatIf` previews the operation without performing it.

# 🗁 Deleting Directories

Use `Remove-Item` with `-Recurse` to remove a directory and its contents.

```powershell
Remove-Item `
    -Path "C:\Projects\OldFolder" `
    -Recurse
```

**Forcefully delete a directory:**

```powershell
Remove-Item `
    -Path "C:\Projects\OldFolder" `
    -Recurse `
    -Force
```

**Delete only an empty directory:**

```powershell
Remove-Item "C:\Projects\EmptyFolder"
```

**Preview directory deletion:**

```powershell
Remove-Item `
    -Path "C:\Projects\OldFolder" `
    -Recurse `
    -WhatIf
```

Always verify the target path before recursive deletion. Avoid constructing destructive paths from unvalidated input.

# 🗁 Working with File Extensions

Use `.Extension` to retrieve a file extension.

```powershell
$file = Get-Item "C:\Projects\report.pdf"

$file.Extension
```

**Get a filename without its extension:**

```powershell
$file.BaseName
```

**Get the filename with its extension:**

```powershell
$file.Name
```

**Change a file extension by renaming:**

```powershell
Rename-Item `
    -Path "C:\Projects\notes.txt" `
    -NewName "notes.md"
```

Changing a filename extension does not convert the file's internal format.

**Find files by extension:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Where-Object {
        $_.Extension -in @(".txt", ".md", ".log")
    }
```

# 🗁 Working with File Paths

Use `Join-Path` to combine path components.

```powershell
$basePath = "C:\Projects"
$fileName = "notes.txt"

$filePath = Join-Path $basePath $fileName

$filePath
```

**Build nested paths:**

```powershell
$basePath = "C:\Projects"

$logsPath = Join-Path $basePath "Application\Logs"

$logsPath
```

**Resolve a path:**

```powershell
Resolve-Path ".\notes.txt"
```

`Resolve-Path` normally requires the target path to exist.

**Get an absolute path:**

```powershell
$absolutePath = [System.IO.Path]::GetFullPath(".\notes.txt")

$absolutePath
```

**Get a parent directory:**

```powershell
$directory = Split-Path "C:\Projects\notes.txt" -Parent

$directory
```

**Get a filename from a path:**

```powershell
Split-Path "C:\Projects\notes.txt" -Leaf
```

**Get a path without its filename:**

```powershell
Split-Path "C:\Projects\notes.txt" -Parent
```

**Use literal paths:**

```powershell
Get-Item -LiteralPath "C:\Projects\[Archive]\notes.txt"
```

`-LiteralPath` treats wildcard characters such as `[` and `]` as ordinary path characters rather than wildcard expressions.

# 🗁 Wildcards in File Operations

PowerShell supports wildcard patterns in many filesystem commands.

| Wildcard | Meaning |
|---|---|
| `*` | Matches zero or more characters |
| `?` | Matches exactly one character |
| `[abc]` | Matches one character from the specified set |
| `[a-z]` | Matches one character from a range |

**Find all text files:**

```powershell
Get-ChildItem "C:\Projects\*.txt"
```

**Find files beginning with `app`:**

```powershell
Get-ChildItem "C:\Projects\app*"
```

**Find files with a three-character name before the extension:**

```powershell
Get-ChildItem "C:\Projects\???.txt"
```

**Delete all temporary files:**

```powershell
Remove-Item "C:\Projects\*.tmp" -WhatIf
```

Use `-LiteralPath` when a path contains wildcard characters that should be interpreted literally.

# 🗁 Searching for Files

Use `Get-ChildItem` with `-Recurse` and filtering.

**Find a specific filename:**

```powershell
Get-ChildItem `
    -Path "C:\Projects" `
    -Filter "config.json" `
    -File `
    -Recurse
```

**Find all PowerShell scripts:**

```powershell
Get-ChildItem `
    -Path "C:\Scripts" `
    -Filter "*.ps1" `
    -File `
    -Recurse
```

**Find large files:**

```powershell
Get-ChildItem `
    -Path "C:\Projects" `
    -File `
    -Recurse |
    Where-Object {
        $_.Length -gt 100MB
    }
```

**Find files modified before a date:**

```powershell
$cutoffDate = Get-Date "2026-01-01"

Get-ChildItem -Path "C:\Logs" -File -Recurse |
    Where-Object {
        $_.LastWriteTime -lt $cutoffDate
    }
```

**Find empty files:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse |
    Where-Object {
        $_.Length -eq 0
    }
```

# 🗁 Searching Inside Files

Use `Select-String` to search for text patterns inside files.

**Search for a word:**

```powershell
Select-String `
    -Path "C:\Projects\*.txt" `
    -Pattern "PowerShell"
```

**Search recursively:**

```powershell
Get-ChildItem `
    -Path "C:\Projects" `
    -Filter "*.log" `
    -File `
    -Recurse |
    Select-String -Pattern "ERROR"
```

**Search without case sensitivity:**

```powershell
Select-String `
    -Path "C:\Projects\notes.txt" `
    -Pattern "powershell" `
    -CaseSensitive:$false
```

**Search for multiple patterns:**

```powershell
Select-String `
    -Path "C:\Projects\application.log" `
    -Pattern "ERROR", "WARNING", "FAILED"
```

**Display matching line numbers:**

```powershell
Select-String `
    -Path "C:\Projects\application.log" `
    -Pattern "ERROR" |
    Select-Object Path, LineNumber, Line
```

**Use regular expressions:**

```powershell
Select-String `
    -Path "C:\Projects\application.log" `
    -Pattern "\bERROR\b"
```

`Select-String` uses regular expressions by default. Use `-SimpleMatch` when searching for a literal string.

# 🗁 File Size and Disk Usage

File sizes are available through the `.Length` property.

**Display file sizes:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Select-Object Name, Length
```

**Display file sizes in megabytes:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Select-Object Name,
        @{Name = "SizeMB"; Expression = {
            [math]::Round($_.Length / 1MB, 2)
        }}
```

**Calculate total directory file size:**

```powershell
$files = Get-ChildItem `
    -Path "C:\Projects" `
    -File `
    -Recurse

$totalBytes = ($files | Measure-Object -Property Length -Sum).Sum

$totalMB = [math]::Round($totalBytes / 1MB, 2)

Write-Output "Total size: $totalMB MB"
```

**Find the five largest files:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse |
    Sort-Object Length -Descending |
    Select-Object -First 5 Name, FullName, Length
```

# 🗁 Working with File Attributes

Files have attributes such as Hidden, ReadOnly, Archive, and System.

**Display attributes:**

```powershell
Get-Item "C:\Projects\notes.txt" |
    Select-Object Name, Attributes
```

**Set a file as read-only:**

```powershell
$file = Get-Item "C:\Projects\notes.txt"

$file.Attributes = $file.Attributes -bor [System.IO.FileAttributes]::ReadOnly
```

**Remove the read-only attribute:**

```powershell
$file = Get-Item "C:\Projects\notes.txt"

$file.Attributes = $file.Attributes -band (-bnot [System.IO.FileAttributes]::ReadOnly)
```

**Set a file as hidden:**

```powershell
$file = Get-Item "C:\Projects\notes.txt"

$file.Attributes = $file.Attributes -bor [System.IO.FileAttributes]::Hidden
```

**Remove the hidden attribute:**

```powershell
$file = Get-Item "C:\Projects\notes.txt"

$file.Attributes = $file.Attributes -band (-bnot [System.IO.FileAttributes]::Hidden)
```

The `-bor`, `-band`, and `-bnot` operators perform bitwise operations on attribute flags.

# 🗁 Working with Temporary Files

Use the system temporary directory for temporary data.

**Get the temporary directory:**

```powershell
$tempPath = [System.IO.Path]::GetTempPath()

$tempPath
```

**Create a temporary file:**

```powershell
$tempFile = [System.IO.Path]::GetTempFileName()

$tempFile
```

`GetTempFileName()` creates an empty temporary file and returns its full path.

**Write temporary content:**

```powershell
$tempFile = [System.IO.Path]::GetTempFileName()

Set-Content -Path $tempFile -Value "Temporary information"
```

**Read temporary content:**

```powershell
Get-Content -Path $tempFile
```

**Remove the temporary file:**

```powershell
Remove-Item -LiteralPath $tempFile
```

# 🗁 Working with File Streams

For large files, reading the entire file into memory may be inefficient. .NET stream classes allow data to be processed incrementally.

**Read a file line by line:**

```powershell
$filePath = "C:\Projects\application.log"

$reader = [System.IO.StreamReader]::new($filePath)

try {
    while (-not $reader.EndOfStream) {
        $line = $reader.ReadLine()

        Write-Output $line
    }
}
finally {
    $reader.Dispose()
}
```

**Write to a file using StreamWriter:**

```powershell
$filePath = "C:\Projects\output.log"

$writer = [System.IO.StreamWriter]::new($filePath, $false)

try {
    $writer.WriteLine("Application started.")
    $writer.WriteLine("Processing completed.")
}
finally {
    $writer.Dispose()
}
```

The second constructor argument controls append behavior:

* `$false`: Replace the existing file content.
* `$true`: Append to the existing file.

For ordinary file operations, `Get-Content`, `Set-Content`, and `Add-Content` are usually simpler.

# 🗁 Working with File Permissions

PowerShell can inspect and modify filesystem access control lists (ACLs).

**Get file permissions:**

```powershell
Get-Acl "C:\Projects\notes.txt"
```

**Display access rules:**

```powershell
$acl = Get-Acl "C:\Projects\notes.txt"

$acl.Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

**Get directory permissions:**

```powershell
Get-Acl "C:\Projects"
```

**Set the owner:**

```powershell
$path = "C:\Projects\notes.txt"

$acl = Get-Acl $path

$owner = [System.Security.Principal.NTAccount]::new("Administrators")

$acl.SetOwner($owner)

Set-Acl -Path $path -AclObject $acl
```

Changing ownership and permissions requires appropriate privileges. Always inspect existing ACLs before modifying them.

# 🗁 Exporting Directory Information

Use `Export-Csv` to save file metadata.

**Export directory contents:**

```powershell
Get-ChildItem -Path "C:\Projects" -File |
    Select-Object Name, FullName, Extension, Length, LastWriteTime |
    Export-Csv `
        -Path "C:\Projects\inventory.csv" `
        -NoTypeInformation
```

**Export recursive file information:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse |
    Select-Object Name, FullName, Length, CreationTime, LastWriteTime |
    Export-Csv `
        -Path "C:\Projects\file-inventory.csv" `
        -NoTypeInformation
```

**Export directory contents to JSON:**

```powershell
Get-ChildItem -Path "C:\Projects" -File -Recurse |
    Select-Object Name, FullName, Length, LastWriteTime |
    ConvertTo-Json -Depth 3 |
    Set-Content "C:\Projects\file-inventory.json"
```

# 🗁 Comparing Files

Use `Compare-Object` to compare file contents or collections.

**Compare two text files:**

```powershell
$file1 = Get-Content "C:\Projects\version1.txt"
$file2 = Get-Content "C:\Projects\version2.txt"

Compare-Object `
    -ReferenceObject $file1 `
    -DifferenceObject $file2
```

**Compare file hashes:**

```powershell
Get-FileHash "C:\Projects\version1.zip"

Get-FileHash "C:\Projects\version2.zip"
```

**Compare SHA-256 hashes:**

```powershell
$hash1 = (Get-FileHash "C:\Projects\version1.zip" -Algorithm SHA256).Hash

$hash2 = (Get-FileHash "C:\Projects\version2.zip" -Algorithm SHA256).Hash

if ($hash1 -eq $hash2) {
    Write-Output "Files are identical."
}
else {
    Write-Output "Files are different."
}
```

Matching cryptographic hashes provide strong evidence that file contents are identical.

# 🗁 File Hashing

Use `Get-FileHash` to calculate a cryptographic hash of a file.

```powershell
Get-FileHash "C:\Projects\notes.txt"
```

**Specify an algorithm:**

```powershell
Get-FileHash `
    -Path "C:\Projects\notes.txt" `
    -Algorithm SHA256
```

Supported algorithms commonly include:

* `SHA1`
* `SHA256`
* `SHA384`
* `SHA512`
* `MD5`

For integrity verification, prefer SHA-256 or a stronger supported algorithm rather than MD5 or SHA-1.

**Verify a downloaded file:**

```powershell
$expectedHash = "EXPECTED_SHA256_HASH"

$fileHash = (
    Get-FileHash `
        -Path "C:\Downloads\application.zip" `
        -Algorithm SHA256
).Hash

if ($fileHash -eq $expectedHash) {
    Write-Output "File integrity verified."
}
else {
    Write-Output "Hash mismatch."
}
```

Replace the placeholder with a trusted hash obtained from the software publisher.

# 🗁 Working with Symbolic Links

PowerShell can create symbolic links using `New-Item`.

**Create a symbolic link to a file:**

```powershell
New-Item `
    -ItemType SymbolicLink `
    -Path "C:\Links\notes.txt" `
    -Target "C:\Projects\notes.txt"
```

**Create a symbolic link to a directory:**

```powershell
New-Item `
    -ItemType SymbolicLink `
    -Path "C:\Links\Projects" `
    -Target "C:\Projects"
```

**Create a directory junction:**

```powershell
New-Item `
    -ItemType Junction `
    -Path "C:\Links\ProjectData" `
    -Target "C:\Projects"
```

**Inspect a symbolic link:**

```powershell
Get-Item "C:\Links\notes.txt" |
    Format-List Name, FullName, LinkType, Target
```

Creating symbolic links may require Developer Mode or elevated privileges, depending on Windows configuration and policy.

# 🗁 Working with ZIP Archives

PowerShell provides `Compress-Archive` and `Expand-Archive` for ZIP files.

**Compress a directory:**

```powershell
Compress-Archive `
    -Path "C:\Projects\MyApplication" `
    -DestinationPath "C:\Backup\MyApplication.zip"
```

**Compress multiple files:**

```powershell
Compress-Archive `
    -Path "C:\Projects\*.ps1" `
    -DestinationPath "C:\Backup\Scripts.zip"
```

**Update an existing archive:**

```powershell
Compress-Archive `
    -Path "C:\Projects\README.md" `
    -DestinationPath "C:\Backup\Scripts.zip" `
    -Update
```

**Extract an archive:**

```powershell
Expand-Archive `
    -Path "C:\Backup\MyApplication.zip" `
    -DestinationPath "C:\Restored\MyApplication"
```

**Overwrite existing extracted files:**

```powershell
Expand-Archive `
    -Path "C:\Backup\MyApplication.zip" `
    -DestinationPath "C:\Restored\MyApplication" `
    -Force
```

# 🗁 Error Handling in File Operations

File operations can fail because of missing paths, access restrictions, locked files, invalid filenames, or storage problems.

Use `try`, `catch`, and `-ErrorAction Stop` to handle terminating errors.

**Handle file reading errors:**

```powershell
$file = "C:\Projects\notes.txt"

try {
    $content = Get-Content -LiteralPath $file -ErrorAction Stop

    Write-Output $content
}
catch {
    Write-Error "Unable to read file: $($_.Exception.Message)"
}
```

**Handle directory creation errors:**

```powershell
$directory = "C:\Projects\MyApplication"

try {
    New-Item `
        -Path $directory `
        -ItemType Directory `
        -ErrorAction Stop |
        Out-Null

    Write-Output "Directory created successfully."
}
catch {
    Write-Error "Directory creation failed: $($_.Exception.Message)"
}
```

**Handle file deletion errors:**

```powershell
$file = "C:\Projects\temporary.txt"

try {
    Remove-Item `
        -LiteralPath $file `
        -ErrorAction Stop

    Write-Output "File deleted successfully."
}
catch {
    Write-Error "Unable to delete file: $($_.Exception.Message)"
}
```

`-ErrorAction Stop` converts applicable non-terminating errors into terminating errors so they can be handled by `catch`.

# 🗁 Practical Example: Create a Project Structure

Create a standard application directory structure.

```powershell
$projectRoot = "C:\Projects\InventorySystem"

$directories = @(
    "src"
    "config"
    "logs"
    "backups"
    "scripts"
    "documentation"
)

if (-not (Test-Path -LiteralPath $projectRoot)) {
    New-Item `
        -Path $projectRoot `
        -ItemType Directory `
        -Force |
        Out-Null
}

foreach ($directory in $directories) {
    $path = Join-Path $projectRoot $directory

    New-Item `
        -Path $path `
        -ItemType Directory `
        -Force |
        Out-Null
}

$files = @(
    "README.md"
    "config\settings.json"
    "logs\application.log"
    "scripts\setup.ps1"
)

foreach ($file in $files) {
    $path = Join-Path $projectRoot $file

    New-Item `
        -Path $path `
        -ItemType File `
        -Force |
        Out-Null
}

Write-Output "Project structure created."
```

# 🗁 Practical Example: Automated Log Cleanup

Find and remove old log files.

```powershell
$logDirectory = "C:\Application\Logs"
$retentionDays = 30

$cutoffDate = (Get-Date).AddDays(-$retentionDays)

if (-not (Test-Path -LiteralPath $logDirectory -PathType Container)) {
    Write-Error "Log directory does not exist."
    return
}

$oldLogs = Get-ChildItem `
    -Path $logDirectory `
    -Filter "*.log" `
    -File `
    -Recurse |
    Where-Object {
        $_.LastWriteTime -lt $cutoffDate
    }

foreach ($log in $oldLogs) {
    Remove-Item `
        -LiteralPath $log.FullName `
        -WhatIf
}
```

After reviewing the preview, remove `-WhatIf` to perform the deletion.

# 🗁 Practical Example: Backup Files

Create timestamped backups of a directory.

```powershell
$source = "C:\Projects\MyApplication"
$backupRoot = "C:\Backups"

$timestamp = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"

$backupPath = Join-Path $backupRoot "MyApplication_$timestamp"

if (-not (Test-Path -LiteralPath $source -PathType Container)) {
    Write-Error "Source directory does not exist."
    return
}

New-Item `
    -Path $backupRoot `
    -ItemType Directory `
    -Force |
    Out-Null

Copy-Item `
    -Path $source `
    -Destination $backupPath `
    -Recurse

Write-Output "Backup created: $backupPath"
```

**Create a compressed backup:**

```powershell
$source = "C:\Projects\MyApplication"
$backupRoot = "C:\Backups"

$timestamp = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"

$archive = Join-Path $backupRoot "MyApplication_$timestamp.zip"

New-Item `
    -Path $backupRoot `
    -ItemType Directory `
    -Force |
    Out-Null

Compress-Archive `
    -Path $source `
    -DestinationPath $archive

Write-Output "Archive created: $archive"
```

# 🗁 Practical Example: Find and Report Large Files

Generate a report of files larger than a specified size.

```powershell
$searchPath = "C:\Projects"
$minimumSize = 100MB

$largeFiles = Get-ChildItem `
    -Path $searchPath `
    -File `
    -Recurse |
    Where-Object {
        $_.Length -gt $minimumSize
    } |
    Select-Object Name,
        FullName,
        @{Name = "SizeMB"; Expression = {
            [math]::Round($_.Length / 1MB, 2)
        }},
        LastWriteTime

$largeFiles |
    Sort-Object SizeMB -Descending |
    Format-Table -AutoSize
```

**Export the report:**

```powershell
$largeFiles |
    Export-Csv `
        -Path "C:\Reports\large-files.csv" `
        -NoTypeInformation
```

# 🗁 Practical Example: Synchronize a Directory

Copy files from a source directory to a destination when they are missing or newer.

```powershell
$source = "C:\Projects\MyApplication"
$destination = "C:\Backups\MyApplication"

if (-not (Test-Path -LiteralPath $source -PathType Container)) {
    Write-Error "Source directory does not exist."
    return
}

New-Item `
    -Path $destination `
    -ItemType Directory `
    -Force |
    Out-Null

$sourceFiles = Get-ChildItem `
    -Path $source `
    -File `
    -Recurse

foreach ($file in $sourceFiles) {
    $relativePath = $file.FullName.Substring($source.Length).TrimStart('\')

    $destinationFile = Join-Path $destination $relativePath

    $destinationDirectory = Split-Path $destinationFile -Parent

    New-Item `
        -Path $destinationDirectory `
        -ItemType Directory `
        -Force |
        Out-Null

    $shouldCopy = -not (Test-Path -LiteralPath $destinationFile)

    if (-not $shouldCopy) {
        $existingFile = Get-Item -LiteralPath $destinationFile

        $shouldCopy = (
            $file.LastWriteTime -gt $existingFile.LastWriteTime
        )
    }

    if ($shouldCopy) {
        Copy-Item `
            -LiteralPath $file.FullName `
            -Destination $destinationFile `
            -Force
    }
}
```

This example copies missing files and files with newer source modification timestamps. It does not delete extra destination files or guarantee content-level synchronization.

For robust directory synchronization, consider `robocopy`, which provides retry, logging, mirroring, and other advanced options.

# 🗁 Practical Example: Directory Inventory

Create a report containing files and directories.

```powershell
$root = "C:\Projects"

$inventory = Get-ChildItem `
    -Path $root `
    -Recurse `
    -Force |
    Select-Object `
        Name,
        FullName,
        @{Name = "Type"; Expression = {
            if ($_.PSIsContainer) {
                "Directory"
            }
            else {
                "File"
            }
        }},
        @{Name = "SizeBytes"; Expression = {
            if ($_.PSIsContainer) {
                $null
            }
            else {
                $_.Length
            }
        }},
        CreationTime,
        LastWriteTime

$inventory |
    Export-Csv `
        -Path "C:\Projects\directory-inventory.csv" `
        -NoTypeInformation
```

# 🗁 PowerShell Filesystem Providers

PowerShell providers expose different data stores through a common navigation model.

Common providers include:

| Provider | Drive examples | Purpose |
|---|---|---|
| FileSystem | `C:`, `D:` | Files and directories |
| Registry | `HKLM:`, `HKCU:` | Windows Registry |
| Environment | `Env:` | Environment variables |
| Certificate | `Cert:` | Certificate stores |
| Alias | `Alias:` | PowerShell aliases |
| Function | `Function:` | PowerShell functions |
| Variable | `Variable:` | PowerShell variables |

**List available drives:**

```powershell
Get-PSDrive
```

**Display filesystem drives:**

```powershell
Get-PSDrive -PSProvider FileSystem
```

**Navigate to an environment provider:**

```powershell
Set-Location Env:

Get-ChildItem
```

**Return to the filesystem:**

```powershell
Set-Location C:\
```

Filesystem commands are designed to work with filesystem items. Other providers may have different capabilities and semantics.

# 🗁 Common Mistakes

**Using a directory path where a file path is expected:**

```powershell
Get-Content "C:\Projects"
```

Use `Get-ChildItem` to list directory contents and `Get-Content` to read files.

**Confusing `Set-Content` and `Add-Content`:**

```powershell
Set-Content "C:\Projects\notes.txt" "New content"
```

`Set-Content` replaces existing content.

```powershell
Add-Content "C:\Projects\notes.txt" "Additional content"
```

`Add-Content` appends new content.

**Assuming `Get-Content` returns a single string:**

```powershell
$content = Get-Content "C:\Projects\notes.txt"
```

This normally returns separate line objects. Use `-Raw` when a single string is required.

**Using wildcard paths when literal paths are needed:**

```powershell
Get-Item -LiteralPath "C:\Projects\[Archive]\notes.txt"
```

Use `-LiteralPath` for filenames containing wildcard characters.

**Assuming renaming converts a file format:**

```powershell
Rename-Item "report.txt" -NewName "report.pdf"
```

This changes only the filename. It does not convert the file content into PDF format.

**Ignoring hidden files:**

```powershell
Get-ChildItem -Force
```

Use `-Force` when hidden or system items must be included in supported operations.

**Deleting files without checking the target:**

```powershell
Remove-Item "C:\Projects\*.tmp" -WhatIf
```

Preview destructive operations with `-WhatIf` before executing them.

**Using relative paths without checking the current location:**

```powershell
Get-Location
```

Use absolute paths in automation scripts when predictable behavior is required.

**Assuming `-Force` bypasses permissions:**

`-Force` does not grant administrator privileges or bypass filesystem access controls.

**Ignoring errors in bulk operations:**

Use `-ErrorAction Stop` with `try` and `catch` when an operation must fail explicitly and be handled.

# 🗁 Best Practices

* Use absolute paths in scheduled scripts and automation tasks.
* Use `Join-Path` to construct paths instead of manually concatenating path strings.
* Use `-LiteralPath` when filenames contain wildcard characters.
* Check path existence with `Test-Path` before performing dependent operations.
* Use `-File` and `-Directory` to filter filesystem items efficiently.
* Use `-Recurse` only when recursive processing is necessary.
* Use `-Force` deliberately and understand its behavior.
* Use `-WhatIf` to preview destructive or bulk operations.
* Use `-Confirm` when interactive confirmation is appropriate.
* Use `Get-Content -Raw` when the entire file must be read as one string.
* Use `Set-Content` for replacement and `Add-Content` for appending.
* Specify file encoding when exchanging files between different platforms or applications.
* Use `try`, `catch`, and `-ErrorAction Stop` for reliable error handling.
* Use `Get-FileHash` to verify file integrity.
* Use `Export-Csv` or `ConvertTo-Json` for structured reports.
* Avoid repeatedly reading very large files entirely into memory.
* Use streams when processing large files incrementally.
* Validate source and destination paths before copying or moving data.
* Keep backups before bulk renaming, moving, or deleting important files.
* Avoid storing passwords and secrets in plaintext files.
* Use appropriate permissions when modifying protected directories.
* Use `robocopy` when advanced directory synchronization is required.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Processes and Services](./07-processes-and-services.md)
* [PowerShell Networking](./08-networking.md)
* [PowerShell System Administration](./10-system-administration.md)
