# Configure Linux File System Permissions

**Lab 7 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | January 18, 2026 |

> Portfolio edition: All ten original student-authored answers are preserved below (with Markdown formatting and line wrapping normalized). Topic headings paraphrase the publisher's questions. Lab context, figure captions and retrospective evidence notes are additions. All seven screenshots are unchanged original lab captures.

## Lab context

This academic virtual lab involved creating a Linux directory hierarchy and administering ownership, group membership of directories, and discretionary access permissions using the command line. The exercise relates these mechanisms to least privilege and group-based access control.

## Assessment responses

### 1. Change the working directory

The command used to change directories on a Linux is "cd".

### 2. Create a directory

The command used to create this directory on a Linux is "mkdir MyDirectory".

### 3. Location of a newly created directory

With the previous command, "mkdir MyDirectory", the directory named "MyDirectory" is created as a child directory inside the current working directory (the parent directory).

### 4. Basic directory listing

The command used to list the contents of a directory without the permission strings on a Linux is "ls".

### 5. Detailed directory listing

The command used to list the contents of a directory in long format on a Linux is "ls -al"

### 6. Change the directory owner

The command used to change the owner of "MyDirectory" to "myuser" on a Linux is "sudo chown myuser MyDirectory".

### 7. Owner-only directory permissions

The permission string "drwx------" indicates that only the directory owner has read, write, and execute permissions for the directory.

### 8. Change the owning group

The command used to change the group owner of "MyDirectory" to "clients" is "sudo chgrp clients MyDirectory".

### 9. Add group read permission

The command used to add group read permissions to "MyDirectory" is "chmod g+r MyDirectory".

### 10. File permissions for owner and group

The permission string "-rwxrwx---" indicates that only the file’s owner and owning group have read, write, and execute permissions.

## Screenshots and implementation evidence

### 1. Directory structure

![Creation of coursework directories](images/figure-01-directory-creation.webp)

*Figure 1. January 17, 2026, 19:56:01 (capture overlay): creation of the coursework hierarchy with mkdir; the StudentWorkspace listing shows two user directories.*

### 2. Individual ownership

![Change of student directory ownership](images/figure-02-student-directory-owner.webp)

*Figure 2. 20:16:22: chown assigns BetsyAfiles to betsya; ls -al confirms the owner.*

![Change of lecture directory ownership](images/figure-03-lecture-directory-owner.webp)

*Figure 3. 20:34:40: an incomplete chown command reports a missing operand. The corrected command assigns LectureSlides to suej, and the listing confirms the change.*

### 3. Symbolic permissions

![Owner-only student directory and lecture directory modes](images/figure-04-permission-changes.webp)

*Figure 4. 21:08:18: chmod removes group and other read/search rights from BetsyAfiles, producing mode 700. Removing group and other search rights from LectureSlides produces mode 744.*

### 4. Group ownership

![Faculty and student group ownership](images/figure-05-group-ownership.webp)

*Figure 5. 21:14:08: chgrp assigns FacultyNotes to faculty and StudentWorkspace to student. Both changes are confirmed by long listings.*

### 5. Group-specific permissions

![Student workspace group permissions](images/figure-06-student-workspace-permissions.webp)

*Figure 6. 21:18:12: StudentWorkspace reaches mode 770 after removing other read/search rights and granting group read, write and search rights.*

![Faculty notes permissions and final directory listing](images/figure-07-faculty-notes-permissions.webp)

*Figure 7. 21:33:06: removing other read/search rights from FacultyNotes produces mode 750; the final coursework listing also retains the shown LectureSlides and StudentWorkspace permissions.*

## Retrospective evidence and technical notes

These notes were added after submission; they do not replace the original assessment responses.

### Observed directory state

| Directory (relative to /usr/coursework) | Owner | Group | Permission string | Octal mode | Evidence |
|---|---|---|---|---|---|
| FacultyNotes | root | faculty | `drwxr-x---` | 750 | Figure 7 |
| LectureSlides | suej | root | `drwxr--r--` | 744 | Figures 4, 7 |
| StudentWorkspace | root | student | `drwxrwx---` | 770 | Figures 6, 7 |
| StudentWorkspace/BetsyAfiles | betsya | root | `drwx------` | 700 | Figure 4 |
| StudentWorkspace/adamc | root | root | `drwxr-xr-x` | 755 | Figure 4 |

The table records the last visible listing for each directory, not a complete independently tested final system state.

### Interpretation and limitations

- Directory read permission allows listing entry names; directory execute permission is search/traversal permission. Directory write permission normally requires search permission for creating or removing entries. File access also depends on the relevant file permissions and parent directories.
- LectureSlides has group and other read permission but lacks group and other search permission (744). This is **not** equivalent to ordinary read-only access to the files inside that directory. An ordinary read-only browsable directory would generally need read and search permissions for its intended readers (for example, 755 if everyone is intended to browse), together with appropriate file and parent-directory permissions. No corrective change is claimed.
- FacultyNotes grants the faculty group read/search but not write permission. StudentWorkspace grants its owning group read/write/search; other ordinary users have no mode-bit access. BetsyAfiles is owner-only in its last visible listing.
- The strings in responses 7 and 10 describe conventional mode-bit access for ordinary users; privileged processes and additional access-control mechanisms may affect actual permissions. The leading `d` denotes a directory, whereas the leading `-` denotes a regular file.
- The screenshots document visible commands, their output and a corrected command syntax error. They do not show actual access testing under alternate identities, recursive permissions on future files, or ACLs. The student assessment answers are not a production configuration recommendation.

For further technical context, see [GNU Coreutils Manual, Chapter 27: File permissions](https://www.gnu.org/s/coreutils/manual/coreutils.pdf#page=255).

## Source and publication review

Student-completed ISM530 Lab 7 assessment worksheet (due January 18, 2026) and seven separate screenshots captured January 17, 2026. Publisher-supplied questions and worksheet pages are not reproduced.

These original captures show the student's name, lab hostname, private lab IP address, and training account names. No passwords or access tokens are visible; sudo password prompts are shown without entered values. Confirm training identities are synthetic and provider terms permit public sharing before publication. Retain the original materials privately if redaction is required.
