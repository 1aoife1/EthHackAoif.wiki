# Living Off the Land on Linux – Host Enumeration

SEC-335 | Tech Journal

## Lab Environment Setup and Prerequisites

I connected to my assigned container, ws-06, using the standard account bthomas. I verified the compression utilities were available and created a private directory for the enumeration output. The utilities checked were `tar`, `gzip`, `zip`, and `7z`. Output was saved under `/tmp/enumeration/`. The directory was restricted to its owner. I used the authorized administrative account tcarpenter for SSH configuration validation, authentication log inspection, and elevated firewall checks.

**Verifying the account, compression utilities and output directory.**

## Task 1 – Enumeration (30 points)

### 01. Current user and groups

**Command:** `id`

**Screenshot:**

<img width="389" height="187" alt="01_5" src="https://github.com/user-attachments/assets/15d11497-ac40-45fa-a4aa-090efd9def63" />

**Current user and groups output.**

**What the Output Reveals to an Attacker:**

The account was bthomas, with UID and GID 1004 and supplementary membership in lab (GID 1011). This establishes the identity and access context of the shell. An attacker could use identity and group information to understand the access already available to an account.

**MITRE ATT&CK:** T1033, T1087.001

### 02. Running processes

**Command:** `ps aux`

**Screenshot:**

<img width="604" height="547" alt="02_6" src="https://github.com/user-attachments/assets/696f5f33-5c07-4a7a-b3dd-f82bdb13ba68" />

**Running processes output.**

**What the Output Reveals to an Attacker:**

The process list included cron and PostgreSQL. The USER column identifies the account running a process, PID identifies the process, and COMMAND identifies the executable or service. These fields help distinguish ordinary user activity from background services and establish what software is active. A running process alone does not establish that it is vulnerable.

**MITRE ATT&CK:** T1057

### 03. Network sockets

**Commands:** `ss -atun`

**Screenshot:**

<img width="563" height="552" alt="03_7" src="https://github.com/user-attachments/assets/6555c6a1-8f88-4ea4-b94d-8151aa5d5d17" />

**Network sockets output.**

<img width="512" height="581" alt="01_Task_03-1_sockets" src="https://github.com/user-attachments/assets/e3d3ddf8-228f-4733-9029-44ef8f87b346" />

**TCP and UDP socket listing.**

**What the Output Reveals to an Attacker:**

The socket listing includes all TCP and UDP socket states rather than only listening sockets. Netid, State, local and peer addresses identify protocol, connection state and endpoints. The screenshot shows UDP UNCONN entries; established connections are not confirmed by the visible portion.

**MITRE ATT&CK:** T1049

### 04. Running services

**Command:** `systemctl list-units --type=service --state=running --no-pager`

**Screenshot:**

<img width="543" height="462" alt="04_8" src="https://github.com/user-attachments/assets/061df8c2-bef4-4eac-a11f-16e40bc0beda" />

**Running services output.**

**What the Output Reveals to an Attacker:**

Apache, PostgreSQL, SSH and EasyTier were among the running services. This reveals the roles of the machine and the services administrators need to monitor. An attacker could use the service inventory to understand the host’s function.

**MITRE ATT&CK:** T1007

### 05. Local users

**Command:** `cut -d: -f1 /etc/passwd`

**Screenshot:**

<img width="556" height="567" alt="05_9" src="https://github.com/user-attachments/assets/2770f64a-7b59-43cc-9f71-a6a31d6088f0" />

**Local users output.**

**What the Output Reveals to an Attacker:**

The output included root, daemon, www-data and nobody. These names distinguish administrative, service and restricted accounts. Because the command only returns the first colon-separated field, it does not show account IDs, login shells or whether authentication is permitted. Account discovery provides context about the identities present, not proof that any account can be accessed.

**MITRE ATT&CK:** T1087.001

### 06. Local groups

**Command:** `cut -d: -f1 /etc/group`

**Screenshot:**

<img width="549" height="557" alt="06_10" src="https://github.com/user-attachments/assets/901abe3b-8228-409e-b994-db442119f785" />

**Local groups output.**

**What the Output Reveals to an Attacker:**

The output included root, daemon, adm, sudo and www-data. These group names show that Linux separates permissions by role, including administration and service access. The command returns group names only, so membership and effective permissions cannot be inferred from this output alone.

**MITRE ATT&CK:** T1069.001

### 07. Administrator group

**Command:** `getent group sudo`

**Screenshot:**

<img width="510" height="33" alt="11_20261209-024822" src="https://github.com/user-attachments/assets/d85c8ab5-2de1-4359-ab66-fd12b92c2c54" />

**Administrator group output.**

**What the Output Reveals to an Attacker:**

The sudo group had GID 27 and four listed members; bthomas was not listed. This distinguishes group membership from individual delegated permissions. The later privilege check demonstrated that absence from this group does not necessarily mean an account has no delegated administrative rights.

**MITRE ATT&CK:** T1069.001

### 08. Network configuration

**Command:** `ip addr; ip route; cat /etc/resolv.conf`

**Screenshot:**

<img width="1023" height="566" alt="09_20261209-024546" src="https://github.com/user-attachments/assets/1803af9b-c1c1-4506-a518-85120cbb5c8f" />

**Network configuration output.**

**What the Output Reveals to an Attacker:**

The output showed the eth0 and tun0 interfaces, IPv4 addresses with /24 prefixes, a default route and a systemd-resolved DNS stub. The interface and route fields describe how the host is connected and how traffic is routed; the resolver configuration describes local name resolution. These fields provide network context but do not establish reachability of other systems.

**MITRE ATT&CK:** T1016

### 09. Firewall policies

**Command:** `sudo ufw status verbose`

**Screenshot:**

<img width="554" height="83" alt="13_20261209-025039" src="https://github.com/user-attachments/assets/3d61d241-56df-4164-8b75-e8d9b6109df5" />

**Firewall policies output (standard user denial).**

<img width="475" height="71" alt="09_firewall_elevated" src="https://github.com/user-attachments/assets/478e7109-c05c-4ef2-9fd2-e7e3186caf67" />


**What the Output Reveals to an Attacker:**

The standard account (bthomas) was denied permission to run `ufw status verbose`. When the same command was executed with the authorized administrative account (tcarpenter), the firewall reported **Status: inactive**. This shows that the standard account cannot inspect firewall policy and that no UFW rules are currently enforced on the host. An attacker would note the absence of a host-based firewall as reduced defensive friction.

**MITRE ATT&CK:** T1016

### 10. ARP table

**Command:** `ip neigh show`

**Screenshot:**

<img width="531" height="35" alt="14_20261209-025206" src="https://github.com/user-attachments/assets/6450e650-62f3-4244-a015-245c14df324a" />

**ARP table output.**

**What the Output Reveals to an Attacker:**

The neighbor table showed a gateway entry marked REACHABLE on eth0. The address, interface, link-layer address and state fields describe a recently reachable local neighbor. This is a snapshot of the neighbor cache, not a complete inventory of the network.

**MITRE ATT&CK:** T1016

### 11. SMB sessions

**Commands:** `dpkg -l samba smbclient samba-common 2>&1`

**Screenshot:**

<img width="262" height="43" alt="15_20261209-025229" src="https://github.com/user-attachments/assets/fc05968c-b0bc-4e14-b993-c295b804ae17" />

**SMB sessions output.**

<img width="514" height="100" alt="02_Task_11-1_samba" src="https://github.com/user-attachments/assets/3a3c0af4-994a-421e-8a95-adc00e8014ff" />

**Samba package query.**

**What the Output Reveals to an Attacker:**

The package query reported no matching packages for all three names. Together with the missing smbstatus utility, this explains why SMB sessions could not be listed. It does not prove that no SMB service exists elsewhere.

**MITRE ATT&CK:** T1049

### 12. System information

**Command:** `uname -a`

**Screenshot:**

<img width="558" height="73" alt="16_20261209-025243" src="https://github.com/user-attachments/assets/f125f4ab-8bd1-4cdf-a41f-7771b7e3bdb8" />

**System information output.**

**What the Output Reveals to an Attacker:**

The hostname was ws-06 and the kernel was 7.0.0-30-generic on x86_64. This identifies the system and architecture. An attacker could identify the platform and architecture from these fields.

**MITRE ATT&CK:** T1082

### 13. Sudo privileges

**Commands:** `sudo -l`

**Screenshot:**

<img width="559" height="140" alt="42_20261209-031017" src="https://github.com/user-attachments/assets/4cba5cbe-9596-4fad-8eec-eb83ba8e06fa" />

**Sudo privileges output.**

<img width="519" height="159" alt="03_Task_13-1_sudo" src="https://github.com/user-attachments/assets/f7d3c62f-f0b4-4c6b-bea7-3c4d42fad869" />

**Sudo privilege listing.**

**What the Output Reveals to an Attacker:**

The account bthomas has a passwordless (NOPASSWD) sudo rule limited to `/usr/bin/find /opt/lab/tools/*`. This is a delegated privilege boundary. While it does not grant full root, an attacker would examine whether the allowed path or the tools under `/opt/lab/tools` can be abused for further access. No privilege escalation was attempted.

**MITRE ATT&CK:** T1069.001

### 14. Active sessions

**Commands:** `who; last -n 10`

**Screenshot:**

<img width="539" height="59" alt="17_20261209-025303" src="https://github.com/user-attachments/assets/3a67f04b-189a-47bb-8f3d-adf0ca69923e" />

**Active sessions output.**

<img width="515" height="192" alt="04_Task_14-1_sessions" src="https://github.com/user-attachments/assets/2c73d47f-dbad-4909-a658-9bcc984096af" />

**Active sessions and login history.**

**What the Output Reveals to an Attacker:**

The active session was bthomas on pts/1. The login history also showed earlier tcarpenter sessions and reboot records. User, terminal, source address and duration provide evidence of account activity and session timing.

**MITRE ATT&CK:** T1033

### 15. Shell history

**Commands:** `history | wc -l; history | awk '{print $2}'`

**Screenshot:**

<img width="432" height="48" alt="05_Task_15-1_history_count" src="https://github.com/user-attachments/assets/2abf9965-a642-461c-b9a5-be0c8b774dbc" />

**History count.**

<img width="474" height="167" alt="06_Task_15-2_history_names" src="https://github.com/user-attachments/assets/d84b6d41-647a-4bb9-b68a-a455dd507362" />

**command-name listing.**

**What the Output Reveals to an Attacker:**

The current shell reported 115 history entries at the time of the count. The command-name listing showed actual command names including hostname, whoami, id, mkdir, chmod, ps and ss. This reveals prior administrative activity without retaining command arguments. Other accounts and full arguments were not inspected.

**MITRE ATT&CK:** T1552.003

### 16. Environment variables

**Commands:** `printenv USER HOME SHELL LANG TERM; printenv | cut -d= -f1`

**Screenshot:**

<img width="435" height="113" alt="07_Task_16-1_environment_values" src="https://github.com/user-attachments/assets/f2958877-b722-4579-bfc9-e1fcdbc3f13f" />

**Selected environment values.**

<img width="473" height="324" alt="08_Task_16-2_environment_names" src="https://github.com/user-attachments/assets/db6c2964-265b-4a6f-9b8e-b385a0eeb6a9" />

**exported variable names.**

**What the Output Reveals to an Attacker:**

The selected values identify bthomas, /home/bthomas, /bin/bash, C.UTF-8 and xterm-256color. The variable-name inventory also included PATH and SSH_CONNECTION. LAB_PASSWORD was a test variable created for a lab demonstration, not a discovered credential. These fields reveal session context; other process environments were not inspected.

**MITRE ATT&CK:** T1552.001

### 17. SUID and SGID permissions

**Command:** `stat -c '%a %A %U %G %n' /usr/bin/passwd /usr/bin/chage /usr/bin/su /usr/bin/mount /usr/bin/umount`

Additional discovery commands used:
```bash
find / -perm -4000 -type f 2>/dev/null | head -50
find / -perm -2000 -type f 2>/dev/null | head -30
```

**Screenshot:**

<img width="566" height="57" alt="20_20261209-025624" src="https://github.com/user-attachments/assets/46ed53b8-b6ed-4580-9bbe-f79cfae80d5c" />

**SUID permissions output.**

<img width="441" height="82" alt="09_Task_17-1_numeric_permissions" src="https://github.com/user-attachments/assets/8e60c767-0ebf-4fcd-81d7-210c2ecc6930" />

**Two-binary numeric permissions.**

<img width="490" height="105" alt="10_Task_17-2_five_binaries" src="https://github.com/user-attachments/assets/f56be771-50c4-4680-a595-cc16753cbca1" />

**Five-binary permissions.**

<img width="471" height="188" alt="17_suid" src="https://github.com/user-attachments/assets/da0b7883-1186-4023-a5f2-041fb8e18725" />

<img width="464" height="165" alt="17_sgid" src="https://github.com/user-attachments/assets/19fd1a2a-2ffd-4a08-a50f-0ffff8942cff" />


**What the Output Reveals to an Attacker:**

A filesystem search for SUID binaries (`find / -perm -4000`) returned common privileged programs including `/usr/bin/sudo`, `/usr/bin/pkexec`, `/usr/bin/passwd`, `/usr/bin/su`, `/usr/bin/mount`, `/usr/bin/umount`, and `/usr/lib/openssh/ssh-keysign`. SGID binaries (`-perm -2000`) included `/usr/bin/chage`, `/usr/bin/crontab`, `/usr/bin/ssh-agent`, and several PAM-related helpers. Targeted `stat` checks confirmed the expected modes (4755 for most, 2755 for chage). These special permission bits allow execution with elevated privileges and are standard targets for privilege-escalation review.

**MITRE ATT&CK:** T1548.001

### 18. File capabilities

**Command:** `getcap /usr/bin/ping /usr/bin/traceroute /usr/bin/arping`

**Screenshot:**

<img width="563" height="64" alt="40_20261209-030757" src="https://github.com/user-attachments/assets/d1ca2dc6-7d21-4e23-8e0f-d21a8d952a1e" />

**File capabilities output.**

<img width="480" height="85" alt="11_Task_18-1_capabilities" src="https://github.com/user-attachments/assets/98480b67-5af7-4dd1-97ce-7539cb539fe7" />

**File capability check.**


<img width="472" height="52" alt="18_capabilities" src="https://github.com/user-attachments/assets/005a5774-bc3d-40c7-ae13-e4a7752ddbda" />


**What the Output Reveals to an Attacker:**

The capability check showed cap_net_raw=ep for ping, allowing raw socket operations without full root privileges. The specified traceroute and arping paths were absent. This identifies a normal delegated capability; the broader installed-binary inventory was not performed.

**MITRE ATT&CK:** T1548 (related)

### 19. Scheduled tasks

**Commands:** `crontab -l; systemctl list-timers --all --no-pager; cat /etc/crontab; ls -l /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly`

**Screenshot:**

<img width="554" height="520" alt="22_20261209-025736" src="https://github.com/user-attachments/assets/37548a2f-dbe4-4a81-949d-8d4f710c80fa" />

**Scheduled timers output.**

<img width="512" height="514" alt="12_Task_19-1_timers" src="https://github.com/user-attachments/assets/4b13d4e4-2a83-4e92-8d17-e74cfd638480" />

**Personal crontab and timers.**

<img width="518" height="417" alt="13_Task_19-2_crontab" src="https://github.com/user-attachments/assets/3d962662-e3b5-48a8-9b0a-9885e666b9d3" />

**system crontab.**

<img width="468" height="530" alt="14_Task_19-3_cron_directories" src="https://github.com/user-attachments/assets/ab444309-6150-4efa-9a35-409fe3192ebb" />

**cron directory listing.**

**What the Output Reveals to an Attacker:**

No personal crontab existed for bthomas. Fifteen systemd timers were listed, and the system crontab contained hourly, daily, weekly and monthly root jobs. The directory listing included lab-agent, lab-backup and lab-rotate, all root-owned. Schedule, execution identity and ownership reveal maintenance activity and administrative boundaries; names alone do not prove a vulnerability.

**MITRE ATT&CK:** T1053.006

### 20. Security software

**Commands:** `dpkg -l apparmor; systemctl status apparmor --no-pager`

**Screenshot:**

<img width="563" height="297" alt="41_20261209-030815" src="https://github.com/user-attachments/assets/59e7cce0-4152-4101-a810-050caeb23dc9" />

**Security software output.**

<img width="516" height="329" alt="15_Task_20-1_apparmor" src="https://github.com/user-attachments/assets/3bf63041-1ab2-473e-b2cf-cb4c07a6f186" />

**AppArmor package and service status.**

**What the Output Reveals to an Attacker:**

AppArmor version 3.0.4-2ubuntu2.5 was installed on amd64. The service was enabled and active (exited), consistent with successful profile loading. Some journal entries were inaccessible. This identifies a security control, but does not establish profile coverage or a complete EDR inventory.

**MITRE ATT&CK:** T1518.001

### 21. Installed packages

**Command:** `dpkg -l`

**Screenshot:**

<img width="549" height="562" alt="23_20261209-025842" src="https://github.com/user-attachments/assets/eded019e-ad9d-49fb-b036-ceddc73041b5" />

**Installed packages output.**

**What the Output Reveals to an Attacker:**

The package inventory included Apache 2.4.52 and AppArmor 3.0.4. The ii status indicates installed packages, while the version and architecture columns identify the installed builds. An attacker could learn which software is present; version information alone does not prove a vulnerability because distributions may backport security fixes.

**MITRE ATT&CK:** T1518

### 22. Kernel version

**Command:** `uname -srv`

**Screenshot:**

<img width="561" height="66" alt="24_20261209-025858" src="https://github.com/user-attachments/assets/d6c6d7ec-58e6-433b-a12e-0f4983e4dc0d" />

**Kernel version output.**

**What the Output Reveals to an Attacker:**

The output identified Linux 7.0.0-30-generic and its build information. This provides system version context. An attacker could identify the kernel build; a version alone does not prove vulnerability.

**MITRE ATT&CK:** T1082

### 23. Filesystems

**Command:** `df -h; lsblk; findmnt`

**Screenshot:**

<img width="548" height="531" alt="25_20261209-025918" src="https://github.com/user-attachments/assets/f971812b-3b19-4cfb-a1ca-f8e2d9731d54" />

**Filesystems output.**

**What the Output Reveals to an Attacker:**

The root filesystem was approximately 77% used, with 107 GB available. The commands show capacity, block devices and mount information. An attacker could understand storage capacity and filesystem layout.

**MITRE ATT&CK:** T1082

### 24. SSH configuration

**Commands:** `ssh -V; ls -ld ~/.ssh; ls -l /etc/ssh/sshd_config; ssh -G localhost; sudo sshd -t`

Additional discovery:
```bash
find /home /root -name authorized_keys -ls 2>/dev/null
```

**Screenshot:**

<img width="427" height="52" alt="26_20261209-030005" src="https://github.com/user-attachments/assets/7c9b01c5-df16-48d2-95b2-9c360319120b" />

**SSH version output.**

<img width="504" height="52" alt="16_Task_24-1_ssh_version" src="https://github.com/user-attachments/assets/89a56c9c-2cd7-4383-a95c-37955d86fb3d" />

**SSH version and missing personal directory.**

<img width="522" height="77" alt="17_Task_24-2_server_permissions" src="https://github.com/user-attachments/assets/a80f36a6-5c60-4b8e-a9ec-16d9c427003b" />

**server file permissions.**

<img width="478" height="470" alt="18_Task_24-3_client_settings" src="https://github.com/user-attachments/assets/d33676e3-6b38-4bb1-a10f-01184a97f2c8" />

**effective client settings.**

<img width="259" height="47" alt="19_Task_24-4_syntax_validation" src="https://github.com/user-attachments/assets/3af85364-6fa1-4aab-b50a-3cc70e5e9a8b" />

**administrator syntax validation.**

<img width="473" height="32" alt="24_ssh_dir" src="https://github.com/user-attachments/assets/3e8c1afd-a8aa-432f-abef-3bdd32cc2b27" />

<img width="477" height="74" alt="24_authorized_keys" src="https://github.com/user-attachments/assets/1ed83bc5-3fcc-49e6-b108-3290b682f63c" />

<img width="478" height="493" alt="24_ssh_G" src="https://github.com/user-attachments/assets/04f518f9-713a-4016-8b43-53ce8b14547c" />


**What the Output Reveals to an Attacker:**

OpenSSH 8.9p1 was installed. The personal `.ssh` directory was absent for bthomas, and a search for `authorized_keys` under `/home` and `/root` returned no files. The server configuration was root-owned with mode 644. Effective client settings (`ssh -G localhost`) included port 22, password and public-key authentication enabled, and strict host key checking set to ask. The authorized administrator ran server syntax validation without errors. These findings describe SSH configuration and access boundaries.

**MITRE ATT&CK:** T1518

### 25. Password store permissions

**Command:** `ls -l /etc/shadow; test -r /etc/shadow (readability check)`

**Screenshot:**

<img width="540" height="114" alt="28_20261209-030210" src="https://github.com/user-attachments/assets/19c590e2-3a56-4095-8197-dee64f8b628e" />

**Password store permissions output.**

**What the Output Reveals to an Attacker:**

The file was owned by root and group shadow with mode 640. The current account could not read it. No hashes were accessed. An attacker would learn that the current account cannot directly read the password store.

**MITRE ATT&CK:** T1003.008 (related)

<img width="516" height="88" alt="27_20261209-030122" src="https://github.com/user-attachments/assets/053c9572-9ee4-49ef-b53d-04d0868bae58" />

**Original file ownership and permissions.**

### 26. Authentication logs

**Commands:** `ls -l /var/log/auth.log; sudo journalctl -u ssh -n 20 --no-pager`

**Screenshot:**

<img width="570" height="67" alt="29_20261209-030228" src="https://github.com/user-attachments/assets/0ee97989-e2af-4101-8011-7a14d6721856" />

**Authentication logs output.**

<img width="449" height="169" alt="20_Task_26-1_log_readability" src="https://github.com/user-attachments/assets/c8bb5bcd-9298-4e6d-9540-94d7cf2dd46f" />

**Standard-user readability check.**

<img width="477" height="473" alt="21_Task_26-2_authentication" src="https://github.com/user-attachments/assets/4b4114b0-fe28-4069-a2aa-c1aaf9703e9f" />

**elevated SSH journal output.**

**What the Output Reveals to an Attacker:**

The standard account could not read the authentication log (syslog:adm, mode 640). Using the authorized administrative account, recent SSH journal entries showed accepted passwords, a failed bthomas login followed by successful authentication, and session opening and closing. These events reveal account activity and authentication outcomes; a failed login alone is not evidence of an attack.

**MITRE ATT&CK:** T1083 (related)

### 27. Container utilities

**Commands:** `lxc --version; lxd --version; systemd-detect-virt; snap list lxd; snap services lxd`

Additional discovery:
```bash
ls -l /var/snap/lxd/common/lxd/unix.socket /var/lib/lxd/unix.socket /run/lxd.socket 2>/dev/null
```

**Screenshot:**

<img width="552" height="82" alt="30_20261209-030259" src="https://github.com/user-attachments/assets/77fbe824-6d6c-4525-a567-9a80be3ea523" />

**Container utilities output.**

<img width="509" height="48" alt="22_Task_27-1_version" src="https://github.com/user-attachments/assets/cb4f3ed2-b592-445a-8c4d-19f7aaf53117" />

**Version output.**

<img width="472" height="56" alt="23_Task_27-2_virtualization" src="https://github.com/user-attachments/assets/60d38ac7-6aba-4ba5-b9ad-6aba4fdb088e" />

**virtualization type.**

<img width="482" height="134" alt="24_Task_27-3_lxd_services" src="https://github.com/user-attachments/assets/9ff4ac46-0718-4a09-bec7-f1bf5dadb83a" />

**LXD package and service status.**

<img width="473" height="49" alt="27_virt" src="https://github.com/user-attachments/assets/83762f7e-3037-4d78-9e74-58213a1d81b0" />

<img width="477" height="58" alt="27_lxd_socket" src="https://github.com/user-attachments/assets/a93404d4-3ed5-4a6d-a3c2-47f90dae154d" />


**What the Output Reveals to an Attacker:**

The system identified itself as LXC (`systemd-detect-virt` returned `lxc`) and reported LXD version 5.0.13. LXD services were enabled but inactive, with daemon services socket-activated. An LXD Unix socket was present at `/var/snap/lxd/common/lxd/unix.socket` with permissions `srw-rw----` owned by `root:lxd`. Socket permissions determine which users can interact with the container runtime. No running containers were enumerated in this pass; the socket itself is the primary local attack surface for container-related abuse if group membership allows access.

**MITRE ATT&CK:** T1613 (related)

### 28. AppArmor status

**Command:** `cat /sys/module/apparmor/parameters/enabled`

**Screenshot:**

<img width="563" height="83" alt="31_20261209-030316" src="https://github.com/user-attachments/assets/aea15ae3-767f-4690-a080-7ac609d0e080" />

**AppArmor status output.**

**What the Output Reveals to an Attacker:**

The value Y indicates AppArmor was enabled at the kernel level. Individual profile enforcement was not verified. An attacker could identify that a mandatory access control mechanism is enabled.

**MITRE ATT&CK:** T1518.001

### 29. Network shares

**Commands:** `findmnt -t nfs,nfs4,cifs; cat /etc/exports; command -v exportfs`

**Screenshot:**

<img width="543" height="49" alt="32_20261209-030334" src="https://github.com/user-attachments/assets/32d361a7-2881-4ce9-a22e-b57cf548295a" />

**Network shares output.**

<img width="520" height="105" alt="25_Task_29-1_mounts" src="https://github.com/user-attachments/assets/49cf5b53-7e3a-444b-afcd-71588a29e989" />

**Mount check.**

<img width="520" height="105" alt="25_Task_29-1_mounts" src="https://github.com/user-attachments/assets/0b76bcd4-21ed-48e5-990d-0951b86baf2c" />

**missing exports file.**

<img width="509" height="78" alt="26_Task_29-2_exports" src="https://github.com/user-attachments/assets/d16df585-a753-4123-b17a-8548b7e2fad2" />

**unavailable exportfs.**

**What the Output Reveals to an Attacker:**

No matching network mounts were returned, /etc/exports was absent, and exportfs was unavailable in PATH. Together with the Samba package check, these results show no evidence of configured shares through the inspected interfaces.

**MITRE ATT&CK:** T1135

### 30. Hostname and domain

**Commands:** `hostname; hostname -f; hostname -d; hostnamectl; command -v realm; domainname`

**Screenshot:**

<img width="559" height="94" alt="33_20261209-030351" src="https://github.com/user-attachments/assets/2af9c53e-b053-4dd6-b028-0f11b70ac281" />

**Hostname and domain output.**

<img width="513" height="92" alt="28_Task_30-1_hostname" src="https://github.com/user-attachments/assets/61ab16af-93a4-45d0-a5ae-0e06faeeb164" />

**Hostname and DNS domain.**

<img width="527" height="245" alt="29_Task_30-2_hostnamectl" src="https://github.com/user-attachments/assets/5b65bac3-e3cc-456b-aa45-8ccc6d9e8d5d" />

**hostnamectl and realm availability.**

<img width="449" height="54" alt="30_Task_30-3_domainname" src="https://github.com/user-attachments/assets/6ff357a2-3641-42c6-ae74-ec85b29e6e74" />

**NIS domain.**

**What the Output Reveals to an Attacker:**

Hostname and FQDN were ws-06; no DNS suffix was returned. hostnamectl identified Ubuntu 22.04.5 LTS and LXC virtualization. realm was unavailable and domainname returned (none). These fields identify host and naming context; LDAP or Active Directory membership was not conclusively ruled out.

**MITRE ATT&CK:** T1082

### 31. Directory permissions / World-writable files

**Command:** `ls -ld /tmp /var/tmp /tmp/enumeration` and `ls -ld /etc /usr/bin /usr/sbin /var/log /opt /tmp /var/tmp`

Additional discovery:
```bash
find /etc /usr /var /opt /tmp -type d -perm -0002 2>/dev/null | head -40
find /etc /usr /var /opt -type f -perm -0002 2>/dev/null | head -20
```

**Screenshot:**

<img width="553" height="88" alt="34_20261209-030422" src="https://github.com/user-attachments/assets/9247baa9-d401-48fe-a067-843161e2494f" />

**Directory permissions output.**

<img width="509" height="99" alt="31_Task_31-1_temporary_directories" src="https://github.com/user-attachments/assets/6140d902-c5ad-4ccf-9c8c-9ca47f5bbde6" />

**Temporary directory permissions.**

<img width="482" height="132" alt="32_Task_31-2_system_directories" src="https://github.com/user-attachments/assets/6a24592c-60e7-4bee-a29a-592beaa6f605" />

**System directory permissions.**

<img width="466" height="175" alt="31_ww_dirs" src="https://github.com/user-attachments/assets/2aa939e2-92fe-40a3-83fd-38937b97fadd" />


<img width="472" height="55" alt="31_ww_files" src="https://github.com/user-attachments/assets/3ece46f8-50b7-4241-b1ee-b604b498a62d" />


**What the Output Reveals to an Attacker:**

The directory check showed /etc, /opt, /usr/bin and /usr/sbin at 755, /var/log at 775, and /tmp and /var/tmp at 1777. The temporary directories are world-writable with sticky bits; the enumeration directory was 700. A broader search for world-writable files revealed two notable scripts: `/opt/lab/bin/backup.sh` and `/opt/lab/scripts/rotate.sh`. World-writable files in system or lab paths are high-value findings because an attacker can modify them to achieve persistence or command execution when the scripts are later run by a privileged account.

**MITRE ATT&CK:** T1083

### 32. Open files

**Commands:** `ls -l /proc/$$/fd; command -v lsof; lsof -p $$`

Additional discovery:
```bash
lsof +L1 2>/dev/null | head -20
```

**Screenshot:**

<img width="553" height="113" alt="35_20261209-030433" src="https://github.com/user-attachments/assets/9d7c82b3-118e-46f3-b444-7aa1e0a4de83" />

**Open files output.**

<img width="510" height="117" alt="33_Task_32-1_descriptors" src="https://github.com/user-attachments/assets/4c8bc7c3-fd34-491a-83f2-e6f77ead3658" />

**Shell descriptors.**

<img width="513" height="574" alt="34_Task_32-2_lsof" src="https://github.com/user-attachments/assets/caf48c0f-1137-45f0-817e-527e035f464c" />

**detailed lsof output.**


<img width="472" height="472" alt="32_lsof" src="https://github.com/user-attachments/assets/0cc7bfbd-2e28-4b49-9700-4e551d2cb74e" />


<img width="476" height="43" alt="32_deleted_open" src="https://github.com/user-attachments/assets/50f3ce68-c5c1-492b-a6ce-2c3bc8821927" />


**What the Output Reveals to an Attacker:**

The shell had descriptors 0, 1, 2 and 255 pointing to /dev/pts/1. lsof was installed and showed Bash process details, working directory, executable, shared libraries and terminal references. A check for deleted-but-still-open files (`lsof +L1`) returned no results at the time of enumeration. FD, TYPE, DEVICE and NAME describe how the process uses files. This technique is used by attackers to locate sensitive data that has been deleted from the filesystem but is still held open by a process.

**MITRE ATT&CK:** T1083


## Additional Research – Five Linux LOLBins

### Uptime

**Command:** `uptime`

**Flags:** None

**Screenshot:**

<img width="500" height="65" alt="43_20261209-031127" src="https://github.com/user-attachments/assets/5781a455-73b8-4d68-8412-20813ab89ce1" />

**Uptime output.**

**Information gathered:** Shows uptime, logged-in user count and load averages. The host reported approximately 65 days of uptime. This provides operational context.

**Why an attacker would want this information:** Provides context about system availability and workload.

**MITRE ATT&CK:** T1082 (related system information).

### Memory

**Command:** `free -h`

**Flags:** -h: human-readable units

**Screenshot:**

<img width="556" height="94" alt="44_20261209-031137" src="https://github.com/user-attachments/assets/85ad2c9f-8c71-4bcb-8838-9f20dd43513d" />

**Memory output.**

**Information gathered:** The -h flag uses human-readable units. The output showed approximately 60 GiB of RAM and 8 GiB of swap, which describes available resources.

**Why an attacker would want this information:** Provides context about system resource capacity.

**MITRE ATT&CK:** T1082 (related system information).

### CPU

**Command:** `lscpu`

**Flags:** None

**Screenshot:**

<img width="556" height="539" alt="45_20261209-031205" src="https://github.com/user-attachments/assets/5af4a557-b98c-420c-a054-5f03980149ec" />

**CPU output.**

**Information gathered:** No flags were used. The output identified an Intel Xeon processor and eight logical CPUs, describing architecture and compute resources.

**Why an attacker would want this information:** Identifies processor architecture and available computing resources.

**MITRE ATT&CK:** T1082 (related system information).

### System time

**Command:** `date -Is`

**Flags:** -I with seconds precision: ISO 8601 timestamp

**Screenshot:**

<img width="555" height="48" alt="46_20261209-031217" src="https://github.com/user-attachments/assets/d427de81-6237-4445-94f8-41f84acb56c4" />

**System time output.**

**Information gathered:** The -I option with seconds precision produces an ISO timestamp. The output used UTC, which is useful for correlating logs.

**Why an attacker would want this information:** Provides a time reference for interpreting recorded activity.

**MITRE ATT&CK:** T1082 (related system information).

### OS release

**Command:** `cat /etc/os-release`

**Flags:** None; the argument is the OS release file

**Screenshot:**

<img width="552" height="197" alt="47_20261209-031227" src="https://github.com/user-attachments/assets/3c879da2-4e9f-45aa-b4c2-2363ae22d750" />

**OS release output.**

**Information gathered:** No flags were used. The file identified Ubuntu 22.04.5 LTS (Jammy), providing distribution and maintenance context.

**Why an attacker would want this information:** Identifies the distribution and release for understanding the software environment.

**MITRE ATT&CK:** T1082 (related system information).

## Compression – Four Archive Formats

I created four archives of the collected output using tar, gzip, zip and 7z.

### Tar

`tar -cvf ~/enumeration.tar -C /tmp enumeration`

<img width="561" height="560" alt="49_20261209-031313" src="https://github.com/user-attachments/assets/c2b96623-974b-4307-ae86-abbe8e5a4bcd" />

**Creating the Tar archive.**

### Gzip

`gzip -kv ~/enumeration.tar`

<img width="550" height="34" alt="50_20261209-031322" src="https://github.com/user-attachments/assets/14f94abb-be67-4d28-b6c3-c5176ca35946" />

**Creating the Gzip archive.**

### Zip

`zip -r ~/enumeration.zip enumeration/`

<img width="550" height="448" alt="51_20261209-031330" src="https://github.com/user-attachments/assets/b1e4a834-9410-4abe-9b5a-d2160979d6fa" />

**Creating the Zip archive.**

### 7-Zip

`7z a ~/enumeration.7z /tmp/enumeration/`

<img width="555" height="248" alt="48_20261209-031301" src="https://github.com/user-attachments/assets/8b70fd87-a122-437c-9d8f-931fed3597d1" />

**Creating the 7-Zip archive.**

## Tech Journal Submission and Verification

<img width="540" height="178" alt="52_20261209-031431" src="https://github.com/user-attachments/assets/e24ee17d-8b99-4cc6-8f23-c5540c10ea57" />

**GitHub link to 32 output files:** https://github.com/1aoife1/EthHackAoif/tree/main/SEC335-Host-Enumeration

**Bash script:** https://github.com/1aoife1/EthHackAoif/blob/main/SEC335-Host-Enumeration/enumeration.sh

