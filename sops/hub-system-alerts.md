# Got a System Alert Email?

Two automatic checks watch the Hub and email the people on the **System Alerts** list when something needs fixing. Nothing is changed for you. The email tells you what to do.

> **Do this**
> 1. **Read the first item.** Each one has four parts: **What happened**, **What it affects**, **Fix it now**, and **If you meant to do it**.
> 2. **Follow "Fix it now"** step by step. Most fixes take under two minutes.
> 3. **Wait for the next check.** When everything is fixed, you get a short "all clear" email. An unfixed item is repeated once a day.

<div class="clear"></div>

<details class="accordion" open> <summary>The two kinds of email</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>Email</th><th>When</th><th>What it catches</th></tr></thead>
<tbody>
<tr><td><strong>Start-Up Hub Guardrail</strong><br>"N thing(s) need fixing"</td><td>Within an hour of the problem</td><td>Deleted tables or fields, renamed or deleted protected dropdown options, and broken formulas: changes to how the Hub is <strong>built</strong>.</td></tr>
<tr><td><strong>Start-Up Hub Health Check</strong><br>"N thing(s) to look at"</td><td>7:13 AM, only on days it finds something</td><td>Data problems: bookings missing a job or type, techs missing a supervisor or union local, active jobs missing a checklist or Coverage Board dates.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>A field was deleted</summary> <div class="accordion-body">

The email names the exact field and table, and the **date** it must be restored by.

<div class="numbered-group">
<h4>Restore it</h4>
<ol>
<li>Open the Start-Up Hub base itself (not an interface).</li>
<li>Click the <strong>base history</strong> icon (the clock) next to <strong>Share</strong> at the top-right.</li>
<li>Click <strong>Trash</strong>.</li>
<li>Find the field named in the email and click <strong>Restore</strong>.</li>
</ol>
</div>

- **Only a Creator can restore fields and tables,** and only for **7 days**. Do it the same day if you can.
- **Formulas that used it come back to life** on their own once it's restored.

</div> </details>

<details class="accordion"> <summary>A dropdown option was renamed or deleted</summary> <div class="accordion-body">

- **Renamed:** rename it back to the exact spelling in the email. That fully fixes it, and no data was lost.
- **Deleted:** add it back with the exact spelling to stop further breakage. Records that had it are blank now. Fix the most important ones by hand, or ask the Hub owner about restoring values.
- **Meant to change it?** The email lists which formulas use the old wording. Those must be updated first. Then tick **Accept Current Setup** (see [Changing the Hub Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md)).

</div> </details>

<details class="accordion"> <summary>Who gets these emails</summary> <div class="accordion-body">

- The list is set by the Hub owner in the base, on the Supervisors table (**zz Gets System Alerts**, with optional start and stop dates).
- Each supervisor can see whether they're on it on **My Email Settings** ("Always on" or "Not included").
- **If nobody is on the list,** every active supervisor gets the emails, so they're never lost.

</div> </details>
