<h1>WARC Preservation Toolkit – Step-by-Step Guide</h1>

<p>This guide explains how to use the WARC Preservation Toolkit to download, verify, extract, rename, and analyze Archive-It WARC files on a Windows computer. No technical experience is required.</p>

<hr>

<h2>What This Toolkit Does</h2>

<p>The toolkit helps you:</p>

<ul>
  <li>Download WARC files from an Archive-It collection</li>
  <li>Check that all WARC files downloaded correctly</li>
  <li>Extract compressed WARC files (<code>.warc.gz</code>) into regular <code>.warc</code> files</li>
  <li>Rename WARC files using a clear pattern (AgencyName + Date)</li>
  <li>Identify seed URLs (the original website addresses that were crawled)</li>
  <li>Create CSV spreadsheets with metadata for preservation</li>
</ul>

<p>All steps are done by running simple scripts through right-click → <strong>Run with PowerShell</strong>. You do not need to write code.</p>

<hr>

<h2>What You Need Before You Begin</h2>

<p>Before using the toolkit, make sure:</p>

<ul>
  <li>You downloaded and extracted the full Toolkit folder<br>
      (instructions are in the repository README)</li>
  <li>Python is installed on your computer<br>
      (instructions are also in the README)</li>
  <li>You can run PowerShell scripts</li>
  <li>You have:
    <ul>
      <li>Your Archive-It username</li>
      <li>Your Archive-It password or API key (depending on the script)</li>
      <li>The Archive-It Collection ID you want to work with</li>
    </ul>
  </li>
</ul>

<hr>

<h2>A Note About PowerShell</h2>

<p>Some steps ask you to choose <strong>Run with PowerShell</strong> from the right-click menu.</p>

<p>PowerShell is built into Windows and lets each script prompt you for simple information like:</p>

<ul>
  <li>Your Archive-It username</li>
  <li>A folder path</li>
  <li>The agency name you want to use</li>
</ul>

<p>You will only type small pieces of information when prompted. Everything else is automatic.</p>

<hr>

<h2>Workflow Steps</h2>

<p>Follow the steps in order for each Archive-It collection:</p>

<ol>
  <li><a href="Step-1-Download-WARC-Files">Step 1 – Download WARC Files</a></li>
  <li><a href="Step-2-Verify-and-Repair-WARC-Downloads">Step 2 – Verify and Repair WARC Downloads</a></li>
  <li><a href="Step-3-Extract-WARC-Files">Step 3 – Extract WARC Files</a></li>
  <li><a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></li>
  <li><a href="Step-5-Identify-Seed-URLs">Step 5 – Identify Seed URLs</a></li>
</ol>

<hr>

<h2>Recommended Order of Use</h2>

<ol>
  <li>Read the README on the main repository page</li>
  <li>Confirm Python is installed</li>
  <li>Confirm that PowerShell can run scripts</li>
  <li>Use the Wiki to complete:
    <ul>
      <li>Step 1 – Download WARC Files</li>
      <li>Step 2 – Verify and Repair Downloads</li>
      <li>Step 3 – Extract Files</li>
      <li>Step 4 – Rename Files</li>
      <li>Step 5 – Identify Seed URLs</li>
    </ul>
  </li>
</ol>

<p>After finishing Step 5, you will have complete metadata for the entire collection. You may repeat this workflow for as many collections as needed.</p>
