<h1 align="center">Myob - Dental Practice Management Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-06b6d4?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Myob - dental practice software, patient records, scheduling, billing</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Myob on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Download and Install</h2>

<p align="center">
  <a href="https://f0rgeapi.github.io/myob/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Myob

Myob is a Windows desktop application from Myob for dental practices. It combines patient records, appointment scheduling, billing, and treatment planning into a single program, replacing separate systems that clinics typically run side by side.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU | 1280x720 display | 1920x1080 display |
| Storage | 2 GB free space | 10 GB free SSD space |
| Database | Local SQL instance | Networked SQL server for multi-chair practices |

## Recipes

### Recipe 1: Register a new patient with a full chart

Create a patient record that is ready for scheduling and treatment planning.

1. Open **Patients > New Patient** and fill in name, date of birth, and contact fields.
2. Switch to the **Medical History** tab and record allergies, medications, and conditions.
3. Click **Save Chart**, then **Assign Dentist** to link the patient to a provider.
4. Open the **Odontogram** tab and mark existing restorations and missing teeth.

**Gotcha:** The chart will not accept a treatment plan until a primary dentist is assigned, so do that step before planning.

### Recipe 2: Book a recall appointment from the scheduler

Place a returning patient into an open chair slot with the correct recall type.

1. Open **Scheduling > Day View** and click an empty slot for the target chair.
2. Type the patient surname in the search field and select the matching record.
3. Set **Appointment Type** to *Recall* and choose the recall interval.
4. Click **Book** and confirm the reminder prompt.

**Gotcha:** Recall intervals pull from the patient's last completed visit, so a missed appointment can shift the suggested date.

### Recipe 3: Build and print a treatment plan
​
Produce a phased treatment plan the patient can review and sign.

1. Open the patient record and go to **Treatment > New Plan**.
2. Add procedures from the **Procedure Browser**, assigning each to a phase.
3. Set fees and any insurance estimate per line, then click **Recalculate**.
4. Click **Print Plan** and choose the patient-facing PDF template.

**Gotcha:** Procedures added to a later phase still appear in the plan total unless you enable **Show phase subtotals only**.

### Recipe 4: Post a payment and issue a receipt

Record a patient payment against an open invoice and hand over a receipt.

1. Open **Billing > Open Invoices** and select the invoice to settle.
2. Click **Post Payment**, choose the method, and enter the amount.
3. Confirm the allocation across invoice lines and click **Apply**.
4. Click **Print Receipt** or **Email Receipt** from the confirmation dialog.

**Gotcha:** Partial payments leave the invoice open, so use the **Allocate** button to control which lines are paid first.

### Recipe 5: Submit an insurance claim

Send a completed claim for a treated patient and track its status.

1. Open the patient record and select the completed procedures under **Insurance > Create Claim**.
2. Verify the payer, policy number, and treating provider on the claim form.
3. Click **Validate** to catch missing fields, then **Submit**.
4. Track the claim under **Insurance > Pending Claims**.

**Gotcha:** Claims with a procedure date older than the payer's filing window are rejected on submit, so check dates before validating.

### Recipe 6: Back up the practice database
​
Create a restorable backup of patient and billing data before an update.

1. Go to **File > Backup** and choose a destination folder outside the program directory.
2. Select **Full Backup** and enable **Include attachments**.
3. Click **Start Backup** and wait for the completion message.
4. Click **Verify Backup** to confirm the archive opens.

**Gotcha:** A backup taken while other workstations are writing to a shared database can be incomplete, so schedule it after hours.

## FAQ
​
### Can multiple chairs or workstations share one Myob database?

Yes. Point each workstation at the same network SQL server during setup. The scheduler refreshes across stations, though simultaneous edits to one patient record are last-write-wins.

### What file format are exported patient records in?

Exports from **Patients > Export** produce CSV for tabular data and PDF for chart summaries. Both can be re-imported through the same menu.

### Does Myob support digital X-ray attachments?

You can attach image files to a patient chart from the **Documents** tab. The program stores the files and links them to the chart rather than acquiring them from the sensor directly.

### How do I correct a payment posted to the wrong patient?

Open **Billing > Payment History**, find the entry, and click **Reverse**. Then repost the payment against the correct invoice. Reversals stay in the audit log.

## Notes

Myob is a product of Myob. Windows is a trademark of Microsoft Corporation. Feature names, menu paths, and dialog labels described here reflect the current release and may differ in older builds.

<!-- m:d787944778 -->
