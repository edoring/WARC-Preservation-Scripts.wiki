<h1>Step 3 – Extract WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the PowerShell script <code>3_Extract-Collection-WARCs_Python.ps1</code> to extract all compressed <code>.warc.gz</code> files in a collection folder into standard <code>.warc</code> files. This step runs the Python script <code>convert_warc_gz.py</code> behind the scenes, working at the <strong>collection level</strong> and producing clean, preservation-ready WARC files for later steps.</p>

<p style="margin-top: 0.75em;"><em>
If you encounter extraction errors or unexpected temporary files, see 
<a href="Troubleshooting-WARC-Extraction">Troubleshooting WARC Extraction</a> for additional guidance.
</em></p>

<hr>

<h2>Before You Start</h2>

<p>Make sure you have:</p>

<ul>
  <li>Completed <strong>Step 1 – Download WARC Files</strong></li>
  <li>Completed <strong>Step 2 – Verify and Repair WARC Downloads</strong></li>
  <li>A <strong>collection folder</strong> containing one or more <code>.warc.gz</code> files<br>
      (for example: <code>C:\Users\YourName\Desktop\WARCs\Collection-2568</code>)</li>
  <li>Installed Python 3.8 or higher</li>
  <li>Downloaded this repository so that the following files are in the <strong>same folder</strong>:
    <ul>
      <li><code>convert_warc_gz.py</code></li>
      <li><code>3_Extract-Collection-WARCs_Python.ps1</code></li>
      <li><code>Legacy_Extract-Folder-Warcs.ps1</code> (legacy method, optional)</li>
    </ul>
  </li>
</ul>

<p>To confirm Python is available, open <strong>PowerShell</strong> and run:</p>

<pre><code>python --version</code></pre>

<p>If a version number appears (for example <code>Python 3.11.2</code>), you are ready to proceed.</p>

<hr>

<h2>Step 3.1 – Identify the Collection Folder</h2>

<p>You will need the path to the folder that holds the collection’s <code>.warc.gz</code> files.</p>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to the collection folder containing your <code>.warc.gz</code> files.</li>
  <li>Click once in the <strong>address bar</strong> at the top of the window.</li>
  <li>Copy the full folder path, for example:<br>
      <code>C:\Users\YourName\Desktop\WARCs\Collection-2568</code></li>
</ol>

<p>You will paste this path into the PowerShell window when prompted.</p>

<hr>

<h2>Step 3.2 – Open the Toolkit Folder and Launch the Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong> again.</li>
  <li>Navigate to the folder where this toolkit repository is stored. For example:<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Locate the file:<br>
      <strong>3_Extract-Collection-WARCs_Python.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open and display a header for <strong>Step 3 – Extract Collection WARCs (Python-based extraction)</strong>.</p>

<hr>

<h2>Step 3.3 – Respond to the Prompts</h2>

<p>The script will guide you through a few questions.</p>

<ul>
  <li><strong>1. Collection folder path</strong><br>
      You will see:<br>
      <code>Enter the FULL path to the collection folder containing .warc.gz files</code><br>
      Paste the collection folder path you copied earlier, then press <strong>Enter</strong>.</li>

  <li style="margin-top: 0.5em;"><strong>2. Output folder (optional)</strong><br>
      The script will suggest a default output folder named <strong>Extracted</strong> inside the collection folder, for example:<br>
      <code>C:\Users\YourName\Desktop\WARCs\Collection-2568\Extracted</code><br><br>
      You will be prompted to either:
      <ul>
        <li>Press <strong>Enter</strong> to accept the default, or</li>
        <li>Type a different folder path for the extracted <code>.warc</code> files and press <strong>Enter</strong>.</li>
      </ul>
  </li>

  <li style="margin-top: 0.5em;"><strong>3. Confirmation</strong><br>
      The script will summarize:
      <ul>
        <li>The collection folder containing <code>.warc.gz</code> files</li>
        <li>The output folder for extracted <code>.warc</code> files</li>
      </ul>
      Then it will ask:<br>
      <code>Proceed with extraction? (Y/N)</code><br>
      Type <strong>Y</strong> and press <strong>Enter</strong> to begin. Type <strong>N</strong> to cancel.</li>
</ul>

<hr>

<h2>Step 3.4 – What the Script Does</h2>

<p>When you confirm, <code>3_Extract-Collection-WARCs_Python.ps1</code> will call <code>python convert_warc_gz.py</code> using the paths you provided. At the collection level, the script will:</p>

<ul>
  <li>Scan the selected folder for all files ending in <code>.warc.gz</code> (non-recursive, one collection folder at a time)</li>
  <li>Create the output folder (for example, <strong>Extracted</strong>) if it does not already exist</li>
  <li>Decompress each <code>.warc.gz</code> file into a corresponding <code>.warc</code> file</li>
  <li>Write each <code>.warc</code> file to the output folder</li>
  <li>Leave all original <code>.warc.gz</code> files untouched</li>
</ul>

<p>Example folder structure <strong>before</strong> extraction:</p>

<pre><code>Collection-2568\
  ARCHIVEIT-2568-20110428.warc.gz
  ARCHIVEIT-2568-20130418.warc.gz
  ARCHIVEIT-2568-20250107.warc.gz
</code></pre>

<p>Example folder structure <strong>after</strong> extraction (using the default <code>Extracted</code> subfolder):</p>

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

<h2>Step 3.5 – While the Script Is Running</h2>

<ul>
  <li>Each <code>.warc.gz</code> file being processed will be displayed in the PowerShell window.</li>
  <li>Success messages will appear for each extracted <code>.warc</code> file.</li>
  <li>If a file is corrupted or unreadable, an error message will appear for that specific file.</li>
  <li>Do <strong>not</strong> close the PowerShell window until the script finishes and displays the extraction summary.</li>
</ul>

<hr>

<h2>Step 3.6 – When Extraction Is Complete</h2>

<p>At the end of the process, the PowerShell window will display a summary indicating how many files were:</p>

<ul>
  <li>Successfully extracted</li>
  <li>Skipped (if an output file already existed)</li>
  <li>Failed (due to errors or corruption)</li>
</ul>

<p>For each collection, you should now have:</p>

<ul>
  <li>The original <code>.warc.gz</code> files in the collection folder</li>
  <li>A matching set of extracted <code>.warc</code> files in the chosen output folder (typically an <strong>Extracted</strong> subfolder)</li>
</ul>

<p>These extracted <code>.warc</code> files will be used in subsequent steps of the workflow.</p>

<hr>

<h2>Optional: Legacy 7-Zip Extraction Script</h2>

<p>If Python is not available in your environment, or if you need to use the previous 7-Zip based method, a legacy script remains included:</p>

<ul>
  <li><strong>Script name:</strong> <code>Legacy_Extract-Folder-Warcs.ps1</code></li>
  <li><strong>Location:</strong> repository root</li>
</ul>

<p>This legacy script uses 7-Zip to extract <code>.warc.gz</code> files and may create temporary <code>.open</code> files in some cases. The Python-based workflow described above is the <strong>recommended default</strong> for collection-level extraction.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></p>
