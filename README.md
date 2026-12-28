# Pulse CRM

A personal CRM in a single HTML file, with sign-in, admin and user roles, and browser storage as its database. It has no server and no build step.

## Run it

Open `pulse-crm.html` in a modern browser. An internet connection is only needed to load the font.

## Demo logins

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| User | `asha` | `asha123` |
| User | `ravi` | `ravi123` |
| User | `meera` | `meera123` |

Accounts created on the sign-in screen start as users. Change the demo passwords before entering real information.

## Roles

| Area | Admin | User |
|---|---|---|
| Dashboard | All records, plus finance summary and team tasks | Own records |
| Contacts, Pipeline, Tasks, Calendar | View, add, edit and delete all | View, add and edit own |
| Finances, Categories, Reports | Yes | No |
| User management | Add, delete and change roles | No |
| Backup, restore, delete all data | Yes | No |
| Theme and own password | Yes | Yes |

When an admin deletes a user, that user's records move to the admin.

## Features

- **Contacts:** search, categories, tags, birthdays and an activity history (call, email, meeting, WhatsApp, note).
- **Relationship pulse:** Warm means contacted within 7 days, Cooling within 30 days, and Cold longer ago or never.
- **Pipeline:** drag deals between Lead, Qualified, Proposal, Won and Lost.
- **Tasks and calendar:** due dates, priorities, owners and birthday reminders on the calendar.
- **Finances:** income, expenses, balance and totals by category, in ₹.
- **Reports:** win rate, a simple forecast (40% of open deal value), sources and team figures.

## Data storage

| Key | Where | Contents |
|---|---|---|
| `pulsecrm.v1` | localStorage | CRM records and preferences |
| `pulsecrm.users` | localStorage | Accounts, with salted SHA-256 password hashes |
| `pid` | sessionStorage | Signed-in user |

## Backup and restore

As admin, open **Settings**, choose **Show backup** and copy the text somewhere safe. To restore, paste it back and choose **Restore**. User accounts are not included. **Show contacts CSV** gives the contact list for spreadsheets.

## Going to production

A real deployment needs a server, a database, server-side authentication and permission checks, and scheduled backups.
