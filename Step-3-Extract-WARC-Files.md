<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Extract all compressed <code>.warc.gz</code> files in a collection folder into standard <code>.warc</code> files using a Python script. This method works at the <strong>collection level</strong>, avoids temporary <code>.warc.gz.open</code> files, and produces clean output for the next steps in the workflow.</p>

<p style="margin-top: 0.75em;"><em>
If you encounter errors during extraction or see unexpected <code>.warc.gz.open</code> files in other workflows, see the
<a href="Troubleshooting-WARC-Extraction">Troubleshooting WARC Extraction</a> page for additional guidance.
</em></p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>You completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>You have a <strong>collection folder</strong> containing one or more <code>.warc.gz</code> files<br>
      (for example: <code>C:\WARCs\Collection-2568</code>)</li>
  <li>Python 3.8 or higher is installed on your computer</li>
  <li>The script <code>convert_warc_gz.py</code> is available in your toolkit under:<br>
      <code>python-tools\convert_warc_gz.py</code></li>
</ul>

<p>To confirm Python is installed, open <strong>PowerShell</strong> and run:</p>

<pre><code>python --version</code></pre>

<p>If you see a version number (for example <code>Python 3.11.2</code>), you are ready to proceed. If not, install Python from:<br>
<a href="https://www.python.org/downloads/">https://www.python.org/downloads/</a>.</p>

<hr>

<h2>Locate Your Collection Folder</h2>

<p>Identify the folder where the collection’s <code>.warc.gz</code> files are stored:</p>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to the collection folder that contains your <code>.warc.gz</code> files.</li>
  <li>Click once in the <strong>address bar</strong> at the top.</li>
  <li>Copy the full folder path, for example:<br>
      <code>C:\Users\YourName\Desktop\WARCs\Collection-2568</code></li>
</ol>

<p>This folder path will be used as the input to the Python script.</p>

<hr>

<h2>Open PowerShell in the Toolkit’s Python Tools Folder</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to your toolkit folder, for example:<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Open the <strong>python-tools</strong> subfolder.</li>
  <li>Click the <strong>address bar</strong>, type <code>powershell</code>, and press <strong>Enter</strong>.</li>
</ol>

<p>PowerShell will open with the current directory set to:</p>

<pre><code>...WARC-Preservation-Scripts\python-tools</code></pre>

<hr>

<h2>Run the Extraction for the Entire Collection</h2>

<p>You will now run the script once for the entire collection folder. In the PowerShell window, enter:</p>

<pre><code>python convert_warc_gz.py "C:\path\to\CollectionFolder" -o "C:\path\to\CollectionFolder\Extracted"</code></pre>

<p>Replace the paths with your actual collection folder. For example:</p>

<pre><code>python convert_warc_gz.py "C:\Users\YourName\Desktop\WARCs\Collection-2568" -o "C:\Users\YourName\Desktop\WARCs\Collection-2568\Extracted"</code></pre>

<p>This command will:</p>

<ul>
  <li>Scan the collection folder for all files ending in <code>.warc.gz</code></li>
  <li>Decompress each file into a corresponding <code>.warc</code> file</li>
  <li>Place all extracted <code>.warc</code> files into the <strong>Extracted</strong> subfolder inside that collection</li>
  <li>Leave the original <code>.warc.gz</code> files unchanged</li>
</ul>

<hr>

<h2>What the Script Does</h2>

<p>At the collection level, the script:</p>

<ul>
  <li>Iterates over every <code>.warc.gz</code> file in the specified folder</li>
  <li>Opens each compressed file using Python’s GZIP library</li>
  <li>Streams its contents into a new <code>.warc</code> file in the <strong>Extracted</strong> folder</li>
  <li>Does not create temporary <code>.warc.gz.open</code> files</li>
  <li>Does not modify or delete the original <code>.warc.gz</code> files</li>
</ul>

<p>Example folder structure <strong>before</strong> extraction:</p>

<pre><code>Collection-2568\
  ARCHIVEIT-2568-20110428-00001.warc.gz
  ARCHIVEIT-2568-20130418-00001.warc.gz
  ARCHIVEIT-2568-20250107-00001.warc.gz
</code></pre>

<p>Example folder structure <strong>after</strong> extraction:</p>

<pre><code>Collection-2568\
  ARCHIVEIT-2568-20110428-00001.warc.gz
  ARCHIVEIT-2568-20130418-00001.warc.gz
  ARCHIVEIT-2568-20250107-00001.warc.gz
  Extracted\
    ARCHIVEIT-2568-20110428-00001.warc
    ARCHIVEIT-2568-20130418-00001.warc
    ARCHIVEIT-2568-20250107-00001.warc
</code></pre>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>PowerShell will display which files are currently being processed.</li>
  <li>Each successful extraction will be reported in the console.</li>
  <li>Any errors (for example, corrupted or unreadable files) will also be displayed.</li>
  <li>Do <strong>not</strong> close the PowerShell window until the script has finished processing all files.</li>
</ul>

<hr>

<h2>When the Script Finishes</h2>

<p>For each collection, you should now have:</p>

<ul>
  <li>A collection folder containing the original <code>.warc.gz</code> files</li>
  <li>An <strong>Extracted</strong> subfolder containing the corresponding <code>.warc</code> files</li>
</ul>

<p>These extracted <code>.warc</code> files are used in the next step of the workflow.</p>

<hr>

<h2>Optional: Legacy 7-Zip Extraction Script</h2>

<p>If you are working in an environment where Python is not available, or if your institution prefers a 7-Zip–based workflow, a legacy PowerShell script is still included:</p>

<ul>
  <li>Script name: <code>3_Extract-Folder-Warcs.ps1</code></li>
  <li>Location: toolkit root directory</li>
</ul>

<p>That script uses 7-Zip to extract <code>.warc.gz</code> files at the folder level. However, the <strong>Python method described above is the recommended default</strong> for collection-level processing.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
