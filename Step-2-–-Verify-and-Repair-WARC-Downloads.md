<h1>Step 2 – Verify and Repair WARC Downloads</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>2_Check-WarcDownloads.ps1</code> to make sure all of your downloaded WARC files are complete. 
This step checks for missing files, zero-byte files, and incorrect downloads. 
If anything is missing or broken, the script automatically downloads the correct version for you.</p>

<hr>

<h2>Before You Start</h2>

<p>You should have:</p>

<ul>
  <li>Completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>A folder containing the WARC files you downloaded</li>
  <li>Your Archive-It username and password</li>
</ul>

<p>Example WARC folder:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<p>This is the folder the script will check.</p>

<hr>

<h2>How to Run the Verification Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>2_Check-WarcDownloads.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open and begin asking questions.</p>

<hr>

<h2>What the Script Will Ask You</h2>

<p>You will be asked for:</p>

<ul>
  <li><strong>Archive-It Collection ID</strong><br>
      (example: <code>2091</code>)</li>
  <li><strong>Archive-It username</strong></li>
  <li><strong>Archive-It password</strong><br>
      (your password will be hidden as you type)</li>
  <li><strong>The folder where your WARC files are stored</strong><br>
      Paste in the full folder path from File Explorer.</li>
</ul>

<p>After this, the script will begin checking your files.</p>

<hr>

<h2>What the Script Does</h2>

<ul>
  <li>Checks your folder against Archive-It’s official file list</li>
  <li>Finds missing WARC files</li>
  <li>Finds any files that downloaded incorrectly (0 bytes)</li>
  <li>Automatically re-downloads missing or broken files</li>
  <li>Shows a simple progress bar for each download</li>
  <li>Saves a text report describing what it found and fixed</li>
</ul>

<hr>

<h2>What You Will See</h2>

<p>When the script finishes, your WARC folder will include two new files:</p>

<pre><code>wasapi_manifest.json       ← list of every expected WARC file
WarcDownloadReport.txt     ← summary of what was checked or repaired
</code></pre>

<p>If the script reports no issues, you're ready to move on.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-3-Extract-WARC-Files">Step 3 – Extract WARC Files</a></p>
