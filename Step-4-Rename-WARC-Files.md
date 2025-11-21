<h1>Step 4 – Rename WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>4_Rename-WARCs.ps1</code> to create clean, consistent filenames for your WARC files. 
This script uses a Python tool in the background to extract crawl dates and produce new copies of each file in a folder named <code>renamed</code>.</p>

<hr>

<h2>Before You Start</h2>

<p>You should have:</p>

<ul>
  <li>Completed <strong>Step 3 – Extract WARC Files</strong></li>
  <li>A folder containing <code>.warc</code> or <code>.warc.gz</code> files</li>
  <li>An agency name you want to use in the filenames (for example: <code>ODL</code>)</li>
</ul>

<p>Example folder:</p>

<pre><code>D:\Webcrawl Tools\WARC-Preservation-Scripts\WARCs\Collection-2568\Extracted
</code></pre>

<hr>

<h2>What This Step Does</h2>

<p>The renaming tool:</p>

<ul>
  <li>Reads each WARC or WARC.GZ file</li>
  <li>Extracts a date from the filename or the WARC header</li>
  <li>Creates a new filename in the format:<br>
      <code>AGENCY_YYYYMMDD.warc</code></li>
  <li>Cuts no corners – it makes <strong>copies</strong> rather than modifying your originals</li>
  <li>Creates a folder named <strong>renamed</strong> inside your WARC folder</li>
  <li>Creates a CSV spreadsheet documenting:
    <ul>
      <li>Original filename</li>
      <li>New filename</li>
      <li>Date extracted</li>
      <li>How the date was found</li>
      <li>Full original path</li>
      <li>Full renamed path</li>
    </ul>
  </li>
</ul>

<hr>

<h2>How to Run the Rename Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder, for example:<br>
      <code>D:\Webcrawl Tools\WARC-Preservation-Scripts</code></li>
  <li>Find the script:<br>
      <strong>4_Rename-WARCs.ps1</strong></li>
  <li>Right-click it.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask</h2>

<p>You will be prompted for:</p>

<ul>
  <li>The folder that contains your WARC files</li>
  <li>The agency name to use in the new filenames</li>
</ul>

<p>Paste the folder path into PowerShell when asked.</p>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>Each WARC file will be scanned for a date</li>
  <li>If the script cannot find a date, the file is skipped</li>
  <li>New copies of the files are added to the <strong>renamed</strong> folder</li>
  <li>A CSV metadata file is created as the script runs</li>
</ul>

<p>You will see messages such as:</p>

<pre><code>Copying:
  ARCHIVEIT-16335-JOB12345...warc.gz
→ ODL_20210331.warc.gz
</code></pre>

<hr>

<h2>When the Script Finishes</h2>

<p>Inside your WARC folder, you will now see:</p>

<ul>
  <li>A new folder named <strong>renamed</strong></li>
  <li>A CSV file inside that folder, named like:<br>
      <code>ODL_warc_renames.csv</code></li>
</ul>

<p>Example renamed files:</p>

<pre><code>ODL_20110428.warc
ODL_20130418.warc
ODL_20250107.warc
</code></pre>

<p>You will use these renamed files in the next step.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-5-Identify-Seed-URLs">Step 5 – Identify Seed URLs</a></p>
