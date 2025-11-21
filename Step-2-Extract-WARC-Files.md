<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Convert downloaded <code>.warc.gz</code> files into standard <code>.warc</code> files using the script <code>3_Extract-Folder-Warcs.ps1</code>.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>You have a folder that contains <code>.warc.gz</code> files</li>
</ul>

<p>Example folder:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<hr>

<h2>Confirm Your Download Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to your download folder.</li>
  <li>Verify it contains files ending in <code>.warc.gz</code>.</li>
  <li>Click in the <strong>address bar</strong> and copy the full folder path.</li>
</ol>

<p>You will paste this path into the script.</p>

<hr>

<h2>How to Run the Extract Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>3_Extract-Folder-Warcs.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask</h2>

<p>You will see a prompt asking for:</p>

<p><strong>“Enter the path to the folder containing your .warc.gz files”</strong></p>

<p>Paste the folder path you copied earlier and press <strong>Enter</strong>.</p>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>Each <code>.warc.gz</code> file will be extracted into a new <code>.warc</code> file.</li>
  <li>The new <code>.warc</code> files appear in the same folder.</li>
  <li>Your original <code>.warc.gz</code> files will <strong>not</strong> be deleted.</li>
  <li>Do <strong>not</strong> close PowerShell until it finishes.</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>Go back to your download folder. You should now see two kinds of files:</p>

<ul>
  <li><code>.warc.gz</code> files (compressed)</li>
  <li><code>.warc</code> files (extracted)</li>
</ul>

<p>Example:</p>

<pre><code>ARCHIVEIT-XXXX-JOBXXXXX-....warc.gz
ARCHIVEIT-XXXX-JOBXXXXX-....warc
</code></pre>

<p>Use the new <code>.warc</code> files for the next step.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
