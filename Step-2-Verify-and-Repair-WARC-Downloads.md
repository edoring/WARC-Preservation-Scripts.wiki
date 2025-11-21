<h1>Step 2 – Verify and Repair WARC Downloads</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>2_Check-WarcDownloads.ps1</code> to make sure all downloaded WARC files are complete. 
This step checks for missing files or zero-byte files and automatically downloads any that need to be fixed.</p>

<hr>

<h2>Before You Start</h2>

<p>You should have:</p>

<ul>
  <li>Completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>A folder containing the <code>.warc.gz</code> files you downloaded</li>
  <li>Your Archive-It username and password</li>
</ul>

<p>Example WARC download folder:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<hr>

<h2>How to Run the Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>2_Check-WarcDownloads.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask</h2>

<p>You will be prompted for:</p>

<ul>
  <li><strong>Collection ID</strong></li>
  <li><strong>Archive-It username</strong></li>
  <li><strong>Password</strong> (hidden as you type)</li>
  <li><strong>The WARC folder path</strong></li>
</ul>

<p>Paste your folder path from File Explorer and press <strong>Enter</strong>.</p>

<hr>

<h2>While the Script Is Running</h2>

<p>The script will:</p>

<ul>
  <li>Check the list of all expected WARC files</li>
  <li>Compare your downloaded files to the manifest</li>
  <li>Download any missing files</li>
  <li>Replace any zero-byte or incomplete files</li>
  <li>Create a report describing what was fixed</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>You will see two new files in your WARC folder:</p>

<pre><code>wasapi_manifest.json
WarcDownloadReport.txt
</code></pre>

<p>Your download set is now complete.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-3-Extract-WARC-Files">Step 3 – Extract WARC Files</a></p>
