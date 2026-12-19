# Operating Systems Security: Endpoint Security & Linux File Permission Management

## Introduction

As part of my learning journey in Cybersecurity, I worked on a practical Operating Systems Security exercise focused on understanding how operating systems manage users, permissions, services, and security configurations.

This practical exercise exposed me to important security concepts in both Windows and Linux environments. I explored how to inspect file permissions, identify running services, understand endpoint security, and investigate access control issues.

One of the major practical exercises involved a simulated financial organization called **Nova Finance**, where I investigated a file permission misconfiguration that could expose sensitive payroll information to unauthorized users.

In this project, I documented the commands I used, what I observed, the security issue I identified, and how I applied a remediation.

## Project Objectives

The main objectives of this exercise were to:

- Understand how operating systems manage users and groups.
- Learn how file permissions determine access to system resources.
- Inspect Windows Access Control Lists (ACLs).
- Identify running services in Windows.
- Understand patch management and secure system configuration.
- Explore Windows Event Viewer and Endpoint Detection and Response (EDR).
- Practice navigating directories and switching user accounts in Linux.
- Identify excessive file permissions.
- Apply appropriate Linux file permission settings using `chmod`.
- Verify security changes after remediation.

## Tools and Technologies Used

- **Kali Linux:** Linux practical exercises and file permission management.
- **Windows:** Operating system security concepts and configuration.
- **Windows PowerShell:** Inspecting file permissions and running services.
- **Windows Event Viewer:** Understanding system and security logs.
- **Linux Terminal:** Navigating directories and managing file permissions.
- **Linux Commands:** `pwd`, `ls`, `cd`, `sudo`, `chmod`, `whoami`.
- **PowerShell Commands:** `Get-Acl`, `Get-Service`.

---

## 1. Understanding Operating Systems Security

An operating system (OS) is software that manages computer hardware and provides an environment for other applications to run.

Examples include Windows, macOS, Linux, Android, and iOS.

During this exercise, I learned that securing an operating system involves understanding who can access the system, what resources they can access, and what actions they are permitted to perform.

### Users and Groups

- **Users:** Individual accounts that can access a computer or system.
- **Groups:** Collections of users who share common permissions.
- **Access:** Determines who can view files, modify information, execute applications, or manage system settings.

An important security consideration is reviewing enabled accounts, identifying users with administrative privileges, and ensuring that every privilege has a legitimate purpose.

## 2. Understanding File Permissions

File permissions determine what users can do with files and directories.

The three basic Linux permissions are:

| Permission | Meaning |
|---|---|
| `r` | Read: Allows a user to view a file. |
| `w` | Write: Allows a user to modify a file. |
| `x` | Execute: Allows a user to execute a file or access a directory. |

I also learned about the importance of applying permissions according to users' responsibilities rather than granting unnecessary access.

## 3. Windows Security: Access Control Lists (ACLs)

Windows uses Access Control Lists to determine which users and groups can access files and directories.

I explored the PowerShell `Get-Acl` command, which retrieves the Access Control List associated with a specified file or directory.

**Command used:**

```powershell
Get-Acl "C:\Users\Public"
```

This command helps inspect the access control information associated with the specified location.

Understanding ACLs is important because improperly assigned permissions can allow users to access resources they do not need for their responsibilities.

## 4. Windows Security: Inspecting Running Services

Windows services are background programs responsible for performing different system and application functions.

I learned that unnecessary, misconfigured, or vulnerable services can increase a system's attack surface.

To inspect services in Windows, I used:

```powershell
Get-Service
```

To display only running services, I used:

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

This command filters the service list and displays services whose status is Running.

Reviewing running services is an important part of system security because administrators should understand which services are active and whether they are necessary.

## 5. Patching and Secure Configuration

I also learned about patch management and secure system configuration.

### Patching

Patching is the process of updating operating systems and applications to fix security vulnerabilities, correct bugs, and improve performance.

The general patch management process involves:

1. Identifying vulnerabilities.
2. Obtaining the appropriate patch.
3. Applying the patch.
4. Testing the system.
5. Verifying that the update was successfully applied.

### Secure Configuration

Secure configuration involves setting up systems in a way that reduces security risks and prevents unauthorized access.

Some important practices include:

- Using strong authentication.
- Enabling firewalls.
- Keeping systems updated.
- Reviewing unnecessary services.
- Restricting administrative privileges.
- Enabling security logging.
- Protecting endpoints.

## 6. Windows Event Viewer and EDR

I explored how Windows Event Viewer can be used to inspect system and security logs.

To open Event Viewer:

1. Press `Win + R`.
2. Enter `eventvwr.msc`.
3. Press Enter.

I also learned about Endpoint Detection and Response (EDR).

EDR solutions help security teams monitor endpoint activities, detect suspicious behavior, and investigate security incidents.

### Example of an EDR Activity Chain

A seemingly normal action can lead to suspicious activity:

1. A user opens a document.
2. Microsoft Word launches PowerShell.
3. PowerShell downloads a file.
4. The downloaded file executes.
5. EDR records the activity.

This helped me understand why security monitoring should focus on the relationship between activities rather than looking at individual events in isolation.

---

# 7. Practical Lab: Nova Finance Linux File Permission Audit

## Scenario

One of the most interesting parts of this exercise was the Nova Finance practical lab.

I was given two files:

- `Setup_Nova_Finance_Lab.sh`
- `Teardown_Nova_Finance_Lab.sh`

The purpose of the exercise was to investigate file permissions within the simulated organization and determine whether employees could access files outside their authorized responsibilities.

The investigation focused on identifying files that could be read, modified, or executed by users who were not supposed to have such access.

### Step 1: Setting Up the Lab Environment

I started by navigating through the Linux environment and locating the supplied lab files.

Commands used:

```bash
pwd
ls
cd Desktop
ls
ls -a
cd Nova
ls
```

I then initialized the Nova Finance environment:

```bash
sudo bash Setup_Nova_Finance_Lab.sh
```

The lab directory was:

```bash
/opt/nova_finance
```

### Step 2: Attempting Directory Access

I attempted to access the finance directory:

```bash
cd /opt/nova_finance/finance
```

The access attempt was denied because the current account did not have the required permissions.

This demonstrated how Linux permissions can restrict access to directories and their contents.

### Step 3: Switching to an Authorized User

I switched to the authorized finance user, `dmorales`, using:

```bash
sudo su -s /bin/bash dmorales
```

I then navigated through the finance and payroll directories:

```bash
ls
cd finance
ls
cd payroll
ls
```

This allowed me to inspect the payroll directory using the authorized account.

### Step 4: Investigating the Payroll File Permissions

I used the `ls -l` command to inspect the permissions of the sensitive payroll file.

```bash
ls -l /opt/nova_finance/finance/payroll/2026_salaries.csv
```

The expected permission output was:

```text
-rw-r--r--
```

### Understanding the Permission Output

The permission string was:

`-rw-r--r--`

I broke it down as follows:

| Category | Permission | Meaning |
|---|---|---|
| Owner (root) | `rw-` | Read and write |
| Group (finance) | `r--` | Read only |
| Others | `r--` | Read only |

### Security Finding

I identified a potential security issue with the payroll file.

Although the owner and finance group had their intended permissions, the Others category also had read access.

This meant that users outside the intended owner and finance group could potentially read the sensitive payroll information, provided they could also traverse the parent directories.

For example, an unauthorized user such as Amara could potentially access the salary information.

This was an example of excessive file permissions and a potential confidentiality risk.

## 8. Calculating the Required Linux Permissions

After identifying the issue, I needed to determine the appropriate permissions for the payroll file.

The required configuration was:

- Owner: Read and write.
- Group: Read only.
- Others: No access.

Linux uses numerical values to represent permissions:

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

### Permission Calculation

| Category | Permission | Calculation | Octal Value |
|---|---|---|---:|
| Owner | `rw-` | 4 + 2 | 6 |
| Group | `r--` | 4 | 4 |
| Others | `---` | 0 | 0 |

The final permission value was:

```text
640
```

This means:

- `6` = Owner can read and write.
- `4` = Group can read only.
- `0` = Others have no permissions.

## 9. Remediating the File Permission Issue

After calculating the required permissions, I proceeded to correct the misconfiguration.

The command used was:

```bash
sudo chmod 640 /opt/nova_finance/finance/payroll/2026_salaries.csv
```

The `chmod` command modifies file permissions, while `sudo` allows an authorized administrator to execute the command with elevated privileges.

### Understanding the Administrative Privilege Issue

During the exercise, I learned that attempting to execute the remediation command as `dmorales` would fail because this standard finance account did not have sudo privileges.

This happened because I had previously switched from my original administrator account using:

```bash
sudo su -s /bin/bash dmorales
```

To resolve this, I opened a separate terminal session with administrative privileges and executed the remediation command there.

This reinforced the importance of understanding user privileges and the difference between standard and administrative accounts.

## 10. Verifying the Remediation

After applying the permission change, I used the `ls -l` command again to verify the result.

```bash
ls -l /opt/nova_finance/finance/payroll/2026_salaries.csv
```

The expected updated permission was:

```text
-rw-r-----
```

The new permission configuration meant:

| Category | Permission | Access |
|---|---|---|
| Owner (root) | `rw-` | Read and write |
| Group (finance) | `r--` | Read only |
| Others | `---` | No access |

### Remediation Outcome

The permission change removed read access for users outside the file's owner and group.

This helped reduce the risk of unauthorized access to sensitive payroll information.

It is also important to ensure that group membership and directory permissions are properly managed, since file permissions alone do not guarantee complete protection.

---

# 11. Additional Linux Permission Management Commands

I also explored other ways of modifying Linux permissions using `chmod`.

### Granting Full Permissions

```bash
chmod 777 filename
```

This grants read, write, and execute permissions to the owner, group, and others.

Although useful for understanding permission structures, granting `777` to sensitive files is generally insecure and should be avoided.

### Adding Permissions to the Owner

```bash
chmod u+rwx filename
```

This adds read, write, and execute permissions to the file owner.

### Understanding Symbolic Permission Targets

| Symbol | Meaning |
|---|---|
| `u` | User/Owner |
| `g` | Group |
| `o` | Others |
| `a` | All users |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

These commands provide another way of managing access without always using numerical permission values.

---

# 12. Project Screenshots and Practical Evidence

The following screenshots document my practical exercises and the commands I used throughout this project.

### Screenshot 1: Linux Lab Environment and Setup

![Linux Lab Setup](screenshots/01-linux-lab-setup.png)

This screenshot shows my Linux environment, navigation through the lab directories, and the setup of the Nova Finance practical environment.

### Screenshot 2: User Access and Payroll Directory

![User Access](screenshots/02-user-access-and-payroll.png)

Here, I demonstrated switching to the authorized finance user and navigating through the finance and payroll directories.

### Screenshot 3: Initial File Permission Audit

![Initial Permissions](screenshots/03-initial-file-permissions.png)

This screenshot captures my inspection of the payroll file permissions using `ls -l`. The original permission exposed the file to read access by Others.

### Screenshot 4: Permission Calculation

![Permission Calculation](screenshots/04-permission-calculation.png)

This screenshot documents how I calculated the required permission value of `640` based on the access requirements for the owner, group, and others.

### Screenshot 5: Applying Permission Remediation

![Chmod Remediation](screenshots/05-chmod-remediation.png)

Here, I applied the `chmod 640` command using administrative privileges to correct the excessive permissions.

### Screenshot 6: Verifying Updated Permissions

![Permission Verification](screenshots/06-permission-verification.png)

This screenshot shows the verification process after remediation. The expected permission changed from `-rw-r--r--` to `-rw-r-----`.

### Screenshot 7: Windows Running Services Inspection

![Windows Services](screenshots/07-windows-service-inspection.png)

This screenshot demonstrates my use of PowerShell to inspect running Windows services and understand their relevance to endpoint security.

### Screenshot 8: Windows Access Control List Inspection

![Windows ACL](screenshots/08-windows-acl-inspection.png)

Here, I used PowerShell's `Get-Acl` command to inspect the Access Control List of a Windows directory.

---

# 13. Key Lessons and Takeaways

This practical exercise helped me understand that operating system security involves more than installing antivirus software or setting passwords.

I learned the importance of:

- Understanding users, groups, and their assigned privileges.
- Applying the Principle of Least Privilege.
- Inspecting Windows Access Control Lists.
- Reviewing running services to understand the system's attack surface.
- Understanding patch management and secure configuration.
- Exploring Windows security logs and EDR activity monitoring.
- Auditing Linux file and directory permissions.
- Understanding numerical and symbolic Linux permissions.
- Identifying excessive permissions on sensitive files.
- Applying appropriate permission settings using `chmod`.
- Verifying security changes after remediation.

## Conclusion

This exercise gave me a better understanding of how operating systems manage access to resources and how improper configurations can introduce security risks.

The Nova Finance scenario was particularly valuable because it allowed me to identify a real security concern within a simulated environment, investigate the cause, calculate the appropriate permission settings, and apply a remediation.

One important lesson I took away from this exercise is that **users should only have access to the resources they need to perform their responsibilities.**

Security is not only about preventing external attacks; it is also about properly managing access, monitoring system activities, and maintaining secure configurations.

I am continuing to build my practical knowledge in Cybersecurity, and this project is another step in developing my understanding of operating system security and access control.

---

**Project:** Operating Systems Security Lab  
**Focus Areas:** Endpoint Security | Linux File Permissions | Windows ACLs | Access Control | Security Remediation  
**Practical Environment:** Kali Linux and Windows

