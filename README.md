# Advanced Honey Pot w/Live Breach

This is my Cyber Range SecOps 6 Cyber Defense Final Project. I set up a Windows computer in Azure with a MySQL database, put monitoring in place, and then opened it to the internet on purpose. The goal is to watch real attackers try to break in and then investigate what they did.

Status: in progress. Setup is done and the computer is exposed. As of the afternoon of December 22, 2026, nobody has broken in yet.

## Summary

I built a Windows virtual machine (VM) called `CORP-FH07-HG756`. My first VM was deleted automatically, so I rebuilt it under this name. I installed MySQL on it and loaded a sample company database.

Next, I connected the VM to Microsoft Defender and sent the MySQL logs to a shared log workspace. Before opening anything up, I created two alert rules. One looks for a successful login to the VM. The other looks for a successful login to MySQL.

After that, I made the VM easy to attack, which is the point of a honeypot. I turned on weak Windows accounts, allowed remote root logins to MySQL, turned off the Windows firewall, and allowed all inbound traffic. I took a snapshot of the VM first so I can compare it later. The VM went live on the internet at about 7:42 PM ET on December 21, 2026.

So far, attackers have found it, but none have gotten in:

- On the VM, one address (`194.180.49.141`) tried to log in as administrator 3 times between 1:28 AM and 1:35 AM ET on December 22. All 3 tries failed.
- On MySQL, outside addresses tried to log in as root. Every one of those logins was denied.
- No MySQL queries were run from outside after the VM went live.

The alert rules only fire on a successful login, so no incident has been created yet. I'm keeping the VM online and checking it until someone gets in. The investigation, containment, and final report will come after that.

## My Role

I did this project myself, following the Cyber Range project steps. I set up the VM, installed and loaded MySQL, connected the logs, and wrote the two alert rules. I weakened the system, exposed it, and recorded the time it went live. Since then I've been checking the login records for both the VM and MySQL to see if anyone got in.

## Evidence

### Phase 1 and 2: Build the VM and MySQL

Screenshots 01 to 06 are from my first VM, `CORP-PA01-HF233`, which was deleted automatically. I rebuilt the setup as `CORP-FH07-HG756`.

The first VM in Azure:

![Original VM overview](screenshots/phase1-01-original-vm-overview-corp-pa01-hf233.png)

The VM showing up in Defender:

![Defender device info](screenshots/phase1-02-defender-deviceinfo-original-vm.png)

Program activity from the VM being recorded in Defender:

![Defender process events](screenshots/phase1-03-defender-process-events-original-vm.png)

MySQL running in MySQL Workbench:

![MySQL working](screenshots/phase2-04-mysql-workbench-original-vm.png)

The sample company data loaded into MySQL:

![MySQL dummy data](screenshots/phase2-05-mysql-dummy-data-original-vm.png)

The MySQL log recording connections and queries:

![MySQL general log](screenshots/phase2-06-mysql-general-log-original-vm.png)

### Phase 3: Send the MySQL logs to the workspace

The rule that collects the MySQL log file:

![Data collection rule](screenshots/phase3-07-data-collection-rule-mysql-log.png)

The Azure Monitor Agent installed on `CORP-FH07-HG756`:

![Azure Monitor Agent](screenshots/phase3-08-azure-monitor-agent-installed.png)

MySQL logs from `CORP-FH07-HG756` arriving in the workspace:

![MySQL log ingestion](screenshots/phase3-09-mysql-logs-arriving-in-workspace.png)

### Phase 4: Set up the alerts

The alert rule for successful logins to the VM, `Cyber-Defense-Final-CORP-FH07-HG756`:

![VM logon rule](screenshots/phase4-10-vm-logon-alert-rule.png)

That rule enabled:

![VM logon rule enabled](screenshots/phase4-10b-vm-logon-alert-rule-enabled.png)

The alert rule for successful MySQL logins, `Cyber-Defense-Final-MySQL`:

![MySQL login rule](screenshots/phase4-11-mysql-login-alert-rule.png)

Both rules enabled:

![Both rules enabled](screenshots/phase4-12-both-alert-rules-enabled.png)

### Phase 5: Weaken and expose the VM

The weak Windows accounts turned on:

![Weak accounts](screenshots/phase5-13-weak-windows-accounts.png)

Remote root logins allowed on MySQL:

![MySQL remote root](screenshots/phase5-14-mysql-remote-root-login-enabled.png)

A snapshot of the VM taken before exposure, at 7:12 PM ET on December 21:

![Baseline investigation package](screenshots/phase5-15-baseline-investigation-package.png)

The Windows firewall turned off:

![Firewall off](screenshots/phase5-16a-windows-firewall-off.png)

All inbound traffic allowed, which put the VM on the open internet:

![NSG allow all inbound](screenshots/phase5-16b-nsg-allow-all-inbound.png)

### Phase 6: Watch for the breach (in progress)

Checking the MySQL logs on December 22:

![MySQL check](screenshots/phase6-17-mysql-log-check-dec22.png)

No MySQL queries since the VM went live:

![No MySQL queries](screenshots/phase6-18-no-mysql-queries-after-exposure.png)

MySQL starting back up at 2:20 PM ET on December 22:

![MySQL restart](screenshots/phase6-19-mysql-restart-entries-dec22.png)


### Queries

The queries I use to check for logins and activity after exposure are in the [queries](queries/) folder:

- [mysql-logins-after-exposure.kql](queries/mysql-logins-after-exposure.kql)
- [mysql-queries-after-exposure.kql](queries/mysql-queries-after-exposure.kql)
- [vm-logons-after-exposure.kql](queries/vm-logons-after-exposure.kql)
