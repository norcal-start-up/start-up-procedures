# Add or Change Dropdown Options

**For paid seats.** Dropdowns (single select fields) are things like Status, Job Category, Role, and Union Local.

> **Do this**
> - **Add an option:** open the base, click the field's column header arrow, choose **Edit field**, click **Add option**, type it, and click **Save**. Always safe.
> - **Rename an option:** same steps, then click the option's text and retype it. Every record that has it updates at once. Safe for most dropdowns, **but check the list below first**.
> - **Delete an option:** don't. See why below.

<div class="clear"></div>

<details class="accordion" open> <summary>Can I rename this one?</summary> <div class="accordion-body">

- **Yes, freely:** Crew > Role, Crew > Level, Jobs > Job Category, Jobs > Contract Type, and any dropdown not listed below.
- **No (keep the exact words):** Jobs > Status, Jobs > Job Type, Assignments > Type, Crew > Team, Crew > Union Local, and every Holidays dropdown. The full list is on [Changing the Hub Safely](sop.html?role=supervisor&file=sops%2Fhub-change-safely.md).
- **Pattern only:** Jobs > Warranty Term. New terms are fine if they follow "number + space + Year" (for example "4 Year").

**Renamed a protected one by accident?** Rename it back to the exact old spelling. That fully fixes it. The system alert email gives the exact spelling.

</div> </details>

<details class="accordion"> <summary>Why not delete an option?</summary> <div class="accordion-body">

When you delete an option, every record that had it goes **blank**, and Airtable doesn't remember which records those were. Adding the option back doesn't refill them.

**Retire an option instead:** rename it with "(old)" at the end, for example "Commissioning Technician (old)", and stop picking it. Records keep their value, and the old name tells people not to use it. (Don't do this to the protected ones.)

</div> </details>

<details class="accordion"> <summary>New job category or contract type from the job list</summary> <div class="accordion-body">

If the monthly job list has a category or contract type the Hub doesn't have, the import leaves that field blank on the new job and says so in its summary.

<div class="numbered-group">
<h4>Fix it</h4>
<ol>
<li>Add the new option to <strong>Jobs > Job Category</strong> (use the short code, like SERVICE) or <strong>Jobs > Contract Type</strong> (use the exact wording from the list).</li>
<li>Open each new job and pick the value.</li>
<li>Future imports fill it in automatically.</li>
<li>Want it as a Dashboard tab too? See <a href="sop.html?role=supervisor&file=sops%2Fhub-change-pages.md">Change a Page</a>.</li>
</ol>
</div>

</div> </details>

<details class="accordion"> <summary>New union local</summary> <div class="accordion-body">

A local has to be added in **two** places, spelled exactly the same, or its techs get no holidays:

1. Crew > **Union Local**
2. Holidays > **Locals** (and **Off Day Locals** if that local gets the extra days off listed there)

The system alert email warns you if they don't match.

</div> </details>
