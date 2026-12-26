markdown
# 🐧 Day 2: Linux Navigation & File Inspection

**Date:** December 26, 2026  
**Environment:** Ubuntu 26.04.1 LTS Server (`kochsoc`) & OverTheWire Bandit (Levels 0–4)  
**Objective:** Master essential command-line navigation, uncover hidden files, handle special characters in filenames, and identify true file types without a graphical interface.

---

## 🛠️ Core Commands Covered

### 1. `pwd` — Print Working Directory
* **What it does:** Displays the full, absolute path of the folder you are currently standing in from the root (`/`) directory down.
* **Why it matters in a SOC:** When investigating a live server or incident, verifying your exact location prevents you from inspecting the wrong directory or running commands in unintended paths.
* **Example:**
  ```bash
  pwd
Output & Explanation:
text
/home/kakashka
Confirmed I was inside my user's home directory before inspecting local configuration files and directories.

2. ls — List Directory Contents

• What it does: Lists the files and subdirectories inside your current folder. Combining flags makes it much more powerful:
	• -l (long format): Shows file permissions, owner, group, byte size, and last modified timestamp.
	• -a (all): Reveals hidden files and folders whose names begin with a dot (.).
• Why it matters in a SOC: Attackers frequently hide backdoors, persistence scripts, or stolen data inside hidden dot-files or directories. Running ls -la ensures nothing stays invisible.
• Example:bash
ls -la
Output & Explanation:text
drwxr-xr-x 2 bandit3 bandit3 4096 ... .
drwxr-xr-x 3 root    root    4096 ... ..
-rw-r----- 1 bandit4 bandit3   33 ... ...Hiding-From-You
In OverTheWire Bandit Level 3, running standard ls showed an empty directory, whereas ls -la immediately uncovered the hidden ...Hiding-From-You file.

3. cd — Change Directory

• What it does: Moves your terminal session from one directory to another:
	• cd folder_name — Moves into a subdirectory.
	• cd .. — Moves up one level to the parent directory.
	• cd ~ — Jumps straight back to your user's home directory.
• Why it matters in a SOC: Security analysts rely on cd to navigate system log folders (such as /var/log), application directories, and compromised user home folders over SSH.
• Example:bash
cd inhere
Explanation:
Moved from /home/bandit3 into /home/bandit3/inhere to locate and inspect the target file stored inside.

4. cat — Concatenate & Display File Contents

• What it does: Reads one or more files and prints their entire text content directly into the terminal screen.
• Why it matters in a SOC: Used constantly to quickly read short log files, configuration files, bash histories, and suspicious scripts during triage.
• Examples (Including Special Filenames):bash
# Reading a standard file
cat readme


Reading a file named "-" (dash) so Linux doesn't mistake it for a command flag

cat ./-

Reading a filename containing both leading dashes and spaces

cat "./--spaces in this filename--"
**Explanation:**
*Using `./` tells Linux to look inside the current directory explicitly, while wrapping the name in double quotes (`" "`) prevents the shell from splitting spaces into separate arguments.*

---

### 5. `file` — Determine True File Type
* **What it does:** Inspects a file's internal header (magic bytes) to identify its actual format (e.g., ASCII text, ELF executable, gzip compressed data), completely ignoring its filename or extension.
* **Why it matters in a SOC:** Malware authors routinely disguise malicious binaries or scripts as harmless `.txt`, `.jpg`, or `.pdf` files. Running `file` reveals what a file truly is before you open or execute it.
* **Example:**
  ```bash
  file ./*
Use code with caution.
Output & Explanation:
text
./readme: ASCII text
Use code with caution.
Using ./* checks every item in the current folder at once, confirming which files contain safe, human-readable ASCII text versus raw binary data.

🏆 Practical Lab Milestone Completed

• Connected remotely via OpenSSH from Windows PowerShell to the OverTheWire Bandit wargame (port 2220).
• Applied ls -la, cd, pwd, cat, and ./ path referencing to progress from bandit0 through bandit4.
• Connected remotely via OpenSSH from Windows PowerShell to the OverTheWire Bandit wargame (port 2220).
• Applied ls -la, cd, pwd, cat, and ./ path referencing to progress from bandit0 through bandit4.
