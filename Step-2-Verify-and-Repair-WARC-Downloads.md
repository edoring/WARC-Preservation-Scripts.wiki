<h1>Step 2 – Verify and Repair WARC Downloads</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>2_Check-WarcDownloads.ps1</code> to check that all downloaded WARC files are complete. 
This step compares your folder against the Archive-It manifest, detects missing or zero-byte files, and automatically downloads or re-downloads anything that needs to be fixed.</p>

<hr>

<h2>Before You Start</h2>

<p>You will need:</p>

<ul>
  <li>Your <strong>Archive-It username</strong></li>
  <li>Your <strong>Archive-It password</strong></li>
  <li>The <strong>Collection ID</strong> you downloaded in Step 1</li>
  <li>The folder containing your downloaded WARC files</li>
  <li>A folder where the script can save the manifest and report</li>
</ul>

<p>Example WARC folder:</p>

<pre><code>D:\Webcrawl Tools\WARC-Preservation-Scripts\WARCs\Collection-2536
</code></pre>

<p>Example report folder:</p>

<pre><code>D:\Webcrawl Tools\WARC-Preservation-Scripts\Reports
</code></pre>

<hr>

<h2>How to Run the Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>D:\Webcrawl Tools\WARC-Preservation-Scripts</code></li>
  <li>Find:<br>
      <strong>2_Check-WarcDownloads.ps1</strong></li>
  <li>Right-click it.</li>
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
  <li><strong>FULL path to your WARC folder</strong>  
      (the folder containing <code>.warc</code> or <code>.warc.gz</code> files)</li>
  <li><strong>FULL path for saving the manifest and report</strong></li>
</ul>

<p>Paste each folder path into PowerShell when asked.</p>

<hr>

<h2>What the Script Does</h2>

<p>The script performs the following steps automatically:</p>

<ul>
  <li>Downloads the complete WASAPI manifest for your collection</li>
  <li>Saves a combined file named <code>wasapi_manifest.json</code></li>
  <li>Scans your WARC folder (recursively) for:
    <ul>
      <li><code>.warc</code> files</li>
      <li><code>.warc.gz</code> files</li>
      <li>Temporary or incomplete files (<code>.open</code>, <code>.part</code>, <code>.tmp</code>)</li>
    </ul>
  </li>
  <li>Identifies:
    <ul>
      <li>Missing files</li>
      <li>Zero-byte files (treated as partial/corrupt)</li>
      <li>Temporary extension files</li>
    </ul>
  </li>
  <li>Automatically downloads:
    <ul>
      <li>Any missing files</li>
      <li>Any zero-byte files (after deleting the bad copy)</li>
    </ul>
  </li>
  <li>Writes a full text report called <strong>WarcDownloadReport.txt</strong></li>
</ul>

<p>If Archive-It returns an error page instead of JSON, the script saves a file named <strong>wasapi_error_page.html</strong> for troubleshooting.</p>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>Each WASAPI page will be displayed as it loads</li>
  <li>The tool lists missing and partial files</li>
  <li>Each re-download shows:
    <ul>
      <li>The download URL</li>
      <li>The final file size</li>
      <li>Success or error messages</li>
    </ul>
  </li>
  <li>Do <strong>not</strong> close the window until the script finishes</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>Your report folder will contain:</p>

<pre><code>wasapi_manifest.json
WarcDownloadReport.txt
</code></pre>

<p>Your WARC folder will now contain:</p>

<ul>
  <li>All expected WARC files</li>
  <li>No zero-byte files</li>
  <li>No missing files</li>
</ul>

<p>The download set is now complete and ready for extraction.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-3-Extract-WARC-Files">Step 3 – Extract WARC Files</a></p>
