<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>3_Extract-Folder-Warcs.ps1</code> to extract compressed <code>.warc.gz</code> files into regular <code>.warc</code> files. 
This step uses the 7-Zip command-line tool and creates an <strong>Extracted</strong> folder next to each original file.</p>

<p style="margin-top: 0.75em;"><em>
If you run into issues—such as 7-Zip creating unexpected <code>.warc.gz.open</code> files or failing to extract certain WARCs—you can visit the 
<a href="Troubleshooting-WARC-Extraction">Troubleshooting WARC Extraction</a> page for guidance and an optional Python fallback method.
</em></p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>You have a folder containing <code>.warc.gz</code> files</li>
  <li>7-Zip is installed at:<br>
      <code>C:\Program Files\7-Zip\7z.exe</code></li>
</ul>

<p>If 7-Zip is not installed, download it from <a href="https://www.7-zip.org/">https://www.7-zip.org/</a>.</p>

<hr>

<h2>Confirm Your Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to the folder containing your <code>.warc.gz</code> files.</li>
  <li>Click once in the <strong>address bar</strong>.</li>
  <li>Copy the full folder path.</li>
</ol>

<p>You will paste this path into PowerShell when prompted.</p>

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

<ul>
  <li><strong>Folder path</strong>  
      – Paste the folder containing your <code>.warc.gz</code> files  
      – Press <strong>Enter</strong></li>

  <li><strong>Include subfolders?</strong> (Y/N)  
      – Choose <strong>Y</strong> if your WARC files are inside multiple subfolders  
      – Choose <strong>N</strong> for one folder</li>

  <li><strong>Proceed with extraction?</strong> (Y/N)  
      – Choose <strong>Y</strong> to begin extracting  
      – Choosing <strong>N</strong> cancels the process</li>
</ul>

<hr>

<h2>What the Script Does</h2>

<p>For every <code>.warc.gz</code> file it finds, the script will:</p>

<ul>
  <li>Create a folder named <strong>Extracted</strong> next to the original file</li>
  <li>Extract the <code>.warc</code> file into that folder using 7-Zip</li>
  <li>Keep the original <code>.warc.gz</code> untouched</li>
  <li>Display success or error messages for each extraction</li>
</ul>

<p>Example folder structure <strong>before</strong> extraction:</p>

<pre><code>WARC_Downloads\
  ARCHIVEIT-XXXX....warc.gz
</code></pre>

<p>Example folder structure <strong>after</strong> extraction:</p>

<pre><code>WARC_Downloads\
  ARCHIVEIT-XXXX....warc.gz
  Extracted\
    ARCHIVEIT-XXXX....warc
</code></pre>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>You will see each file listed as it is extracted</li>
  <li>Success messages appear for each completed file</li>
  <li>Do <strong>not</strong> close PowerShell until the script finishes all files</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>Each WARC’s extracted version will be located in an <strong>Extracted</strong> folder next to the original file.</p>

<p>You should now see the following for each WARC:</p>

<ul>
  <li><code>.warc.gz</code>  – original compressed file</li>
  <li><code>Extracted\*.warc</code> – extracted WARC file</li>
</ul>

<p>These extracted <code>.warc</code> files are used in the next step.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
