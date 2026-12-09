# Job Statuses, Start to Finish

Every job has one **Status**. Most changes happen on their own. You only set a status by hand at three points: when a new job arrives, when work pauses, and when you enter its warranty.

> **What do I need to do?**
> 1. **New job shows Set Status?** Open it and pick **Backlog** (booked, not started) or **Active** (work underway).
> 2. **Job shows Add Warranty?** Open it and fill in **Warranty Start** and **Warranty Term**. The status moves to Under Warranty by itself.
> 3. **Work paused?** Set **On Hold**. Set it back to Active when work restarts.
>
> Everything else happens automatically.

<div class="clear"></div>

<details class="accordion" open> <summary>Every status, in order</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>Status</th><th>What it means</th><th>How it gets here</th><th>What happens next</th></tr></thead>
<tbody>
<tr><td><strong>Set Status</strong></td><td>Nobody has looked at it yet. A Status needs to be added.</td><td>Added by the monthly job-list import</td><td>You pick Backlog, Active, On Hold, etc.</td></tr>
<tr><td><strong>Backlog</strong></td><td>Booked, not started.</td><td>You set it</td><td>Turns Active <strong>by itself</strong> once the job has a Job Number, a Lead Tech, and a PM.</td></tr>
<tr><td><strong>Active</strong></td><td>Work is underway.</td><td>You set it, OR Automatically (see Backlog).</td><td>Gets its full SOP checklist and Coverage Board dates right away.</td></tr>
<tr><td><strong>On Hold</strong></td><td>Paused (owner hold, waiting on equipment, etc.).</td><td>You set it</td><td>Drops off the Coverage Board overnight. Set Status to Active to resume. The checklist stays.</td></tr>
<tr><td><strong>Add Warranty</strong></td><td>Every checkpoint is closed (100%). Warranty dates are needed.</td><td>Automatic at 100%</td><td>You enter Warranty Start and Warranty Term.</td></tr>
<tr><td><strong>Under Warranty</strong></td><td>Job is done and under warranty.</td><td>Automatic once both warranty fields are filled</td><td>Archives itself the day after <strong>Warranty End</strong>.</td></tr>
<tr><td><strong>Archived</strong></td><td>Finished, warranty over. Kept for the record.</td><td>Automatic</td><td>Nothing. You can still open it, and you can <a href="sop.html?role=supervisor&file=sops%2Fhub-restore-archived-job.md">restore it</a> any time.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>Warranty: the details</summary> <div class="accordion-body">

- **Warranty End** is calculated for you, to the exact anniversary: 1/15/2026 + 1 Year = 1/15/2027.
- **The job archives the next morning** after Warranty End.
- **Warranty dates already in the past?** The job goes straight to Archived as soon as you enter them.
- **Cleared a warranty date by mistake?** The job drops back to **Add Warranty** until both fields are filled again.
- **No warranty on this job?** Set the status to **Archived** by hand.
- **Need a new term length** (like 4 Year)? Add it to the Warranty Term dropdown with the same spelling pattern: a number, a space, then "Year". See [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md).

</div> </details>

<details class="accordion"> <summary>Things that surprise people</summary> <div class="accordion-body">

- **A Backlog job turned Active on its own.** It got a Job Number, a Lead Tech, and a PM. That's on purpose. Set it back to Backlog if work really hasn't started, and remove the Lead Tech until it does.
- **Unticking a checkpoint doesn't reopen a finished job.** If a job really reopens, set its status back to Active by hand.
- **Setting a job back to Active doesn't create a second checklist.** It reuses the one it has.
- **Training and Internal jobs** never get a checklist or Coverage Board dates, whatever their status.

</div> </details>

<details class="accordion"> <summary>Don't rename these statuses</summary> <div class="accordion-body">

The Hub's automations look for these exact words: **Set Status, Active, Add Warranty, Under Warranty, Archived**. Renaming one is caught within the hour by the system alert email, which explains how to put it back. If you truly need different wording, follow [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md) first.

</div> </details>
