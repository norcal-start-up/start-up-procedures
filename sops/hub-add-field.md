# Add a Field and Show It on a Page

**For paid seats.** A field is a column of information, like "Permit Number" on a job. Adding one takes two parts: **create the field** in the base, then **show it** on the pages where people need it.

> **Do this**
> 1. **Create it:** open the Start-Up Hub base (not an interface), go to the right table, click **+** at the far right of the column headers, name it, pick a type, and click **Create field**.
> 2. **Show it:** open the interface, click **Edit** (top-right), click the list or record detail where it belongs, and add the field in the panel on the right.
> 3. **Publish:** click **Publish** (top-right). Now everyone sees it.

<div class="clear"></div>

<details class="accordion" open> <summary>Step 1: create the field (MOP)</summary> <div class="accordion-body">

**Before you start:** decide which table it belongs in. Ask "what is this a fact about?" A permit number is about a job (Jobs table). A truck plate is about a tech (Crew table). A start time is about a booking (Assignments table).

<div class="numbered-group">
<h4>Create</h4>
<ol>
<li>Open <strong>airtable.com</strong>, then the <strong>Start-Up Hub</strong> base. Click <strong>Data</strong> at the top if you land on an interface.</li>
<li>Click the table's tab (for example <strong>Jobs</strong>).</li>
<li>Scroll right to the last column header and click <strong>+</strong>.</li>
<li>Type a clear name people will understand. Don't start it with "zz" (that's reserved for machinery).</li>
<li>Pick the type (see the table below), then click <strong>Create field</strong>.</li>
</ol>
</div>

<div class="table-scroll">
<table>
<thead><tr><th>You want…</th><th>Pick this type</th></tr></thead>
<tbody>
<tr><td>A few words (a permit number, a name)</td><td>Single line text</td></tr>
<tr><td>Notes or a paragraph</td><td>Long text</td></tr>
<tr><td>A date</td><td>Date</td></tr>
<tr><td>Yes / no</td><td>Checkbox</td></tr>
<tr><td>One choice from a fixed list</td><td>Single select (see <a href="sop.html?role=supervisor&file=sops%2Fhub-dropdowns.md">Dropdown Options</a>)</td></tr>
<tr><td>A count or amount</td><td>Number or Currency</td></tr>
<tr><td>A person who uses Airtable</td><td>User</td></tr>
<tr><td>A link to a job, tech, or PM already in the Hub</td><td>Link to another record (ask the Hub owner first: links add a field on the other table too)</td></tr>
</tbody>
</table>
</div>

**Check:** the new column shows up at the right end of the table, empty. Nothing else changed.

**Rollback:** made it in the wrong table or with the wrong type? Right after creating it, click the column header's arrow and choose **Delete field**. A brand-new empty field is the one kind of field that's safe to delete.

</div> </details>

<details class="accordion"> <summary>Step 2: show it on a page</summary> <div class="accordion-body">

Most pages show **two** places a field can appear: the **list** (one row per record) and the **detail page** (what opens when you click a row). Add it to whichever people need, often both.

<div class="numbered-group">
<h4>Add it to a list</h4>
<ol>
<li>Open the interface page (for example <strong>Job Tracker</strong>) and click <strong>Edit</strong> at the top-right.</li>
<li>Click the list itself. A settings panel opens on the right.</li>
<li>Find the <strong>Fields</strong> section and switch on your new field. Drag it to where you want it in the order.</li>
</ol>
</div>

<div class="numbered-group">
<h4>Add it to the detail page</h4>
<ol>
<li>Still in Edit, click any row to open its detail page.</li>
<li>Click <strong>+</strong> (or <strong>Add element</strong>) where you want the field, and pick it.</li>
<li>Decide if people can change it: in the right panel, set it to <strong>Editable</strong> or <strong>Read only</strong>.</li>
</ol>
</div>

- **One detail page, many lists:** the Job Tracker and Dashboard open the same job detail page. Add a field there once and it shows everywhere jobs open.
- **Techs' pages** (My Schedule) are separate. Add it there too if techs need it.

</div> </details>

<details class="accordion"> <summary>Step 3: publish and check</summary> <div class="accordion-body">

<div class="numbered-group">
<h4>Publish</h4>
<ol>
<li>Click <strong>Publish</strong> at the top-right of the interface.</li>
<li>Click <strong>Exit</strong> (or the X) to leave Edit, and open the page as everyone else sees it.</li>
<li>Open one record and type a test value to make sure it saves. Delete the test value.</li>
</ol>
</div>

**Publishing publishes every unpublished change in that interface,** including anyone else's drafts. If you see changes you didn't make, ask before publishing.

</div> </details>

<details class="accordion"> <summary>Organizing fields into sections (subfolders)</summary> <div class="accordion-body">

Airtable doesn't have folders, but you can group fields on a detail page so they're easy to find.

- **On a detail page:** in Edit, add a <strong>section</strong> (sometimes called a group), give it a title like "Permits", and drag fields into it.
- **On a list:** use the page's <strong>tabs</strong> or <strong>dropdowns</strong> to split records into groups. See [Change a Page or the Left Menu](sop.html?role=supervisor&file=sops%2Fhub-change-pages.md).
- **A whole new kind of thing to track** (not just a field)? That's a new table, and it should be planned with the Hub owner so it connects correctly.

</div> </details>
