# Security and data at HakiHR

HR software holds salaries, bank details and identity papers. This is how HakiHR looks after them.

| Topic | How it works |
| --- | --- |
| **Separate data** | Every company has its own database and its own web address |
| **Sign-in** | Passwords are stored as hashes. Passkeys and a second step (authenticator app) are available; single sign-on on Business and up |
| **Access** | Roles decide what each person sees and changes. Seeing salaries is a permission of its own |
| **Audit log** | Sensitive actions are recorded; admins read them on the Growth plan and up |
| **Encryption** | HTTPS for all traffic. Bank details, saved logins and mail passwords are also encrypted in the database |
| **Files** | Kept per company and opened through signed links that expire |
| **Tracking** | Screenshots and app names are off until the company turns them on. What people type is never recorded |

Full text: [Security](https://hakihr.in/legal/security) · [Privacy](https://hakihr.in/legal/privacy) · [Data processing terms](https://hakihr.in/legal/dpa) · [Status page](https://hakihr.in/status)

## Reporting a security problem

Please write to [hr@hakihr.in](mailto:hr@hakihr.in). Do not open a public issue. Give us time to fix it before you tell others.

[Back to the overview](README.md)
