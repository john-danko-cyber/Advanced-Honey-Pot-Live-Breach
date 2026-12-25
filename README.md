# Advanced Honey Pot w/Live Breach

This is my Cyber Range SecOps 6 Cyber Defense Final Project. I set up a Windows computer in Azure with a MySQL database, put monitoring in place, and then opened it to the internet on purpose. The goal is to watch real attackers try to break in and then investigate what they did.

Status: complete. On the evening of December 22, 2026, an attacker logged into MySQL and left a ransom note. The VM was then isolated, hardened, and the sample data was restored.

Reports and map:

- [Incident Report: MySQL Ransomware on corp-fh07-hg756](reports/MySQL-Ransomware-Incident-Report.pdf)
- [DFIR Comparison Report: CORP-FH07-HG756 MDE Investigation Packages](reports/DFIR-Comparison-Report-CORP-FH07-HG756.md)
- [Attack source map](#phase-10-reporting)

## Contents

- [Summary](#summary)
- [My Role](#my-role)
- [Evidence](#evidence)
- [Phase 1 and 2: Build the VM and MySQL](#phase-1-and-2-build-the-vm-and-mysql)
- [Phase 3: Send the MySQL logs to the workspace](#phase-3-send-the-mysql-logs-to-the-workspace)
- [Phase 4: Set up the alerts](#phase-4-set-up-the-alerts)
- [Phase 5: Weaken and expose the VM](#phase-5-weaken-and-expose-the-vm)
- [Phase 6: Watch for the breach](#phase-6-watch-for-the-breach)
- [Phase 8: Contain the breach](#phase-8-contain-the-breach)
- [Phase 9: Eradication and recovery](#phase-9-eradication-and-recovery)
- [Phase 10: Reporting](#phase-10-reporting)
- [Queries](#queries)
- [Incident Report](#incident-report)
- [DFIR Comparison Report](#dfir-comparison-report)

## Summary

I built a Windows virtual machine (VM) called `CORP-FH07-HG756`. I installed MySQL on it and loaded a sample company database.

Next, I connected the VM to Microsoft Defender and sent the MySQL logs to a shared log workspace. Before opening anything up, I created two alert rules. One looks for a successful login to the VM. The other looks for a successful login to MySQL.

After that, I made the VM easy to attack, which is the point of a honeypot. I turned on weak Windows accounts, allowed remote root logins to MySQL, turned off the Windows firewall, and allowed all inbound traffic. I took a snapshot of the VM first so I can compare it later. The VM went live on the internet at about 7:42 PM ET on December 21, 2026.

Attackers found it, and on the evening of December 22, 2026, one of them got into MySQL:

- On the VM, one address (`194.180.49.141`) tried to log in as administrator 3 times between 1:28 AM and 1:35 AM ET on December 22. All 3 tries failed.
- Earlier on December 22, outside addresses tried to log in to MySQL as root, and those logins were denied.
- Later that evening, an attacker logged into MySQL, read the sample databases, deleted them, and left a ransom note in a database called `recover_your_data`.

The investigation, containment, eradication and recovery, and the reports are in the sections below.

## My Role

I did this project myself, following the Cyber Range project steps. I set up the VM, installed and loaded MySQL, connected the logs, and wrote the two alert rules. I weakened the system, exposed it, and recorded the time it went live. I then checked the login records for both the VM and MySQL, investigated the breach, isolated the VM, and hardened it.

## Evidence

<details>
<summary>Phases 1 through 5: Build, monitor, and expose the VM</summary>

### Phase 1 and 2: Build the VM and MySQL

This is the overview page in Azure for my VM, CORP-FH07-HG756. It shows the VM running Windows 11 Pro, along with its public IP address, 20.65.90.149, and its private IP address, 10.3.0.4.

![VM overview](screenshots/phase1-01-vm-overview-corp-fh07-hg756.png)

I ran a query in Microsoft Defender's Advanced hunting to check that the VM was reporting in. The results show it as a Windows 11 device, which means Defender was collecting information from it.

![Defender device info](screenshots/phase1-02-defender-deviceinfo.png)

This is another Advanced hunting query, this time looking at programs started on the VM. It found 192 events, and each row shows a program that was started, such as svchost.exe or Microsoft Edge. This shows Defender was recording program activity on the VM.

![Defender process events](screenshots/phase1-03-defender-process-events.png)

I'm connected to the VM, and MySQL Workbench is open. I ran a query on the address table in the sakila sample database, and it returned 603 rows. This shows MySQL was installed and working.

![MySQL working](screenshots/phase2-04-mysql-workbench.png)

Here I'm looking at the sample company data I loaded into MySQL. I ran a query on the credentials table in the cr_corp_01 database, and it returned 1,000 rows of sample records. The list of tables on the left shows the rest of the sample data.

![MySQL dummy data](screenshots/phase2-05-mysql-dummy-data.png)

This is the MySQL general log from the VM, opened as a text file. Each line is a connection or a query, with the time it happened and the user who did it. This log is what I later sent to the shared workspace.

![MySQL general log](screenshots/phase2-06-mysql-general-log.png)

### Phase 3: Send the MySQL logs to the workspace

This is where I set up the data collection rule in Azure. I pointed it at the MySQL general log file on the VM and chose MySQLAudit_CL as the table where the entries would be saved. This rule tells Azure which log file to collect.

![Data collection rule](screenshots/phase3-07-data-collection-rule-mysql-log.png)

This is the Extensions page for CORP-FH07-HG756 in Azure. It shows the Azure Monitor Agent installed, with the status "Provisioning succeeded." This agent is what sends the VM's logs to the workspace.

![Azure Monitor Agent](screenshots/phase3-08-azure-monitor-agent-installed.png)

I ran a query on the MySQLAudit_CL table in Advanced hunting, looking for entries from CORP-FH07-HG756. It returned 20 items, and each row points to corp-fh07-hg756. This shows the MySQL logs from the VM were arriving in the workspace.

![MySQL log ingestion](screenshots/phase3-09-mysql-logs-arriving-in-workspace.png)

### Phase 4: Set up the alerts

This is the review page for my first alert rule, Cyber-Defense-Final-CORP-FH07-HG756, right before I saved it. The rule watches for a successful login to the VM by the administrator or guest account, and it runs every 10 minutes. Its severity is Medium and its status is Enabled.

![VM logon rule](screenshots/phase4-10-vm-logon-alert-rule.png)

This is the list of alert rules in Microsoft Defender. Cyber-Defense-Final-CORP-FH07-HG756 is at the top of the list, and its status is Enabled. This confirms the VM login alert was turned on.

![VM logon rule enabled](screenshots/phase4-10b-vm-logon-alert-rule-enabled.png)

This is the review page for my second alert rule, Cyber-Defense-Final-MySQL, right before I saved it. The rule looks for a successful login to MySQL, and it runs every 10 minutes. Its severity is Medium and its status is Enabled.

![MySQL login rule](screenshots/phase4-11-mysql-login-alert-rule.png)

This is the alert rules list again, after I added the MySQL rule. Cyber-Defense-Final-MySQL and Cyber-Defense-Final-CORP-FH07-HG756 are both near the top, and both show Enabled. So both alert rules were on before I exposed the VM.

![Both rules enabled](screenshots/phase4-12-both-alert-rules-enabled.png)

### Phase 5: Weaken and expose the VM

This is Computer Management on CORP-FH07-HG756, open to the list of local users. It shows Administrator, Guest, Jamacdor, and WDAGUtilityAccount. I turned on the weak Windows accounts to make the VM easier to attack.

![Weak accounts](screenshots/phase5-13-weak-windows-accounts.png)

This is MySQL Workbench on CORP-FH07-HG756. I ran commands to create a root user that can connect from any computer and give it full access, and the output at the bottom shows each command finished without errors. This is how I allowed remote root logins to MySQL.

![MySQL remote root](screenshots/phase5-14-mysql-remote-root-login-enabled.png)

This is the Defender device page for corp-fh07-hg756, with the Action center open on the right. It shows an investigation package submitted for the Pre-Breach Lab on December 21, 2026 at 7:12:37 PM, and the package is available. This is the snapshot I took before exposing the VM, so I can compare it later.

![Baseline investigation package](screenshots/phase5-15-baseline-investigation-package.png)

This is Windows Defender Firewall on CORP-FH07-HG756. The Domain, Private, and Public profiles all say the firewall is off. Turning it off was one of the steps to make the VM easier to reach.

![Firewall off](screenshots/phase5-16a-windows-firewall-off.png)

This is the Network settings page for CORP-FH07-HG756 in Azure. The top inbound rule is called DANGER-Allow-All-Inbound, and it allows any traffic from any source. This rule is what opened the VM to the internet.

![NSG allow all inbound](screenshots/phase5-16b-nsg-allow-all-inbound.png)

</details>

### Phase 6: Watch for the breach

This is a check of the MySQL logs in Advanced hunting. The results show 75 entries, and the ones on screen are connections and queries from root on the VM itself. I was going through the MySQL logs to see what had been recorded.

![MySQL check](screenshots/phase6-17-mysql-log-check-dec22.png)

This query looks for MySQL queries on CORP-FH07-HG756 after the VM went live at 7:42 PM ET on December 21. When I ran it in the afternoon of December 22, the result said "No results found in the specified time frame," and the count was 0. At that point, no MySQL queries had been run after the VM was exposed.

![No MySQL queries](screenshots/phase6-18-no-mysql-queries-after-exposure.png)

This query lists all MySQL log entries for CORP-FH07-HG756 after the VM went live, and it returned 26 items. The newest entries, from 2:20 PM on December 22, are MySQL starting back up. They are startup messages, not queries run by an attacker.

![MySQL restart](screenshots/phase6-19-mysql-restart-entries-dec22.png)

This is MySQL Workbench on the VM. I ran a query on the `recover_your_data` table, and it returned 2 rows. The result is the ransom note. It says the data was backed up, asks for 0.0176 bitcoin, and says to email `ak+2wnvl@onionmail.org` after payment. The DATAID is 2WNVL. On the left, the only databases listed are `recover_your_data` and `sys`.

![Ransom note in MySQL Workbench](screenshots/phase6-23-workbench-ransom-note.png)

This diagram shows the path the intruder took into the MySQL database on CORP-FH07-HG756. It starts when the server was opened to the internet, follows the successful root login from 45.153.34.81, and ends when the databases were deleted, the ransom note was left, and MySQL was shut down.

![Intruder travel path](screenshots/phase6-24-intruder-travel-path.png)


### Phase 8: Contain the breach

This is the Defender device page for corp-fh07-hg756, with the Action center open on the right. The device is marked Isolated. The Action center shows the isolation was applied, submitted as "Post-Breach Isolation - JD" on December 23, 2026 at 3:53:00 PM. It also shows a post-breach investigation package, submitted as "Post-Breach Collection - JD" at 3:20:00 PM, and that package is available. This is the second snapshot of the VM, taken after the breach so I can compare it with the one from before the VM was exposed.

![VM isolated and post-breach package](screenshots/phase8-25-vm-isolated-and-post-breach-package.png)


### Phase 9: Eradication and recovery

This is the Defender device page for corp-fh07-hg756, with the release from isolation dialog open. The device is still marked Isolated. The last action is still the isolation from December 23, 2026 at 3:53:00 PM. This screenshot is the step before the release was confirmed.

![Release from isolation dialog](screenshots/phase9-26-release-from-isolation-dialog.png)

This is the Network settings page for CORP-FH07-HG756 in Azure. The inbound rules are only the default ones, and the last of them denies all other inbound traffic. The DANGER-Allow-All-Inbound rule that opened the VM to the internet is gone.

![NSG default inbound rules](screenshots/phase9-27-nsg-default-inbound-rules.png)

This is Computer Management on the VM, open to the local users. The administrator account is still in the list, and a prompt asks if I want to delete it. Later screenshots of this list no longer show administrator.

![Delete administrator prompt](screenshots/phase9-28-delete-administrator-prompt.png)

This is the Guest account properties, on the Member Of tab. Guest is a member of the Guests group. The administrator account is no longer in the user list.

![Guest member of Guests](screenshots/phase9-29-guest-member-of-guests.png)

This is the General tab of the Guest account properties. Account is disabled is checked, so the guest account is left disabled.

![Guest account disabled](screenshots/phase9-30-guest-account-disabled.png)

This is the Set Password dialog for Jamacdor. I set a new password for this local account. The password itself is hidden.

![Set password for Jamacdor](screenshots/phase9-31-set-password-jamacdor.png)

This is the MySQL settings file, my.ini, on the VM. The line bind-address = 0.0.0.0 is highlighted. That setting lets MySQL listen on all network addresses.

![MySQL bind address](screenshots/phase9-32-mysql-bind-address.png)

This is MySQL Workbench on the VM. I ran a query on the credentials table in the lnp_corp database, and it returned 316 rows of sample records. The output also shows the ransom database recover_your_data was dropped. This is the sample data after it was restored.

![Restored credentials](screenshots/phase9-33-restored-credentials.png)

This is Windows Defender Firewall on the VM. The Domain, Private, and Public profiles all say the firewall is on.

![Windows firewall on](screenshots/phase9-34-windows-firewall-on.png)

This is the scan options page in Windows Security. Full scan is selected. The last scan listed is a quick scan from December 23, 2026 at 12:55 PM, which found 0 threats.

![Full scan selected](screenshots/phase9-35-full-scan-selected.png)


### Phase 10: Reporting

This is a Sentinel workbook map showing where outside login attempts against corp-fh07-hg756 came from. It includes attempts against the Windows VM and against MySQL. Each dot is a location. Larger dots mean more login attempts. The colors use a cold to hot scale for the same count. Blue means fewer attempts, green means a middle amount, and red means the most. The large red dot over Bulgaria is the highest count, 100 Windows logon attempts from 194.180.49.141. The ransom came from 45.153.34.81 in Amsterdam, in the cluster over the Netherlands.

![Attack source map](screenshots/phase10-attack-source-map.png)

### Queries

The queries I use to check for logins and activity after exposure are in the [queries](queries/) folder:

- [mysql-logins-after-exposure.kql](queries/mysql-logins-after-exposure.kql)
- [mysql-queries-after-exposure.kql](queries/mysql-queries-after-exposure.kql)
- [vm-logons-after-exposure.kql](queries/vm-logons-after-exposure.kql)

### Incident Report

[Incident Report: MySQL Ransomware on corp-fh07-hg756](reports/MySQL-Ransomware-Incident-Report.pdf)

### DFIR Comparison Report

[DFIR Comparison Report: CORP-FH07-HG756 MDE Investigation Packages](reports/DFIR-Comparison-Report-CORP-FH07-HG756.md)
