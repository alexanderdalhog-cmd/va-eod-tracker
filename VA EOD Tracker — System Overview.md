# 📋 VA EOD Tracker — System Overview
**Alexander Dalhog | Development & Experience Manager | Workspaceco Outsourcing**
*Set up: March 18, 2026 | 50 Active VAs*

---

## What Was Built

You now have a fully automated EOD tracking system with three components working together:

| Component | What It Does |
|---|---|
| **Asana Project** | Your dashboard — tracks all 50 VAs, their submission status, and escalations |
| **Daily Reminder (4:30 PM PHT)** | Automatically emails all 50 VAs to submit their EOD by 5:00 PM |
| **Daily Gmail Scan (5:30 PM PHT)** | Checks your inbox, marks who submitted, escalates non-submitters, emails you a summary |

---

## Daily Flow (What Happens Automatically)

```
4:30 PM PHT  →  Reminder email sent to all 50 VAs
               "Please submit your EOD by 5 PM today"

5:00 PM PHT  →  EOD deadline (VAs send to their email, CC'ing you)

5:30 PM PHT  →  Gmail is scanned for all 50 VAs
               ✅ Submitted → Asana task updated as SUBMITTED
               🔴 No email found → Asana task flagged as MISSING
                                  → Follow-up email sent to VA
                                  → You receive a summary email with full compliance report
```

---

## Your Asana Dashboard — "📋 VA EOD Tracker"

The project has 6 sections:

| Section | Purpose |
|---|---|
| 🟡 Pending — Awaiting EOD | Starting state each day |
| ✅ Submitted Today | VAs auto-moved here after Gmail scan confirms submission |
| 🔴 Missing EOD — Escalated | VAs who missed + received follow-up |
| 📊 Weekly Compliance Reviews | Pre-scheduled weekly review tasks (every Friday) |
| ⚙️ System & Maintenance | Onboarding/offboarding VA task templates |
| 📌 VA Master Reference | Full list of all 50 VAs and their emails |

---

## Emails That Go Out Automatically

### 1. Daily Reminder (to each VA at 4:30 PM)
> Subject: `📋 EOD Reminder — Please Submit Your Report by 5:00 PM Today`
>
> Friendly tone — reminds them to CC you, gives them a loose format guide.

### 2. Follow-up Escalation (to non-submitters at 5:30 PM)
> Subject: `⚠️ EOD Not Yet Received — Action Required`
>
> Firm but respectful — asks them to submit ASAP or confirm if already sent.

### 3. Your Daily Summary (to you at 5:30 PM)
> Subject: `📊 EOD Compliance Summary — [Date]`
>
> Shows: ✅ Submitted list | 🔴 Missing list | Compliance % for the day.

---

## One-Click Manual Trigger

Want to fire the reminder blast manually at any time?

1. Open **Cowork** → **Scheduled Tasks** (sidebar)
2. Find **`eod-reminder-blast`**
3. Click **Run Now**

Same for the Gmail scan — find **`eod-gmail-scan-asana-update`** and run it on demand.

---

## Managing Your VA List

**Adding a new VA:**
1. Update your Active Team Members Excel file
2. Open the `eod-reminder-blast` and `eod-gmail-scan-asana-update` scheduled tasks
3. Add the new VA's name and email to both task prompts
4. The next automation run will include them

**Removing a VA:**
1. Update your Active Team Members Excel file
2. Remove them from both scheduled task prompts
3. Archive their task in Asana

---

## Your 50 Active VAs

| # | Name | Email |
|---|---|---|
| 1 | Angel Corpuz | angelc@workspacecooutsourcing.com |
| 2 | Angelica Joy De Jesus | angelicadj@workspacecooutsourcing.com |
| 3 | Arnold Tomonas | arnoldt@workspacecooutsourcing.com |
| 4 | Carmela Pablo | carmelap@workspacecooutsourcing.com |
| 5 | Catrine Ocampo | catrineo@workspacecooutsourcing.com |
| 6 | Charish Ann Japona | charishc@workspacecooutsourcing.com |
| 7 | Denille Zamora | devz@workspacecooutsourcing.com |
| 8 | Dhannica Medina | dhannicam@workspacecooutsourcing.com |
| 9 | Dianne Mabalot | diannem@workspacecooutsourcing.com |
| 10 | Elaine Amponin | elainea@workspacecooutsourcing.com |
| 11 | Endrick Ben Apostol | bena@workspacecooutsourcing.com |
| 12 | Faye Marielle Espinosa | fayee@workspacecooutsourcing.com |
| 13 | Grethel Lalaine Caballero | grethelc@workspacecooutsourcing.com |
| 14 | Hernan Sena | hernans@workspacecooutsourcing.com |
| 15 | Homer Superio | homers@workspacecooutsourcing.com |
| 16 | Jane Rolfmar De La Cruz | janed@workspacecooutsourcing.com |
| 17 | Jan Ian Ebarle | jane@workspacecooutsourcing.com |
| 18 | Janice Gabalfin | janiceg@workspacecooutsourcing.com |
| 19 | Jan Nicole Lorenzo | janl@workspacecooutsourcing.com |
| 20 | Jenalyn Tabuzo | jenalynt@workspacecooutsourcing.com |
| 21 | Jeremy Binwag | jeremyb@workspacecooutsourcing.com |
| 22 | Jezryl Recla | jezrylr@workspacecooutsourcing.com |
| 23 | Jhonett Marie Ricohermoso | jmr@workspacecooutsourcing.com |
| 24 | Joana Paladar | joanap@workspacecooutsourcing.com |
| 25 | Jyla Pino | jylap@workspacecooutsourcing.com |
| 26 | Kristienne Mae Roslin | kristienner@workspacecooutsourcing.com |
| 27 | Kristine Joy Alejandro | kristineja@workspacecooutsourcing.com |
| 28 | Lana Rose De Guzman | lanad@workspacecooutsourcing.com |
| 29 | Liezel Lea Mesias | liezelm@workspacecooutsourcing.com |
| 30 | Loulizerl Infante | loulizerli@workspacecooutsourcing.com |
| 31 | Ma. Grace Althea Carreon | mariagracec@workspacecooutsourcing.com |
| 32 | Maria Beatriz Paula Royeca | mariar@workspacecooutsourcing.com |
| 33 | Mariel Calimon | marielc@workspacecooutsourcing.com |
| 34 | Marie Lorbis | mariel@workspacecooutsourcing.com |
| 35 | Mark Anthony Cabrera | markanthonyc@workspacecooutsourcing.com |
| 36 | Mary Roxanne Mausic | marym@workspacecooutsourcing.com |
| 37 | Melleth Smiley Marcos | mellethm@workspacecooutsourcing.com |
| 38 | Michelle Clapano | michellec@workspacecooutsourcing.com |
| 39 | Michelle Ernest | michellee@workspacecooutsourcing.com |
| 40 | Monica Hernandez | monicah@workspacecooutsourcing.com |
| 41 | Mystee Oliveros | mysteeo@workspacecooutsourcing.com |
| 42 | Nica Roxas | nicar@workspacecooutsourcing.com |
| 43 | Nikki Mulato | nicolem@workspacecooutsourcing.com |
| 44 | Patricia Anne Bañares | patriciab@workspacecooutsourcing.com |
| 45 | Paul Adrian Agregado | paula@workspacecooutsourcing.com |
| 46 | Rio Dela Peña | carmenadp@workspacecooutsourcing.com |
| 47 | Sarah Balala | sarahb@workspacecooutsourcing.com |
| 48 | Shane Almazar | shobana@workspacecooutsourcing.com |
| 49 | Wilber Lorenzo Gundino | wilber@workspacecooutsourcing.com |
| 50 | Yvette Gaviola | yvetteg@workspacecooutsourcing.com |

---

*VA EOD Tracker System — Workspaceco Outsourcing | Built March 18, 2026*
