![Coaching Ji logo](Coaching-Ji-logo.png)

# Coaching Ji

**Coaching Centre Management System**

Manages batches, students, attendance, tests and fees of a coaching centre.

Coaching Ji runs on **Android phones** and **Windows PCs**, keeps working **without internet**, and shares your organisation's data safely between everyone who uses it.

---

## Who is it for?

Everyone in your organisation gets a role, and sees only what that role needs.

| Role | What they can do |
|---|---|
| **Organisation Admin** | Everything: courses, batches, students, fees, tests, users and reports. |
| **Centre Head** | Whole centre: approvals (fee waivers), reports, all records. |
| **Faculty** | Own batches: marks class attendance, sets tests, enters marks, shares study material. |
| **Counsellor / Front Office** | Enquiries, follow-ups and admissions; sees courses, batches and students. |
| **Accountant** | Fees: instalments, receipts, dues and reminders. |
| **Student / Parent** | Own attendance, results and fees; study material. |

---

## What you can manage

Coaching Ji has 9 main areas:

- **Courses**
- **Batches**
- **Enquiries**
- **Students**
- **Class attendance**
- **Tests**
- **Test results**
- **Fees**
- **Study material**

### Courses

**You record:** Course, Course fee, Duration (months), Description, Status.
- **Status:** Active / Inactive
- **Shows what belongs to it:** batches, on the same screen.

### Batches

**You record:** Batch, Course, Timing, Faculty, Faculty mobile, Capacity, Start date, End date, Status.
- **Status:** Planned / Running / Completed
- **Linked to:** course, so you pick them from a list instead of retyping.
- **Shows what belongs to it:** students, tests, study material, on the same screen.

### Enquiries

**You record:** Name, Mobile, Course interested in, Batch, Source, Enquiry date, Follow-up date, Status, Notes.
- **Source:** Walk-in / Phone / Website / Referral / Social media / Other
- **Status:** New / Follow-up / Admitted / Lost
- **Linked to:** course, batch, so you pick them from a list instead of retyping.
- **Colour-coded rows:** light red when overdue or expired, orange when due soon, green when fine.
- **One-tap actions:** “Admit as student”, “Mark lost”.

### Students

**You record:** Student name, Batch, Student ID, Parent / guardian, Parent mobile (parent logs in with this), Student mobile, Joining date, Documents received, Status.
- **Status:** Active / Completed / Dropped
- **Linked to:** batch, so you pick them from a list instead of retyping.
- **Colour-coded rows:** light red when overdue or expired, orange when due soon, green when fine.
- **Shows what belongs to it:** attendance, results, fees, on the same screen.

### Class attendance

**You record:** Date, Batch, Student, Status, Remarks.
- **Status:** Present / Absent / Late
- **Linked to:** batch, student, so you pick them from a list instead of retyping.
- **Colour-coded rows:** light red when overdue or expired, orange when due soon, green when fine.

### Tests

**You record:** Test, Batch, Date, Syllabus, Maximum marks.
- **Linked to:** batch, so you pick them from a list instead of retyping.
- **Shows what belongs to it:** marks, on the same screen.

### Test results

**You record:** Test, Student, Marks obtained, Rank, Remarks.
- **Linked to:** test, student, so you pick them from a list instead of retyping.

### Fees

**You record:** Student, Fee type, Amount, Due date, Paid on, Payment mode, Status, Waiver reason.
- **Fee type:** Admission fee / Instalment / Exam fee / Material / Other
- **Payment mode:** Cash / UPI / Bank transfer / Cheque / Card / Other
- **Status:** Due / Paid / Waived
- **Linked to:** student, so you pick them from a list instead of retyping.
- **Numbered automatically:** COA-yyyy-nnn.
- **Colour-coded rows:** light red when overdue or expired, orange when due soon, green when fine.
- **One-tap action:** “Collect fee”. Available to: Organisation Admin, Centre Head, Accountant.
- **One-tap action:** “Waive”. Available to: Organisation Admin, Centre Head.

### Study material

**You record:** Title, Batch, Type, Link, Details, Submit by (assignments).
- **Type:** Notes / Assignment / Link / Video
- **Linked to:** batch, so you pick them from a list instead of retyping.
- **Colour-coded rows:** light red when overdue or expired, orange when due soon, green when fine.

### Highlights

Beyond simple record keeping, Coaching Ji includes:

- Enquiries with follow-up alerts and one-tap admission.
- Courses.
- Batches (capacity).
- Students (parent logs in with the parent mobile).
- Whole-class attendance screen with attendance % and low-attendance alert (75%).
- Tests with automatic ranks.
- Fees with receipts.
- Dues.
- Overdue alerts and head-only waiver.
- Study material.
- 8 reports.

---

## Alerts that tell you what needs attention

Rows are colour-coded, and an alerts screen lists everything that needs attention. It is worked out on your own device, so it works offline too.

- 🔴 **Light red**: Fee overdue / low attendance. Instalment unpaid past due date or attendance below the limit.
- 🟠 **Orange**: Due soon. Instalment due within the alert period.
- 🟢 **Green**: Regular. Paid and attending.

---

## Dashboard, search and reports

- **Dashboard:** the figures that matter at a glance, items that need attention, and shortcuts to every area.
- **Search:** one search box across everything you are allowed to see.
- **8 ready-made reports:**

  - Enquiry to admission conversion
  - Batch strength
  - Attendance summary
  - Absentees (to inform parents)
  - Test results
  - Fee collection
  - Fee dues
  - Faculty workload

  Choose a report and a period, view it on screen, or download it as **Excel, PDF or CSV**.

---

## Who can see and change what

*Edit* means the role can add and change records; *View* means read-only.

| Module | Organisation Admin | Centre Head | Faculty | Counsellor / Front Office | Accountant | Student / Parent |
|---|---|---|---|---|---|---|
| Courses | Edit | Edit | View | View | View | View |
| Batches | Edit | Edit | View | View | View | View |
| Enquiries | Edit | Edit | – | Edit | – | – |
| Students | Edit | Edit | View | Edit | View | View |
| Class attendance | Edit | Edit | Edit | View | View | View |
| Tests | Edit | Edit | Edit | View | View | View |
| Test results | Edit | Edit | Edit | View | View | View |
| Fees | Edit | Edit | – | – | Edit | View |
| Study material | Edit | Edit | Edit | View | View | View |

People can be assigned to specific centres, and then see only the records of the centres they belong to. This is checked on the device **and again** in the organisation's shared sheet, so hiding a screen is never the only protection.

---

## Works without internet

Every phone and PC keeps its own copy of your data. You can add and change records anywhere, with or without a connection. When the internet is available, the app shares changes with your organisation's **own Google Sheet**, which holds the shared copy. There is no other server and no subscription server to depend on.

If two people change the same record at the same time, the app shows both versions **side by side** and lets you choose which to keep. Nothing is overwritten silently.

---

## Signing in (no passwords to remember)

1. **The administrator sets up the organisation once.** Choose *I am the admin*, enter your mobile number, name and organisation name, and connect the organisation's own Google Sheet by pasting a small script (an in-app guide walks you through it, with a *Copy script* button). The organisation is created and an **invite code** is shown.
2. **Each team member asks for access.** Choose *I am a user*, enter your mobile number, name and the invite code, and tap *Request access*.
3. **The administrator approves** the request under *Users & roles* and gives the person one or more roles.
4. From then on the app **opens straight in**. Each approved device keeps its own secret key; the shared sheet stores only a fingerprint of it.

The administrator can approve or reject requests, change roles, disable a person who has left, sign everyone out of every device, and recover the organisation on a new phone or PC with the admin key.

---

## Backup, history and your data

- **Password-protected backups:** create an encrypted backup of everything on your device, store it wherever you like, and check that it can be restored.
- **Change history:** an audit log records who changed what, and when.
- **Your own logo and organisation name:** the administrator can set them in the app.
- **Your data is yours:** it lives on your devices and in your own Google Sheet.

---

## Where things stand today

The **Android app** and the **Windows app** are both built (27 Nov 2026) and have passed our automated checks of the screens, forms, reports and business rules, and of the permission rules in the shared sheet.

**What this means for you**

- The Android app is a ready-to-install file and the Windows app is a ready-to-run folder. Neither is in the Google Play Store or the Microsoft Store yet.
- We have not yet tried them on real devices in the field. If you would like to pilot it with your team, contact us.

**Not included yet**

- SMS / WhatsApp reminders to parents
- Fee plan generator
- Progress-report PDF

---

## Frequently asked questions

**Do we need internet to use Coaching Ji?**  
No. Everything works offline. Internet is only needed to share changes between devices.

**Where is our data stored?**  
On each device, and in a Google Sheet that belongs to your organisation. We do not keep your data on our servers.

**Can several people use it at once?**  
Yes. Each person is approved by the administrator and given a role. Changes are shared when devices connect.

**What if someone leaves the organisation?**  
The administrator disables the account, and can sign that person out of every device.

**We have more than one centre. Can each see its own records?**  
Yes. Assign people to a centre and they see only that centre's records.

**Can I take my data out?**  
Yes. Every report can be downloaded as Excel, PDF or CSV, and encrypted backups can be created at any time.

**Is there an iPhone version?**  
Not yet. Today there are Android and Windows apps.
