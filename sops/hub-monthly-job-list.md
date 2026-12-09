# Add This Month's Jobs

New jobs come from the **NorCal Active Job List**. The Hub adds any job it doesn't have yet. It never changes jobs it already has.

> **Do this**
> 1. **Usually, do nothing.** When the job list arrives by email, the Hub imports it on its own.
> 2. **Got the file some other way?** In **Service Setup**, open **Import History** and click **Import Job List**. Drop in the file exactly as you received it (.xlsx or .csv) and submit.
> 3. **Wait a minute or two,** then check **Import History**. The newest row says what was added.
> 4. **Open the Job Tracker,** set the **Status** dropdown to **Set Status**, and give each new job a real status. See [Job Statuses](sop.html?role=supervisor&file=sops%2Fhub-job-statuses.md).

<div class="clear"></div>

<details class="accordion" open> <summary>What the import does (and doesn't do)</summary> <div class="accordion-body">

**It does:**

- Add every job number that isn't in the Hub yet, with Status **Set Status** and Job Type **Start-Up Job**.
- Fill in the official job name, category, contract type, customer, project coordinator, city, address, and PM from the list.
- Add any PM who isn't on the **Master PM Roster** yet.
- Log every added job and PM on **Job Changes**.

**It doesn't:**

- Change a job that's already in the Hub. Keep those details up to date on the Job Tracker yourself.
- Create checklists or Coverage Board dates. Those come when a job turns Active.
- Remove jobs that dropped off the list.

</div> </details>

<details class="accordion"> <summary>Read the import summary</summary> <div class="accordion-body">

Each upload gets a row on **Import History** with:

- **Import Status:** Running, **Done**, or **Failed**.
- **Summary:** how many jobs were on the list, which jobs and PMs were added, and how many were already in the Hub.
- **Notes** about anything left blank, like a job category or contract type the Hub doesn't have as an option yet.

**A note says a category or contract type was left blank?** Add that option to the dropdown (see [Dropdown Options](sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md)), then fill it in on the job by hand.

</div> </details>

<details class="accordion"> <summary>The import failed</summary> <div class="accordion-body">

Open the **Failed** row on Import History. The **Error** field says why in plain words.

<div class="table-scroll">
<table>
<thead><tr><th>Error says…</th><th>Fix</th></tr></thead>
<tbody>
<tr><td>Old .xls format</td><td>Open it in Excel, choose Save As, pick .xlsx or .csv, and upload again.</td></tr>
<tr><td>Could not find a "Job Number" column header</td><td>Wrong file. Make sure it's the NorCal Active Job List, not a different report.</td></tr>
<tr><td>Missing required column(s)</td><td>The list's layout changed. Check that "Job Number" and "Job Name" columns still exist, spelled exactly that way.</td></tr>
<tr><td>The new-job Status option… was deleted</td><td>Someone deleted the Set Status option. Follow the system alert email to add it back, then upload again.</td></tr>
<tr><td>Stopped partway</td><td>Some jobs may already be added. Check Job Changes before uploading again. Uploading again never creates duplicates, because jobs already in the Hub are skipped.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>Fix a PM name that came in wrong</summary> <div class="accordion-body">

The import matches PMs ignoring capitals, extra spaces, and periods. If the list spells someone differently (for example "Jon Smith" vs "Jonathan Smith"), the import adds them as a new PM.

<div class="numbered-group">
<h4>Merge a duplicate PM</h4>
<ol>
<li>In <strong>Service Setup</strong>, open <strong>Master PM Roster</strong>.</li>
<li>On the correct PM, add the other spelling to <strong>Also Spelled As</strong>. Future imports will match it.</li>
<li>Move any jobs from the duplicate PM to the correct one, then untick <strong>Active</strong> on the duplicate.</li>
</ol>
</div>

</div> </details>
