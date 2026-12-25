# DFIR Comparison Report: CORP-FH07-HG756 MDE Investigation Packages

**Report ID:** IR-2026-1222-02  
**Analyst:** John Danko  
**Date written:** December 25, 2026  
**Status:** Draft for review

## 1. Baseline Determination

- **Baseline package (pkg1):** `a36cabe3b0902bce5b21609d0ddef5a0ba9a1bd1d3e6bdda2f39f2818cd5cf64.zip` (11.3 MB)
- **Comparison package (pkg2):** `92aa877fa85ea5109cd6be7fe897cb4cd635d248f4377aba50f47977b61f7417.zip` (17.2 MB)
- **Basis:**
  - `Forensics Collection Summary.csv` in pkg1 logs collection from `2026-12-22T00:13:03Z` to `2026-12-22T00:13:46Z` (Dec 21, 2026, 7:13:03 PM to 7:13:46 PM ET).
  - `Forensics Collection Summary.csv` in pkg2 logs collection from `2026-12-23T20:21:22Z` to `2026-12-23T20:21:55Z` (Dec 23, 2026, 3:21:22 PM to 3:21:55 PM ET).
  - Both packages are from the same host, `CORP-FH07-HG756`, private IP `10.3.0.4`.
  - The attached label reads `Pre-Breach_MDE_Investigation_Package`, which matches pkg1 as the pre-breach baseline.

## 2. Summary Verdict

- **Compromise indicators found:** Yes
- **Confidence:** High
- **Justification:** The attacker succeeded. On Dec 22, 2026, at 7:10:37 PM ET, root logged into MySQL from `45.153.34.81`. That session read databases, dropped them, and left a ransom note demanding 0.0176 bitcoin. The two Defender packages do not contain the database tables or the MySQL logs, so the ransom note is not inside those archives. It is still evidence from this host, and it shows the attack succeeded.

The packages themselves show the Windows Firewall turned off and 40 failed outside Windows logons. They do not show a successful attacker login to Windows, a new admin account, or persistence on Windows. The successful compromise was of MySQL, not a confirmed Windows takeover.

## 3. Artifact Comparison and Notable Deltas

- **Autoruns / persistence:** CHANGED. No malicious Run key, startup entry, or persistence was added. The active Windows Firewall profiles changed from on to off. Defender and Edge updates are benign.
- **Running processes:** CHANGED, benign. The later package was collected about 3 minutes after a Windows Update reboot, with no user logged on, so desktop processes such as MySQL Workbench are absent. `mysqld.exe` is running in both packages.
- **Installed services and drivers:** CHANGED, benign. Defender update service and driver changes.
- **Scheduled tasks:** CHANGED, benign. No new suspicious task.
- **Network connections and listening ports:** UNCHANGED listeners. MySQL listens on `0.0.0.0:3306` and `0.0.0.0:33060`, and RDP 3389 and SMB 445 listen on all interfaces, in both packages.
- **Local users and groups:** UNCHANGED. Administrators are only `administrator` and `Jamacdor`.
- **Security event log:** CHANGED. The later package adds 40 failed outside network logons. Successful non-system logons are only `Jamacdor` from internal `10.0.8.x` addresses. There is no log-cleared event. The later log starts at Dec 22, 2026, 2:20 PM ET because it rolled over.
- **Prefetch, temp, installed programs:** CHANGED, benign. Updates and collection tools.
- **DNS cache and firewall log:** DNS cache has only Microsoft and Azure names. The firewall log file was not present in either package.
- **Defender logs:** The MAPS cloud check succeeded in the baseline and failed later. That is weak and can be a network or reboot issue.
- **MySQL ransom note:** Not present in either Defender package. Present in the MySQL query log and in the Workbench view of `recover_your_data`.

### Table of Notable Deltas

| Category | Item | Change type | Benign vs suspicious | Evidence |
| --- | --- | --- | --- | --- |
| MySQL | Ransom note in `RECOVER_YOUR_DATA`, demanding 0.0176 bitcoin | Added after baseline | Suspicious. Confirms successful compromise | MySQL query log, inserts at 7:10:38 PM and 7:11:12 PM ET on Dec 22, 2026. Workbench screenshot of `recover_your_data` |
| MySQL | Remote root login from `45.153.34.81` | Added after baseline | Suspicious | MySQL auth log, Dec 22, 2026, 7:10:37 PM ET |
| MySQL | Databases `cr_corp_01`, `recover_your_data`, `sakila`, and `world` dropped | Added after baseline | Suspicious | MySQL query log, 7:11:09 PM to 7:11:11 PM ET on Dec 22, 2026 |
| Firewall | Active Domain, Public, and Standard profiles changed from on to off | Changed | Suspicious exposure. The packages do not show who turned it off | Later `Autoruns/Autoruns.txt` lines 14304, 14831, 15367. Event 4944 shows the firewall starting as Off on Dec 23 |
| Security log | 36 failed network logons from `122.165.141.97` as `AZUREUSER` and `STUDENT` | Added | Suspicious, all failed | Later `Security.evtx`, Event 4625, Dec 22, 8:36 PM to 9:09 PM ET |
| Security log | 4 failed network logons from `80.82.77.202`, `167.172.54.198`, and `80.66.83.80` | Added | Suspicious, all failed | Later `Security.evtx`, Event 4625 |
| Network listeners | MySQL 3306 and 33060, RDP 3389, SMB 445 listening on all interfaces | Unchanged | Exposure, because the firewall is off later | `Network Connections/ActiveNetConnections.txt` |
| Defender | MAPS cloud check failed later | Changed | Weak, not confirmed as tampering | `WdSupportLogs/MpCmdRunLog.txt` line 1 |
| Users | Local groups unchanged | Unchanged | Benign | `Users and Groups/LocalGroups.txt` |
| OS | Windows build 26200 to 26300, reboot Dec 23, 3:18 PM ET | Changed | Benign | `System Information/SystemInformation.txt` |

## 4. Prioritized Compromise Indicators

1. **Ransom note left in MySQL.** The note demands 0.0176 bitcoin to `bc1qhz3y7c38hnhc5gdgkxkphzeer8sn36tmwjxqqu`, with contact `ak+2wnvl@onionmail.org`, link `https://is.gd/mysql43`, and DATAID `2WNVL`. This is the clearest sign the attacker succeeded. ATT&CK Impact: Data Encrypted for Impact is not shown for files. The matching impact techniques are Data Destruction (T1485) for the dropped databases, and the ransom demand itself.
2. **Successful remote MySQL login as root from `45.153.34.81`** at Dec 22, 2026, 7:10:37 PM ET. ATT&CK Initial Access, Valid Accounts (T1078), and External Remote Services (T1133).
3. **Databases read and dropped**, including `customers`, `credentials`, `orders`, and `payments` in `cr_corp_01`. ATT&CK Collection (T1005) and Impact, Data Destruction (T1485). Whether the data was copied off the server is not determined.
4. **Windows Firewall off** on all three active profiles in the later package. ATT&CK Defense Evasion, Impair Defenses (T1562.004). The packages do not record who changed it.
5. **40 failed outside Windows network logons.** ATT&CK Credential Access, Brute Force (T1110), attempted and unsuccessful.

### IOC Hunt

| IOC | Type | Baseline package | Later package | MySQL evidence |
| --- | --- | --- | --- | --- |
| `45.153.34.81` | First successful remote MySQL IP | Absent | Absent | Present |
| `bc1qhz3y7c38hnhc5gdgkxkphzeer8sn36tmwjxqqu` | Bitcoin address | Absent | Absent | Present |
| `ak+2wnvl@onionmail.org` | Contact email | Absent | Absent | Present |
| `https://is.gd/mysql43` | Reference URL | Absent | Absent | Present |
| `2WNVL` | DATAID | Absent | Absent | Present |
| `RECOVER_YOUR_DATA` | Ransom database | Absent | Absent | Present |
| `122.165.141.97` | Failed Windows logon IP | Absent | Present | Not the MySQL login |
| `80.82.77.202` | Failed Windows logon IP | Absent | Present | Not the MySQL login |
| `167.172.54.198` | Failed Windows logon IP | Absent | Present | Not the MySQL login |
| `80.66.83.80` | Failed Windows logon IP | Absent | Present | Not the MySQL login |

## 5. Probable Incident Type

**MySQL ransomware and database destruction.** The ransom note, the remote root login, and the dropped databases support this. The Defender packages alone do not contain that note, which is why a package-only reading looked inconclusive. Combined with the MySQL evidence, the incident type is determined.

A successful attacker login to Windows is still not shown. The Windows failures in the later package are separate outside attempts that did not succeed.

## 6. Gaps

- The Defender packages do not include MySQL tables, MySQL audit logs, or query logs. That is why the ransom note is missing from the package comparison.
- The later Security log rolled over, so events from Dec 21, 7:13 PM ET to Dec 22, 2:20 PM ET are missing. The three failed administrator logons from `194.180.49.141` fall in that gap and are not in these packages.
- System, Application, PowerShell, RDP, and firewall operational logs were not collected.
- The hosts file, firewall log, browser data, and file-event log are not in the packages. File encryption on the VM is not determined.
- The later package was collected after a reboot with no user logged on, so user registry keys and desktop processes are not a clean comparison.
- Times are Eastern Time. The VM clock is Pacific Time, and the collection timestamps are UTC.
