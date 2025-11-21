<h1>Step 3 (Legacy) – Extract WARC Files Using 7-Zip</h1>

<p>
  <span style="
    display:inline-block;
    padding:2px 8px;
    margin-bottom:6px;
    border-radius:999px;
    background-color:#fce4e4;
    color:#b91c1c;
    font-size:12px;
    font-weight:600;
    letter-spacing:0.03em;
    text-transform:uppercase;
  ">
    Legacy method
  </span>
</p>

<p><strong>Purpose:</strong><br>
This page documents the <em>older</em> WARC extraction workflow that relied on the script 
<code>Legacy_Extract-Folder-Warcs.ps1</code>.  
This method uses the 7-Zip command-line tool to extract each <code>.warc.gz</code> file into a 
regular <code>.warc</code> file.</p>

<p><strong>Note:</strong><br>
The Python-based extractor is now the recommended method.  
Use this page only if you need legacy compatibility.</p>

<p>
  We recommend using 
  <a href="Step-3-Extract-WARC-Files"><strong>Step 3 – Extract WARC Files (Python)</strong></a> 
  for all current workflows.
</p>


<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>You have <code>.warc.gz</code> files inside the collection folder</li>
  <li>7-Zip is installed at:<br>
      <code>C:\Program Files\7-Zip\7z.exe</code></li>
</ul>

<p>If 7-Zip is missing, download it from:  
<a href="https://www.7-zip.org/">https://www.7-zip.org/</a></p>

<hr>

<h2>Confirm Your Collection Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to the folder containing your <code>.warc.gz</code> files.</li>
  <li>Click the <strong>address bar</strong>.</li>
  <li>Copy the full path.</li>
</ol>

<p>You will paste this into PowerShell when prompted.</p>

<hr>

<h2>How to Run the Legacy Extraction Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder.</li>
  <li>Find the file:<br><strong>Legacy_Extract-Folder-Warcs.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>PowerShell will open and walk you through the process.</p>

<hr>

<h2>What the Script Will Ask</h2>

<ul>
  <li><strong>Collection folder path</strong><br>
      Paste the path to the folder containing <code>.warc.gz</code> files.</li>

  <li><strong>Include subfolders?</strong><br>
      Type <strong>Y</strong> if files are in nested folders,  
      or <strong>N</strong> if they are all in one folder.</li>

  <li><strong>Confirmation</strong><br>
      Type <strong>Y</strong> to begin extraction.</li>
</ul>

<hr>

<h2>What the Script Does</h2>

<p>The legacy script will:</p>

<ul>
  <li>Scan the folder (and optional subfolders) for <code>.warc.gz</code> files</li>
  <li>Create an <strong>Extracted</strong> folder alongside each compressed file</li>
  <li>Use 7-Zip to extract the <code>.warc</code> into that folder</li>
  <li>Leave the original <code>.warc.gz</code> untouched</li>
</ul>

<p>Example folder structure <strong>before</strong>:</p>

<pre><code>Collection-2091\
  ARCHIVEIT-XXXX.warc.gz
</code></pre>

<p>Example folder structure <strong>after</strong>:</p>

<pre><code>Collection-2091\
  ARCHIVEIT-XXXX.warc.gz
  Extracted\
    ARCHIVEIT-XXXX.warc
</code></pre>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>Each file will print as it is being extracted</li>
  <li>7-Zip messages may appear during extraction</li>
  <li>Do <strong>not</strong> close PowerShell until the script completes</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>You will see:</p>

<ul>
  <li><code>.warc.gz</code> — original compressed files</li>
  <li><code>Extracted\*.warc</code> — extracted files created by 7-Zip</li>
</ul>

<p>These extracted <code>.warc</code> files are used in the next step (renaming).</p>

<hr>

<h2>Recommended Method</h2>

<p>For most users, the new Python-based extractor offers:</p>

<ul>
  <li>Faster performance</li>
  <li>Better error handling</li>
  <li>Smoother progress tracking</li>
  <li>No dependency on 7-Zip</li>
</ul>


<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
