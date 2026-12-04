---
title: "Log management, Security Information and Event Management (SIEM), and Elastic (ELK) Stack"
author: ["Z. Cliffe Schreuders", "Thomas Shaw"]
license: "CC BY-SA 4.0"
description: "Learn Linux logging with journald and syslog, then use the Elastic (ELK) Stack as a SIEM to investigate an attack on your desktop, write and tune a detection rule, and finish a SOAR playbook that responds automatically."
overview: |
  This lab covers logging and security information and event management (SIEM), with an emphasis on Linux systems. Logging is a core part of system administration and security: logs record what happened on a system, and they are often the main evidence available when investigating a security incident. The lab starts with the fundamentals, the systemd journal and traditional syslog, and shows why logs kept only on the machine that wrote them cannot be trusted once an attacker has control of it.

  The second part of the lab uses the Elastic (ELK) Stack as a SIEM. You will configure Auditbeat to collect audit events from your desktop, search and visualise them in Kibana, and then use the SIEM to investigate a complete attack, from an SSH brute force through privilege escalation, persistence and data theft to the attacker covering their tracks. You will then move from investigating after the event to detecting it as it happens, by writing and tuning a detection rule, and finally to responding automatically, by finishing a security orchestration, automation and response (SOAR) playbook that blocks an attacker and opens a case.

  This is a Hackerbot lab. Work through the lab sheet, then when prompted interact with Hackerbot.
tags: ["logging", "syslog", "journald", "systemd", "siem", "soar", "elastic", "elk", "kibana", "auditbeat", "detection-rules", "incident-response", "hackerbot"]
categories: ["response_and_investigation"]
type: ["ctf-lab", "hackerbot-lab", "lab-sheet"]
difficulty: "intermediate"
cybok:
  - ka: "SOIM"
    topic: "Fundamental Concepts"
    keywords: ["workflows and vocabulary", "PURPOSE OF LOGGING AND AUDITING"]
  - ka: "SOIM"
    topic: "Monitor: Data Sources"
    keywords: ["system and kernel logs", "Syslog", "Linux Journal and SystemD", "EVENTS - LOGGING", "LOG FILES - CENTRALIZED LOGGING", "LOG FILES - EVENT SOURCE CONFIGURATION", "LOGGING AND AUDITING OF CHANGES", "MONITORING - INTEGRITY", "AuditBeat"]
  - ka: "SOIM"
    topic: "Analyse: Analysis Methods"
    keywords: ["contribution of SIEM to analysis and detection", "EVENTS - ANALYSIS", "misuse detection"]
  - ka: "SOIM"
    topic: "Plan: Security Information and Event Management"
    keywords: ["data collection", "alert correlation", "LOG FILES - INCIDENT RESPONSE", "MONITORING - INCIDENT RESPONSE"]
  - ka: "SOIM"
    topic: "Execute: Mitigation and Countermeasures"
    keywords: ["SIEM platforms and countermeasures", "SOAR: Security Orchestration, Automation and Response", "SECURITY INFORMATION AND EVENT MANAGEMENT (SIEM)", "Configuring Elastic Stack for centralised logging and SIEM"]
  - ka: "SOIM"
    topic: "Knowledge: Intelligence and Analytics"
    keywords: ["cyber-threat intelligence", "information sharing"]
---

## Getting started {#getting-started}

### VMs in this lab {#vms-in-this-lab}

\==action: Start these VMs== (if you haven't already):

- hackerbot_server (leave it running, you don't log into this)
- desktop
- siem_management

All of these VMs need to be running to complete the lab.

### Your login details for the "desktop" and "siem_management" VMs {#your-login-details}

\==VM: On the desktop and siem_management VMs==, log in using:

- User: ==edit: your username, given to you when you claimed the VMs==
- Password: `tiaspbiqe2r` (**t**his **i**s **a** **s**ecure **p**assword **b**ut **i**s **q**uite **e**asy **2** **r**emember)

The same username and password also log you in to Kibana, the SIEM's web interface, later in the lab.

> Tip: If you are not sure of your username, ==action: open a terminal and run `whoami`==.

### Note the IP addresses of your VMs {#note-the-ip-addresses}

You will need the IP addresses of both the desktop and the siem_management VMs.

\==VM: On each of the desktop and siem_management VMs==, ==action: open a terminal and run:==

```bash
hostname -I
```

> Make a note of the IP addresses of each VM

{% include hackerbot-intro.md role="attack your desktop, and task you with investigating, detecting and responding to the attack using a SIEM" chat="full" %}

# Part 1: Logging on a Linux system {#part-1}

## An introduction to logging and systemd {#an-introduction-to-logging-and-systemd}

Most Linux systems used to keep all of their logs as text files. The introduction of systemd changed this: systemd is a suite of tools that starts and manages a Linux system and its services, replacing the older init system, and it includes its own logging service.

That logging service is the **journal**. The journald daemon collects the messages produced by the kernel, by services and by programs, and stores them together in a binary format that can be searched and filtered quickly. The `journalctl` command queries the journal, and the `systemctl` command manages the services that systemd runs.

## Journald basics {#journald-basics}

\==VM: On the desktop VM:==

\==action: View the whole of the journal:==

```bash
sudo journalctl
```

The output is shown in the `less` pager (use the arrow keys and Page Up/Page Down, and press "q" to quit). The `--no-pager` switch turns the pager off, which you need when sending the output to a file or to another command.

\==action: Save the journal to a file, and check its size:==

```bash
sudo journalctl --no-pager > journalroot.txt
ls -lh journalroot.txt
```

The journal is listed oldest first. ==action: Show the newest first, then just the 20 most recent entries:==

```bash
sudo journalctl -r
sudo journalctl -n 20
```

A time range reduces what is displayed. ==action: Try each of these:==

```bash
sudo journalctl --since today
sudo journalctl --since "2 hours ago"
sudo journalctl --since yesterday --until today
```

The journal also records which boot each entry came from. ==action: List the boots the journal knows about, then show entries from the current boot and the previous one:==

```bash
sudo journalctl --list-boots
sudo journalctl -b
sudo journalctl -b -1
```

\==action: Show the entries for one service, and for that service today:==

```bash
sudo journalctl -u ssh
sudo journalctl -u ssh --since today
```

\==action: Show the kernel's messages (the same as `dmesg`):==

```bash
sudo journalctl -k
```

Entries can be filtered by priority. ==action: List the error messages from this boot:==

```bash
sudo journalctl -p err -b
```

> Tip: If you get no error messages, try the command again without `-b` to show the errors from every boot the journal holds.

The priorities, from most to least severe, are 0 emerg, 1 alert, 2 crit, 3 err, 4 warning, 5 notice, 6 info and 7 debug. Either the name or the number can follow `-p`.

The journal's output can also be searched with the usual text tools. ==action: Open a new terminal tab, and run any command with sudo, typing the wrong password three times.== Then ==action: find the failed attempts:==

```bash
sudo journalctl --no-pager | grep "incorrect password attempts"
```

The `-f` (follow) switch shows the most recent entries and then waits, printing new entries as they arrive. ==action: Run:==

```bash
sudo journalctl -f
```

\==action: In another terminal tab, run a command with sudo== (for example `sudo ls`) and watch the entries appear. When you are done, ==action: press Ctrl+C in the `journalctl -f` tab to stop it.==

## Syslog basics {#syslog-basics}

Syslog is the traditional Unix logging system, which writes messages to separate text files according to rules in its configuration. Rsyslog is a widely used version of syslog, and on Debian it runs alongside journald: journald passes each message on to rsyslog, which writes it to the text files in `/var/log`.

\==action: Check that the rsyslog service is running:==

```bash
sudo systemctl status rsyslog
```

\==action: List the log files:==

```bash
ls /var/log
```

\==action: Look through a few of the files, and try to work out what each one is for:==

```bash
sudo less /var/log/syslog
sudo less /var/log/auth.log
```

> Tip: Type `sudo less /var/log/` and then, without pressing Enter, press Tab twice. The shell lists every file you could complete the command with.

Which files exist depends on the distribution and its configuration. On Debian, `/var/log/syslog` is the general catch-all log (other distributions call it `/var/log/messages`), and `/var/log/auth.log` holds authentication and authorisation events: logins, `sudo` and `su`, and SSH. The `journal` directory holds journald's own files.

Each syslog line has the same shape. For example:

```
2026-12-01T10:14:22.481530+00:00 desktop sshd[1834]: Accepted password for alice from 10.0.0.5 port 51122 ssh2
```

The line starts with a timestamp, followed by the name of the computer (`desktop`), the name of the program that sent the message, with its process ID in brackets (`sshd[1834]`), and finally the message itself.

\==action: Find some security-relevant events in `/var/log/auth.log`==, such as your failed `sudo` attempts from earlier.

## Watching for file changes {#watching-for-file-changes}

Keeping an eye on log files is a common task, and there are a few ways to do it.

\==action: Print the last few lines of a log, then follow the end of it as new lines are written:==

```bash
sudo tail /var/log/syslog
sudo tail -f /var/log/syslog
```

\==action: Press Ctrl+C to stop following.== The `less` pager can do the same: ==action: run `sudo less /var/log/syslog` and press Shift+F==, then Ctrl+C and "q" to exit.

## Writing to syslog from the command line {#writing-to-syslog}

Any local program can send a message to syslog, and so can you. ==action: Run:==

```bash
logger Hello, world!
sudo tail /var/log/syslog
```

Your message appears at the end of the log, under your username. A program can choose the name its entries appear under. ==action: Run this, replacing *your-name*:==

```bash
logger -t your-name-program Hello, world!
sudo tail /var/log/syslog
```

This means log entries cannot simply be trusted: anyone who can run commands on the system can write entries that look as though they came from another program.

Each syslog message has a priority, made up of a **facility** (the kind of program that sent it, such as `auth`, `user` or `daemon`) and a **level** (from `emerg` down to `debug`, as for the journal). See `man logger` for the full lists. ==action: Send a message with the `user` facility and the `info` level:==

```bash
logger -p user.info Doing something interesting!
sudo tail /var/log/user.log
```

Messages with the `user` facility also go to `/var/log/user.log`.

> Note: You may see `qemu-ga` lines in `user.log` every few minutes. That is the virtualisation guest agent checking in, and you can ignore it.

\==action: Send an emergency message:==

```bash
logger -p user.emerg Oh no!
```

Emergency messages are sent to every logged-in user's terminal. Many desktop environments also send them to a popup window.

## Writing syslog configuration rules {#writing-syslog-configuration-rules}

Rsyslog's rules are in `/etc/rsyslog.conf` (and any files in `/etc/rsyslog.d/`). ==action: Open the configuration:==

```bash
sudo vi /etc/rsyslog.conf
```

> Note: In vi, press "i" to insert and edit text, then Esc, then type ":wq" and Enter to write the changes and quit.

\==action: Read the RULES section== and work out where `auth` messages and emergency messages are sent.

\==action: Add a rule that sends all messages from the program "mymonitor" to `/var/log/mymonitor`==, by adding these lines at the end of the file:

```
if ($programname == 'mymonitor') \
then    /var/log/mymonitor
```

\==action: Check the configuration, restart rsyslog, and test your rule:==

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
logger -t mymonitor Hello, world!
sudo tail /var/log/mymonitor
```

> Log Book Question: Add a rule so that any sudo command sends a message to all logged-in users (as the emergency rule does). Hint: look at how the existing emergency rule sends its output, and combine that with a rule like the one above that matches the program `sudo`. Remember to restart rsyslog, and record your rule and its effect.

\==warning: Remove the rules you added above, and restart rsyslog, before continuing.==

<details markdown="1">
<summary>Regular expressions refresher (optional)</summary>

Log files are long, and regular expressions (regex) help you cut through them. A regex is a pattern that describes some text; tools such as `grep`, `sed`, `awk` and `less` all accept them.

The simplest regex is plain text. ==action: Find the kernel's lines in the syslog:==

```bash
sudo grep --color 'kernel' /var/log/syslog
```

Special characters make patterns that match more than one string. ==action: Find the `su` and `sudo` lines in `auth.log`:==

```bash
sudo grep --color 'sudo:\|su:' /var/log/auth.log
sudo grep --color -E 'sudo:|su:' /var/log/auth.log
```

Both commands do the same thing. The pipe character means "or". In grep's default (basic) syntax it needs a backslash before it to have that meaning; with `-E` (extended syntax) it works without one, as in most other regex tools.

Another way of matching both `su:` and `sudo:`:

```bash
sudo grep --color 'su\(do\)*:' /var/log/auth.log
```

The brackets group `do`, and `*` lets the group appear zero or more times. The common special characters are:

- `*` zero or more of the previous item; `+` one or more; `?` zero or one
- `{n}` exactly n times, and `{n,m}` between n and m times
- `[a-z]` any one character in the range; `.` any character
- `^` the start of the line; `$` the end of the line

\==action: Work out what this matches, and check you understand each part:==

```bash
sudo grep --color 'sudo:.*USER=root.*COMMAND=.*ls' /var/log/auth.log
```

</details>

## Logrotate {#logrotate}

A busy system writes a great many log lines, so old logs are rotated: the `logrotate` tool renames the current file, starts a new one and compresses older ones. Debian runs it once a day from a systemd timer, using the rules in `/etc/logrotate.d/`. ==action: Look at the timer and the rsyslog rules:==



```bash
systemctl list-timers logrotate.timer
cat /etc/logrotate.d/rsyslog
```

==action: now force a rotation and see the result:==
```bash
sudo logrotate -f /etc/logrotate.d/rsyslog
ls /var/log/syslog*
```

## Central logging, and why it matters {#central-logging}

All logs we've encountered so far have been stored on the system that wrote them. That is a problem once an attacker has control of that computer: with root access they can edit or delete the logs that record what they did. If each system also sends its logs to a central server as they are written, the attacker would need to break into that server as well to remove the evidence. Central logging also makes logs from many systems easier to search and monitor together, which is why the security of the log server matters so much.

Rsyslog can forward messages to another syslog server, and the agents you will meet in Part 2 do the same job for a SIEM. For correlation across systems to work, the systems' clocks also need to agree (normally kept in step with NTP); otherwise events from different machines appear in the wrong order, and a timeline of an attack becomes unreliable.

### Covering tracks {#covering-tracks}

Here is how easily local logs can be changed. \==VM: On the desktop VM==, ==action: log a message, then check it is there:==

```bash
logger -t evil-tool "Attacker was here"
sudo grep evil-tool /var/log/syslog
```

Now, acting as an attacker with root, ==action: remove the line from the log:==

Now, acting as an attacker with root, ==action: remove the line from the log:==

```bash
# become root so the redirections below can write to /var/log/syslog
sudo -i

# grep -v prints every line that does NOT match, giving a copy of the
# log with the evil-tool line(s) stripped out
grep -v evil-tool /var/log/syslog > /tmp/clean

# overwrite the log in place with that filtered copy; the > truncates and
# rewrites the SAME file rather than creating a new one
cat /tmp/clean > /var/log/syslog

# clean up the temp file, then drop back to the normal user
rm /tmp/clean
exit
```

Now ==action: confirm the line is gone:==

```bash
sudo grep evil-tool /var/log/syslog
```

The line has gone from the file. The key step is `grep -v`, which inverts the usual match: instead of printing the lines containing `evil-tool`, it prints everything *except* them, giving a copy of the log with the attacker's entry removed. Writing that filtered copy back with `cat > file` overwrites the log in place rather than replacing it (as `sed -i` would), which keeps the same file open that rsyslog is already writing to, so logging carries on and nothing else looks wrong.

> Question: Run `sudo journalctl -t evil-tool`. Is the message still in the journal? What would an attacker need to do to remove it from there too?

Your desktop already sends its logs to the SIEM. In Part 2 you will see whether this message is still there.

# Part 2: SIEM, detection and response {#part-2}

## Security information and event management (SIEM) {#siem}

A security information and event management (SIEM) system collects, stores and analyses large amounts of data from across a network. It gathers events from servers (system, web, email and other application logs), network devices (proxies, routers), security devices (firewalls, intrusion detection systems, data loss prevention, vulnerability scanners) and workstations (antimalware, system logs).

![An overview of the data sources a SIEM collects from][siem-overview]

Image source: https://www.splunk.com/en_us/data-insider/what-is-siem.html

A SIEM provides dashboards and ways of querying all of this data, manually or as scheduled reports, so that analysts can see what is happening across their systems. Most SIEMs also run **detection rules** over the incoming events, raising an **alert** when a rule matches, and many provide a way of tracking the response to each incident as a **case**.

## Security Operations Centre (SOC) and SIEM {#soc-and-siem}

A Security Operations Centre (SOC) is the team, and the processes, that monitor an organisation's systems and respond to incidents, and the SIEM is its main tool. Many SOCs work in tiers: tier 1 analysts **triage** incoming alerts, deciding quickly whether each one is real and how urgent it is; tier 2 analysts investigate confirmed incidents in depth; and tier 3 analysts hunt for threats that no rule has caught yet. Smaller organisations often outsource this to a managed service, sometimes called SOC-as-a-Service (SOCaaS), which receives their logs and responds on their behalf. A good provider tunes its rules to each customer, although standard rule sets are usually applied at first.

The NCSC publishes guidance on which data sources a SOC should collect: https://www.ncsc.gov.uk/collection/building-a-security-operations-centre/onboarding-systems-and-log-sources

Two problems shape much of a SOC's work. The first is **alert fatigue**: a rule that alerts too often, mostly on harmless activity (false positives), trains analysts to ignore it, and the real attack is then missed among the noise. The second is speed: an attacker can move from first access to causing damage in minutes, faster than a person can read the alert. **Security orchestration, automation and response (SOAR)** tools address the second problem by running **playbooks**, scripted responses that enrich an alert with further information, decide what to do and act (for example by blocking an address), escalating to a person only when needed.

Related tools collect data at the endpoints themselves. Endpoint detection and response (EDR) agents watch processes, files and network connections on each workstation or server and can act there (for example by stopping a process); extended detection and response (XDR) combines endpoint, network and cloud data in one product. Both feed into, or overlap with, the SIEM.

## Elastic (ELK) Stack as a SIEM {#elastic-stack-as-a-siem}

The Elastic (ELK) Stack is a popular open source search and analytics platform, which can be used as the base of a SIEM. Other products fill the same role, such as Splunk, and some are more ready-made SIEM solutions (such as Wazuh, which is itself built on a fork of the Elastic Stack).

The core parts of the Elastic Stack are:

- Beats: agents that run on each computer and send data, such as audit events (Auditbeat) and log files (Filebeat)
- Logstash: a server-side pipeline that receives the data, parses it into fields and passes it on
- Elasticsearch: the search and analytics engine that stores the data
- Kibana: the web interface for searching, visualising and managing the data, including the Security app

![The components of the Elastic Stack][elastic-stack-components]

Kibana's Security app adds SIEM features: detection rules, alerts, timelines for investigations, and cases.

![Elastic Security detections view][elastic-security-1]

![Elastic Security timeline view][elastic-security-2]

![Elastic Security overview dashboard][elastic-security-3]

Image source: https://www.elastic.co/siem/

In this lab, the **desktop** VM runs Auditbeat (audit events and file integrity) and Filebeat (it ships `/var/log/auth.log` and `/var/log/syslog`). Both send to Logstash on the **siem_management** VM, which also runs Elasticsearch and Kibana. Logstash parses the SSH lines from `auth.log` into separate fields, such as the user name and the client's address, so that they can be searched and counted.

## Logging in to Kibana {#logging-in-to-kibana}

\==VM: On the siem_management VM==, Firefox opens Kibana for you once Kibana has started, which takes a few minutes after the VM boots.

> Tip: If Firefox shows "Unable to connect", Kibana is still starting: wait a minute, then click "Try Again". Use the siem_management IP address in the address bar, not `localhost`: Kibana only listens on the VM's network address, at port 5601 (so, http://10.x.x.2:5601).

\==action: Log in to Kibana with your username and password== (the same as your VM login). If Kibana asks, ==action: click "Explore on my own".==

### Index patterns {#index-patterns}

Kibana needs an **index pattern** to know which data to search. Logstash writes Auditbeat's events to indices named `auditbeat-` followed by the date, and Filebeat's log lines to `filebeat-` indices.

\==action: Click the menu== (![Kibana hamburger menu icon][kibana-hamburger-menu]) ==action: then "Stack Management", then under "Kibana" choose "Index Patterns", then click "Create index pattern".==

![The Kibana navigation menu][kibana-menu]

The wizard has two steps:

1. ==action: Enter `auditbeat-*` as the index pattern name, then click "Next step".==
2. ==action: Choose `@timestamp` as the time field, then click "Create index pattern".==

![Creating an index pattern in Kibana][kibana-create-index-pattern]

\==action: Create a second index pattern, `filebeat-*`, in the same way.==

### Discover {#discover}

\==action: Open the menu, then "Discover".== Choose an index pattern from the drop-down list at the top left. Discover lists the events in the selected time range (the last 15 minutes by default; change it with the date picker at the top right), with a histogram of when they happened.

\==action: Explore the events:== set the start time to some point before you booted the VM then click on the histogram to zoom in, and expand an event to see all of its fields. Click a field name in the left-hand list to see its most common values, and add a field as a column with the "add" button that appears next to it.

The search bar takes **KQL** (Kibana Query Language) queries, such as `event.action : "executed"`, `user.name : root` or `message.keyword : *evil-tool*`. Combine terms with `and`, `or` and `not`.

\==action: Select the `filebeat-*` index pattern, set the time range to "Today", and search for the message you deleted from the desktop's syslog:==

```
message.keyword: *evil-tool*
```

> Question: The line is gone from `/var/log/syslog` on the desktop, but is it in the SIEM? What does this mean for an attacker who wants to hide what they have done?

## Collecting audit events with Auditbeat {#using-auditbeat}

Auditbeat monitors the activity of users and processes. Its **auditd** module uses the Linux kernel's audit framework, which reports system calls and file accesses that match audit rules; its **file_integrity** module records hashes of files as they change; and its **system** module (not used here) reports on processes, packages and logins.

\==VM: On the desktop VM==, ==action: look at Auditbeat's configuration:==

```bash
sudo less /etc/auditbeat/auditbeat.yml
```

> Note: The auditd module loads its rules from the `.conf` files in `/etc/auditbeat/audit.rules.d/`, which starts empty. The file_integrity module is already set up to watch `/etc` and everything below it.

### Audit rules {#audit-rules}

\==action: Create a rules file:==

```bash
sudo vi /etc/auditbeat/audit.rules.d/monitor.conf
```

\==action: Add these rules to watch for changes to identity files:==

```
-w /etc/group -p wa -k identity
-w /etc/passwd -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/shadow -p rwa -k identity
```

> Note: `-w` watches a file or directory, `-p` gives the kinds of access to record (r read, w write, x execute, a attribute change), and `-k` sets a key, a label you can search for in the SIEM.

\==action: Add rules that record failed attempts to open files, such as a user trying to read a file they have no permission for:==

```
-a always,exit -F arch=b64 -S open,truncate,ftruncate,creat,openat,open_by_handle_at -F exit=-EACCES -F auid>=1000 -F auid!=4294967295 -F key=access
-a always,exit -F arch=b64 -S open,truncate,ftruncate,creat,openat,open_by_handle_at -F exit=-EPERM -F auid>=1000 -F auid!=4294967295 -F key=access
```

> Note: `-a always,exit` records a system call when it returns. These rules match the file-opening system calls (`-S`) that failed with "access denied" or "not permitted", made by real users (`auid`, the login user ID, is 1000 or more, and not the "unset" value).

\==action: Add a rule that records every program that is run:==

```
-a always,exit -F arch=b64 -S execve,execveat -k exec
```

\==warning: Put the exec rule in this one file only.== Auditbeat refuses to start if the same rule appears twice, in one file or across files.

\==action: Save the file, restart Auditbeat, and check that it loaded your rules:==

```bash
sudo systemctl restart auditbeat
sudo systemctl status auditbeat

# wait for approx 10 seconds then check the rules have loaded correctly
sudo auditbeat show auditd-rules
```

> Note: Restarting Auditbeat can take a minute. If it fails to start, run `sudo journalctl -u auditbeat -n 30` to see why: a typing mistake in a rule, or a duplicate rule, is the usual cause.

> Tip: Recording every connection (`-S accept,bind,connect`) is also possible, but on a busy system it produces a very large number of events. Choosing what to collect is a balance between visibility and cost, and real deployments tune their rules carefully.

\==action: Generate some audit events:==

- Run some commands
- Try to read a file you are not allowed to, without sudo (such as `cat /etc/shadow`)
- Read the shadow file with sudo
- Create a file in `/etc` with sudo (such as `sudo vi /etc/test`), then edit it again

\==VM: On the siem_management VM==, in Discover with the `auditbeat-*` index pattern, ==action: find your events.== Try searching for `tags : identity`, `tags : access`, `event.action : "executed"` and `event.module : file_integrity`, and expand an event of each kind.

> Tip: For file integrity events, look at the `file.path` and `file.hash.sha1` fields. Each time the file changes, a new event records its new hash.

### The same address in three places {#raw-and-parsed-fields}

A value buried in a line of text can be found with a text search, but the SIEM cannot count or group it reliably until it has been parsed into a field of its own.

\==VM: On the siem_management VM==, ==action: try to log in to the desktop over SSH as a user that does not exist, getting the password wrong three times:==

```bash
ssh nosuchuser@<desktop IP address>
```

> Note: Answer "yes" if SSH asks whether to trust the host key, then type any wrong password three times.

\==action: In Discover, find these attempts in both index patterns.== In `filebeat-*`, the raw `auth.log` line is in the `message` field, and Logstash has also parsed the address into `source.ip` and the user name into `user.name`. In `auditbeat-*`, the audit framework's own events carry the address in `auditd.data.addr`, which Logstash also copies into `source.ip`.

\==action: Search for `source.ip : <siem_management IP address>` in each index pattern, and compare the number of events== found by each.

> Log Book Question: The same three wrong passwords produce a different number of events in each source. How many did each record, and why might they differ? Which would you count to find out how many passwords an attacker tried?

## Visualising the data {#visualising-the-data}

\==action: Open the menu, then "Dashboard", then "Create new dashboard".==

\==action: Click "Create new", and choose "Lens".== Make a chart of the hosts being logged: ==action: drag the field `agent.hostname.keyword` onto the chart, and change the chart type to "Pie".== ==action: Click the "Save" button (top right), add a title, then "Save and return"==.

\==action: Add a second chart in the same way, of `event.category`.==

\==action: Experiment by adding more than one field, and by applying filters.==

\==action: Click the "Save" button (top right) and add a title to save your dashboard.==.

> Log Book Question: Design a dashboard with a number of visualisations that show the security events you are now collecting. Take a screenshot of it, and explain which fields and chart types you chose and why.

## Investigation: following an attack through the SIEM {#investigation}

Hackerbot is about to attack your desktop. The attack follows a typical intrusion: it guesses its way into an account over SSH, escalates to root, makes sure it can get back in, steals some data, and finally covers its tracks. Each `ready` moves the attack on one stage. After each stage, use Kibana to answer Hackerbot's question.

> Note: Before you start, make sure the exec rule is loaded (`sudo auditbeat show auditd-rules` on the desktop lists `execve`). Hackerbot checks, and will not start without it.

Some tips for investigating in Kibana:

- Set the time range to cover the attack (for example "Last 1 hour"), and refresh after each stage: events take a few seconds to arrive.
- Use the attacker's address and the account name as filters as soon as you know them. Clicking the magnifying glass icon next to a field value in an expanded event adds it as a filter.
- Add useful fields as columns, such as `user.name`, `source.ip`, `event.action`, `process.executable`, `process.args` and `message`.
- Auditbeat's `executed` events record each program run and its arguments; its `authenticated` and `logged-in` events record logins; Filebeat's `message` field has the raw log lines.

> Tip: The answers differ for every student and every build. Answer Hackerbot with `answer` followed by your answer, for example `answer bob 10.0.0.5`.

#### Hackerbot Attack #1 {#hackerbot-attack-1}

You can skip the bot to here, by saying **goto 1**.

> Hackerbot: An attacker brute forces an account on your desktop over SSH. Find which account was broken into, and from which address.

When you are ready for the bot to run the attack, ==action: say 'ready'== to Hackerbot.

> Note: Answer with the username and the IP address, separated by a space.

#### Hackerbot Attack #2 {#hackerbot-attack-2}

You can skip the bot to here, by saying **goto 2**.

> Hackerbot: The attacker logs back in to look around. Meanwhile, look back at the brute force: how many wrong passwords did they try before getting in?

\==action: Say 'ready'== to Hackerbot.

> Note: Count login attempts, not audit events. SSH writes one `Failed password` line to `auth.log` for each wrong password, but the audit framework can record more than one event for a single attempt (as you saw in "The same address in three places").

#### Hackerbot Attack #3 {#hackerbot-attack-3}

You can skip the bot to here, by saying **goto 3**.

> Hackerbot: The compromised account may run one program as root with sudo, which is enough for the attacker to run anything they like as root. Which program did they use?

\==action: Say 'ready'== to Hackerbot.

> Note: Answer with the program's name (such as `vim`), not `sudo` itself.

<details markdown="1">
<summary>Hint</summary>

Look at the `executed` events from the attacker's session, in time order. A program run through sudo appears with `sudo` before it in `process.args`, and the commands it then runs as root appear with `user.name` root shortly after.

</details>

#### Hackerbot Attack #4 {#hackerbot-attack-4}

You can skip the bot to here, by saying **goto 4**.

> Hackerbot: Now root, the attacker makes sure they can get back in even if the stolen password is changed. Find the account they created.

\==action: Say 'ready'== to Hackerbot.

> Tip: Your `identity` audit rules, the `executed` events and the file integrity events for `/etc/passwd` all record this in different ways.

#### Hackerbot Attack #5 {#hackerbot-attack-5}

You can skip the bot to here, by saying **goto 5**.

> Hackerbot: The attacker packs up some files to steal, then deletes the archive. Find the name of the archive.

\==action: Say 'ready'== to Hackerbot.

> Note: The archive no longer exists on the desktop, so you will not find it on the disk. The SIEM recorded the commands that created and removed it.

#### Hackerbot Attack #6 {#hackerbot-attack-6}

You can skip the bot to here, by saying **goto 6**.

> Hackerbot: The attacker covers their tracks on the desktop. Find out which program they used to remove their lines from `auth.log`.

Before you say `ready`, ==action: search `auth.log` on the desktop for the attacker's IP address, and note how many lines you find:==

```bash
sudo grep -c <attacker IP address> /var/log/auth.log
```

\==action: Say 'ready'== to Hackerbot, wait a minute, then ==action: run the same search again.==

> Question: What does the desktop's own log now say about the attack? What does the SIEM still hold?

## Detection: alerting as it happens {#detection}

Answering questions after the event is too slow: by the time anyone looks, the attacker has finished. A detection rule runs a query on a schedule and raises an alert as soon as it matches, so the SOC can respond while the attack is still under way.

The Security app keeps its alerts in an index of its own. ==action: Open the menu, then "Security", then "Detections".== Opening it for the first time sets up that index.

> Note: In Kibana 7.10 the Security app calls the results of detection rules "alerts", and some of its API calls still call them "signals". They are the same thing.

### Writing a threshold rule {#threshold-rule}

A brute force is many failed logins from one address in a short time. A **threshold** rule counts the events matching a query, grouped by a field, and alerts when any group reaches the threshold.

\==action: On the Detections page, click "Manage detection rules", then "Create new rule".== The rule has four steps.

1. **Define rule.** ==action: Select the "Threshold" rule type.== Keep the default index patterns (they include `auditbeat-*` and `filebeat-*`). For the **custom query**, write a KQL query that matches only failed SSH logins in the parsed `auth.log` lines: Logstash tags each SSH line it parses with `sshd_parsed`, and sets `event.outcome` to `failure` or `success`. ==action: Set the threshold field to `source.ip`, and the threshold to 5.== Click "Continue".
2. **About rule.** ==action: Give the rule a name and a description== (for example, "SSH brute force"), and choose a severity and risk score. Click "Continue".
3. **Schedule rule.** ==action: Set "Runs every" to 1 minute, and "Additional look-back time" to 2 minutes==, so that the rule checks often and does not miss events that arrive late. Click "Continue".
4. **Rule actions.** ==action: Leave the default of no action, and click "Create & activate rule".==

> Tip: Test your query in Discover (in `filebeat-*`) before you use it in the rule. It should find your failed `nosuchuser` logins from earlier and nothing else.

> Note: This rule counts the parsed `auth.log` lines: one per wrong password, plus one `Invalid user` line per connection when the account does not exist. A rule over the audit events would also work, but it counts differently, so its threshold would mean something else. Choose one source for each rule, and know what it counts.

#### Hackerbot Attack #7 {#hackerbot-attack-7}

You can skip the bot to here, by saying **goto 7**.

> Hackerbot: Create a detection rule that alerts when one address fails to log in over SSH 5 or more times. Hackerbot launches a brute force from a new address, then checks the SIEM for your alert.

\==action: Say 'ready'== to launch the attack. Then ==action: watch the Alerts table on the Detections page==, and once your rule has had time to run (a minute or two), ==action: say 'ready' again.==

### Tuning out a false positive {#tuning}

A rule that alerts on harmless activity is a **false positive**, and a rule that produces many of them gets ignored. Tuning a rule means narrowing it so that it stops alerting on known, harmless activity while still catching the attack: if you narrow it too far, it stops catching real attacks as well (a **false negative**).

#### Hackerbot Attack #8 {#hackerbot-attack-8}

You can skip the bot to here, by saying **goto 8**.

> Hackerbot: An administrator often mistypes their password when logging in to the desktop over SSH, and your rule alerts on it. Tune the rule so it ignores those mistakes but still catches attackers.

\==action: Say 'ready'== to run both the administrator's mistakes and a new attack. A minute or two later, ==action: say 'ready' again==, and Hackerbot reports which of them your rule alerted on. ==action: Look at the alerts your rule raised, and work out what is different about the administrator's attempts.==

\==action: Edit your rule== (on the rule's page, click "Edit rule settings") to exclude the administrator's mistakes. Then, as before, ==action: say 'ready'== to run both again, and ==action: say 'ready' once more a minute or two later== for Hackerbot to check.

<details markdown="1">
<summary>Hint</summary>

Compare the `source.ip` and `user.name` of the administrator's alerts with the attacker's. KQL's `and not` excludes matching events from the query.

</details>

> Log Book Question: You could exclude the administrator's mistakes by their user name or by the address they log in from. Which did you choose? What could an attacker do with each choice, and which is safer?

## Response: a SOAR playbook {#response-soar}

A detection rule tells you an attack is happening, but someone still has to act. A SOAR playbook automates that response. Yours will run on the siem_management VM and, for each address with open alerts:

1. **Enrich**: look the address up in a threat intelligence list.
2. **Decide**: block it, ignore it, or ask the analyst.
3. **Contain**: block the address on the desktop's firewall.
4. **Record**: mark the alerts as in progress (or closed, if the activity is expected) and open a case in Kibana.

Steps 1 to 3 are left for you to finish; the rest is provided.

### The starter playbook {#starter-playbook}

\==VM: On the siem_management VM==, ==action: look at the files in `~/soar`:==

```bash
cd ~/soar
ls -l
less threat_intel.csv
less playbook.py
```

- `playbook.py` is the playbook. The functions you write are at the top, under "The parts you write"; the helpers below them talk to Kibana's API and to the desktop.
- `threat_intel.csv` is a threat intelligence list: each row gives an address (the indicator), a verdict (`malicious`, `suspicious`, `authorised` or `benign`), where the information came from, and a note.
- `soar_key` is the private key the playbook uses to log in to the desktop over SSH.

\==action: Run the playbook in dry-run mode:==

```bash
./playbook.py --dry-run
```

It asks for your Kibana password (the same as your VM password), fetches the open alerts, and stops at the first unfinished part. It changes nothing until you have finished all three.

### Finishing the playbook {#finishing-the-playbook}

\==action: Edit `playbook.py`== (for example with `vi playbook.py`) and replace each `raise NotImplementedError(...)` line with your code. Each function's description (the text in triple quotes) explains what it receives and what it must return.

**TODO 1, `enrich(ip, intel)`.** `intel` is a Python dictionary built from `threat_intel.csv`, mapping each address to its row. Return the row for `ip`, or `None` if the list does not mention it.

**TODO 2, `decide(ip, intel_row)`.** Return `'block'` for an address the list says is malicious, `'ignore'` for one it says is authorised (such as the organisation's own vulnerability scanner), and `'ask'` for anything else, including an address the list does not know. `intel_row` is whatever `enrich()` returned, so it may be `None`.

**TODO 3, `contain(ip)`.** Block `ip` on the desktop, and return `True` if that worked. The helper `run_on_desktop(args)` runs one command on the desktop as the `soar` user, and returns a pair `(ok, output)`. The `soar` user may run `/usr/sbin/iptables` as root with `sudo -n`, and nothing else.

<details markdown="1">
<summary>Hint for TODO 3</summary>

An iptables rule that drops all traffic from an address is inserted (`-I`) into the `INPUT` chain, matches the source address (`-s`), and jumps (`-j`) to `DROP`. Pass the command to `run_on_desktop()` as a list of separate words, starting with `'sudo', '-n', '/usr/sbin/iptables'`.

</details>

\==action: Run `./playbook.py --dry-run` again after each TODO== to check your progress. Python reports any mistakes with the line number.

> Tip: To see what your playbook blocked, run `sudo iptables -L INPUT -n --line-numbers` on the desktop. To remove a block, run `sudo iptables -D INPUT <line number>`. If you block an address that Hackerbot's earlier attacks use, those attacks will fail until you remove it.

### Running it against a live attack {#running-the-playbook}

#### Hackerbot Attack #9 {#hackerbot-attack-9}

You can skip the bot to here, by saying **goto 9**.

> Hackerbot: Finish the playbook. Hackerbot launches two brute forces at your desktop; your playbook must block the malicious one, leave the authorised scanner alone, and record what it did.

Your detection rule from attack 7 must be enabled, because the playbook acts on its alerts.

1. ==action: Say 'ready'== to launch the attacks.
2. ==action: Wait until your rule's alerts for the new addresses appear== on the Detections page (a minute or two).
3. ==action: Run your playbook== (without `--dry-run`):

    ```bash
    ./playbook.py
    ```

4. ==action: Say 'ready' again== for Hackerbot to check.

> Note: Your rule runs every minute and looks back three minutes, so it can raise a new alert for the attacker after your playbook has run. Hackerbot doesn't hold that against you. It is one reason real playbooks run on a schedule rather than once by hand.

> Note: The playbook may also find open alerts from earlier attacks, for addresses that are not in the threat intelligence list, and ask you whether to block them. Think before you answer. One of them may be your own desktop's address, from the administrator's mistakes in attack 8: blocking it on the desktop would do no harm here, but an automatic playbook blocking an organisation's own systems is a common and damaging mistake.

\==action: Open the menu, then "Security", then "Cases"==, and read the case your playbook opened.

> Log Book Question: Your playbook blocks addresses on the threat intelligence list automatically, but asks a person about everything else. What could go wrong if it blocked every address that triggered the rule? Consider shared addresses (many users behind one NAT gateway), spoofed or borrowed addresses, and an attacker who deliberately fails to log in from an administrator's address.

### The SOAR server holds the keys {#soar-keys}

To act on the desktop, your playbook logs in with an SSH key. A real SOAR platform holds credentials for firewalls, servers, directories and cloud accounts across the whole organisation, which makes it a very attractive target: an attacker who controls it can act everywhere it can. The desktop limits what this key can do.

\==VM: On the desktop VM==, ==action: look at how the `soar` account is restricted:==

```bash
sudo cat /home/soar/.ssh/authorized_keys
sudo cat /etc/sudoers.d/secgen-soar
```

> Log Book Question: List each restriction on the `soar` account (look at the options before the key, and at the sudo rule), and explain what each one prevents. What could an attacker still do with the key if they stole it from the siem_management VM?

## Wrap-up {#wrap-up}

You have written one detection rule by hand. Elastic also provides hundreds of prebuilt rules (on the "Manage detection rules" page, "Load Elastic prebuilt rules and timeline templates"), each written for the fields a particular Beat or integration produces, and most SOCs start from a library like this and tune it. **Sigma** is a vendor-neutral format for detection rules, which can be converted into queries for many SIEMs, including Elastic; its public rule repository is a good place to see how others detect common attacks: https://github.com/SigmaHQ/sigma

### Further challenges {#further-challenges}

If you want to build on these skills further, here are some unmarked challenges:

- Write a detection rule over the audit events that alerts when a new account is created, and test it with `sudo useradd`.
- Extend your playbook to remove a block after a set time, and think about whether that is a good idea.
- Load Elastic's prebuilt rules. Which of them can fire on the data you are collecting, and why do the others never fire?

## Conclusion {#conclusion}

In this lab you have learned:

- How log events are generated, processed and stored on Linux systems, using journald and syslog.
- Why logs kept only on the computer that wrote them cannot be trusted after an attack, and how central logging addresses this.
- How a SIEM such as the Elastic Stack collects, parses and stores audit events and logs, and why parsed fields matter.
- How to investigate an attack through a SIEM, stage by stage, even after the attacker has removed the local evidence.
- How to write a detection rule, and tune it to avoid false positives without missing real attacks.
- How a SOAR playbook enriches, decides, contains and records, and the risks of automated response.

Well done! That's it for now!

[siem-overview]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/siem-overview.png
[elastic-stack-components]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/elastic-stack-components.png
[elastic-security-1]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/elastic-security-1.png
[elastic-security-2]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/elastic-security-2.png
[elastic-security-3]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/elastic-security-3.png
[kibana-hamburger-menu]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/kibana-hamburger-menu.png
[kibana-menu]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/kibana-menu.png
[kibana-create-index-pattern]: {{ site.baseurl }}/assets/images/response_and_investigation/9_siem/kibana-create-index-pattern.png
