This project demonstrates OWASP A7: Identity & Authentication Failures through a simulated attack
and defense scenario.

Attack

- Simulated brute-force attack on Metasploitable 2 using John the Ripper.
- Extracted `/etc/shadow` password hashes and cracked weak credentials with the rockyou.txt wordlist.

Defence

- Hardened a Lubuntu VM by:
  - Restricting access to `/etc/shadow`
  - Enforcing least privilege and limiting sudo group membership
  - Migrating to yescrypt password hashing

Skills demonstrated: penetration testing, password cracking, Linux hardening, authentication defense.
