# OverTheWire Bandit: Levels 0-10

What I learned working through the first 11 levels of Bandit,
a legal wargame for practising the Linux terminal.
(No passwords are shared, per OverTheWire's rules.)

## Level 0 → 1
- **Clue:** password is in a file called readme
- **Commands:** ssh, ls, cat readme
- **Lesson:** ssh connects me to a remote machine; I must always check my prompt to know which computer I'm on.

## Level 1 → 2
- **Clue:** password is in a file called - located in the home directory
- **Commands:** ls -la, cat ./-
- **Lesson:** separate data from options with ./ or --; this is how argument injection is prevented.
  
## Level 2 → 3
- **Clue:** The password for the next level is stored in a file called --spaces in this filename-- located in the home directory
- **Commands:** ls -la, cat ./--
- **Lesson:** always quote names and variables

## Level 3 → 4
- **Clue:** The password for the next level is stored in a hidden file in the inhere directory.
- **Commands:** ls -la, cd ~/inhere
- **Lesson:** always list hidden items, attackers hide malware in dotted-files and hiding is not security

## Level 4 → 5
- **Clue:** The password for the next level is stored in the only human-readable file in the inhere directory.
- **Commands:** ls -la, cd ~/inhere, ls, 
- **Lesson:** judge a file by its content, not its name. Attackers disguise malware, so analysts check with file before opening anything.

## Level 5 → 6
- **Clue:** one human-readable file, 1033 bytes, not executable, hidden somewhere in 20 folders.
- **Commands:** ls -la, find . -size 1033c
- **Lesson:** when you don't know the name, search by properties with find


## Level 6 → 7
- **Clue:** somewhere on the server, owned by user bandit7, group bandit6, 33 bytes
- **Commands:** ls -la, find / -user -group -size
- **Lesson:** find / with ownership filters searches the whole system; 2>/dev/null hides the noise.

## Level 7 → 8
- **Clue:** the password is next to the word "millionth" in a huge file.
- **Commands:** ls -la, grep millionth data.txt
- **Lesson:** grep is Ctrl+F for the terminal, and how analysts search logs.


## Level 8 → 9
- **Clue:** the only line in the file that appears once.
- **Commands:** ls -la, sort data.txt | uniq -u
- **Lesson:** pipes chain simple tools into powerful ones; sort before uniq.

## Level 9 → 10
- **Clue:** a few human-readable strings, after several = signs, inside a mostly binary file.
- **Commands:** strings data.txt | grep "=="
- **Lesson:** strings pulls readable text out of binary files; analysts use it to peek inside malware safely.
  
## Level 10 → 11
- **Clue:** the data is base64-encoded.
- **Commands:** base64 -d data.txt
- **Lesson:** base64 hides, it doesn't protect. Decode with base64 -d, and never trust it as security.


## Biggest takeaways
1. Read the error message before changing anything
2. Always know where you are.
3. Dont trust names, check things for what they really are.
4. Small tools chained together solve problems
5. Hiding isn't protecting

## How this applies to SOC work
Analysts search logs and systems the same way: find, grep, sort, uniq and
reading error messages carefully are everyday tools.

## Speed runs
| Date | Run | Time |
|------|-----|------|
| 6 Dec 2026 | Levels 0 → 10 from memory | 12:08 |
