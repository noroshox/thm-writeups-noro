# Biohazard — TryHackMe (Medium)

**Techniques:** Resident Evil themed riddle/puzzle chain, nested multi-
layer encoding (base64, base32, hex, binary, base58, Caesar/ROT cipher),
source code inspection for hidden paths

## Overview

A puzzle-driven room rather than a classic exploit chain. The whole box is
a Resident Evil mansion themed CTF where progress comes from finding
hidden paths in page source, answering lore trivia, and decoding flags
through several layers of encoding at once (sometimes three or four
stacked). Very little actual system exploitation, almost all web/crypto
puzzle solving.

## Recon

```bash
nmap -sC -sV -Pn 10.113.147.100
```

```
21/tcp  ftp   vsftpd 3.0.3
22/tcp  ssh   OpenSSH 7.6p1
80/tcp  http  Apache 2.4.29 — "Beginning of the end"
```

Three open ports, which happens to be the first in-room trivia question.

## Mansion: First Flag and Hidden Paths

The homepage asks a lore question (STARS team name), answerable from the
game's canon. The `mansion` page's source has an HTML comment pointing to
a hidden `/diningRoom/` path.

```
emblem{[REDACTED]}
```

## diningRoom: Base64 Chain

Source on `/diningRoom/` has a base64 string:

```bash
echo "<base64>" | base64 -d
```

```
How about the /teaRoom/
```

## teaRoom: lock_pick Flag

Source on `/teaRoom/` (specifically `master_of_unlock_html`) has a flag
directly:

```
lock_pick{[REDACTED]}
```

![teaRoom source](images/tearoom-source.png)
![lock_pick flag](images/lock-pick-flag.png)

## barRoom: Base32 → music_sheet and gold_emblem

Submitting the lock_pick flag in `barRoom` unlocks a base32 string:

```bash
echo "<base32>" | base32 -d
```

```
music_sheet{[REDACTED]}
```

Submitting that flag back in `barRoom` reveals:

```
gold_emblem{[REDACTED]}
```

## diningRoom: Caesar Cipher → shield_key

Reloading `diningRoom` and entering the previous flags there (rather than
`barRoom`) reveals a Caesar-ciphered hint:

![Caesar cipher hint](images/caesar-cipher-hint.png)

Decoded, it points to `/diningRoom/the_great_shield_key.html`:

```
shield_key{[REDACTED]}
```

## diningRoom2: ROT13 → blue_jewel

Source on `/diningRoom2/` has a ROT13-encoded hint:

```
Lbh trg gur oyhr trz...
```

Decoded:

```
You get the blue gem by pushing the statue to the lower floor. The gem is
on the diningRoom first floor. Visit sapphire.html
```

```
blue_jewel{[REDACTED]}
```

## tigerStatueRoom: Multi-Layer Decoding (crest1-4)

Submitting the blue gem flag here reveals several encoded "crest" pieces,
each needing a different combination of base64/base32/base58/hex to
decode:

![tigerStatueRoom crest puzzle](images/tiger-statue-crest.png)

```bash
echo "<crest1>" | base64 -d   # -> base32 string
echo "<result>" | base32 -d   # crest1
```

```bash
# crest2: base32 then base58
```

```bash
# crest3: base64, then binary-to-ASCII via perl/xxd
echo "<b64>" | base64 -d | perl -lane 'print map chr oct "0b$_", @F' | xxd -r -p
```

```bash
# crest4: base58 + hex, found in /atticRoom
```

![atticRoom crest](images/attic-room-crest.png)

Concatenating all four crest pieces and decoding the full base64 string:

```bash
echo "<full-string>" | base64 -d
```

```
FTP user: [REDACTED], FTP pass: [REDACTED]
```

## FTP: Grabbing Files

```bash
ftp 10.114.165.169
get important.txt
get 001-key.jpg 002-key.jpg 003-key.jpg
```

```bash
cat important.txt
```

```
/hidden_closet/
```

![hidden_closet files](images/hidden-closet-1.png)
![hidden_closet decoding](images/hidden-closet-2.png)
![hidden_closet result](images/hidden-closet-3.png)
![hidden_closet flag](images/hidden-closet-4.png)

```bash
echo "<base64>" | base64 -d
```

```
plant42_can_be_destroy_with_vjolt
```

```
helmet_key{[REDACTED]}
```

## studyRoom: doom.tar.gz

Downloading and extracting a tarball from `studyRoom` reveals text files
with the final pieces:

![doom.tar.gz contents](images/study-room-doom.png)
![studyRoom files extracted](images/study-room-extract.png)

A ROT-style cipher in one file decodes to login credentials:

```
wesker login password: [REDACTED]
```

Another file gives:

```
SSH password: [REDACTED]
```

![SSH password reveal](images/ssh-password-reveal.png)

## Final Trivia and Root Flag

The last stage is pure lore trivia (STARS Bravo team leader, where Chris
was found, who the traitor is, the traitor's password, the name of the
ultimate form). Answering correctly unlocks the final flag:

![Final answer screen](images/final-trivia-answer.png)

```
root flag: [REDACTED]
```

## Notes

This room is almost entirely puzzle/trivia based rather than real
exploitation, so there isn't a meaningful "root cause and remediation"
section the way there would be for a vulnerable box. The main technical
takeaway is practice recognizing and chaining different encodings
(base64, base32, base58, hex, binary, Caesar/ROT ciphers) quickly, since
several stages stack two or three of them in a row.
