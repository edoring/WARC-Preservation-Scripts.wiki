<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>3_Extract-Folder-Warcs.ps1</code> to convert downloaded <code>.warc.gz</code> files into regular <code>.warc</code> files. 
These extracted files are needed for renaming and seed URL analysis in later steps.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>You have a folder containing <code>.warc.gz</code> files</li>
</ul>

<p>Example folder:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<hr>

<h2>Confirm Your Download Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to your download folder.</li>
  <li>Check that it contains files ending in <code>.warc.gz</code>.</li>
  <li>Click once in the <strong>address bar</strong> and copy the full folder path.</li>
</ol>

<p>You will paste this folder path into the script when prompted.</p>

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

<p>A PowerShell window will open and begin asking questions.</p>

<hr>

<h2>What the Script Will Ask</h2>

<p>You will see a prompt that says:</p>

<p><strong>“Enter the path to the folder containing your .warc.gz files”</strong></p>

<p>Paste the folder path you copied earlier, then press <strong>Enter</strong>.</p>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>Each <code>.warc.gz</code> file will be extracted into a new <code>.warc</code> file.</li>
  <li>The new <code>.warc</code> files will appear in the same folder unless the script prompts otherwise.</li>
  <li>Your original compressed <code>.warc.gz</code> files will <strong>not</strong> be deleted.</li>
  <li>Do <strong>not</strong> close the PowerShell window until the script finishes.</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>Return to your download folder. You should now see two sets of files:</p>

<ul>
  <li><code>.warc.gz</code> files (compressed originals)</li>
  <li><code>.warc</code> files (extracted versions)</li>
</ul>

<p>Example:</p>

<pre><code>ARCHIVEIT-XXXX-JOBXXXXX-....warc.gz
ARCHIVEIT-XXXX-JOBXXXXX-....warc
</code></pre>

<p>The extracted <code>.warc</code> files will be used for renaming in the next step.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>

