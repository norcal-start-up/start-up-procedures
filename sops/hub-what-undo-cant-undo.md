# What Undo Can't Undo

Most mistakes in the Start-Up Hub can be fixed in under a minute. A few can't. This page tells you which is which, and what to do first.

> **Made a mistake just now? Do these in order.**
> 1. **Stop.** Don't try a second fix on top of the first one.
> 2. **Press Ctrl + Z** (Cmd + Z on a Mac) if you're still on the same page. It reverses your last few edits.
> 3. **Job detail changed?** Open **Service Setup > Job Changes**, find the row, and tick **Undo**.
> 4. **Still broken, or it's in the red table below?** Message the Hub owner before changing anything else. Say what you changed, where, and about what time.

<div class="clear"></div>

<details class="accordion"> <summary>What Undo CAN fix</summary> <div class="accordion-body">

The **Undo** box on the **Job Changes** page puts back one job detail exactly as it was. It works for these fields on any job:

Job Name, Job Number, Status, Job Type, Site Address, Commissioning In Scope, Notes, Job Start, Deadline, Job Category, Lead Tech, Assigned Crew, Project Manager, Official Job Name, Contract Type, Customer, Project Coordinator, City, Warranty Start, and Warranty Term.

- **Who changed it** and **when** are on every row, so you can see what happened before you undo it.
- **Rows are kept for 90 days.** After that, the history is gone.

</div> </details>

<details class="accordion" open> <summary>What Undo CAN'T fix (and what to do instead)</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>If you…</th><th>What happens</th><th>What to do</th></tr></thead>
<tbody>
<tr><td>Changed a job more than 90 days ago</td><td>The history row was deleted on day 91.</td><td>Fix the field by hand on the Job Tracker.</td></tr>
<tr><td>Ticked or unticked a checklist item</td><td>Checklists aren't tracked on Job Changes.</td><td>Tick it back by hand on <strong>Job Checklists</strong>.</td></tr>
<tr><td>Moved, deleted, or edited a booking on the calendar</td><td>Bookings aren't tracked on Job Changes.</td><td>Ctrl + Z right away. Otherwise re-book it by hand.</td></tr>
<tr><td>Changed a crew member, holiday, tool, or email setting</td><td>Only job details are tracked.</td><td>Ctrl + Z right away. Otherwise change it back by hand.</td></tr>
<tr><td>Set a job to <strong>Active</strong> by mistake</td><td>Undo puts the status back, but the checklist and Coverage Board dates it created stay. The dates clear overnight. The checklist stays on the job.</td><td>Undo the status. Leave the checklist alone: it's harmless and is reused if the job goes Active later.</td></tr>
<tr><td>Did anything that sent an email</td><td>Emails can't be unsent.</td><td>Send a short correction to whoever got it.</td></tr>
<tr><td>Want to undo a status that was changed before a dropdown option was renamed</td><td>Undo may look for the old name, which no longer exists, and fail.</td><td>Set the status by hand.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion" open> <summary>🛑 Permanent changes: ask before you do these</summary> <div class="accordion-body">

These can't be reversed by you, by Undo, or (sometimes) at all. If you think one of these needs doing, read [Changing the System Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md) first, or ask the Hub owner.

<div class="table-scroll">
<table>
<thead><tr><th>Change</th><th>Why it's permanent</th><th>If it already happened</th></tr></thead>
<tbody>
<tr><td><strong>Deleting a job, crew member, or other record</strong></td><td>Its links to bookings, checklists, and history break.</td><td>Ctrl + Z immediately. If you've left the page, tell the Hub owner today.</td></tr>
<tr><td><strong>Deleting a dropdown option</strong> (for example a Status or Role)</td><td>Every record that had it goes blank. Airtable doesn't remember which records those were.</td><td>Tell the Hub owner today. Don't re-add the option yourself: that won't refill the blanks.</td></tr>
<tr><td><strong>Deleting a field (column)</strong></td><td>Its data disappears from every record, and anything that used it stops working.</td><td>Tell the Hub owner right away. Deleted fields can be restored from Airtable's trash for a short time only.</td></tr>
<tr><td><strong>Renaming a protected dropdown option</strong> (Active, Archived, Set Status, Add Warranty, Under Warranty, Superintendent, Service Manager)</td><td>Automations look for these exact words and quietly stop working.</td><td>Rename it back to the exact spelling. That fully fixes it.</td></tr>
<tr><td><strong>Turning off an automation</strong></td><td>Anything that happens while it's off is skipped for good. Turning it back on doesn't catch up.</td><td>Turn it back on, then ask the Hub owner to check what was missed.</td></tr>
<tr><td><strong>Restoring the base from a snapshot</strong></td><td>It creates a separate copy. Links, logins, and automations don't come with it.</td><td>Hub owner only, last resort.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>Why some things can't be undone</summary> <div class="accordion-body">

- **Job Changes only watches job details.** Watching every table would slow the Hub down and fill it with noise, so it tracks the fields people actually need back.
- **Automations act on what they see, once.** When a job goes Active, the checklist is created right then. Undoing the status changes the status, not what already happened because of it.
- **Deleting is different from changing.** A changed value still has a record to go back to. A deleted record or option has nothing to go back to.

</div> </details>
