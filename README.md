# Project-3-Work-3
Hash crackingPassword Cracking Lab: John the Ripper & NetworkWalks Tools
📖 Overview
This repository documents a hands-on cybersecurity lab focused on Password Cracking. The objective was to demonstrate how attackers recover passwords from protected files and why strong password policies are critical.

The lab is divided into two modules. In both modules, the goal was to crack the password of an encrypted PDF file (My Locked PDF1.pdf) by first extracting its hash and then running it through a cracking tool.

🛠️ Tools Used
John the Ripper (JTR): A popular command-line password cracking tool.

Johnny: The graphical user interface (GUI) for JTR.

OnlineHashCrack: An online tool used to extract the $pdf$ hash from the locked PDF file.

NetworkWalks Hash Calculator: A web-based tool to extract hashes from PDFs.

NetworkWalks Password Cracker: A web-based tool that uses dictionary attacks to crack hashes.

📂 Module 1: Password Cracking with JTR & Johnny
Step-by-Step Execution
Download & Install:

Downloaded John the Ripper (Windows 64-bit) from the official Openwall website.

Downloaded and installed the Johnny GUI.

Configuration:

Opened Johnny and went to Settings.

Browsed and set the "John the Ripper executable" path to john.exe located inside the run folder of the JTR directory.

Hash Extraction:

Uploaded My Locked PDF1.pdf to OnlineHashCrack PDF Hash Extractor.

Copied the extracted hash (starting with $pdf$...).

Saved the hash into a text file named hash1.txt.

Cracking:

Opened Johnny, clicked Open password file, and loaded hash1.txt.

Started the attack. Johnny utilized a dictionary attack to find the matching password.

🌐 Module 2: Password Cracking with NetworkWalks Tools
Step-by-Step Execution
Hash Extraction:

Opened the NetworkWalks Hash Calculator.

Uploaded My Locked PDF1.pdf to the "File" tab.

The tool automatically extracted and displayed the $pdf$ hash.

Cracking:

Copied the complete hash.

Opened the NetworkWalks Password Cracker.

Pasted the hash into the input field.

Clicked Start Cracking.

The tool ran a dictionary attack and successfully found the password.

🔑 The Result
Cracked Password: password1

Final Step: Opened the locked PDF file, entered the password, and successfully accessed the document to capture the flag.

🧠 Key Takeaways
Encryption vs. Hashing: Encryption is a two-way function (encrypt/decrypt with a key), whereas hashing is a one-way function designed to scramble plain text into a unique digest for validation.

Password Strength: Simple, common passwords (like password1) are incredibly vulnerable to dictionary attacks and can be cracked in seconds.

Hash Extraction: Many file formats (PDF, ZIP, Office) store passwords as hashes. If an attacker can extract the hash, they can attempt to crack it offline.


