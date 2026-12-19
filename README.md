# Help-Desk-Ticketing-System

A self-hosted help desk built with Zammad, populated with realistic end-user tickets and worked through the way an IT support team would: categorise, prioritise against SLA targets, assign, troubleshoot with internal notes, reply to the user, tag the root cause, and close, One ticket was also escalated as a security incident.

---

## 1. Environment

| Component | Detail |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Server | Ubuntu Server VM, hostname `zammad01` (2 vCPU, 4GB RAM, 30GB disk, NAT network) |
| Container runtime | Docker Engine with Docker Compose |
| Help desk platform | Zammad 7.3.1 (official `zammad-docker-compose` project) |
| Supporting services | PostgreSQL 17, Elasticsearch 9, Redis 8, Memcached |
| Access | Web interface on port 8080 |
| Organisation | Belta University (fictional) |

## 2. Setup summary

1. Built the `zammad01` Ubuntu Server VM and installed OpenSSH so commands could be pasted over SSH.
2. Extended the root logical volume to use the whole 30GB disk (the installer had only allocated about 17GB).
3. Installed Docker and added the user to the `docker` group.
4. Set `vm.max_map_count=262144`, which Elasticsearch needs, and made it persistent across reboots.
5. Cloned the official Zammad compose repository and started the stack with `docker compose up -d`.
6. Completed the setup wizard and created the administrator account and organisation.

## 3. Queue configuration

**Groups (queues):** Hardware, Software, Network, Account-Access, Printer
![groups created on zammad](images/groups.png)

**SLA tiers**

| SLA | Priority | First response | Solution |
|---|---|---|---|
| Urgent | 3 high | 2 hours | 8 hours |
| Normal | 2 normal | 24 hours | 72 hours |
| Low | 1 low | 48 hours | 120 hours |

![SLAs Tier](images/SLA-Tiers.png)

**Team :**

| Role | Responsibility |
|---|---|
| Tier 1 agent | Password resets, lockouts, printers, software requests, basic connectivity |
| Tier 2 agent | VPN and network faults, hardware, offboarding, security reports |
| Admin | Configuration and anything left over |

![Agents(Tier 1 & 2)](images/agents.png)

**Customers:** six end users across Sales, HR and Finance, in the Belta University organisation.
![belta university staff](images/beltauniversitystaff.png)

## 4. How tickets were handled

For each ticket:

1. **Triage:** checked group and priority, assigned an owner, moved the state from `new` to `open`.
2. **Internal note:** recorded the troubleshooting steps and the commands used. 
3. **Customer reply:** a short plain-language concise explanation of what was done
4. **Root-cause tag:** a tag on every ticket (for example `root-cause:stale-saved-password`) so categories can be counted later.
5. **Close:** state set to `closed` with the resolution summarised.

Customers can create and reply to tickets, but only agents can set the group, priority and owner or write internal notes. I checked this by switching to a customer account.

## 5. Queue metrics

**Tickets logged:** 18
**Resolved and closed:** 7
**Still open:** 11 (left open on purpose, so the queue looks like a real working day)

![ticket alerts](images/ticketalert.png)
![ticket alerts](images/ticketalert2.png)

**Most common category among the tickets I resolved:** Account-Access (4 of 7), which matches what real help desks report: access and password problems are the largest single share of requests.

## 6. Resolved tickets

| Ticket # | Title | Group | Root cause |
|---|---|---|---|
| 61003 | Account locked out after password change | Account-Access | Stale saved password on another device |
| 61005 | Account locked out after password change | Account-Access | Stale saved password on another device |
| 61006 | Outlook won't send emails | Software | Stuck large attachment in the Outbox |
| 61008 | Printer on 3rd floor offline | Hardware | Printer IP changed after a DHCP renewal |
| 61012 | Password reset request | Account-Access | Forgotten password, identity verified first |
| 61013 | Employee leaving Friday: disable access | Account-Access | Offboarding request, followed the offboarding checklist |
| 61018 | Suspicious email asking for my password | Account-Access | Phishing credential harvest, **escalated** |

### Security escalation: ticket 61018

A user reported clicking a link in a fake "your mailbox is full" email. I treated it as a possible credential compromise, not a normal ticket, i told the user to stop interacting with the email, reset the password, kept the email headers as evidence, and escalated it to the security team with the details. 

![escalated alert](images/escalatedalert.png)

## 7. Evidence

Screenshots are in the [images folder](images/).

| What it shows | Screenshot |
|---|---|
| Zammad containers running (`docker compose ps`) | ![Zammad containers running](images/compose-ps.png) |
| Setup wizard / dashboard | ![Zammad dashboard](images/dashboard.png) |
| All assigned tickets | ![Assigned tickets](images/assigned.png) |
| Resolved ticket: account lockout | ![Account lockout ticket](images/lockout-ticket.png) |
| Escalated ticket: phishing report | ![Phishing escalation](images/phishing-ticket.png) |



## 9. Limits and what I did not do

- **11 of the 18 tickets are still open.** The queue shows what is resolved, what is in progress and what is waiting.
- **Tickets are simulated scenarios.** Where I could test a fix (for example account lockouts in my Active Directory lab), I used my lab results. The other tickets are scenarios with the troubleshooting steps I would use on a real machine.
- **Email channels were not configured.** There is no mail server in the lab, so tickets were created in the web interface and notifications are not delivered.
- **No automation yet.** No triggers, macros or auto-assignment rules.
