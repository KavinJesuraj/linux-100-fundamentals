# Searching and Enumeration

## locate

Searches for files using a database.

locate notes.txt

Advantages:

- Fast

Limitations:

- Database may not be updated immediately

---

## find

Searches the filesystem directly.

find /home -name notes.txt

Advantages:

- Accurate

Limitations:

- Slower than locate

---

## grep

Searches files for text patterns.

grep "password" notes.txt

Cybersecurity Usage:

grep "Failed password" auth.log

Used for:

- Log analysis
- Incident investigation
- Authentication monitoring

---

## Gobuster

Gobuster is a directory and file enumeration tool.

Example:

gobuster dir -u http://target -w wordlist.txt

Purpose:

- Discover hidden directories
- Discover hidden files
- Enumerate web applications

Commonly used during web application reconnaissance.
