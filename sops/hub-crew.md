# Add, Change, or Retire a Crew Member

Everyone on the crew lives on one list: **Service Setup > Master Crew Roster**. What you enter there decides their holidays, which supervisor's forecast they're in, and whether they show up on the Coverage Board.

> **Do this**
> - **New hire:** on **Master Crew Roster**, click **Add Technician**. Fill in every field on the form and submit.
> - **Something changed** (union local, team, supervisor, role): open their row and change that field. It saves as you go.
> - **Leaving:** check that their **Tools Out** count is 0, then untick **Active**. Don't delete them.

<div class="clear"></div>

<details class="accordion" open> <summary>What each field does</summary> <div class="accordion-body">

<div class="table-scroll">
<table>
<thead><tr><th>Field</th><th>What it controls</th></tr></thead>
<tbody>
<tr><td><strong>Name</strong></td><td>How they appear everywhere. A row left with no name is removed automatically after about 30 minutes.</td></tr>
<tr><td><strong>Team</strong></td><td>Start-Up or Service. Picks the holiday schedule (Start-Up follows the Construction MLA, Service follows the NorCal Service Agreement). Only Start-Up techs are in the labor forecast.</td></tr>
<tr><td><strong>Role</strong></td><td>Their title. Superintendents and service managers aren't counted as free techs. Safe to rename any time.</td></tr>
<tr><td><strong>Level</strong></td><td>Apprentice, Journeyman, Foreman, and so on.</td></tr>
<tr><td><strong>Union Local</strong></td><td>Sets their calendar bar color and which paid holidays they get.</td></tr>
<tr><td><strong>Supervisor</strong></td><td>Puts them in that supervisor's labor forecast email. Leave it blank and they're in nobody's forecast.</td></tr>
<tr><td><strong>Email</strong></td><td>Where their weekly schedule email goes.</td></tr>
<tr><td><strong>Login</strong></td><td>Their Airtable account. My Schedule shows each tech only their own work, matched by this field.</td></tr>
<tr><td><strong>Checklist Access</strong></td><td>Lets them see (view only) checklists for jobs where they're on Assigned Crew. Lead Techs always see their own jobs.</td></tr>
<tr><td><strong>Active</strong></td><td>Unticked = retired. They drop off the Coverage Board, forecasts, and emails. Their history stays.</td></tr>
</tbody>
</table>
</div>

</div> </details>

<details class="accordion"> <summary>New hire: after the form</summary> <div class="accordion-body">

Within the hour, without you doing anything:

- They appear on the **Coverage Board** and become bookable.
- Their union holidays for the next 90 days land on their calendar.
- If they're Start-Up with a Supervisor, they show up in that supervisor's next forecast email.

**To let them see their schedule in Airtable**, invite them to **My Schedule** (see [Give Someone Access](sop.html?role=supervisor&file=sops%2Fhub-access.md)), then pick their account in **Login** on their row.

</div> </details>

<details class="accordion"> <summary>Union local or team changed</summary> <div class="accordion-body">

<div class="numbered-group">
<h4>Move someone to a new local or team</h4>
<ol>
<li>Change <strong>Union Local</strong> or <strong>Team</strong> on their row.</li>
<li>Untick <strong>Holidays Added</strong>. The new local's holidays come in within the hour.</li>
<li>On the Dispatch Calendar, delete the old local's holidays from their schedule by hand. Those don't remove themselves.</li>
</ol>
</div>

**New local that isn't in the list?** Add it in two places, spelled exactly the same: Crew > Union Local, and Holidays > Locals (plus Off Day Locals if it applies). If they don't match, that local's techs get no holidays, and the system alert email will say so.

</div> </details>

<details class="accordion"> <summary>New role titles</summary> <div class="accordion-body">

- **Renaming a role** (for example Commissioning Technician to CX Commissioning Technician) updates everyone who has it, all at once. Nothing breaks.
- **Adding a role:** any new title counts as a field tech, unless its name contains "Superintendent" or "Service Manager". Those are left out of the free-tech counts automatically.
- **Changing one person's role:** pick the new role on their row. Only they change.

</div> </details>

<details class="accordion"> <summary>Supervisors (people who get forecast emails)</summary> <div class="accordion-body">

Supervisors are a separate list from crew, because they get emails instead of bookings.

- **Add a supervisor:** in **Service Setup > My Email Settings**, use **Add Supervisor**. Fill in their name, email, and Airtable login.
- **Their own settings:** each supervisor sees only their own row on **My Email Settings** and turns their Monday and Thursday forecasts on or off there. Every change sends them a confirmation email.
- **System Alerts** (emails about anything broken in the Hub) are set by the Hub owner, not on this page.

</div> </details>
