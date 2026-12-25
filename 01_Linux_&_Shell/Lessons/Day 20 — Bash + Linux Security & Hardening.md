Day 20 — Bash + Linux Security & Hardening
Today we'll focus on securing a Linux server using the concepts you've already learned: users, groups, permissions, SSH, services, processes, firewall rules, and Bash automation.

Goal: Build a Linux security audit script that checks common security misconfigurations.
1. Linux Security Fundamentals
Linux server security can be divided into several layers:
             Linux Server Security
                      │
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
   User Access     File Access    Network Access
       ↓              ↓              ↓
   SSH / Sudo     Permissions     Firewall
       │              │              │
       └──────────────┼──────────────┘
                      ↓
               Process Security
                      ↓
                System Updates
                      ↓
                Security Audit


The main principle is least privilege:

Give users, applications, and services only the permissions they actually need.
2. User and Group Security
Check logged-in users:
who
w


List users:
cut -d: -f1 /etc/passwd


Find users with UID 0:
awk -F: '$3 == 0 {print $1}' /etc/passwd


Normally, only root should have UID 0.

Why?

Linux uses UID 0 to represent the superuser. Any additional account with UID 0 effectively has root-level privileges.

Check sudo access:
getent group sudo


On some distributions, the administrative group is wheel:
getent group wheel


Check a particular user:
id username


Security recommendation: Review privileged users regularly and remove unnecessary sudo access.
3. File Permission Security
Linux permissions:
-rwxr-xr--


They represent:
Owner | Group | Others
 rwx  |  r-x  |  r--


Numeric permissions:
Permission	Meaning
7	Read + Write + Execute
6	Read + Write
5	Read + Execute
4	Read only
0	No permission
Common security-sensitive permissions:
chmod 600 ~/.ssh/id_rsa
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys


Check permissions:
ls -la ~/.ssh


Check sensitive system files:
ls -l /etc/passwd
ls -l /etc/shadow
ls -l /etc/sudoers


Important:
- /etc/passwd is generally readable by users.
- /etc/shadow contains password hashes and must be restricted.
- /etc/sudoers controls sudo privileges.
Validate sudoers configuration:
sudo visudo -c


Never edit /etc/sudoers casually with a normal text editor. Use visudo.
4. SUID and SGID Security
These permissions deserve special attention.
SUID
SUID allows an executable to run with the file owner's effective privileges.

Find SUID files:
find / -type f -perm -4000 2>/dev/null


SGID
Find SGID files:
find / -type f -perm -2000 2>/dev/null


Why monitor them?

Unexpected SUID/SGID executables can create privilege-escalation risks.

Don't automatically remove them. Some legitimate system utilities require these permissions.

Security workflow:
Find
 ↓
Identify owner
 ↓
Check package/source
 ↓
Review necessity
 ↓
Remediate if unauthorized


5. SSH Hardening
SSH is one of the most important remote-access components.

Configuration:
sudo nano /etc/ssh/sshd_config


Important settings:
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
X11Forwarding no


These settings are examples, not universal defaults.

Before disabling password authentication, confirm that key-based authentication works in a separate session. Otherwise, you can lock yourself out.

Validate configuration:
sudo sshd -t


Reload SSH:
sudo systemctl reload ssh


On some distributions, the service name is sshd:
sudo systemctl reload sshd


Check status:
sudo systemctl status ssh


SSH Key Permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub


Private keys should never be publicly accessible.
6. Firewall Security
A firewall controls network traffic.

On Ubuntu, you may use UFW.

Check status:
sudo ufw status verbose


Allow SSH:
sudo ufw allow 22/tcp


Allow HTTP and HTTPS:
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp


Enable firewall:
sudo ufw enable


Deny an unused port:
sudo ufw deny 8080/tcp


Delete a rule:
sudo ufw delete allow 8080/tcp


View numbered rules:
sudo ufw status numbered


AWS / Azure Connection
Remember:
Cloud Security Group / NSG
             ↓
       Network filtering
             ↓
       Linux Firewall
             ↓
       Application Port


These are separate security layers.

For example, even if an AWS Security Group allows port 443, UFW can still block it.
7. Process and Service Security
Check processes running as root:
ps -eo user,pid,ppid,cmd | awk '$1 == "root"'


Check services:
systemctl --type=service --state=running


Find failed services:
systemctl --failed


Inspect a particular service:
systemctl status nginx


Why Should Applications Avoid Running as Root?
Consider:
Application
    ↓
Runs as root
    ↓
Application vulnerability
    ↓
Potential root-level system compromise


Better:
Application
    ↓
Runs as appuser
    ↓
Limited filesystem permissions
    ↓
Reduced impact of compromise


For systemd services, configure:
[Service]
User=appuser
Group=appuser


Other useful systemd hardening options include:
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true


These options can affect application behavior, so test them before production deployment.
8. System Updates and Security Patching
Security vulnerabilities are frequently fixed through package updates.

On Ubuntu/Debian:
sudo apt update


List available upgrades:
apt list --upgradable


Apply upgrades:
sudo apt upgrade


On RHEL-based distributions:
sudo dnf check-update
sudo dnf upgrade


Check the installed kernel:
uname -r


Check distribution information:
cat /etc/os-release


Production principle: Establish a patching schedule, test updates, maintain backups, and plan reboots when required.
9. Check Listening Ports
Unexpected exposed services are a security risk.

List listening TCP/UDP sockets:
sudo ss -tulnp


Example:
Netid  State   Local Address:Port
tcp    LISTEN  0.0.0.0:22
tcp    LISTEN  0.0.0.0:80
tcp    LISTEN  0.0.0.0:443


Investigate:
- Why is the port open?
- Which process owns it?
- Does the application need external access?
- Should access be restricted to localhost or a private network?
Find the process:
sudo ss -lntp


10. Check File Ownership
Find files owned by root in an application directory:
find /opt/myapp -user root -ls


Find world-writable files:
find /opt/myapp -type f -perm -0002 -ls


Find world-writable directories:
find /opt/myapp -type d -perm -0002 -ls


World-writable means any local user may be able to modify the file or directory, subject to other filesystem protections.

Don't blindly change permissions across an entire application directory. Review ownership and application requirements first.
11. Bash Security Best Practices
Your scripts also need security controls.
A. Always quote variables
Bad:
rm -rf $TARGET


Better:
rm -rf -- "$TARGET"


But quoting alone does not make deletion safe. Validate the target before deleting.
B. Validate input
if [[ ! -d "$TARGET" ]]; then
    echo "Invalid directory" >&2
    exit 1
fi


C. Avoid hardcoded credentials
Bad:
DB_PASSWORD="my-secret-password"


Better:
DB_PASSWORD="${DB_PASSWORD:?DB_PASSWORD is required}"


Use a proper secret manager or restricted secret file for production workloads.
D. Use restrictive permissions
umask 077


New files will generally be created with owner-only permissions unless the application changes them.
E. Avoid executing untrusted input
Dangerous:
eval "$USER_INPUT"


Never use eval to execute arbitrary user-provided data.
12. Build a Linux Security Audit Script
Now let's combine these concepts.

File: security-audit.sh

Location:
linux-learning/
└── day-20/
    └── security-audit.sh


#!/bin/bash

set -Eeuo pipefail

AUDIT_DIR="${AUDIT_DIR:-/tmp}"
REPORT_FILE="${REPORT_FILE:-$AUDIT_DIR/security-audit.log}"

umask 077

log() {
    local level="$1"
    local message="$2"

    printf '[%s] %s\n' "$level" "$message" | tee -a "$REPORT_FILE"
}

check_root_accounts() {
    local accounts

    accounts=$(awk -F: '$3 == 0 {print $1}' /etc/passwd)

    if [[ "$accounts" == "root" ]]; then
        log "OK" "Only root has UID 0"
    else
        log "WARNING" "Review accounts with UID 0: $accounts"
    fi
}

check_ssh_config() {
    local config="/etc/ssh/sshd_config"

    if [[ ! -f "$config" ]]; then
        log "WARNING" "SSH configuration not found"
        return
    fi

    if grep -Eiq '^[[:space:]]*PermitRootLogin[[:space:]]+no([[:space:]]|$)' "$config"; then
        log "OK" "PermitRootLogin is disabled in main config"
    else
        log "WARNING" "Review effective SSH root login setting"
    fi

    if sshd -t 2>/dev/null; then
        log "OK" "SSH configuration syntax is valid"
    else
        log "CRITICAL" "SSH configuration validation failed"
    fi
}

check_firewall() {
    if command -v ufw >/dev/null 2>&1; then
        if ufw status | grep -q "Status: active"; then
            log "OK" "UFW is active"
        else
            log "WARNING" "UFW is inactive"
        fi
    else
        log "INFO" "UFW not installed; inspect the active firewall"
    fi
}

check_world_writable() {
    local count

    count=$(find /etc -xdev -type f -perm -0002 2>/dev/null | wc -l)

    if (( count == 0 )); then
        log "OK" "No world-writable regular files found in /etc"
    else
        log "WARNING" "$count world-writable files found in /etc"
    fi
}

check_failed_services() {
    local failed

    failed=$(systemctl --failed --no-legend --plain 2>/dev/null | wc -l)

    if (( failed == 0 )); then
        log "OK" "No failed systemd services"
    else
        log "WARNING" "$failed failed systemd services found"
    fi
}

main() {
    mkdir -p "$AUDIT_DIR"

    : > "$REPORT_FILE"

    log "INFO" "Starting Linux security audit"

    check_root_accounts
    check_ssh_config
    check_firewall
    check_world_writable
    check_failed_services

    log "INFO" "Security audit completed"
    log "INFO" "Report: $REPORT_FILE"
}

main "$@"


Run:
chmod +x security-audit.sh
sudo ./security-audit.sh


View report:
sudo cat /tmp/security-audit.log


Important limitations: This is a basic audit, not a complete security scanner. The SSH check examines the main configuration file, not necessarily the effective configuration after included files and Match blocks. A production audit should inspect effective settings using sshd -T and verify the actual firewall implementation.
13. Linux Security Checklist
Use this when preparing a Linux server for production.
Security area	What to verify
Users	No unauthorized privileged accounts
Groups	Sudo access restricted
SSH	Key-based access and root login policy
Permissions	Sensitive files protected
SUID/SGID	No unauthorized executables
Firewall	Only required traffic allowed
Ports	No unnecessary exposed services
Processes	Applications avoid root
Services	Unnecessary services disabled
Updates	Security patches applied
Secrets	No credentials committed to Git
Logs	Authentication and system events reviewed
14. Connection to Docker, Kubernetes, AWS and Azure
These security concepts apply across your DevOps stack.
Linux

Users, groups, SSH, permissions, firewall

Docker
USER appuser


Non-root containers, read-only filesystems, capabilities.

Kubernetes
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false


Pod security, service accounts, RBAC.

AWS / Azure

IAM, Security Groups, NSGs, managed identities, secrets management.

The core principle is identical: least privilege and defense in depth.
15. Day 20 Practical Tasks
Create this project structure:
day-20/
├── security-audit.sh
├── user-audit.sh
├── permission-audit.sh
├── ssh-audit.sh
└── firewall-audit.sh


Task	Requirement
User audit	Find UID 0 accounts and sudo users
Permission audit	Find world-writable files
SSH audit	Validate SSH configuration
Firewall audit	Detect active firewall
Security audit	Combine all checks into one report
Advanced challenge: Add a --fix option to your audit tool, but only for explicitly approved, low-risk remediations. Default behavior must remain read-only. Never automatically change SSH, firewall, or privileged-user settings without confirmation and a recovery plan.
Day 20 — What You Should Master
- Linux security layers
- User and sudo access auditing
- File permissions and ownership
- SUID and SGID
- SSH hardening
- Firewall configuration
- Service and process security
- Package updates
- Listening-port audits
- Bash security practices
- Automated security audits
