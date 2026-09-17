** Disclaimer: ChatGpt Used for Markdown Formatting Ease.**


# Task 1: LOLBin Identification and Documentation

| LOLBin | Legitimate Purpose | How It Can Be Abused | MITRE ATT&CK ID | Advisory Evidence |
|---|---|---|---|---|
| `certutil.exe` | Manages certificates and performs certificate-related tasks in Windows. | Can be abused to encode or decode data and assist with file transfer or collection. | `T1560.001` / varies by use | The advisory identifies `certutil` as one of the built-in Windows tools used during living-off-the-land activity. |
| `dnscmd.exe` | Command-line utility used to manage Windows DNS servers. | Can be used to enumerate DNS records and gather information about the network environment. | `T1016` | The advisory lists `dnscmd` among commands used for network and system discovery. |
| `ldifde.exe` | Imports and exports Active Directory information using LDAP Data Interchange Format. | Can be abused to export Active Directory information for reconnaissance and collection. | `T1069.002` | The advisory describes attackers using `ldifde` to gather information from Active Directory. |
| `makecab.exe` | Compresses files into Microsoft Cabinet (`.cab`) archives. | Can package stolen or collected files before exfiltration. | `T1560.001` | The advisory identifies `makecab` as a built-in tool used during living-off-the-land activity. |
| `net.exe` | Manages Windows users, groups, shares, services, and network connections. | Can enumerate local or domain users and groups. | `T1087.001`, `T1087.002` | The advisory lists commands such as `net user`, `net group`, and `net use` for discovery. |
| `netsh.exe` | Configures Windows networking, interfaces, firewall settings, and related services. | Can create a PortProxy that redirects traffic through a compromised system. | `T1090.001` | The advisory specifically describes the use of `netsh` PortProxy for internal proxy activity. |
| `nltest.exe` | Tests domain controller availability and Windows domain trust relationships. | Can enumerate domain controllers and domain trust relationships. | `T1482` | The advisory includes `nltest` among built-in commands used for domain and network discovery. |
| `ntdsutil.exe` | Performs maintenance and administrative tasks on Active Directory databases. | Can be abused to create Active Directory installation media or gain access to `ntds.dit`. | `T1003.003` | The advisory discusses use of `ntdsutil` in activity involving the Active Directory database. |
| `powershell.exe` | Windows command shell and scripting environment used for administration and automation. | Can execute scripts, gather system information, query logs, and perform many other attacker actions. | `T1059.001` | The advisory identifies PowerShell as a commonly abused built-in Windows utility. |
| `reg.exe` | Views, modifies, exports, and saves Windows Registry information. | Can query sensitive registry information or save registry hives such as SAM and SYSTEM. | `T1012`, `T1003.002` | The advisory lists `reg query` and `reg save` among observed attacker commands. |
| `systeminfo.exe` | Displays detailed information about the Windows operating system and hardware. | Can gather OS version, hostname, installed updates, and other system information. | `T1082` | The advisory lists `systeminfo` as a command used for System Information Discovery. |
| `tasklist.exe` | Displays processes currently running on a Windows system. | Can enumerate processes to identify security software or other useful applications. | `T1057` | The advisory documents `tasklist /v` and maps its use to Process Discovery. |
| `wevtutil.exe` | Manages and queries Windows Event Logs. | Can query event logs for useful information or clear logs to remove evidence. | `T1654` / `T1685.005` | The advisory lists `wevtutil` among the Windows utilities used during living-off-the-land activity. |
| `wmic.exe` | Command-line interface for Windows Management Instrumentation. | Can query hardware, drives, services, software, and other system information or remotely execute actions. | `T1047` | The advisory repeatedly identifies `wmic` as a built-in Windows utility used for discovery and other attacker activity. |
| `xcopy.exe` | Copies files and directory structures in Windows. | Can be used to collect, stage, or move files during an intrusion. | `T1074` / varies by use | The advisory lists `xcopy` as one of the legitimate Windows commands used by the threat actor. |

## Questions to Answer: 

### Which LOLBin appears in both advisories?

WMIC, ntdsutil, netsh, and PowerShell.

### Why do state-sponsored actors prefer LOLBins over custom malware?

Intrinsicall, LOLbins are already installed and trusted on Windows systems, allowing attackers to use tools that are already there and able to be used. It also is much quieter, allowing what should be suspicious activity to go undetected.

###  What is the "living off the land" naming convention based on?

If the "land" is the computer environment and "living" in this case is operating on a computer with malicious intent, living off the land is utilizing what is already natural in the environment. Thus the land (computer) is allowing you to live (operate) off of itself (binaries that are there naturally).

# Task 2: Discovery and Reconnaissance LOLBin Execution


### 1. dnscmd.exe

**Command:**

```cmd
dnscmd.exe /enumzones
```

**Screenshot:**

<img width="440" height="54" alt="image" src="https://github.com/user-attachments/assets/812a746d-d69d-4678-a3ae-e8de6b5e24c6" />

**What the Output Reveals to an Attacker:**

Dnscmd.exe is a Windows utility used by administrators to manage and troubleshoot DNS servers. The command attempts to enumerate DNS zones on the local DNS server, which is why it is not found on the Windows 10 VM. If successful, the output may reveal domain names and information about the organization's DNS structure. An attacker could use this information to better understand the network and identify systems or services associated with different domains. This command may fail on a standalone Windows VM because a DNS server is not configured.

**MITRE ATT&CK:** T1016 (System Network Configuration Discovery)

---

### 2. net.exe

**Command:**

```cmd
net.exe user
```

**Screenshot:**

<img width="472" height="136" alt="image" src="https://github.com/user-attachments/assets/b9a70655-6699-44d5-a134-3d327fbeffdf" />

**What the Output Reveals to an Attacker:**

Net.exe is a administration utility used to manage users, groups, services, and network resources. The command above lists the local user accounts on the computer. The output may reveal usernames that an attacker can use to understand who has accounts on the system. Additional net commands can provide information about groups, services, and shared resources. This makes net.exe useful during reconnaissance because it can collect information without requiring a separate program.

**MITRE ATT&CK:** T1087.001 (Account Discovery: Local Account)

---

### 3. netsh.exe

**Command:**

```cmd
netsh.exe interface ip show config
```

**Screenshot:**

<img width="464" height="286" alt="image" src="https://github.com/user-attachments/assets/c274ac83-75ab-4353-acbe-d2290c86b8e5" />

**What the Output Reveals to an Attacker:**

Netsh.exe is command-line utility used to configure and troubleshoot network settings. The command displays information about network interfaces, including IP addresses, subnet information, and gateways. An attacker can use these details to understand how the computer connects to the network and whether it has access to other network segments. Netsh can also be used for firewall and network configuration.

**MITRE ATT&CK:** T1016 (System Network Configuration Discovery)

---

### 4. netstat.exe

**Command:**

```cmd
netstat.exe -ano
```

**Screenshot:**

<img width="515" height="495" alt="image" src="https://github.com/user-attachments/assets/a7a6ddf2-d229-48d8-82f2-3c339564a94a" />

**What the Output Reveals to an Attacker:**

Netstat.exe is a utility that displays network connections, listening ports, and network statistics. The -a option displays active connections and listening ports, while -n shows numerical addresses and -o includes process IDs. An attacker can use this output to identify services communicating with other systems and determine which ports are listening for connections. The process IDs can also help connect network activity to running applications. This information may help an attacker understand the system's network activity.

**MITRE ATT&CK:** T1049 (System Network Connections Discovery)

---

### 5. nltest.exe

**Command:**

```cmd
nltest.exe /dsgetdc:
```

**Screenshot:**

<img width="431" height="42" alt="image" src="https://github.com/user-attachments/assets/666579c9-3995-45d4-a65c-c7c133b947d2" />

**What the Output Reveals to an Attacker:**

Nltest.exe is used to test domain-controller connectivity and troubleshoot Active Directory relationships. The command attempts to locate a domain controller for the computer's domain. If successful, the output may reveal the domain controller's name, IP address, and domain information. An attacker can use this information to understand the organization's domain infrastructure and identify important systems. The command fails on the Windows VM because the computer is not joined to a domain.

**MITRE ATT&CK:** T1018 (Remote System Discovery)


### 6. ping.exe

**Command:**

```cmd
ping.exe 127.0.0.1
```

**Screenshot:**

<img width="350" height="128" alt="image" src="https://github.com/user-attachments/assets/137597e5-8498-42e7-a3f7-f837381f7e49" />

**What the Output Reveals to an Attacker:**

As we know by now, Ping.exe is a program used to test network connectivity through ICMP. The command sends requests to the local computer using the loopback address 127.0.0.1. The output shows whether the destination responds and provides response times. An attacker can use ping against other systems to determine whether they are reachable on a network. This helps to identify active hosts during reconnaissance. The command itself is common for troubleshooting and does not necessarily indicate malicious activity.

**MITRE ATT&CK:** T1018 (Remote System Discovery)

---

### 7. powershell.exe

**Command:**

```powershell
powershell.exe -Command "Get-ComputerInfo"
```

**Screenshot:**

<img width="611" height="469" alt="image" src="https://github.com/user-attachments/assets/6b521a9e-7587-42c9-a485-15d4fb75cf82" />

**What the Output Reveals to an Attacker:**

PowerShell is a Windows command-line shell and scripting environment used for system admin and automation. The command retrieves detailed information about the computer, including operating-system details, hardware information, and system configuration. An attacker can use this information to identify the environment they are operating in and determine what software or services may be available. PowerShell is especially useful because it can perform many administrative tasks through scripts and commands. 

**MITRE ATT&CK:** T1059.001 (PowerShell)

---

### 8. quser.exe

**Command:**

```cmd
quser.exe
```

**Screenshot:**

<img width="516" height="47" alt="image" src="https://github.com/user-attachments/assets/4e466252-e249-4d18-aec0-f3f464c6e601" />

**What the Output Reveals to an Attacker:**

Quser.exe is a legitimate Windows utility used to display information about users logged into a computer and their terminal sessions. The output can include usernames, session IDs, session states, and login times. An attacker can use this information to determine which users are currently active on the system. This may help them understand the computer's usage and identify accounts that could be important to investigate. Quser is a normal administrative tool, but unexpected use during a compromise may be relevant to defenders.

**MITRE ATT&CK:** T1033 (System Owner/User Discovery)

## Questions to answer:

### 1. Which binary revealed the most useful information for lateral movement?

`netstat.exe` probably revealed the most useful information for lateral movement because its output shows all active network connections and listening ports. The `-o` flag also shows the process ID associated with each connection. An attacker would use this information to identify systems the computer is communicating with, determine what services are available, and find paths to other systems on the network.

### 2. Which binary's output would be most suspicious to a defender?

`nltest.exe` would be suspicious if it is used unexpectedly because it can be used to gather information about domain controllers and the Active Directory environment. While the command has legitimate administrative purposes, an unexpected attempt to locate domain controllers could be relevant during an investigation because attackers can use this information during reconnaissance.

### 3. Why might a threat actor use wmic.exe instead of PowerShell for system queries?

A threat actor might use `wmic.exe` because it is a built-in Windows utility that can query system information without requiring a whole separate program to be installed. It's also much quieter.

# Task 3: Execution, Download, and Defense Evasion LOLBin Execution 

### 1. certutil.exe

**Exact command I ran:**
`certutil.exe -decode C:\Temp\encoded.txt C:\Temp\decoded.txt`

**Screenshot of output:**

<img width="456" height="186" alt="image" src="https://github.com/user-attachments/assets/e6ea0d11-d33d-4f67-b8d1-14f70244b0b5" />

**Why this technique evades detection:**
As a certutil.exe is a legitimate Windows certificate utility, certutil.exe is normally trusted and present on Windows systems. Because it can legitimately encode and decode files, its execution may not immediately appear suspicious. Attackers can abuse this trusted functionality to transfer or decode files while avoiding detection methods that focus only on unknown executables.

**MITRE ATT&CK technique:**
**T1105 – Ingress Tool Transfer**

---

### 2. bitsadmin.exe

**Exact command I ran:**
`bitsadmin /addfile LAB-DEMO C:\Temp\source.txt C:\Temp\bits-copy.txt`

**Screenshot of output:**

<img width="471" height="160" alt="image" src="https://github.com/user-attachments/assets/196e8c84-0702-43ba-ad46-58b182404650" />

I couldn't get this one to work.

This command adds a file-transfer operation to the BITS job named LAB-DEMO. The /addfile option tells BITS to add a file to the job. The first path is the source file and the second path is where the copied file will be placed.
**Why this technique evades detection:**
`bitsadmin.exe` uses the legitimate Background Intelligent Transfer Service. Because BITS is a normal Windows service used for file transfers, activity involving it can blend into legitimate system operations. This can make process-based detection more difficult, although network security controls can still detect or block the traffic.

**MITRE ATT&CK technique:**
**T1105 – Ingress Tool Transfer**

---

### 3. regsvr32.exe

**Exact command I ran:**
`regsvr32.exe /s /n /u /i:C:\Temp\demo.sct scrobj.dll`

**Screenshot of output:**

<img width="391" height="142" alt="image" src="https://github.com/user-attachments/assets/4f66aba1-8ff5-4005-96d5-082dcbbffe5e" />

XML file

<img width="394" height="149" alt="image" src="https://github.com/user-attachments/assets/98fd426f-6ec8-4532-9a48-33da99c2fa5d" />


**Why this technique evades detection:**

This command launches regsvr32.exe and uses its scriptlet functionality to process demo.sct. The /s option runs silently, /n prevents the normal DLL registration function, /u runs the unregister operation, and /i: specifies the scriptlet to use. scrobj.dll provides the scriptlet functionality.
`regsvr32.exe` is a digitally signed Windows utility used to register COM components. Its scriptlet functionality can be abused to execute code through a trusted Microsoft process. This can make detection more difficult because the attacker does not need to launch a suspicious custom executable.

**MITRE ATT&CK technique:**
**T1218.010 – Regsvr32**

---

### 4. mshta.exe

**Exact command I ran:**
`mshta.exe C:\Temp\demo.hta`

**Screenshot of YOUR output:**

<img width="243" height="146" alt="image" src="https://github.com/user-attachments/assets/aa3c11ea-cc02-479f-ba4f-4b4667eec3c3" />

hta file

<img width="292" height="140" alt="image" src="https://github.com/user-attachments/assets/b415d78f-732f-4112-bd09-f8c63cbf0473" />

**Why this technique evades detection:**
This command launches Microsoft's HTML Application Host and opens the demo.hta file. The HTA file contains the benign script used for the demonstration, allowing mshta.exe to process and execute the script.
`mshta.exe` is a legitimate Microsoft HTML Application Host that can execute scripts contained in HTA files. An attacker can abuse this trusted executable to run script code instead of directly executing a newly created malicious executable.

**MITRE ATT&CK technique:**
**T1218.005 – Mshta**

---

### 5. msbuild.exe

**Exact command I ran:**
`C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe C:\Temp\demo.csproj`

**Screenshot of output:**

<img width="534" height="346" alt="image" src="https://github.com/user-attachments/assets/35ede768-025e-4152-b5a1-8d03d9edba74" />

csproj file and execution

**Why this technique evades detection:**
This command runs Microsoft's MSBuild utility and tells it to process the demo.csproj project file. MSBuild reads the project configuration and executes the build targets defined in it. In this demonstration, the target only produces a harmless message in the command prompt.
`msbuild.exe` is a legitimate Microsoft .NET build utility and may be expected on developer systems. Because MSBuild project files can contain executable build tasks, attackers can abuse the trusted program for code execution. Application allowlisting based primarily on trusted Microsoft binaries may therefore allow its execution.

**MITRE ATT&CK technique:**
**T1127.001 – MSBuild**

---

### 6. rundll32.exe

**Exact command I ran:**
`rundll32.exe shell32.dll,Control_RunDLL`

**Screenshot of YOUR output:**

<img width="710" height="268" alt="image" src="https://github.com/user-attachments/assets/07bdf15e-9a4c-4b25-9ea5-77ed1622a001" />

**Why this technique evades detection:**
This command launches the legitimate Windows rundll32.exe utility and tells it to call the Control_RunDLL function from shell32.dll. This demonstrates how Rundll32 can load a DLL and invoke one of its exported functions.
`rundll32.exe` is a utility designed to execute exported functions from DLL files. Attackers can abuse it as a proxy for executing code through a trusted Windows process. Detection therefore needs to examine the DLL being loaded, command-line arguments, parent process, and other information.

**MITRE ATT&CK technique:**
**T1218.011 – Rundll32**

---

## Questions to Answer

### 1. Which LOLBin can download files without triggering typical firewall alerts?

`bitsadmin.exe` can be abused to transfer files through the legitimate Background Intelligent Transfer Service. This can make the activity less obvious to process-based security controls because the transfer is performed through a legitimate Windows service. It does not guarantee that a firewall will fail to detect or block the connection.

### 2. How can regsvr32.exe execute code without writing files to disk?

`regsvr32.exe` can abuse its scriptlet functionality to execute script code through a trusted Windows process. When a remote scriptlet is used, the code can be retrieved and executed without first dropping a conventional executable to disk. This can bypass detections that primarily look for newly created `.exe` files.

### 3. Why is msbuild.exe dangerous in environments with .NET installed?

`msbuild.exe` is a legitimate Microsoft .NET build utility that may already be installed and trusted on developer systems. MSBuild project files can contain executable build tasks, allowing an attacker to use the legitimate build engine for code execution. This can make application-allowlisting and reputation-based controls less effective when they automatically trust Microsoft-signed binaries.


# 5 LOLBins Shown in Event Viewer using Sysmon

1. MSHTA
<img width="677" height="346" alt="image" src="https://github.com/user-attachments/assets/edf080e5-06da-41b1-bcd0-05fb0546cc19" />

2. MSBUILD
<img width="683" height="319" alt="image" src="https://github.com/user-attachments/assets/14806d99-62b0-4463-a422-87eddf94e5ac" />

3. Certutils
<img width="596" height="319" alt="image" src="https://github.com/user-attachments/assets/9885c40c-5739-4d68-8ce3-9b74fa38dd65" />

4. Rundll
<img width="662" height="374" alt="image" src="https://github.com/user-attachments/assets/9a3f879c-9c36-40a4-add2-948b88939bd5" />


5. regsvr32
<img width="655" height="374" alt="image" src="https://github.com/user-attachments/assets/e079912d-f66b-49ef-aec2-6ee1a25fd00a" />


# Executive Summary

Living off the Land Binaries (also known as LOLBins) are Windows programs that are included naturally in any installation of Windows. Since LOLBins are signed Microsoft executables, they can be abused in ways that are harder to detect/prevent. This report intends to examine six LOLBins. certutil.exe, bitsadmin.exe, regsvr32.exe, mshta.exe, msbuild.exe, and rundll32.exe. This will be done by using benign files and commands to demonstrate how the programs can decode, transfer, or execute malicious content while exclusively using software that was naturally included on the OS. Threat actors have used LOLBins in real-world attacks, including groups like Volt Typhoon. These groups have used legitimate Windows utilities as part of techniques for execution, file transfer, and defense evasion. Their use demonstrates why security teams should consider LOLbins as important tools for a malicious actor. 


## 2. LOLBIN Documentation

| LOLBin | Legitimate Purpose | How It Can Be Abused | MITRE ATT&CK ID | Advisory Evidence |
|---|---|---|---|---|
| `certutil.exe` | Manages certificates and performs certificate-related tasks in Windows. | Can encode or decode data and assist with file transfer or collection. | `T1560.001` / varies by use | The advisory identifies `certutil` as a built-in Windows tool used during living-off-the-land activity. |
| `dnscmd.exe` | Manages Windows DNS servers. | Can enumerate DNS records and gather network information. | `T1016` | The advisory lists `dnscmd` among commands used for network and system discovery. |
| `ldifde.exe` | Imports and exports Active Directory information using LDAP Data Interchange Format. | Can export Active Directory information for reconnaissance and collection. | `T1069.002` | The advisory describes attackers using `ldifde` to gather Active Directory information. |
| `makecab.exe` | Compresses files into Microsoft Cabinet (`.cab`) archives. | Can package collected files before exfiltration. | `T1560.001` | The advisory identifies `makecab` as a built-in tool used during living-off-the-land activity. |
| `net.exe` | Manages Windows users, groups, shares, services, and network connections. | Can enumerate users and groups. | `T1087.001`, `T1087.002` | The advisory lists commands such as `net user`, `net group`, and `net use` for discovery. |
| `netsh.exe` | Configures Windows networking, interfaces, firewall settings, and related services. | Can create a PortProxy to redirect traffic through a compromised system. | `T1090.001` | The advisory describes the use of `netsh` PortProxy for internal proxy activity. |
| `nltest.exe` | Tests domain controller availability and domain trust relationships. | Can enumerate domain controllers and domain trusts. | `T1482` | The advisory includes `nltest` among built-in commands used for domain and network discovery. |
| `ntdsutil.exe` | Performs administrative tasks on Active Directory databases. | Can create installation media or provide access to `ntds.dit`. | `T1003.003` | The advisory discusses `ntdsutil` in activity involving the Active Directory database. |
| `powershell.exe` | Windows command shell and scripting environment. | Can execute scripts, gather information, query logs, and perform administrative actions. | `T1059.001` | The advisory identifies PowerShell as a commonly abused Windows utility. |
| `reg.exe` | Views, modifies, exports, and saves Registry information. | Can query sensitive Registry information or save SAM and SYSTEM hives. | `T1012`, `T1003.002` | The advisory lists `reg query` and `reg save` among observed attacker commands. |
| `systeminfo.exe` | Displays Windows operating system and hardware information. | Can gather OS, hostname, update, and system information. | `T1082` | The advisory lists `systeminfo` for System Information Discovery. |
| `tasklist.exe` | Displays running processes. | Can identify security software and other useful processes. | `T1057` | The advisory documents `tasklist /v` for Process Discovery. |
| `wevtutil.exe` | Manages and queries Windows Event Logs. | Can query or clear event logs. | `T1654` / `T1685.005` | The advisory lists `wevtutil` among Windows utilities used during living-off-the-land activity. |
| `wmic.exe` | Command-line interface for Windows Management Instrumentation. | Can query system information and perform administrative actions. | `T1047` | The advisory identifies `wmic` as a built-in utility used for discovery and other activity. |
| `xcopy.exe` | Copies files and directory structures. | Can collect, stage, or move files. | `T1074` / varies by use | The advisory lists `xcopy` as a legitimate Windows command used by the threat actor. |

---

## 3. Execution Evidence

### Task 2: Discovery and Reconnaissance

### 1. dnscmd.exe

**Command:**

```cmd
dnscmd.exe /enumzones
```

**Screenshot:**

<img width="440" height="54" alt="image" src="https://github.com/user-attachments/assets/812a746d-d69d-4678-a3ae-e8de6b5e24c6" />

**What the Output Reveals to an Attacker:**

Dnscmd.exe is a Windows utility used by administrators to manage and troubleshoot DNS servers. The command attempts to enumerate DNS zones on the local DNS server, which is why it is not found on the Windows 10 VM. If successful, the output may reveal domain names and information about the organization's DNS structure. An attacker could use this information to better understand the network and identify systems or services associated with different domains. This command may fail on a standalone Windows VM because a DNS server is not configured.

**MITRE ATT&CK:** T1016 (System Network Configuration Discovery)

---

### 2. net.exe

**Command:**

```cmd
net.exe user
```

**Screenshot:**

<img width="472" height="136" alt="image" src="https://github.com/user-attachments/assets/b9a70655-6699-44d5-a134-3d327fbeffdf" />

**What the Output Reveals to an Attacker:**

Net.exe is a administration utility used to manage users, groups, services, and network resources. The command above lists the local user accounts on the computer. The output may reveal usernames that an attacker can use to understand who has accounts on the system. Additional net commands can provide information about groups, services, and shared resources. This makes net.exe useful during reconnaissance because it can collect information without requiring a separate program.

**MITRE ATT&CK:** T1087.001 (Account Discovery: Local Account)

---

### 3. netsh.exe

**Command:**

```cmd
netsh.exe interface ip show config
```

**Screenshot:**

<img width="464" height="286" alt="image" src="https://github.com/user-attachments/assets/c274ac83-75ab-4353-acbe-d2290c86b8e5" />

**What the Output Reveals to an Attacker:**

Netsh.exe is command-line utility used to configure and troubleshoot network settings. The command displays information about network interfaces, including IP addresses, subnet information, and gateways. An attacker can use these details to understand how the computer connects to the network and whether it has access to other network segments. Netsh can also be used for firewall and network configuration.

**MITRE ATT&CK:** T1016 (System Network Configuration Discovery)

---

### 4. netstat.exe

**Command:**

```cmd
netstat.exe -ano
```

**Screenshot:**

<img width="515" height="495" alt="image" src="https://github.com/user-attachments/assets/a7a6ddf2-d229-48d8-82f2-3c339564a94a" />

**What the Output Reveals to an Attacker:**

Netstat.exe is a utility that displays network connections, listening ports, and network statistics. The -a option displays active connections and listening ports, while -n shows numerical addresses and -o includes process IDs. An attacker can use this output to identify services communicating with other systems and determine which ports are listening for connections. The process IDs can also help connect network activity to running applications. This information may help an attacker understand the system's network activity.

**MITRE ATT&CK:** T1049 (System Network Connections Discovery)

---

### 5. nltest.exe

**Command:**

```cmd
nltest.exe /dsgetdc:
```

**Screenshot:**

<img width="431" height="42" alt="image" src="https://github.com/user-attachments/assets/666579c9-3995-45d4-a65c-c7c133b947d2" />

**What the Output Reveals to an Attacker:**

Nltest.exe is used to test domain-controller connectivity and troubleshoot Active Directory relationships. The command attempts to locate a domain controller for the computer's domain. If successful, the output may reveal the domain controller's name, IP address, and domain information. An attacker can use this information to understand the organization's domain infrastructure and identify important systems. The command fails on the Windows VM because the computer is not joined to a domain.

**MITRE ATT&CK:** T1018 (Remote System Discovery)


### 6. ping.exe

**Command:**

```cmd
ping.exe 127.0.0.1
```

**Screenshot:**

<img width="350" height="128" alt="image" src="https://github.com/user-attachments/assets/137597e5-8498-42e7-a3f7-f837381f7e49" />

**What the Output Reveals to an Attacker:**

As we know by now, Ping.exe is a program used to test network connectivity through ICMP. The command sends requests to the local computer using the loopback address 127.0.0.1. The output shows whether the destination responds and provides response times. An attacker can use ping against other systems to determine whether they are reachable on a network. This helps to identify active hosts during reconnaissance. The command itself is common for troubleshooting and does not necessarily indicate malicious activity.

**MITRE ATT&CK:** T1018 (Remote System Discovery)

---

### 7. powershell.exe

**Command:**

```powershell
powershell.exe -Command "Get-ComputerInfo"
```

**Screenshot:**

<img width="611" height="469" alt="image" src="https://github.com/user-attachments/assets/6b521a9e-7587-42c9-a485-15d4fb75cf82" />

**What the Output Reveals to an Attacker:**

PowerShell is a Windows command-line shell and scripting environment used for system admin and automation. The command retrieves detailed information about the computer, including operating-system details, hardware information, and system configuration. An attacker can use this information to identify the environment they are operating in and determine what software or services may be available. PowerShell is especially useful because it can perform many administrative tasks through scripts and commands. 

**MITRE ATT&CK:** T1059.001 (PowerShell)

---

### 8. quser.exe

**Command:**

```cmd
quser.exe
```

**Screenshot:**

<img width="516" height="47" alt="image" src="https://github.com/user-attachments/assets/4e466252-e249-4d18-aec0-f3f464c6e601" />

**What the Output Reveals to an Attacker:**

Quser.exe is a legitimate Windows utility used to display information about users logged into a computer and their terminal sessions. The output can include usernames, session IDs, session states, and login times. An attacker can use this information to determine which users are currently active on the system. This may help them understand the computer's usage and identify accounts that could be important to investigate. Quser is a normal administrative tool, but unexpected use during a compromise may be relevant to defenders.

**MITRE ATT&CK:** T1033 (System Owner/User Discovery)

# Task 3: Execution, Download, and Defense Evasion LOLBin Execution 

### 1. certutil.exe

**Exact command I ran:**
`certutil.exe -decode C:\Temp\encoded.txt C:\Temp\decoded.txt`

**Screenshot of output:**

<img width="456" height="186" alt="image" src="https://github.com/user-attachments/assets/e6ea0d11-d33d-4f67-b8d1-14f70244b0b5" />

**Why this technique evades detection:**
As a certutil.exe is a legitimate Windows certificate utility, certutil.exe is normally trusted and present on Windows systems. Because it can legitimately encode and decode files, its execution may not immediately appear suspicious. Attackers can abuse this trusted functionality to transfer or decode files while avoiding detection methods that focus only on unknown executables.

**MITRE ATT&CK technique:**
**T1105 – Ingress Tool Transfer**

---

### 2. bitsadmin.exe

**Exact command I ran:**
`bitsadmin /addfile LAB-DEMO C:\Temp\source.txt C:\Temp\bits-copy.txt`

**Screenshot of output:**

<img width="471" height="160" alt="image" src="https://github.com/user-attachments/assets/196e8c84-0702-43ba-ad46-58b182404650" />

I couldn't get this one to work.

This command adds a file-transfer operation to the BITS job named LAB-DEMO. The /addfile option tells BITS to add a file to the job. The first path is the source file and the second path is where the copied file will be placed.
**Why this technique evades detection:**
`bitsadmin.exe` uses the legitimate Background Intelligent Transfer Service. Because BITS is a normal Windows service used for file transfers, activity involving it can blend into legitimate system operations. This can make process-based detection more difficult, although network security controls can still detect or block the traffic.

**MITRE ATT&CK technique:**
**T1105 – Ingress Tool Transfer**

---

### 3. regsvr32.exe

**Exact command I ran:**
`regsvr32.exe /s /n /u /i:C:\Temp\demo.sct scrobj.dll`

**Screenshot of output:**

<img width="391" height="142" alt="image" src="https://github.com/user-attachments/assets/4f66aba1-8ff5-4005-96d5-082dcbbffe5e" />

XML file

<img width="394" height="149" alt="image" src="https://github.com/user-attachments/assets/98fd426f-6ec8-4532-9a48-33da99c2fa5d" />


**Why this technique evades detection:**

This command launches regsvr32.exe and uses its scriptlet functionality to process demo.sct. The /s option runs silently, /n prevents the normal DLL registration function, /u runs the unregister operation, and /i: specifies the scriptlet to use. scrobj.dll provides the scriptlet functionality.
`regsvr32.exe` is a digitally signed Windows utility used to register COM components. Its scriptlet functionality can be abused to execute code through a trusted Microsoft process. This can make detection more difficult because the attacker does not need to launch a suspicious custom executable.

**MITRE ATT&CK technique:**
**T1218.010 – Regsvr32**

---

### 4. mshta.exe

**Exact command I ran:**
`mshta.exe C:\Temp\demo.hta`

**Screenshot of YOUR output:**

<img width="243" height="146" alt="image" src="https://github.com/user-attachments/assets/aa3c11ea-cc02-479f-ba4f-4b4667eec3c3" />

hta file

<img width="292" height="140" alt="image" src="https://github.com/user-attachments/assets/b415d78f-732f-4112-bd09-f8c63cbf0473" />

**Why this technique evades detection:**
This command launches Microsoft's HTML Application Host and opens the demo.hta file. The HTA file contains the benign script used for the demonstration, allowing mshta.exe to process and execute the script.
`mshta.exe` is a legitimate Microsoft HTML Application Host that can execute scripts contained in HTA files. An attacker can abuse this trusted executable to run script code instead of directly executing a newly created malicious executable.

**MITRE ATT&CK technique:**
**T1218.005 – Mshta**

---

### 5. msbuild.exe

**Exact command I ran:**
`C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe C:\Temp\demo.csproj`

**Screenshot of output:**

<img width="534" height="346" alt="image" src="https://github.com/user-attachments/assets/35ede768-025e-4152-b5a1-8d03d9edba74" />

csproj file and execution

**Why this technique evades detection:**
This command runs Microsoft's MSBuild utility and tells it to process the demo.csproj project file. MSBuild reads the project configuration and executes the build targets defined in it. In this demonstration, the target only produces a harmless message in the command prompt.
`msbuild.exe` is a legitimate Microsoft .NET build utility and may be expected on developer systems. Because MSBuild project files can contain executable build tasks, attackers can abuse the trusted program for code execution. Application allowlisting based primarily on trusted Microsoft binaries may therefore allow its execution.

**MITRE ATT&CK technique:**
**T1127.001 – MSBuild**

---

### 6. rundll32.exe

**Exact command I ran:**
`rundll32.exe shell32.dll,Control_RunDLL`

**Screenshot of output:**

<img width="710" height="268" alt="image" src="https://github.com/user-attachments/assets/07bdf15e-9a4c-4b25-9ea5-77ed1622a001" />

**Why this technique evades detection:**
This command launches the legitimate Windows rundll32.exe utility and tells it to call the Control_RunDLL function from shell32.dll. This demonstrates how Rundll32 can load a DLL and invoke one of its exported functions.
`rundll32.exe` is a utility designed to execute exported functions from DLL files. Attackers can abuse it as a proxy for executing code through a trusted Windows process. Detection therefore needs to examine the DLL being loaded, command-line arguments, parent process, and other information.

**MITRE ATT&CK technique:**
**T1218.011 – Rundll32**

## 4. Detection Recommendations

| LOLBin | Detection |
|---|---|
| `mshta.exe` | Monitor Sysmon Event ID 1 for `.hta` files, URLs, unusual parent processes, and execution from user-writable directories. |
| `msbuild.exe` | Monitor Sysmon Event ID 1 for execution outside development systems and project files located in temporary or user-writable directories. |
| `certutil.exe` | Monitor Sysmon Event ID 1 for `-decode`, `-encode`, `-urlcache`, and unusual file paths. |
| `rundll32.exe` | Monitor Sysmon Events 1 and 7 for unusual DLL paths, exports, and parent processes. |
| `regsvr32.exe` | Monitor Sysmon Event ID 1 for `.sct` files, URLs, unusual parent processes, and execution from user-writable directories. |

## 5. Mitigation Recommendations

| LOLBin | Mitigation |
|---|---|
| `mshta.exe` | Block or restrict `mshta.exe` on systems that do not require HTA applications. |
| `msbuild.exe` | Restrict `msbuild.exe` to authorized developers and development systems. |
| `certutil.exe` | Restrict unnecessary use of `certutil.exe` and monitor its file operations. |
| `rundll32.exe` | Restrict DLL execution from user-writable directories and use application control. |
| `regsvr32.exe` | Use application control to restrict `regsvr32.exe` and prevent execution from untrusted locations. |

### Logging

- Enable Sysmon process creation logging with **Event ID 1**.
- Enable Sysmon image-load logging with **Event ID 7** for DLL activity.
- Collect Sysmon logs centrally for SOC monitoring and correlation.
- Monitor command-line arguments, parent processes, executable paths, and user context.