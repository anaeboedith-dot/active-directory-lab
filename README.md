# Active Directory Lab: Build, Attack, Defend

A self-built Windows domain environment, designed and secured from the ground up, used to practice both offensive and defensive security on a realistic target. I stood up a small company on Active Directory, locked it down the way a real organization should be, and I use it to run attacks from a Kali machine and detect them from the administrator side.

Everything runs on an isolated, host-only virtual network with fictional data. No real systems, accounts, or networks are involved.

![Lab architecture](architecture.png)

## The company

The lab models Meridian Trading Group, a small trading and distribution company: one server, two staff workstations, ten employees across five departments, plus an attacker machine and a vulnerable target for practice.

| Machine | Role | Operating system | IP address |
|---|---|---|---|
| DC01 | Domain Controller, DNS, file shares | Windows Server 2022 | 192.168.88.10 |
| WS01 | Staff workstation (Finance, HR) | Windows 11 | 192.168.88.21 |
| WS02 | Staff workstation (Sales, Operations) | Windows 11 | 192.168.88.22 |
| KALI | Attacker | Kali Linux | 192.168.88.129 |
| META | Vulnerable practice target | Metasploitable 2 | 192.168.88.146 |

Active Directory domain: lab.local

## What I built

- A domain controller running Active Directory and DNS on Windows Server 2022
- An organizational unit structure that separates the company by department
- Ten user accounts across Finance, HR, Sales, Operations, and IT
- Seven security groups for role based access, plus a separate administrator account kept apart from daily use
- Department file shares secured with layered share and NTFS permissions
- Two workstations joined to the domain, with staff signing in as domain accounts
- Group Policy managed centrally from the domain controller, including a login banner pushed to every machine
- Verified network segmentation, confirming one department cannot reach another's files

## Proof it works

Each department can reach only its own files. Logged in as a Finance user, I can open the Finance share and its files. The same user is refused the HR share outright.

![Finance user denied access to the HR share](access-denied.png)

The login banner is enforced across the domain through Group Policy, so every machine shows it before sign in.

![Domain-wide login banner](banner.png)

## Design decisions and technical details handled

A domain only behaves correctly when the details are right. This build accounts for several that are easy to miss:

- Domain membership requires a Pro, Enterprise, or Server edition. Home and certain editions cannot join, so domain-capable editions were used on every machine.
- Computer accounts must sit inside the organizational unit a policy is linked to, or computer-level Group Policy never reaches them. The workstations were placed in the company structure so policy applies.
- Share permissions and NTFS permissions are two separate layers, and the most restrictive wins. Both were set so access holds whether a file is reached over the network or locally.
- Administrative work uses a dedicated admin account, separate from the daily account, so an everyday login never carries domain-wide power.
- Workstation DNS points to the domain controller, which is what allows a machine to find and join the domain.
- Active Directory enforces password complexity and rejects passwords containing the user's own name, which was accounted for across all accounts.

## Repository structure

- `01-lab-setup` the virtual machines and the domain controller
- `02-active-directory` the organizational units, users, and groups
- `03-file-shares` the department shares and their permissions
- `04-domain-join` the workstations joined to the domain
- `05-group-policy` central policy and the login banner
- `06-validation` proof the access controls hold
- `07-attack-and-defense` offensive and defensive writeups

## Skills demonstrated

Active Directory administration, DNS, Windows Server 2022, role based access control, file share and NTFS permissions, Group Policy, client administration, network segmentation, and safe isolated lab design. The attack and defense chapters add reconnaissance, exploitation, post exploitation, log analysis, and detection.

## What comes next

The build is the first chapter. The attack and defense folder grows as the project continues: offensive writeups covering reconnaissance, breaking into a workstation, and retrieving target data, then defensive writeups showing the same attacks from the server logs and how a defender catches them.

## About

Built by Edith Chinonye Anaebo as part of a focused move into defensive security and SOC analysis.

LinkedIn: linkedin.com/in/edith-anaebo
