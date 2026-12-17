# Manage Linux Accounts

**Lab 6 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | January 18, 2026 |

> Portfolio edition: All seven original student-authored responses are preserved below. Topic headings paraphrase the publisher's assessment questions. Lab context, figure captions, and retrospective evidence notes were added for the portfolio. All four screenshots are unchanged original lab captures.

## Lab context

This virtual academic exercise involved Linux user-account administration using the graphical Users Settings utility, assigning administrator privileges, managing security groups, and removing unneeded accounts.

## Assessment responses

### 1. Home directory encryption

Encrypting a user’s home directory helps to ensure the user’s home folder and its contents remain protected at rest if the device is lost or stolen. While this does not eliminate all risk associated with the loss of a device, it reduces the likelihood of unauthorized access to any sensitive documents and data stored in that directory.

### 2. Password selection and protection

It is generally recommended that a password be unique, at least 16 characters long, and use a mix of upper and lowercase letters, numbers, and symbol. Using a passphrase can further strengthen login credentials by increasing length and complexity. Credentials should be memorable for the user but difficult to guess, and they should never be shared or written down near the workstation. Organizations may also require additional safeguards, such as multi-factor authentication (MFA), to further enhance security.

### 3. Periodic password changes

Regularly changing passwords is a common practice that can help reduce the risk of compromised credentials being used undetected—for example, in cases of credential stuffing or shoulder surfing—by limiting the window of opportunity for misuse. However, frequent forced password changes can lead to user fatigue and reduced compliance, often resulting in weaker passwords, password reuse, or unsafe storage (such as writing them down near the workstation).

### 4. Desktop user privileges

In this exercise, the privileges listed next to the “Desktop user” option indicated that this user type could perform common tasks (e.g., creating, editing, and deleting files within their home directory), but could not install software or modify settings that impacted other users.

### 5. Administrator privileges

The Change User Account Type options in the User Settings included three account types: “Custom,” “Desktop user,” and “Administrator.” The “Administrator” option indicated that this user type could make any changes on the system, including upgrading and installing software.

![Account type Custom](images/figure-01-custom-account.webp)

*Figure 1. Users Settings, January 15, 2026, 19:39:41 (capture overlay): the selected account has type Custom.*

![Account type Administrator](images/figure-02-administrator-account.webp)

*Figure 2. Users Settings, January 15, 2026, 19:48:14 (capture overlay): the same account now has type Administrator.*

### 6. Example role-based groups for a small business

In a small business environment such as a contact center, creating role-based groups can support the Principle of Least Privilege (PoLP). Useful groups could include:

- Administrators & IT
- Department Managers
- Finance
- Human Resources
- Operations
- Third-Party Contractors

![Faculty group properties and selected membership](images/figure-03-faculty-group.webp)

*Figure 3. Faculty group properties, January 15, 2026, 19:59:38 (capture overlay): group ID 1009 and three checked member entries in the visible list.*

### 7. Role-based access control using Linux groups

The use of groups simplifies Role-Based Access Control (RBAC) by assigning permissions to roles rather than to individual users. When an employee is promoted, changes departments, or leaves the company, their account can be added to or removed from the appropriate groups. This helps ensure that users only retain access relevant to their current role, reducing the risk of unintentionally retaining permissions from a previous position.

![Updated list of Linux users](images/figure-04-updated-user-list.webp)

*Figure 4. Users Settings, January 15, 2026, 20:07:51 (capture overlay): the visible user list has decreased from eight to seven entries compared with Figures 1 and 2.*

---

## Retrospective evidence and technical notes

These notes were added after submission; they do not replace the original responses.

| Evidence | Observed result |
|---|---|
| Initial account view | Custom account type |
| Subsequent account view | Administrator account type |
| Faculty group properties | Group ID 1009; three checked entries visible |
| Later account list | One previously visible user is absent |

- Figures 1 and 2 are distinct images with different capture timestamps and different displayed account types; both are retained as before-and-after evidence. The four uploaded image files also have distinct SHA-256 hashes.
- The account list and account-type screens show the visible GUI state, not a recorded privileged command or authentication test. Figure 3 shows the selected faculty membership but does not independently prove the changes were saved or show the complete group membership. The other group and a second account deletion are not independently documented by the supplied captures. Figure 4 alone does not establish the method by which the absent account was removed.
- The screenshots do not establish actual encryption, MFA, password settings beyond the displayed login prompt status, or command-line account-management operations. The desktop and administrator privilege descriptions refer to the historical lab interface; effective rights depend on system permissions and privilege configuration.
- **Responses 2–3:** NIST SP 800-63B-4 specifies a minimum of 15 characters for passwords used as a sole authentication factor, rejects mandatory character-composition rules and routine forced rotation, and calls for a password change when evidence of compromise exists. The student responses are retained as originally submitted; this clarification distinguishes personal password selection advice from enforced organizational policy. See [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html).
- The small-business groups in response 6 are proposed examples rather than groups implemented in the lab.
- Screenshot review: the captures show the student's name, historical timestamps, private lab IP address, training-account names and usernames. No passwords or access tokens were visible. Confirm that the training identities are synthetic and lab-provider terms allow public sharing. Preserve originals privately if redaction is required.

## Source

Student-completed ISM530 Lab 6 assessment worksheet (due January 18, 2026) and four separately supplied screenshots from January 15, 2026. The publisher's worksheet and instructions are not reproduced in this portfolio edition.
