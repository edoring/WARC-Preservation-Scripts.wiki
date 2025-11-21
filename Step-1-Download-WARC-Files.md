<h1>Step 1 – Download WARC Files</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>1_Download-WARCs-ByCollection.ps1</code> to download all WARC files from an Archive-It collection. 
This step uses built-in prompts and automatically saves files into a folder created by the script. No technical experience is required.</p>

<hr>

<h2>Before You Start</h2>

<p>You will need:</p>

<ul>
  <li>Your <strong>Archive-It username</strong></li>
  <li>Your <strong>Archive-It password</strong></li>
  <li>The <strong>Collection ID</strong> you want to download (for example: <code>2093</code>)</li>
</ul>

<p>The script automatically creates the download folder for you.  
You do not need to create a folder manually.</p>

<hr>

<h2>Where the Files Will Be Saved</h2>

<p>All WARC files are saved inside the Toolkit folder, in this structure:</p>

<pre><code>WARC-Preservation-Scripts\
  WARCs\
    Collection-<CollectionID>\
      (all downloaded .warc.gz files)
</code></pre>

<p>Example:</p>

<pre><code>D:\Webcrawl Tools\WARC-Preservation-Scripts\WARCs\Collection-2536\
</code></pre>

<hr>

<h2>How to Run the Download Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>D:\Webcrawl Tools\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>1_Download-WARCs-ByCollection.ps1</strong></li>
  <li>Right-click it.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask You</h2>

<p>The script will prompt for:</p>

<ol>
  <li><strong>Collection ID</strong>  
      Type only the number and press Enter.</li>

  <li><strong>Archive-It username</strong>  
      Type your username (example: <code>edoring</code>) and press Enter.</li>

  <li><strong>Archive-It password</strong>  
      Type your password (hidden as you type) and press Enter.</li>
</ol>

<p>After entering these values, the script begins gathering WARC URLs from Archive-It.</p>

<hr>

<h2>What the Script Does Automatically</h2>

<p>The script performs the following steps for you:</p>

<ul>
  <li>Contacts Archive-It using your credentials</li>
  <li>Pages through all WASAPI results</li>
  <li>Extracts WARC download URLs using <code>jq.exe</code></li>
  <li>Saves the list of URLs to:<br>
      <code>warc_urls-Collection-&lt;ID&gt;.txt</code></li>
  <li>Downloads all <code>.warc.gz</code> files using <code>wget.exe</code></li>
  <li>Creates a detailed log file of the entire process</li>
</ul>

<p>You do not need to choose a folder.  
Everything is handled automatically.</p>

<hr>

<h2>While the Script Is Running</h2>

<ul>
  <li>You will see messages for each WASAPI page (Page 1, Page 2, etc.)</li>
  <li>You will see filenames appear as they download</li>
  <li>All activity is stored in a timestamped log file</li>
  <li>Do <strong>not</strong> close the window until the script finishes</li>
</ul>

<p>If you see messages like:</p>

<ul>
  <li>“Unauthorized”</li>
  <li>“Collection not found”</li>
  <li>“jq.exe missing”</li>
  <li>“wget.exe missing”</li>
</ul>

<p>Correct the issue and run the script again.</p>

<hr>

<h2>When the Script Finishes</h2>

<p>Open the folder:</p>

<pre><code>WARC-Preservation-Scripts\WARCs\Collection-&lt;ID&gt;\
</code></pre>

<p>You will now see all <code>.warc.gz</code> files for the collection.</p>

<p>Examples:</p>

<pre><code>ARCHIVEIT-2568-JOB1234567-...warc.gz
ARCHIVEIT-2568-JOB1234567-...warc.gz
</code></pre>

<p>These files will be checked and extracted in later steps.</p>

<hr>

<h2>Continue to Next Step</h2>

<p>➡️ <a href="Step-2-Verify-and-Repair-WARC-Downloads">Step 2 – Verify and Repair WARC Downloads</a></p>
