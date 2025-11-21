<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Extract all <code>.warc.gz</code> files in a collection folder into clean, standard <code>.warc</code> files using Python. This method works at the <strong>collection level</strong>, avoids temporary <code>.warc.gz.open</code> files, and generates consistent, preservation-ready output.</p>

<p style="margin-top: 0.75em;"><em>
If you experience extraction errors or see unexpected temporary files, visit the
<a href="Troubleshooting-WARC-Extraction">Troubleshooting WARC Extraction</a> page.
</em></p>

<hr>

<h2>Before You Start</h2>

<p>Confirm the following:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair Downloads</strong></li>
  <li>You have a <strong>collection folder</strong> containing multiple <code>.warc.gz</code> files</li>
  <li>Python 3.8+ is installed</li>
  <li>The script <code>convert_warc_gz.py</code> is in the <strong>root of this repository</strong></li>
</ul>

<p>Check Python installation:</p>

<pre><code>python --version</code></pre>

<p>If you see a version number (example: <code>Python 3.11.2</code>), you are ready.</p>

<hr>

<h2>Locate Your Collection Folder</h2>

<p>You will need the full path to the folder containing the collection’s <code>.warc.gz</code> files.</p>

<ol>
  <li>Open <strong>File Explorer</strong></li>
  <li>Navigate to the folder with the WARC files</li>
  <li>Click the <strong>address bar</strong></li>
  <li>Copy the full path<br>
      (example: <code>C:\Users\YourName\Desktop\WARCs\Collection-2568</code>)</li>
</ol>

<hr>

<h2>Open PowerShell in the Repository Folder</h2>

<p>You will now run Python directly from the root of this repository.</p>

<ol>
  <li>Open <strong>File Explorer</strong></li>
  <li>Navigate to the folder where this toolkit is stored<br>
      (example: <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code>)</li>
  <li>Click the <strong>address bar</strong></li>
  <li>Type <code>powershell</code> and press <strong>Enter</strong></li>
</ol>

<p>Your PowerShell prompt should now look similar to:</p>

<pre><code>PS C:\Users\YourName\Documents\WARC-Preservation-Scripts>
</code></pre>

<hr>

<h2>Run the Extraction for the Entire Collection</h2>

<p>Use the following command to extract <strong>all</strong> <code>.warc.gz</code> files in the collection folder:</p>

<pre><code>python convert_warc_gz.py "C:\path\to\CollectionFolder" -o "C:\path\to\CollectionFolder\Extracted"
</code></pre>

<p>Example:</p>

<pre><code>python convert_warc_gz.py "C:\Users\YourName\Desktop\WARCs\Collection-2568" -o "C:\Users\YourName\Desktop\WARCs\Collection-2568\Extracted"
</code></pre>

<p>This command will:</p>

<ul>
  <li>Search the collection folder for all files ending with <code>.warc.gz</code></li>
  <li>Decompress each one using Python’s GZIP reader</li>
  <li>Write each resulting <code>.warc</code> file to the <strong>Extracted</strong> subfolder</li>
  <li>Keep original <code>.warc.gz</code> files untouched</li>
</ul>

<hr>

<h2>What the Script Does</h2>

<ul>
  <li>Iterates through every <code>.warc.gz</code> file in the folder</li>
  <li>Creates an <strong>Extracted</strong> folder (if not already present)</li>
  <li>Outputs a clean <code>.warc</code> file for each input file</li>
  <li>Does not generate temporary <code>.warc.gz.open</code> files</li>
  <li>Does not alter or delete the original compressed files</li>
</ul>

<p>Example folder structure <strong>before</strong> extraction:</p>

<pre><code>Collection-2568\
  ARCHIVEIT-2568-20110428.warc.gz
  ARCHIVEIT-2568-20130418.warc.gz
  ARCHIVEIT-2568-20250107.warc.gz
</code></pre>

<p>Example folder structure <strong>after</strong> extraction:</p>

<pre><code>Collection-2568\
  ARCHIVEIT-2568-20110428.warc.gz
  ARCHIVEIT-2568-20130418.warc.gz
  ARCHIVEIT-2568-20250107.warc.gz
  Extracted\
    ARCHIVEIT-2568-20110428.warc
    ARCHIVEIT-2568-20130418.warc
    ARCHIVEIT-2568-20250107.warc
</code></pre>

<hr>

<h2>While the Script Runs</h2>

<ul>
  <li>Each file being extracted will be displayed in PowerShell</li>
  <li>Successful extractions will be confirmed</li>
  <li>Any corrupted or unreadable files will trigger an error message</li>
  <li>Do <strong>not</strong> close PowerShell until the script finishes</li>
</ul>

<hr>

<h2>When Extraction is Complete</h2>

<p>You will now have:</p>

<ul>
  <li>The original <code>.warc.gz</code> files in the collection folder</li>
  <li>A complete set of <code>.warc</code> files inside the <strong>Extracted</strong> subfolder</li>
</ul>

<p>These extracted <code>.warc</code> files are required for the next step of the workflow.</p>

<hr>

<h2>Optional: Legacy 7-Zip Extraction Method</h2>

<p>If Python is unavailable in your environment, a 7-Zip–based extraction script remains included for compatibility:</p>

<ul>
  <li>Script name: <code>3_Extract-Folder-Warcs.ps1</code></li>
  <li>Location: repository root</li>
</ul>

<p>This method uses 7-Zip but may generate temporary <code>.open</code> files in some cases. The <strong>Python workflow above is the recommended default.</strong></p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
