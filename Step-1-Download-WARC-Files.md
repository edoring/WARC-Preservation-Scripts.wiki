<h1>Step 1 – Download WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>1_Download-WARCs-ByCollection.ps1</code> to download WARC files from an Archive-It collection. 
This step collects all the <code>.warc.gz</code> files for your chosen collection. No technical experience is required.</p>

<hr>

<h2>Before You Start</h2>

<p>You will need:</p>

<ul>
  <li>Your <strong>Archive-It username</strong></li>
  <li>Your <strong>Archive-It password</strong></li>
  <li>The <strong>Archive-It Collection ID</strong> (a number)</li>
  <li>A folder where the downloaded WARC files will be saved</li>
</ul>

<p>If you don’t have a downloads folder yet, create one:</p>

<ul>
  <li>Open File Explorer</li>
  <li>Go to your <strong>Webcrawl Tools</strong> folder (or any folder you prefer)</li>
  <li>Right-click → <strong>New &gt; Folder</strong></li>
  <li>Name it: <code>WARCs</code></li>
</ul>

<p>Example folder path:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<hr>

<h2>Understanding Folder Paths</h2>

<p>A folder “path” tells the script exactly where to save your downloaded files.</p>

<p>To copy a folder path:</p>

<ol>
  <li>Open the folder in File Explorer</li>
  <li>Click once in the address bar at the top</li>
  <li>The full path will highlight</li>
  <li>Copy the highlighted text</li>
</ol>

<p>You will paste this path into PowerShell when asked.</p>

<hr>

<h2>How to Run the Download Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>1_Download-WARCs-ByCollection.ps1</strong></li>
  <li>Right-click the file.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open and the script will begin asking questions.</p>

<hr>

<h2>What the Script Will Ask You</h2>

<p>You will be prompted for the following:</p>

<ol>
  <li><strong>Archive-It username</strong><br>
      Type it in and press <strong>Enter</strong>.</li>
  <li><strong>Archive-It password</strong><br>
      Type or paste it in (it will be hidden) and press <strong>Enter</strong>.</li>
  <li><strong>Collection ID</strong><br>
      Only type the number (example: <code>2091</code>) and press <strong>Enter</strong>.</li>
  <li><strong>Folder path for downloads</strong><br>
      Paste the folder path you copied earlier and press <strong>Enter</strong>.</li>
</ol>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>You may see messages about contacting Archive-It</li>
  <li>WARC files will begin downloading automatically</li>
  <li>Filenames may appear as they download</li>
  <li>Do <strong>not</strong> close PowerShell until the script finishes completely</li>
</ul>

<p>If you see messages such as:</p>

<ul>
  <li>“Unauthorized”</li>
  <li>“Invalid password”</li>
  <li>“Collection not found”</li>
</ul>

<p>Check your information and try again.</p>

<hr>

<h2>When the Script Finishes</h2>

<ol>
  <li>Open the folder you selected for downloads.</li>
  <li>You should now see several files ending in <code>.warc.gz</code>.</li>
</ol>

<p>Example:</p>

<pre><code>ARCHIVEIT-XXXX-JOBXXXXX-...warc.gz
ARCHIVEIT-XXXX-JOBXXXXX-...warc.gz
</code></pre>

<p>These compressed files will be checked, extracted, and renamed in the following steps.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-2-Verify-and-Repair-WARC-Downloads">Step 2 – Verify and Repair WARC Downloads</a></p>
