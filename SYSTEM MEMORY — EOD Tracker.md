# VA EOD Tracker — System Memory
**Last Updated:** March 19, 2026
**Owner:** Alexander Dalhog, Development & Experience Manager
**Org:** Workspaceco Outsourcing | 50 Active VAs

---

## THE 3-STATE TRACKING SYSTEM

| State | Label | Trigger | Asana Priority | Credit |
|---|---|---|---|---|
| ✅ | SUBMITTED | Email in inbox by 5:30 PM, body confirms today's date | Low | Full |
| 🟠 | LATE SUBMISSION | Email arrives after 5:30 PM or before 9 AM next day, body confirms yesterday's date | Medium | Partial |
| 🔴 | MISSING | No email found by 5:30 PM scan AND not recovered by 9 AM next day | High | None |

---

## AUTOMATION SCHEDULE (Mon–Fri, PHT)

| Time | Task ID | What It Does |
|---|---|---|
| 9:00 AM | `eod-morning-catchup-scan` | Checks yesterday's MISSING VAs for late submissions (before 9 AM). Updates Asana to 🟠 LATE if found. Emails Alexander morning summary. |
| 1:00 PM | `eod-reminder-blast` | Creates Gmail draft → To: Alexander (self), BCC: all 50 VAs. Plain text. Reminds VAs to submit by 5 PM and to BCC Alexander. Flags the date-range subject issue. |
| 5:30 PM | `eod-gmail-scan-asana-update` | Full Gmail scan (3-layer: sender, subject keywords, body date). Updates Asana with 3 states. Sends follow-up to MISSING VAs. Sends Alexander daily compliance summary. |

---

## KEY RULES

- **BCC Required:** VAs must BCC `alexanderd@workspacecooutsourcing.com` on all EODs
- **Date in Body:** VAs using weekly subject ranges (e.g., "16–20 March") MUST write today's date inside the email body
- **Late Window:** Missing VAs have until 9:00 AM the following morning to submit for partial credit
- **Weekend:** Monday 9 AM scan checks Friday's missing VAs. No scans on Sat/Sun.
- **Detection:** Scanner searches by sender email (not CC/BCC field) — catches BCC'd emails correctly
- **Body Verification:** Multiple date formats checked: "March 18, 2026" / "18 March 2026" / "18-03-2026" / "18/03/2026" / "2026-03-18"

---

## ASANA PROJECT: "📋 VA EOD Tracker"

**Sections:**
- 🟡 Pending — Awaiting EOD
- ✅ Submitted Today
- 🔴 Missing EOD — Escalated
- 📊 Weekly Compliance Reviews
- ⚙️ System & Maintenance
- 📌 VA Master Reference (all 50 VAs + emails)

---

## PUBLIC SILHOUETTE DASHBOARD

**File:** `VA EOD Compliance Dashboard.xlsx` (upload to Google Sheets, share as view-only)

**Sheet 1 — 📊 Live Dashboard (Public VA View):**
- 50 👤 silhouette icons in a 5×10 grid
- 🟢 Green = Submitted | 🟠 Orange = Late | 🔴 Red = Missing | ⬜ Gray = Pending
- No VA names visible — silhouettes only (anonymized)
- Stats cards: Submitted / Late / Missing / Compliance % / Team Streak
- Weekly compliance rate bar

**Sheet 2 — 📋 VA Status Log (Alexander updates this):**
- All 50 VAs with Status column: Submitted | Late | Missing | Pending
- Dashboard stat cards pull from this sheet via COUNTIF formulas

**Sheet 3 — 📈 Weekly Summary:**
- Week-by-week compliance rates
- Team streak counter (consecutive days at 80%+ compliance)
- Linked to Live Dashboard

---

## EMAIL TEMPLATES

**Reminder (1 PM, plain text, BCC all 50 VAs):**
- Subject: "EOD Due at 5:00 PM Today — [Day], [Date]"
- Body: Plain text with emoji + ━━━ dividers
- BCC format: To = Alexander (self), BCC = all 50 VAs

**Escalation (5:30 PM, to MISSING VAs only):**
- Subject: "EOD Not Yet Received — [Date]"
- Mentions the 9 AM late submission window

**Morning Catch-Up Summary (9 AM, to Alexander):**
- Subject: "🌅 Morning EOD Catch-Up Summary — [Yesterday's Date]"
- Lists: Late Submissions found + Still Missing

**Daily Compliance Summary (5:30 PM, to Alexander):**
- Subject: "EOD Compliance Summary — [Date]"
- Shows: Submitted / Late / Missing counts + rates

---

## VA MASTER LIST (50 Active VAs)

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
