# Password-Cracking-Lab-Week-3-Project
# Password Cracking Lab — Week 3 Project (Module 1 & 2)

**Course:** Cybersecurity & Ethical Hacking Project Tasks
**Provider:** Networkwalks
**Target File:** `My Locked PDF1.pdf`
**Status:** Educational lab exercise

> ⚠️ These techniques must never be applied to any system or file without explicit written permission from the owner. This lab uses a file provided by the instructor for training purposes only.

---

## 📑 Table of Contents

- [Context](#context)
- [Module 1 — Password Cracking with JTR (John the Ripper)](#module-1--password-cracking-with-jtr-john-the-ripper)
- [Module 2 — Password Cracking with Networkwalks Tools](#module-2--password-cracking-with-networkwalks-tools)
- [Comparison of Methods](#comparison-of-methods)
- [Key Takeaways](#key-takeaways)

---

## Context

This lab covers two different approaches to recovering the password of an encrypted PDF file (`My Locked PDF1.pdf`), as part of Week 3 of the Networkwalks Cybersecurity & Ethical Hacking program:

- **Module 1:** Using **John the Ripper (JTR)** and its GUI version **Johnny**, installed locally on Windows.
- **Module 2:** Using **Networkwalks' own free online tools** — the Hash Calculator and Password Cracker — directly from a web browser, with no installation required.

Both methods follow the same underlying logic: extract a crackable hash from the password-protected PDF, then run that hash against a wordlist (dictionary attack) until a match is found.

---

## Module 1 — Password Cracking with JTR (John the Ripper)

### Background
John the Ripper (JTR) is a widely used password cracking tool for testing password strength. Originally built for Unix, it now runs on Windows, Linux, and Mac, and can crack many hash types as well as unlock protected files (PDF, ZIP, Office documents). **Johnny** is its graphical front-end, making it accessible to beginners without needing command-line syntax.

### Task
Crack the password of `My Locked PDF1.pdf` using JTR **John** and JTR **Johnny** on a Windows PC.

### Solution Steps

**Step 1 — Install John the Ripper**
Download from the official site:
- https://www.openwall.com/john/
- or https://distro.ibiblio.org/openwall/projects/john/1.9.0/

**Step 2 — Install Johnny (GUI)**
Download from:
- https://openwall.info/wiki/john/johnny

Run the installer, then open Johnny. Go to **Settings → Browse**, and point it to `john.exe` (found inside the `run` folder of the JTR installation, e.g. `john-1.9.0-jumbo-1-win64/run/john.exe`).

**Step 3 — Extract the PDF hash**
Open the online PDF hash extractor:
- https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php

Upload `My Locked PDF1.pdf` and click **Upload**. The tool returns a hash starting with `$pdf$`.

> **Note:** If the copied hash has extra characters like `b'` at the start, remove them before saving — the hash must begin cleanly with `$pdf$...`.

**Step 4 — Save the hash**
Open Notepad, paste the hash, and save it as `hash1.txt`.

**Step 5 — Load the hash into Johnny**
In Johnny, click **Open password file**, browse to `hash1.txt`, and open it.

**Step 6 — Start the attack**
Click **Start new attack**. JTR will attempt to crack the hash — the time required depends on password complexity and system speed.

**Step 7 — Result**
The cracked password is displayed in Johnny's password column:
```
password1
```

**Step 8 — Open the PDF**
Open `My Locked PDF1.pdf`, enter `password1` when prompted, and the file unlocks successfully.

---

## Module 2 — Password Cracking with Networkwalks Tools

### Background
This module uses two free, browser-based tools built by Networkwalks instead of a locally installed application:
- **Hash Calculator** — extracts a crackable hash (`$pdf$...`) from a password-protected PDF.
- **Password Cracker** — runs a dictionary attack against that hash using a built-in or custom wordlist.

No installation is required; both tools run entirely in the browser (Windows or Kali Linux).

### Task
Crack the password of `My Locked PDF1.pdf` using the Networkwalks **Hash Calculator** and **Password Cracker**.

### Solution Steps

**Step 1 — Download the target file**
Get `My Locked PDF1.pdf` from the lab page:
- https://networkwalks.com/project-task-lab-password-cracking-with-networkwalks-tools/

**Step 2 — Open the Hash Calculator**
- https://networkwalks.com/hash-calculator/

**Step 3 — Upload the PDF**
Upload `My Locked PDF1.pdf`. The tool parses it locally in the browser and extracts a hash in `pdf2john` / hashcat-compatible format, starting with `$pdf$`.

**Step 4 — Copy the full hash**
Click **Copy**, making sure to capture the entire hash string starting from `$pdf$`.

**Step 5 — Open the Password Cracker**
- https://networkwalks.com/password-cracker/

**Step 6 — Paste the hash and start cracking**
Paste the hash into the input field. Keep the **built-in wordlist (100 passwords)** active, or upload a custom `.txt` wordlist. Click **Start Cracking**.

**Step 7 — Wait for the result**
The tool tries each password in the wordlist and displays progress live. Once a match is found:
```
PASSWORD CRACKED SUCCESSFULLY
password1
```

**Step 8 — Open the PDF**
Enter `password1` to unlock `My Locked PDF1.pdf`.

**Step 9 — Lab complete**
The PDF opens, confirming the password was recovered successfully.

---

## Comparison of Methods

| Aspect | Module 1 — JTR / Johnny | Module 2 — Networkwalks Tools |
|---|---|---|
| Installation required | Yes (John the Ripper + Johnny GUI) | No — runs fully in browser |
| Platform | Windows (pre-installed on Kali Linux) | Any OS with a browser |
| Hash extraction | Online PDF hash extractor (onlinehashcrack.com) | Built-in Hash Calculator |
| Cracking engine | John the Ripper (local) | Networkwalks Password Cracker (browser-based) |
| Wordlist | Default JTR wordlist / custom | Built-in 100-password list / custom upload |
| Result | `password1` | `password1` |
| Best suited for | Learning industry-standard tools used by professionals | Quick, no-install demonstrations |

---

## Key Takeaways

- **Encryption vs. Hashing:** Encryption is reversible with the right key (used to protect PDFs). Hashing is one-way and used to validate passwords without storing them in plain text.
- **Weak passwords are fast to crack:** `password1` was found almost instantly using only a 100-word built-in list — proving how little protection a common password actually provides.
- **Multiple tools, same principle:** Whether using a professional tool like JTR or a simple browser-based tool, password cracking always follows the same chain: **extract the hash → run a wordlist attack → recover the plaintext password.**
- **Real-world relevance:** Weak or reused passwords remain one of the leading causes of data breaches worldwide (e.g., the 2025 leak of ~183 million Gmail credentials), reinforcing the need for strong, unique passwords and multi-factor authentication.

---

*This document was produced for educational purposes only, based on Networkwalks training material (Week 3, Project Modules 1 & 2). These techniques must never be applied to any system or file without explicit written permission from the owner.*
