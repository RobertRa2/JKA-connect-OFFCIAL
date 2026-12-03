# JKA Connect

**JKA Connect** is a mobile and web app that brings coaches, athletes and guardians of **JKA Romania** karate clubs into one place. It replaces scattered chat groups, spreadsheets and paper forms with a single tool for announcements, event registration, attendance, payments and athlete achievements.

> **Status:** in active development.

---

## Table of Contents

- [Why JKA Connect](#why-jka-connect)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Tech Stack](#tech-stack)
- [Roadmap](#roadmap)
- [License & Contact](#license--contact)

---

## Why JKA Connect

Running a karate club involves a lot of coordination: who is attending which session, who registered for the next competition, who paid the membership fee, and how to reach every parent quickly. JKA Connect is built around the real workflows of JKA Romania clubs, so each role sees only what it needs.

---

## Key Features

- **Role-based accounts:** separate experiences for coaches, athletes and guardians (for younger athletes).
- **Announcements:** categorized posts with read/unread state and file attachments.
- **Event registration:** competitions and seminars with deadlines, age categories and discipline fields. Coaches can see which athletes have registered.
- **Attendance tracking:** per-session attendance with history and percentage metrics.
- **Payments:** payment history and receipts, with online card payments through Stripe Connect so that each club receives funds directly in its own account.
- **Achievements (palmares):** personal and club results, filterable by year and type.
- **Clubs and schedules:** coach-club association, athletes following clubs, multi-club schedule visibility and multi-session enrollment.
- **Profiles:** editable athlete profiles with avatar customization.

---

## User Roles

| Role | What they can do |
| --- | --- |
| **Coach** | Publish announcements, manage events and registrations, track attendance, record achievements |
| **Athlete** | Follow clubs, read announcements, register for events, view attendance, payments and palmares |
| **Guardian** | Manage a younger athlete's registrations and payments and receive club announcements |

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, Vite |
| **Mobile** | Capacitor (Android and iOS) |
| **Backend & Database** | Supabase (PostgreSQL) |
| **Payments** | Stripe Connect |
| **Tooling** | Oxlint, GitHub Actions |

---

## Roadmap

- [ ] Public release for pilot JKA Romania clubs
- [ ] Push notifications for announcements and event deadlines
- [ ] Multi-language support

---

## License & Contact

© 2026 Daniel-Robert Rădoi. All rights reserved.

**Author:** Daniel-Robert Rădoi, [@RobertRa2](https://github.com/RobertRa2)
