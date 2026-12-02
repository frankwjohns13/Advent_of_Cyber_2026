# Advent of Cyber 2026
TryHackMe Advent of Cyber 2026 Event


<details>
<summary><strong>Warmup - Snow Trail</strong></summary>

### Warmup - Snow Trail

**Event Overview**  
Advent of Cyber 2026  
Everyone in Wareville received a fully paid December off and took it. Now the town is empty, IT is offline, and someone is inside the network. You’re the only one left.

**Mission:** Save Wareville, one challenge at a time (1–24 December).

---

#### Case Briefing

Wareville is deserted. Something drew everyone away overnight, and by morning a breach had hit the TBFC offices.  

Your digital assistant is sending evidence one piece at a time. There are **five clues** hidden in the evidence that need to be recovered and added to the case file.

---

#### Objective

Read each task carefully, choose the correct device to process the evidence, and collect all five clues.

---

#### Tasks & Devices

| Task | Description                  | Device              |
|------|------------------------------|---------------------|
| 0    | Get a cup of hot cocoa       | —                   |
| 1    | Repair 4K footage            | Workstation         |
| 2    | Search the network log       | Server room         |
| 3    | Recover browser profile      | Laptop              |
| 4    | Restore evidence image       | Desktop             |
| 5    | Scan QR code                 | Phone               |
| 6    | Disconnect IoT devices         | Printer<br>Smart Music Player<br>Thermostat |

---

**Notes**  
This was an interactive room that used WASD movement controls to navigate the environment and interact with devices.

---

**End of Warmup - Snow Trail**

</details>

<details>
<summary><strong>Day 1 - Who’s Home?</strong></summary>

### Day 1 - Who’s Home?

**Story**  
McSkidy has regained access to her SOC, but Wareville is empty. She’s detecting activity that suggests she’s not alone. The task is to investigate user accounts on the Wareville Workstation (running ElfOS, which behaves like Windows).

---

#### Learning Objectives
- Understand what an operating system does and why it tracks user accounts
- Differentiate between standard users and administrators
- Use Local Users and Groups and Event Viewer
- Identify and disable a suspicious account

---

#### Key Concepts

**Operating System**  
The software that sits between the user and the hardware. It manages user accounts, controls access, and keeps a list of who is allowed to use the machine.

**User Accounts**
- Made of a username + password
- Each account has its own files and settings
- Accounts remain even after people leave

**Account Types**
| Type | Privileges |
|------|----------|
| **Standard User** | Can use apps and manage their own files |
| **Administrator** | Full control (install software, change settings, manage other accounts) |

Membership in the **Administrators** group grants full control.

**Built-in Accounts**
- `Administrator` – for setup/recovery
- `Guest` – for temporary access  
Both are usually disabled. Activity on either is suspicious.

---

#### Useful Tools

**Local Users and Groups**
- Lists all accounts
- Shows group membership
- Allows disabling accounts (without deleting them)

**Event Viewer**
Important Security Event IDs:
| Event ID | Meaning |
|----------|---------|
| **4720** | A user account was created |
| **4624** | Successful login |

**Extra (Good to Know, Not Part of the Room)**  
| Event ID | Meaning |
|----------|---------|
| **4625** | Failed login attempt |

---

#### Investigation Steps (Lab)

1. **List all accounts** → Local Users and Groups → Users  
2. **Check Administrators group** → Groups → Administrators  
3. **Find newly created accounts** → Event Viewer → Filter for Event ID **4720**  
4. **Check recent logins** → Filter for Event ID **4624** (focus on activity after 18:00 on 30 Nov)  
5. **Cross-check alibis** using the Notice Board and Mail  
6. **Disable the suspicious account**

---

#### Answers from the Lab

| Question | Answer |
|----------|--------|
| What tells hardware what to do? | Operating System |
| Which group gives full control? | Administrators |
| Which tool records events? | Event Viewer |
| Event ID for successful login? | 4624 |
| Employee of the Month | Vihari |
| New intern | Buzz |
| Suspicious account (disabled) | betti_user |
| Flag | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

---

**End of Day 1**

</details>





