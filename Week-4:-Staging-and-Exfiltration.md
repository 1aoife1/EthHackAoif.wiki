# Task 1: LOLbin documentation and enumeration

### 1. hostname

**Command:**
`hostname`

**Information gathered:** Identifies the hostname of the Windows system.

**Why an attacker wants it:** The hostname identifies the compromised system and helps distinguish it from other systems on the network.

### 2. quser

**Command:**
`quser`

**Information gathered:** Displays currently logged-in users and their session information.

**Why an attacker wants it:** This can show which users are currently active on the system.

### 3. route

**Command:**
`route print`

**Information gathered:** Displays the system's routing table.

**Why an attacker wants it:** The routing table can reveal other networks that the compromised system can communicate with.

### 4. driverquery

**Command:**
`driverquery`

**Information gathered:** Displays installed system drivers.

**Why an attacker wants it:** Installed drivers can provide information about the system's hardware, networking, storage, and security software.

### 5. schtasks

**Command:**
`schtasks /query /fo LIST /v`

**Information gathered:** Displays scheduled tasks and their detailed configuration.

**Why an attacker wants it:** Scheduled tasks can reveal programs and processes configured to execute automatically.

## Compression: 

Once enumerated, the resulting files can be compressed like so:
<img width="778" height="691" alt="image" src="https://github.com/user-attachments/assets/7f591357-a206-43cf-acf5-312da8c87597" />

Tar:

<img width="574" height="381" alt="image" src="https://github.com/user-attachments/assets/6a43c6bb-4a70-4ee8-a5f2-152265d29b50" />

7zip:

<img width="683" height="252" alt="image" src="https://github.com/user-attachments/assets/07d28b80-3a15-45d5-a5d6-32e564f694a7" />

makecab:

For makecab you have to set the directive file. This was functional for this exfiltration lab.

<img width="497" height="148" alt="image" src="https://github.com/user-attachments/assets/96a16c73-f001-4bdc-92db-31eff9b89338" />

directive file:

<img width="384" height="134" alt="image" src="https://github.com/user-attachments/assets/60050a5d-33e0-4f00-92bc-cff198caac4f" />

# Task 2: Exfiltration

The resulting files can then be exfiltrated using a meterpreter reverse tcp session.

# Meterpreter session established: 

Using the multi/handler exploit and the reverse tcp payload, establish a session like so, using: (add detail)

<img width="723" height="434" alt="image" src="https://github.com/user-attachments/assets/38dea58a-5c37-4074-bd23-fd23a807ac7b" />

Then, download the compressed enumeration files to the kali machine using meterpreter's download command

<img width="672" height="191" alt="image" src="https://github.com/user-attachments/assets/4815656c-6fbc-4bee-90e0-5a5f0257f6c6" />

File download verification:

<img width="425" height="187" alt="image" src="https://github.com/user-attachments/assets/4a1b1e0d-7337-4d3f-b4a9-b15ee756a7cc" />

# Task 3: File Decompression:

(Video)

Questions: 

**Which archive format produced the smallest file?**



**Which compression tool was easiest to use?**

Powershell's compress archive was the easiest tool to use in this scenario.

# Task 4: Non-Standard Protocol Exfiltration


