[← Back to Think Tank Home](../README.md)

# Practical Notes on Running Large-Scale Evaluation Workflows
**How to Keep Complex Operations Clean, Predictable, and Error-Free**

*Author: Maren Rau*  
*Note: These notes are based on my seven years of experience managing large-scale, multi-stakeholder evaluation and operations workflows (averaging 200+ concurrent projects per year). All specific names, platforms, and exact figures have been generalized.*

---

## 1. What This Is Really About

When you use standard Western SaaS tools to run complex, real-world operations, you quickly realize there is a gap between how the software expects people to behave and how people actually behave.

Software assumes everyone reads the instructions carefully, submits clean data on time, and follows every rule. Reality is much messier: people leave trailing spaces in email addresses, pick the wrong region, forget to click the final "Submit" button, send last-minute update requests, or ask questions that don't actually matter.

My role over the years has been to sit right in the middle—**turning messy, unpredictable real-world inputs into clean, reliable, and auditable results** without burning out the team.

---

## 2. Understanding How the Tool Actually Works

To run a large workflow smoothly, you have to look past the buttons on the screen and understand four basic mechanics of the system:

1. **Step-by-Step Statuses:** Every project moves through clear stages (`Draft → In Progress → Submitted → Approved → Evaluated`). Most operational rules are simply about controlling who can edit what at each stage.
2. **Role & View Separation:** Applicants, external reviewers, managers, and system owners all see different views. Keeping these permissions clean ensures internal notes and scores stay private.
3. **Using Tags Instead of Folders:** Rigid folders don't scale well. Using custom tags lets you slice hundreds of projects dynamically and match `N` reviewers to `M` projects in bulk.
4. **Background Batch Processing:** Bulk imports and notifications run in the background. They rely on exact spreadsheet headers, unique email addresses for deduplication, and automated text variables (like `{password_set_url}`) for sending invites.

---

## 3. My Four-Step Workflow (4D-Flow)

To get hundreds of projects and reviewers matched accurately without doing manual busywork, I stick to four simple steps:

### Step 1: Clean the Data Before Uploading
* Remove trailing spaces and hidden characters from names and emails so the system doesn't silently skip rows during import.
* Filter out duplicates, opt-outs, and incomplete entries before touching the upload button.
* Standardize formats (like international phone prefixes) and never delete or rename the official template headers.
* When two reviewers share the exact same name, clearly label their institution and unique email in the master sheet so they never get mixed up.

### Step 2: Sort by ID and Route in Bulk Using Tags
* Native assignment screens often sort long, messy project titles alphabetically while hiding ID numbers—making manual matching slow and error-prone.
* Instead, go to the main list, filter by one category at a time, and sort by **ID number from smallest to largest** so the screen matches your offline spreadsheet 1:1.
* Skip any internal test accounts or out-of-scope entries as you go down the list.
* Apply group tags in bulk, then go back to the assignment screen, filter by tag, and use `Select All` to assign reviewers in seconds.

### Step 3: Separate Edge Cases and Standardize Edits
* Handle the **98% normal cases** first. Put the **2% tricky edge cases** (wrong region, unsubmitted drafts, broken links) into a separate tracking list so they don't hold up the main schedule.
* When people ask to edit text fields after the deadline, don't accept full PDF files that force you to hunt for changes line by line. Ask them to reply directly in the email body using a simple format: `Section Name — Old text: "AAAA" → New text: "BBBB"`.
* Always keep a backup file (<800MB) alongside external video links just in case a link fails during review.

### Step 4: Keep One Master Log and Close the Loop
* Write down every manual change, exception, and file replacement in one master spreadsheet with clear dates and notes.
* Send short, clear confirmation emails once an update is done so applicants aren't left guessing.
* Double-check the final assigned counts against your master roster to make sure nothing slipped through the cracks.
* Share a clear written summary of the final numbers and skipped test entries with the team so everyone is on the same page.

---

## 4. Five Practical Habits That Save Time

1. **Ignore Harmless Noise:** If a colleague points out a minor visual difference (like fields appearing in a different order than in a printed guide) that has zero impact on the actual data or scoring, explain why it doesn't matter and leave the live system alone.
2. **Look at Things as Both a Builder and an Auditor:** Ask two questions: *Is this fast enough to scale?* and *If someone checks our records later, can we explain every decision clearly?*
3. **Check If the Story Matches the Work:** If an entry claims to be built from scratch with zero experience, yet looks like it was produced by a professional agency, take note and make sure live Q&A or deeper checks happen in the next round.
4. **Make the Sender Do the Formatting:** Clear instructions save hours. Asking for exact `Before → After` text in an email body prevents copy-paste mistakes.
5. **Hand Over Clean Status, Keep Your Own Playbook:** When wrapping up a role, leave behind accurate spreadsheets, clean accounts, and clear status notes—while keeping your personal checklists and methods in your own toolkit.

---

## 5. Five Real-World Lessons from the Field

### Lesson 1: Silent Skips During Bulk Imports
* **What happened:** While importing 100+ reviewer accounts, a few emails had accidental spaces at the end. The background importer didn't show an error—it simply skipped those rows silently.
* **Takeaway:** Never trust raw spreadsheets. Always run a quick space-trimming and duplicate check before importing.

### Lesson 2: Why ~2% of Records Always Miss Standard Filters
* **What happened:** Out of 350+ valid projects, about 98% showed up normally. The remaining ~2% were hidden because someone picked `Global` instead of the local region, uploaded everything into a draft without clicking `Submit`, or picked the wrong category. Meanwhile, a few internal test accounts were sitting in the active pool.
* **Takeaway:** Standard filters only catch standard behavior. Always compare the system's total count against your offline master list to spot the missing 2%.

### Lesson 3: Long Explanations vs. Simple Facts
* **What happened:** A team sent a 600-word emotional email explaining why they missed a deadline and how hard they worked, while burying their actual request at the very end. Meanwhile, their materials looked far more polished than a typical beginner team's work.
* **Takeaway:** Separate the emotion from the practical request. Fix what is allowed under the rules, keep a neutral note for the evaluators, and let live interviews test the real depth of the team.

### Lesson 4: Don't Touch a Working System for Cosmetic Differences
* **What happened:** After 350+ projects were already assigned to reviewers, a teammate worried that the online form fields were listed in a different order than in the offline handbook.
* **Takeaway:** Since every box had a clear label and reviewers scored the overall content rather than the layout, changing the live system would have created real risk for zero benefit. Know when to say "this is fine as is."

### Lesson 5: Turning Messy PDF Edits into Simple Email Text
* **What happened:** Teams asking for post-deadline text edits initially sent full revised PDFs, which meant manually comparing ten different paragraphs one by one.
* **Takeaway:** Setting a simple rule—*"Reply in the email body with Question Number, Old Text, and New Text by tonight"*—cut the editing time down to two minutes per team.
