# Linux Administration & Security Labs

**Adam Cubbage | Graduate academic portfolio | Colorado State University Global**

This collection documents hands-on Linux administration and security exercises completed during ISM530 graduate coursework. It progresses from identity and group management to command-line directory creation, ownership, and discretionary access control.

## Lab index

| Assignment | Course | Technical focus | Evidence |
|---|---|---|---|
| [Lab 6 — Manage Linux Accounts](ISM530-Lab06-Linux-Accounts/README.md) | ISM530 | User administration, account types, security groups, role-based access concepts | 7 responses, 4 screenshots |
| [Lab 7 — Configure Linux File System Permissions](ISM530-Lab07-Linux-Permissions/README.md) | ISM530 | Linux commands, ownership, group ownership, symbolic permissions | 10 responses, 7 screenshots |

## Technical progression

| Stage | Demonstrated or documented work |
|---|---|
| User administration | Custom and Administrator account views |
| Group administration | Faculty group properties and selected membership |
| Account lifecycle | Later user list with one previously visible account absent |
| Directory organization | Creation and listing of coursework directories and student subdirectories |
| Individual ownership | Directory owner changes verified in terminal output |
| Group ownership | Faculty and student groups assigned to directories |
| Discretionary access | Symbolic chmod changes resulting in documented 700, 744, 750 and 770 directory modes |
| Configuration analysis | Retrospective interpretation of directory search permissions, access scope and evidence limitations |

## Tools and concepts

- Linux virtual lab workstation, terminal and graphical Users Settings utility
- `cd`, `mkdir`, `ls`, `sudo`, `chown`, `chgrp` and `chmod`
- User accounts, group ownership and privilege administration
- Unix-style read, write and execute/search permissions
- Symbolic and octal permission notation
- Discretionary access control, group-based authorization and the principle of least privilege

## Repository structure

```text
README.md
ISM530-Lab06-Linux-Accounts/
  README.md
  images/
ISM530-Lab07-Linux-Permissions/
  README.md
  images/
```

## Source integrity and scope

This repository contains 17 original student assessment responses and 11 original screenshots from January 2026. Publisher-supplied questions are represented by descriptive headings rather than reproduced. Each lab includes its own linked images and separate retrospective technical notes that clarify the original academic evidence.

These assignments were performed in controlled academic lab environments rather than as professional or commercial engagements. The captures document visible configurations and command output, not exhaustive access tests or proof of every worksheet claim. Historical configurations are not presented as current production security recommendations.

Original academic materials are retained privately. Before public distribution, confirm that the lab-provider terms allow publication of the screenshots and that displayed training identities are synthetic; redact sensitive details if needed.
