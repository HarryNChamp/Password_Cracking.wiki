This is a Github detailing different password cracking techniques and tools


### 1. Understanding Password Hashes
Before we delve into cracking techniques, we should talk about the basis of all password cracking, hashes. When a user sets a passwords, systems don’t just store them directly. Instead, they use hashes to obfuscate the password. A hash is a fixed-length string generated from the original password. Here’s how they works:
* Hashing Algorithm: The system applies a hashing algorithm (such as MD5, SHA-1, or bcrypt) to the password.
* Salt: To enhance security, a unique salt (random value) is added to the password before hashing.
* Stored Hash: The salted hash is stored in a file (usually /etc/shadow on Unix-based systems).

### 2. The Shadow File Format
The /etc/shadow file contains user account information, including hashed passwords. Let’s break down its format:

Username: The username associated with the account.
Algorithm Identifier: Indicates the hashing algorithm used ($6$ for SHA-512).
Salt: The unique salt value.
Hash: The actual hashed password.

john:$6$[SALT]$[HASH]:[Everything else that's needed]

### 3. Using unshadow
The unshadow tool combines the /etc/passwd and /etc/shadow files, which creates a single file with both user information and hashed passwords. 
Usage:

`unshadow /etc/passwd /etc/shadow > combined.txt`

### 4. Cracking with John the Ripper (JtR)
John the Ripper (or, JtR) is a powerful password-cracking tool. It supports various encryption technologies and can autodetect hash formats. Here’s how to use it:

Install JtR:
Kali: Pre-installed ($ john)
Ubuntu/Debian: `apt install john`
Windows: Download binaries
Basic modes of JtR:
* Single Crack Mode: Generates variations of a string to create passwords.
* Wordlist Mode: Compares hashes against a dictionary of common passwords.
* Incremental Mode: Tries all possible combinations.
Example: `hash-id.py`
Example of cracking using wordlist: `john --wordlist=rockyou.txt --format=sha512 combined.txt`

### 5. Cracking with Hashcat
Hashcat is another popular password-cracking tool. It uses precomputed dictionaries, rainbow tables, and brute-force approaches. Here’s a basic tutorial:

### Hashcat tutorial 
Basic Modes:
* Dictionary Attack: Uses a wordlist.
* Brute Force: Tries all possible combinations.
And example of this would be: `hashcat -m 0 -a 0 hash.txt rockyou.txt`

### 6. Understanding Hash Algorithms
* $6$: SHA-512 (Unix crypt format)
* $1$: MD5
* $2a$: Blowfish
* $5$: SHA-256
