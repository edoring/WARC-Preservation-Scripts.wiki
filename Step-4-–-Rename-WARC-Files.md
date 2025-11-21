<h1>Step 4 – Rename WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>4_Rename_WARCs.ps1</code> to rename WARC files using a standard naming format and to create a metadata CSV file documenting the changes. The script uses Python in the background; you do not need to run Python yourself.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 3 – Extract WARC Files</strong></li>
  <li>You have a folder containing <code>.warc</code> files<br>
      Example:<br>
      <code>C:\Users\YourName\Documents\WARC_Downloads</code></li>
  <li>You have chosen an <strong>agency name</strong> for the filenames<br>
      Example: <code>ODL</code></li>
</ul>

<hr>

<h2>About the Naming Format</h2>

<p>Renamed files will follow this pattern:</p>

<pre><code>AgencyName_YYYYMMDD.warc
</code></pre>

<p>The script also produces a CSV file that includes:</p>

<ul>
  <li>Original filename</li>
  <li>New filename</li>
  <li>Extracted date</li>
  <li>Any errors or warnings</li>
</ul>

<hr>

<h2>How to Run the Rename Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to your <code>.warc</code> file folder.</li>
  <li>Click in the address bar and copy the full folder path.</li>
  <li>Open a new File Explorer window.</li>
  <li>Go to your Toolkit folder, for example:<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>4_Rename_WARCs.ps1</strong></li>
  <li>Right-click the file and choose <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask You</h2>

<p>The script will prompt for:</p>

<ol>
  <li><strong>Folder containing .warc files</strong><br>
      Paste the folder path you copied and press <strong>Enter</strong>.</li>
  <li><strong>Agency name</strong><br>
      Type the agency name exactly as you want it to appear (for example, <code>ODL</code>) and press <strong>Enter</strong>.</li>
</ol>

<p>The script will then begin processing the files.</p>

<hr>

<h2>While the Script Is Running</h2>

<p>You may see messages about:</p>

<ul>
  <li>Reading WARC files</li>
  <li>Extracting dates</li>
  <li>Creating renamed versions</li>
  <li>Writing CSV metadata</li>
</ul>

<p>A new folder named <strong>renamed</strong> will be created inside the folder you provided.</p>

<hr>

<h2>When the Script Finishes</h2>

<ol>
  <li>Open the folder that contains your <code>.warc</code> files.</li>
  <li>Open the new <strong>renamed</strong> folder.</li>
  <li>You should see files named like:
    <ul>
      <li><code>ODL_20110428.warc</code></li>
      <li><code>ODL_20130418.warc</code></li>
    </ul>
  </li>
  <li>Look for the CSV metadata file created by the script and open it in Excel if needed.</li>
</ol>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-5-Identify-Seed-URLs">Step 5 – Identify Seed URLs</a></p>
