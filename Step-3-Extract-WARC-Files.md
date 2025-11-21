<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the PowerShell script <code>3_Extract-Collection-WARCs_Python.ps1</code> to convert all compressed
<code>.warc.gz</code> files in a collection folder into uncompressed <code>.warc</code> files.  
This step uses a Python-based extractor and provides a clear, per-file progress bar during extraction.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>Your collection folder contains <strong>.warc.gz</strong> files at the top level</li>
  <li>Python is installed and available in your system PATH</li>
</ul>

<p>If Python is not installed, follow the instructions in the README.</p>

<hr>

<h2>Confirm Your Collection Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to the folder containing your <code>.warc.gz</code> files (example):<br>
      <code>D:\Webcrawl Tools\WARCs\Collection-2536</code></li>
  <li>Click the <strong>address bar</strong>.</li>
  <li>Copy the full folder path.</li>
</ol>

<p>You will paste this path into PowerShell when prompted.</p>

<hr>

<h2>How to Run the Extraction Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>D:\Webcrawl Tools</code></li>
  <li>Find the file:<br>
      <strong>3_Extract-Collection-WARCs_Python.ps1</strong></li>
  <li>Right-click the script.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>This will open a PowerShell window and begin the guided process.</p>

<hr>

<h2>What the Script Will Ask</h2>

<ul>
  <li><strong>Collection folder path</strong><br>
      Paste the full path to the folder containing your <code>.warc.gz</code> files.</li>

  <li><strong>Output folder</strong><br>
      Press <strong>ENTER</strong> to accept the default:<br>
      <code>[CollectionFolder]\Extracted</code><br>
      or enter a custom output folder.</li>

  <li><strong>Confirmation</strong><br>
      Type <strong>Y</strong> to begin extraction.</li>
</ul>

<hr>

<h2>What the Script Does</h2>

<p>Once started, the script will:</p>

<ul>
  <li>Scan the selected collection folder for all <code>.warc.gz</code> files</li>
  <li>Create an <strong>Extracted</strong> folder (or your custom folder) if needed</li>
  <li>Run the Python extractor once for each file</li>
  <li>Write each extracted <code>.warc</code> into the output folder</li>
  <li>Leave all original <code>.warc.gz</code> files untouched</li>
</ul>

<p>Your folder structure before extraction:</p>

<pre><code>Collection-2536\
  ARCHIVEIT-XXXX.warc.gz
  ARCHIVEIT-YYYY.warc.gz
</code></pre>

<p>Your folder structure after extraction:</p>

<pre><code>Collection-2536\
  ARCHIVEIT-XXXX.warc.gz
  ARCHIVEIT-YYYY.warc.gz
  Extracted\
    ARCHIVEIT-XXXX.warc
    ARCHIVEIT-YYYY.warc
</code></pre>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>You will see a PowerShell progress bar titled <strong>Extracting WARCs</strong></li>
  <li>Each WARC file will display as it is extracted, for example:<br>
      <code>[3/42] Extracting: ARCHIVEIT-2091-...warc.gz</code></li>
  <li>The progress bar will advance as each file completes</li>
  <li>Do <strong>not</strong> close PowerShell while the script is running</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>The window will show a summary:</p>

<ul>
  <li>Total files extracted</li>
  <li>Number successfully extracted</li>
  <li>Any failures</li>
</ul>

<p>You should now see:</p>

<ul>
  <li><code>.warc.gz</code> – original compressed files</li>
  <li><code>Extracted\*.warc</code> – uncompressed WARC files</li>
</ul>

<p>These extracted <code>.warc</code> files are used in the next step.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
