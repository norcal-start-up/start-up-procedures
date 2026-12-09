# Changing the Hub Safely

**For paid seats.** Adding a field, renaming something, or changing a page is usually safe. A few changes quietly break things for everyone. This page tells you which is which.

> **The five rules**
> 1. **Adding is safe. Deleting is not.** Add fields, options, pages, and tabs freely. Never delete a field, table, or dropdown option without checking this page first.
> 2. **Field and table names are safe to change.** Dropdown option names sometimes aren't (see the list below).
> 3. **Fields starting with "zz" are machinery.** Don't edit, rename, or delete them, even if they look useless.
> 4. **Change layouts in draft, then Publish.** Nobody sees a layout change until you publish, so check it first.
> 5. **Got a system alert email after a change?** Follow it. It says exactly how to put things back.

<div class="clear"></div>

<details class="accordion" open> <summary>Safe, careful, or don't</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>✅ Safe any time</th><th>⚠️ Careful: read the linked page first</th><th>🛑 Don't (ask first)</th></tr></thead>
<tbody>
<tr><td>
Add a field<br>
Rename a field or table<br>
Add a dropdown option<br>
Rename a Role<br>
Add, rename, hide, or reorder interface pages<br>
Add tabs, dropdowns, or sections to a page<br>
Show or hide fields on a page<br>
Edit job, crew, or booking data
</td><td>
<a href="sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md">Rename a dropdown option</a> other than Role<br>
<a href="sop.html?role=supervisor&file=sops%2Fhub-automations.md">Turn an automation off</a><br>
Change a formula field<br>
Edit the Master Job Checklist (changes future jobs only)<br>
Change who has access
</td><td>
Delete a field, table, or dropdown option<br>
Touch any field starting with "zz"<br>
Edit an automation's steps or script<br>
Delete jobs or crew members (retire them instead)<br>
Restore the base from a snapshot<br>
Delete an interface
</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion" open> <summary>Words not to change</summary> <div class="accordion-body">

Automations and formulas look for these dropdown options **by their exact wording**. Renaming one stops something from working. The hourly system check catches it and emails you the fix.

<div class="table-scroll">
<table>
<thead><tr><th>Where</th><th>Keep exactly</th><th>If renamed…</th></tr></thead>
<tbody>
<tr><td>Jobs > Status</td><td>Set Status, Active, Add Warranty, Under Warranty, Archived</td><td>Checklists, Coverage Board dates, import, warranty, and archiving stop working.</td></tr>
<tr><td>Jobs > Job Type</td><td>Start-Up Job, Training, Internal</td><td>Start-up jobs stop getting checklists and Coverage Board dates.</td></tr>
<tr><td>Assignments > Type</td><td>Job, Training, Internal, Out, Holiday, Unassigned</td><td>Calendar colors and labels break, and bookings stop counting on the Coverage Board.</td></tr>
<tr><td>Crew > Team</td><td>Start-Up, Service</td><td>Techs drop out of the forecast, Coverage Board, and holidays.</td></tr>
<tr><td>Crew > Union Local, Holidays > Locals</td><td>38, 159, 342, 343, 393, 447, 467, Non-Union</td><td>That local's techs lose their paid holidays.</td></tr>
<tr><td>Holidays > Agreement, Rule Type</td><td>Every current option</td><td>Holidays land on the wrong people or wrong dates.</td></tr>
<tr><td>Jobs > Warranty Term</td><td>The pattern "number + space + Year"</td><td>Warranty End can't be calculated.</td></tr>
</tbody>
</table>
</div>

**Safe to rename:** Crew > Role (the Hub uses a fixed code behind the scenes), and any dropdown not in this table.

</div> </details>

<details class="accordion"> <summary>Why field names are safe but option names aren't</summary> <div class="accordion-body">

Every field and table in Airtable has a hidden permanent ID. The Hub's automations and formulas point to that ID, not the name, so you can rename a field and everything follows.

Dropdown options are different. Formulas can only read an option's **wording**. So when a formula checks "is this job Active?", renaming Active to "In Progress" makes the check fail, even though every job kept its value.

</div> </details>

<details class="accordion"> <summary>What depends on what</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>If you change…</th><th>It affects…</th></tr></thead>
<tbody>
<tr><td>A job's Status</td><td>Checklist creation, Coverage Board dates, dashboard counts, forecast emails, warranty, and archiving</td></tr>
<tr><td>A job's Job Number, Lead Tech, or PM</td><td>Backlog jobs turn Active once all three are filled</td></tr>
<tr><td>A job's Job Number</td><td>The next import adds the old number back as a new job if it's still on the master list</td></tr>
<tr><td>A tech's Team, Union Local, or Active</td><td>Holidays, calendar colors, Coverage Board, and forecasts</td></tr>
<tr><td>A tech's Supervisor</td><td>Which forecast email they're in</td></tr>
<tr><td>The Master Job Checklist</td><td>Only jobs that turn Active after the change. Existing checklists stay as they are.</td></tr>
<tr><td>Holidays</td><td>Every matching tech's calendar, about 90 days ahead</td></tr>
<tr><td>A Supervisor's email</td><td>Where forecasts and system alerts go</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>After a deliberate change: tell the system check</summary> <div class="accordion-body">

The hourly system check remembers how the Hub is set up. If you deleted or renamed something **on purpose** and followed the safe steps, tell it that this is the new normal so it stops emailing:

<div class="numbered-group">
<h4>Accept a change</h4>
<ol>
<li>Open the Start-Up Hub base itself (not an interface).</li>
<li>Open the <strong>zz Hub Guardrail</strong> table.</li>
<li>Tick <strong>Accept Current Setup</strong>. The next hourly check saves the current setup and unticks the box.</li>
</ol>
</div>

</div> </details>
