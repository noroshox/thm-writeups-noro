# TryHackMe Writeups

Top 2% on TryHackMe. Writeups of medium/hard rooms, focused on the attack
chain, root cause and remediation rather than a step-by-step flag hunt.
Flags and sensitive values are redacted.

| Room | Difficulty | Techniques |
|------|-----------|------------|
| [ContainMe](containme-mid) | Medium | PHP command injection, SUID abuse, password reuse, pivoting |
| [Madeye's Castle](madeye-s-castle-mid) | Medium | SQL injection, offline hash cracking, sudo/editor abuse, SUID PATH hijack |
| [OpenEMR](openemr-hard) | Hard | OpenEMR setup abuse, exposed MariaDB, authenticated RCE, rsync argument injection, writable /etc/passwd |
| [Willow](willow-mid) | Medium | Encoding puzzle, NFS misconfig, toy RSA recovery, sudo mount abuse, steganography |
| [CTF Collection Vol.2](ctf-collection-vol2-mid) | Medium | Multi-layer encoding, SQLi + hash cracking, HTTP header/cookie/UA/referer manipulation, client-side obfuscation |
| [Develpy](develpy-mid) | Medium | Python input() eval-injection RCE, writable root-run script, SUID bash |
| [Inferno](inferno-mid) | Medium | HTTP basic auth brute-force, Codiad RCE, sudo tee abuse |
| [Mnemonic](mnemonic-mid) | Medium | ZIP/SSH key cracking, FTP brute-force, custom mnemonic decryption, sudo script exit-flow bug |
| [Lunizz CTF](lunizz-ctf-mid) | Medium | Hardcoded DB creds, stateful RCE via flag flip, decoy services, bcrypt cracking, backdoor PHP service |
| [Bookstore](bookstore-mid) | Medium | Legacy API LFI, Werkzeug debug PIN recovery, debug console RCE, SUID reverse engineering |
| [Empline](empline-mid) | Medium | Subdomain discovery, OpenCATS RCE, config credential leak, cap_chown privesc |
| [Nax](nax-mid) | Medium | Steganography puzzle (Piet), Nagios XI authenticated RCE, Metasploit |
| [The Server From Hell](the-server-from-hell-mid) | Medium | NFS misconfig, ZIP cracking, SSH port discovery, restricted shell escape, tar capability abuse |
| [The Supermarket](the-supermarket-mid) | Medium | Stored XSS, insecure cookie deserialization, SQLi, tar checkpoint abuse, Docker group privesc |
| [StuxCTF](stuxctf-mid) | Medium | Diffie-Hellman key leak, PHP object injection, RFI, trivial sudo misconfig |
| [CMesS](cmess-mid) | Medium | Subdomain credential leak, Gila CMS RCE, backup password leak, tar wildcard injection |
| [Biohazard](biohazard-mid) | Medium | Resident Evil themed puzzle chain, multi-layer encoding (base64/32/58, hex, Caesar/ROT) |
| [Battery](battery-mid) | Medium | Binary string analysis, command whitelist bypass, sudo script replacement |
| [ConvertMyVideo](convertmyvideo-mid) | Medium | Command injection, .htpasswd hash cracking, writable cron script |
| [Watcher](watcher-mid) | Medium | LFI+RCE, FTP upload chaining, sudo misconfig, cron hijack, whitelist bypass, exposed SSH key |
| [VulnNet](vulnnet-mid) | Medium | Subdomain fuzzing, LFI via referer, ClipBucket authenticated RCE, exposed SSH key, tar checkpoint injection |
| [Cooctus Stories](cooctus-stories-mid) | Medium | NFS credential leak, custom cipher cracking, GPG decryption, git history leak, bind mount hiding root, sudo umount abuse |
