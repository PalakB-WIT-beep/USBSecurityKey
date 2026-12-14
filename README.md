# USBSecurityKey

## The coding was done by Paul Mizzi and Palak Barua (Honorable mention to Othman Khatimi)
## This is a project for our System Analysis and Design class

We wanted to make something that makes logging in to our devices faster and more secure. But we also didn't want to waste money on Security Keys when we had USB drives that could do the same thing with the right know how. 
We took some inspiration from programs like USB Raptor, which does the same thing. 
We also looked at companies like Yubico, which is the main provider of security keys, for ideas on how the firmware works and what security methods they use for their security keys. 

It sets up your USB to store an encrypted token in a file on your USB. Uses AES-256-GCM to encrypt the token and PBKDF2 to derive an encryption key. 
There are 8 options to manage your key, the main two are Enroll new key which is how you set up your key and Reset key which is for when your key gets compromised or if you want to use your USB for something else. 
Last Connection and View Log check the most recent activity on your USB key. 

This program will work via Eclipse IDE & command prompt and will be available on Windows & Ubuntu/Debian Linux Distributions

Requires Java Devlopment Kit 17 and up: https://www.oracle.com/java/technologies/downloads/

## DISCLAIMER!!
Requires additional setup with Windows Hello (Windows) and pam_usb (Linux) to function. This is purely to register and manage your key.

pam_usb: https://github.com/mcdope/pam_usb/wiki/Install

## Security notes and limitations
- A file on a mounted USB drive is not equivalent to a dedicated hardware security key. Files can be copied, and removable media can be lost, damaged, or modified.
- AES-GCM provides authenticated encryption only when used correctly, including safe handling of nonces and authentication failures. Review the implementation and tests before relying on it.
- PBKDF2 iteration count alone does not establish the security of the complete system. Password handling, salts, stored verifier data, file permissions, recovery behavior, and the threat model also matter.
- A rotating `encryptKey` is not automatically a one-time password or a second authentication factor. Its security depends on how it is generated, stored, checked, and protected.
- `access.log` and `host_store.properties` may contain sensitive security information. Protect them with appropriate file permissions.
- Do not modify PAM configuration on a system you depend on for login unless you understand the consequences and have a tested recovery method. PAM changes can prevent desktop or account login.

How to use ->
1. Enter the path to your USB key folder when prompted
   - Go to your file manager
   - Right click the USB key folder
   - Hit Copy
   - Go back to the application/terminal and paste
3. Choose an option from the menu
   - '1' Enroll new key
   - '2' Login
   - '3' Reset key
   - '4' Disable key
   - '5' Enable key
   - '6' Last connection
   - '7' View log
   - '0' Exit

3-1. Hit 1, enter your username twice when prompted (must be the same as the name of your computer), and hit enter
