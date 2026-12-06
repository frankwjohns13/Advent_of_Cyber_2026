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

<details>
<summary><strong>Day 2 - Password Hacked</strong></summary>

### Day 2 - Password Hacked

**Story**  
Unauthorised access was confirmed on **SleighTrack**, Wareville’s gift-tracking system. Multiple elf accounts were compromised because they used extremely weak passwords (e.g. `snowflake123`, `santa`, `wareville1`). McSkidy needs help understanding why these passwords failed and how to build stronger ones.

---

#### Learning Objectives
- Understand what makes a password weak or strong
- Build a strong password using best practices
- Understand password managers and multi-factor authentication (MFA)

---

#### What Makes a Password Weak?

Weak passwords are easy for an attacker to guess or crack. Common traits include:

| Password Example | Why It Is Weak |
|------------------|----------------|
| `123456` | Simple numeric pattern; most common password globally |
| `password` | Dictionary word |
| `sarah1990` | Name + birth year (social engineering data) |
| `qwerty` | Keyboard walk pattern |
| `iloveyou` | Common phrase |
| `Fluffy99` | Pet name + number |

---

#### Common Attack Methods

| Attack Type | How It Works | What It Exploits |
|-------------|--------------|------------------|
| **Brute Force** | Tries every possible character combination | Short passwords with limited character variety |
| **Dictionary Attack** | Tests lists of common words and leaked passwords | Dictionary words, common patterns |
| **Credential Stuffing** | Reuses stolen username/password pairs on other sites | Password reuse |

---

#### Building a Strong Password

A strong password is:
1. **Long**
2. **Unpredictable / random**
3. **Unique** (used only once)

**Improvement example:**
- Weak: `dragon`
- Longer: `dragoncastlefirewing`
- Unpredictable: `marble trumpet cactus railway`
- Final strong version: `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!`

**Most important factor:** Length

---

#### Password Managers

A password manager:
- Generates unique, random passwords for every account
- Stores them securely
- Requires you to remember only one **Master Password**

Examples: 1Password (cloud), KeePass (offline)

---

#### Multi-Factor Authentication (MFA)

MFA requires two or more factors:
- **Something you know** → password / PIN
- **Something you have** → phone, authenticator app, hardware key
- **Something you are** → fingerprint, face

Even if a password is stolen (e.g. via phishing), the attacker still needs the second factor.

---

#### Lab Flags (PassSec Game)

| Challenge | Flag |
|-----------|------|
| The Break-In | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| The Stalker's Notebook | `THM{Y0ur_P0st5_4r3_Clu35}` |
| The Spare Key | `THM{MFA_St0ps_Br34ch3s}` |

---

**End of Day 2**

</details>


<details>
<summary><strong>Day 3 - Gone Phishing</strong></summary>

### Day 3 - Gone Phishing

**Story**  
McSkidy wakes up to find Wareville completely empty. Every resident received (and believed) an email offering a fully paid December off. The email was a phishing attack. McSkidy was the only one who didn’t fall for it.

---

#### Learning Objectives
- Understand what phishing is and why it works
- Recognize the psychological levers used in phishing
- Identify common red flags in suspicious emails
- Practice analyzing real phishing emails

---

#### What is Phishing?

Phishing is a form of **social engineering**.  
It does not break into systems — it tricks **people** into taking an action (clicking a link, entering credentials, approving a payment, etc.).

---

#### Why Phishing Works (Psychological Levers)

| Lever | How It Is Used |
|-------|----------------|
| **Authority** | Appears to come from your employer or a trusted organization |
| **Tempting Offer** | Promises something desirable (e.g. free holiday) |
| **Urgency** | Creates time pressure so you act without thinking |

Modern phishing is often highly personalized thanks to AI, making it harder to spot by scale or poor grammar.

---

#### Red Flags Checklist

1. **Display Name vs Real Address**  
   Always expand the sender to see the actual email address.

2. **Lookalike Domains**  
   Examples: `wareviIle.thm` (capital i instead of L), `wareville-hr.thm`, missing letters, etc.

3. **Masked Links**  
   The text of the link may not match the real destination.

4. **Urgency / Pressure**  
   “Act now or lose this offer.”

5. **Generic Greetings**  
   “Dear Customer” instead of your actual name.

**Note:** Perfect grammar no longer means an email is safe (AI can write clean messages).

---

#### How to Check a Link Safely

- **Desktop:** Hover over the link and look at the real URL in the bottom of the browser.
- **Mobile:** Long-press the link to preview the destination.
- When in doubt, confirm the request through a **second channel** (call a known-good number, message a colleague directly, etc.).

---

#### Lab Flag

| Question | Answer |
|----------|--------|
| Flag from the Wareville inbox | `THM{wareville_mcskidy_last_line_of_defense}` |

---

**Key Takeaway**  
Always verify:
1. The source (real sender address)
2. The destination (real link)
3. The request (does this make sense?)

If anything fails the check → don’t click, report it, and confirm through a trusted second channel.

---

**End of Day 3**

</details>


<details>
<summary><strong>Day 4 - /home Alone</strong></summary>

### Day 4 - /home Alone

**Story**  
McSkidy is inventorying the Wareville Data Centre and discovers an old forgotten test machine that has been running unattended for over a year. She logs in and investigates.

---

#### Learning Objectives
- Navigate a Linux file system
- Read file contents from the terminal
- Check basic system information
- Investigate a running service

---

#### Essential Linux Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `pwd` | Print working directory | `pwd` |
| `ls` | List directory contents | `ls -la` |
| `cd` | Change directory | `cd /var/www` |
| `cat` | Display file contents | `cat notes.txt` |
| `whoami` | Show current user | `whoami` |
| `hostname` | Show machine name | `hostname` |
| `uptime -p` | Show how long the system has been running | `uptime -p` |
| `lsb_release -a` | Show Linux distribution info | `lsb_release -a` |
| `free -h` | Show memory usage (human-readable) | `free -h` |
| `df -h` | Show disk usage (human-readable) | `df -h` |
| `systemctl status` | Show overall system status | `systemctl status` |
| `systemctl status <service>` | Check a specific service | `systemctl status apache2` |

**Useful flags:**
- `-l` → long/detailed listing
- `-a` → show hidden files
- `-h` → human-readable sizes
- `-p` → pretty format (for uptime)

---

#### Key Findings from the Lab

- User: `mcskidy`
- Hostname: `ECTO1-WEB`
- Uptime: Over 397 days
- OS: Ubuntu 24.04.4 LTS
- Running service: **Apache2** (web server)
- Interesting directory: `/var/www/ecto1`
- Notable files:
  - `notes.txt` (old project notes)
  - `call-ecto1.sh` (script containing the secret)
  - `quotes.txt` (Star Wars quotes)
  - `index.html`

---

#### Flag

| Question | Answer |
|----------|--------|
| Secret revealed in the script file | `THM{m3rry_chr1stm4s_mcsk1dy}` |

---

**End of Day 4**

</details>


<details>
<summary><strong>Day 5 - Open House</strong></summary>

### Day 5 - Open House

**Story**  
The phishing emails that emptied Wareville were highly personalized. McSkidy realizes the attackers didn’t need to break into anything — the town simply published the information themselves. She investigates using Open Source Intelligence (OSINT).

---

#### Learning Objectives
- Understand what OSINT is and why attackers start there
- Find pages a website did not intend you to visit
- Read hidden details stored inside a file (metadata)
- Follow a username to the person behind it

---

#### What is OSINT?

**OSINT (Open Source Intelligence)** is information that is publicly available and free for anyone to access.  

Examples:
- Staff pages
- Public social media profiles
- Documents published online
- `robots.txt` files

No hacking or unauthorized access is required.

---

#### Key Techniques Used

**1. Staff / Team Pages**
- Often list names, job titles, and email formats
- Extremely useful for crafting targeted phishing emails

**2. robots.txt**
- A public file that tells search engines which pages not to index
- Does **not** actually block access
- Common place to find unlinked / “hidden” directories

**3. File Metadata**
- Documents (especially PDFs) often contain hidden information such as:
  - Author / username
  - Creation date
  - Software used
- Tool used: `exiftool`

**Example command:**
```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```
**4. Username Reuse**
- People often reuse the same username across multiple sites
- Finding one username can lead to social media profiles, bios, and more personal information

---

#### Lab Answers

| Question                                           | Answer          |
| -------------------------------------------------- | --------------- |
| File that tells search engines which pages to skip | robots.txt      |
| Username stored in the report’s metadata           | jfrostwood      |
| Staff member that username belongs to              | Jamie Frostwood |

---

#### Key TakeawayMost of the information used in the phishing campaign was publicly available.

The best defense against this type of OSINT gathering is being careful about what is published online and stripping metadata from files before sharing them.

---

**End of Day 5**

