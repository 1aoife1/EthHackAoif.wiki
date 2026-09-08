## Run Banner
<img width="1165" height="824" alt="image" src="https://github.com/user-attachments/assets/006316d2-85a6-4400-9d65-d9b9822c661c" />
The command to run this was just the path to the exe file.

## Color Coded Readout

<img width="1010" height="574" alt="image" src="https://github.com/user-attachments/assets/e844dbed-bc48-46e8-bb8d-49cf62d06a0e" />

## Output as text file
<img width="1189" height="815" alt="image" src="https://github.com/user-attachments/assets/f913dbfb-be9f-478d-a21a-887f478b1521" />

# What hash algorithm does WinPEAS use for verification? What is the file hash?+
<img width="1003" height="68" alt="image" src="https://github.com/user-attachments/assets/94fc7f04-985e-4601-af86-f1a69c184836" />

# What does the RED/YELLOW/GREEN color coding indicate?

<img width="987" height="112" alt="image" src="https://github.com/user-attachments/assets/bc3d2e99-174c-4e42-bf91-82a2bc3415da" />

# How long did the full scan take? What factors affect scan duration?

The full scan took around 2 minutes. It parses through things like hidden files, and searches for other similar things consecutively. It depends on how many things there are to search through.

## .\Setup-Lab.ps1 -BenignServicePath “./benign-service/benign-service.exe” -ExploitPayloadPath "exploit-payload/exploit-payload.exe" -LabUser "champuser"
The bypass method here uses a BenignServicePath to hide the ExploitPayloadPath being executed. Essentially, the execution flow is being hijacked.

<img width="747" height="485" alt="image" src="https://github.com/user-attachments/assets/d616b556-aa13-4906-8bbf-69b0262dfd1b" />

1. The unquoted service path vulnerability elevates privileges by allowing an attacker to use it to execute through a malicious service path. If the path points to "C:\Program Files\My Folder\app.exe", Windows tries to run "C:\Program.exe" first, then "C:\Program Files\My.exe", before running the real app

# How to fix
# How to exploit

https://github.com/nickvourd/Windows-Local-Privilege-Escalation-Cookbook/blob/master/Notes/UnquotedServicePath.md

2. According to google, "AlwaysInstallElevated is a Windows policy setting that, when set to 1 in both the user and machine registry paths, forces the Windows Installer to run all .msi packages with full NT AUTHORITY\SYSTEM privileges."

# How to fix
# How to exploit



3. Users can change how the service runs, such as pointing its binary path to a custom payload.

# How to fix
# How to exploit


4. Attackers exploit this to change service execution paths (ImagePath) and run malicious code with elevated NT AUTHORITY\SYSTEM privileges.

# How to fix
# How to exploit


5. This vulnerability allows the user to place malicious DLLS in a specific folder.

# How to fix
# How to exploit


6. This vulnerability allows the user to drop a malicious binary with the same name into that directory. The system will execute the attacker's fake binary first, granting them elevated privileges.

# How to fix
# How to exploit


7. In much the same way, This vulnerability allows the user to drop a malicious binary with the same name into that directory. The system executing the attacker's fake binary first.

# How to fix
# How to exploit


8. This vulnerability allows the user to place files that run on startup for other users.

# How to fix
# How to exploit


9. This vulnerability allows an attacker to read passwords and user information in plaintext in a XML

# How to fix
# How to exploit


10. This vulnerability allows the user to drop a malicious binary into a folder through a scheduled task. 


