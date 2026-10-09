# Task 1: LOLBin Documentation and Enumeration

## Additional LOLBins

### 1. hostname

**Command:**
`hostname`

**Information gathered:** Identifies the hostname of the Windows system.

**Why an attacker wants it:** The hostname identifies the compromised system and helps distinguish it from other systems on the network.

### 2. quser

**Command:**
`quser`

**Information gathered:** Displays currently logged-in users and their session information.

**Why an attacker wants it:** This reveals which users are actively using the system and may help identify potential targets for further access.

### 3. route

**Command:**
`route print`

**Information gathered:** Displays the system's routing table, including network destinations and gateways.

**Why an attacker wants it:** The routing table can reveal other networks the compromised system can communicate with, helping identify potential paths for lateral movement.

### 4. driverquery

**Command:**
`driverquery`

**Information gathered:** Displays installed system drivers.

**Why an attacker wants it:** Installed drivers provide information about the system's hardware, networking, storage, and potentially security software.

### 5. schtasks

**Command:**
`schtasks /query /fo LIST /v`

**Information gathered:** Displays scheduled tasks and their detailed configurations, including execution commands and scheduling information.

**Why an attacker wants it:** Scheduled tasks can reveal programs configured to run automatically, providing insight into system activity and potential persistence mechanisms.

## Compression

After collecting the enumeration results, I compressed the output files into archives using PowerShell's `Compress-Archive`, `tar`, 7-Zip, and `makecab`. This reduces the number of files that need to be transferred and allows the collected data to be moved as a single archive.

### PowerShell Compress-Archive

The PowerShell `Compress-Archive` cmdlet was used to bundle the enumeration output files into a ZIP archive.

<img width="778" height="691" alt="image" src="https://github.com/user-attachments/assets/7f591357-a206-43cf-acf5-312da8c87597" />

### Tar

The native Windows `tar` command was used to create a compressed archive containing the collected files.

<img width="574" height="381" alt="image" src="https://github.com/user-attachments/assets/6a43c6bb-4a70-4ee8-a5f2-152265d29b50" />

### 7-Zip

7-Zip was used to compress the enumeration files into an archive.

<img width="683" height="252" alt="image" src="https://github.com/user-attachments/assets/07d28b80-3a15-45d5-a6d6-32e564f694a7" />

### makecab

Unlike the other tools, `makecab` requires a directive file to specify the files to include in the archive. I created a directive file listing the enumeration output files and used it to generate the CAB archive. This method worked for the lab's data staging and exfiltration process.

<img width="497" height="148" alt="image" src="https://github.com/user-attachments/assets/96a16c73-f001-4bdc-92db-31eff9b89338" />

**Directive file:**

<img width="384" height="134" alt="image" src="https://github.com/user-attachments/assets/60050a5d-33e0-4f00-92bc-cff198caac4f" />

# Task 2: Exfiltration via C2 Channel

## Meterpreter Session Establishment

To transfer the compressed archives from the Windows VM to the Kali machine, I established a Meterpreter session using a reverse TCP payload and Metasploit's `multi/handler`.

The handler was configured to use the same payload type, local host address, and port as the generated payload. After starting the listener, I executed the payload on the Windows VM and verified that the connection established a Meterpreter session.

<img width="723" height="434" alt="image" src="https://github.com/user-attachments/assets/38dea58a-5c37-4074-bd23-fd23a807ac7b" />

## Downloading the Archives

Once the Meterpreter session was established, I used Meterpreter's `download` command to transfer the compressed enumeration archives from `C:\temp\` on the Windows VM to the Kali machine.

This demonstrated how files collected and compressed on a target system can be transferred through an established command-and-control session.

<img width="672" height="191" alt="image" src="https://github.com/user-attachments/assets/4815656c-6fbc-4bee-90e0-5a5f0257f6c6" />

### File Transfer Verification

I verified the transfers on the Kali machine by checking that the downloaded archives were present and that their file sizes matched the expected files.

<img width="425" height="187" alt="image" src="https://github.com/user-attachments/assets/4a1b1e0d-7337-4d3f-b4a9-b15ee756a7cc" />

# Task 3: Archive Decompression and Verification

I decompressed the archives on the Kali machine and checked the extracted files to verify that the enumeration results remained readable after transfer. The accompanying video demonstrates the decompression process and the contents of the extracted files.

https://youtu.be/TfXbPw7wRag 


### Questions

**Which archive format produced the smallest file?**

They all seemed to be of equal size.

**Which compression tool was easiest to use?**

PowerShell's `Compress-Archive` was the easiest tool to use in this scenario because it is built into Windows PowerShell and requires no additional software installation.

# Task 4: Non-Standard Protocol Exfiltration

Video in progress (Almost done. Editing)
