# Using-tools-like-John-the-Ripper-for-password-cracking
## AIM:
To crack password hashes using John the Ripper in Kali Linux.
## REQUIREMENTS:
- **Operating System:** Kali Linux / Ubuntu / Windows (with JtR binaries)
- **Tools:**
    - John the Ripper (Community/Pro version)
    - Hash generating tools (e.g., openssl, unshadow)
- **Test Data:**
    - /etc/shadow file (Linux hashed passwords)
    - Custom password-protected file (ZIP, RAR, etc.)
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Password Protected File / Hash] --> B[John the Ripper]
    B --> C[Select Attack Mode: Dictionary or Brute Force]
    C --> D[Load Wordlist / Charset Rules]
    D --> E[Password Cracking Process]
    E --> F[Recovered Passwords]
```
## DESIGN STEPS:
### Step 1: Install John the Ripper
```bash
sudo apt update
sudo apt install john -y
```

### Step 2: Prepare Hash File
- Extract hashes (Linux example):
```
unshadow /etc/passwd /etc/shadow > myhashes.txt
```
- For a ZIP file:
```
zip2john secret.zip > ziphash.txt
```
### Step 3: Run John the Ripper
- Dictionary Attack:
```
john --wordlist=/usr/share/wordlists/rockyou.txt myhashes.txt
```
- Brute Force (Incremental Mode):
```
john --incremental myhashes.txt
```
### Step 4: Show Cracked Passwords
```
john --show myhashes.txt
```
## PROGRAM:
1. **Hash Extraction** – Obtain password hashes from system files or encrypted archives.
2. **Attack Mode Selection** – Choose between dictionary, brute force, or hybrid.
3. **Cracking Phase** – John the Ripper runs through candidate passwords.
4. **Password Recovery** – Successfully cracked passwords are displayed.

## OUTPUT:
### Cracked Passwords from Hash File
<br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/16c2bd13-6cec-40c1-8323-6a38b716ff35" />
<br>
<br>
<img width="633" height="135" alt="image" src="https://github.com/user-attachments/assets/de0ac7b8-e18d-4086-9401-b6389efa5a9e" />
<br>
<br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/390dda4c-6a06-4831-b57e-0cfe2c6f89f7" />
<br>
<br>
<img width="1430" height="456" alt="image" src="https://github.com/user-attachments/assets/685e3a07-7000-45ca-9e4f-c4b67fda760b" />
<br>
<br>

## RESULT:
The password hashes were successfully cracked using John the Ripper.

