<h1>Step 4 – Rename WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>4_Rename_WARCs.ps1</code> to rename WARC files using a clear naming pattern and create a CSV file with metadata about the changes.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure:</p>

<ul>
  <li>You completed <strong>Step 3 – Extract WARC Files</strong></li>
  <li>You have a folder containing extracted <code>.warc</code> files</li>
  <li>You chose an <strong>agency name</strong> for the filenames</li>
</ul>

<p>Example folder:</p>

<pre><code>C:\Users\YourName\Documents\WARC_Downloads
</code></pre>

<hr>

<h2>How to Run the Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Navigate to your <code>.warc</code> folder.</li>
  <li>Copy the full folder path from the address bar.</li>
  <li>Open a new File Explorer window.</li>
  <li>Go to your Toolkit directory (example):<br>
      <code>C:\Users\YourName\Documents\WARC-Preservation-Scripts</code></li>
  <li>Find:<br>
      <strong>4_Rename_WARCs.ps1</strong></li>
  <li>Right-click → <strong>Run with PowerShell</strong></li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask</h2>

<ul>
  <li><strong>The folder containing your WARC files</strong>  
      Paste the path and press <strong>Enter</strong></li>
  <li><strong>Agency name</strong> (example: <code>ODL</code>)  
      Type the name exactly as you want it to appear</li>
</ul>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>The script reads each WARC file</li>
  <li>Extracts the crawl date</li>
  <li>Creates renamed versions using your agency name</li>
  <li>Writes metadata to a CSV file</li>
</ul>

<p>A new folder named <strong>renamed</strong> will be created inside your WARC folder.</p>

<hr>

<h2>When the Script Finishes</h2>

<ul>
  <li>Open your WARC folder</li>
  <li>Open the <strong>renamed</strong> subfolder</li>
  <li>You should see files like:
    <ul>
      <li><code>ODL_20110428.warc</code></li>
      <li><code>ODL_20130418.warc</code></li>
    </ul>
  </li>
  <li>Find the CSV metadata file and open it in Excel if needed</li>
</ul>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-5-Identify-Seed-URLs">Step 5 – Identify Seed URLs</a></p>
