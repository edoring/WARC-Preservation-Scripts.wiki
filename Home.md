<h1>WARC Preservation Toolkit – Step-by-Step Guide</h1>

<p>This toolkit helps you download, verify, extract, rename, and analyze 
Archive-It WARC files on a Windows computer. All tools are designed to be 
easy to run with simple prompts—no coding experience required.</p>

<hr>

<h2>What This Toolkit Does</h2>

<p>The toolkit provides a complete workflow for preparing Archive-It WARC files 
for digital preservation. Each step uses a script that you run with a 
right-click in Windows.</p>

<ul>
  <li>Download WARC files from Archive-It</li>
  <li>Verify all files were downloaded correctly</li>
  <li>Extract compressed <code>.warc.gz</code> files</li>
  <li>Rename WARC files using a consistent pattern</li>
  <li>Identify primary seed URLs from each WARC</li>
  <li>Create metadata files along the way (TXT, JSON, CSV, XLSX)</li>
</ul>

<p>You do <strong>not</strong> need to know PowerShell or Python—everything runs through simple prompts.</p>

<hr>

<h2>Before You Start</h2>

<p>Make sure you have:</p>

<ul>
  <li>The full Toolkit folder downloaded from GitHub</li>
  <li>Python installed (instructions in the README)</li>
  <li>Permission to run PowerShell scripts on your computer</li>
  <li>Your Archive-It username and password</li>
  <li>Your Archive-It Collection ID</li>
</ul>

<p>The Toolkit folder already contains all helper tools you need, including 
<code>wget</code>, <code>jq</code>, and Python scripts.</p>

<hr>

<h2>About PowerShell</h2>

<p>PowerShell is built into Windows and is needed for running the scripts 
in this toolkit. You do not need to write commands. Instead, you will:</p>

<ul>
  <li>Right-click a script</li>
  <li>Select <strong>Run with PowerShell</strong></li>
  <li>Read the prompts</li>
  <li>Paste in folder paths when asked</li>
</ul>

<p>All scripts guide you through the process from start to finish.</p>

<hr>

<h2>Toolkit Workflow</h2>

<p>The workflow is divided into five steps. Complete them in this order:</p>

<ol>
  <li><a href="Step-1-Download-WARC-Files">Step 1 – Download WARC Files</a></li>
  <li><a href="Step-2-Verify-and-Repair-WARC-Downloads">Step 2 – Verify & Repair Downloads</a></li>
  <li><a href="Step-3-Extract-WARC-Files">Step 3 – Extract WARC Files</a></li>
  <li><a href="Step-4-Rename-WARC-Files">Step 4 – Rename WARC Files</a></li>
  <li><a href="Step-5-Identify-Seed-URLs">Step 5 – Identify Seed URLs</a></li>
</ol>

<p>Each page explains exactly what the step does and how to run it.</p>

<hr>

<h2>Folder Structure</h2>

<p>You can store your WARC files anywhere, but most users find it easiest to keep 
everything inside the main Toolkit folder.</p>

<p>Example structure:</p>

<pre><code>WARC-Preservation-Scripts/
├── 1_Download-WARCs-ByCollection.ps1
├── 2_Check-WarcDownloads.ps1
├── 3_Extract-Folder-Warcs.ps1
├── 4_Rename-WARCs.ps1
├── 5_Identify-Seeds.ps1
├── WARCs/
│   ├── Collection-2568/
│   ├── Collection-2091/
│   └── ...
</code></pre>

<p>Each script will create any needed folders automatically.</p>

<hr>

<h2>Metadata Files Created During the Workflow</h2>

<p>Several helpful files are generated automatically:</p>

<ul>
  <li><strong>warc_urls-Collection-ID.txt</strong> – list of all WARC URLs found</li>
  <li><strong>WarcDownloadReport.txt</strong> – summary of missing/partial files</li>
  <li><strong>wasapi_manifest.json</strong> – complete Archive-It manifest</li>
  <li><strong>AGENCY_warc_renames.csv</strong> – rename metadata</li>
  <li><strong>warc_seed_report.xlsx</strong> – seed URL analysis</li>
</ul>

<p>These files support long-term documentation and preservation needs.</p>

<hr>

<h2>Repository & Documentation</h2>

<p>The full project, scripts, and documentation are available here:</p>

<p><a href="https://github.com/edoring/WARC-Preservation-Scripts">https://github.com/edoring/WARC-Preservation-Scripts</a></p>

<p>The Toolkit is designed to be simple enough for beginners and powerful enough 
for archivists working with large-scale web captures.</p>

<hr>

<p><em>Created and maintained by Elizabeth Doring<br>

---

## Transparency Statement: AI in Toolkit Development

AI tools were incorporated during the development of this project to assist with:

- Generating and refining PowerShell and Python script logic  
- Drafting and structuring user documentation  
- Ensuring instructions are clear for users with minimal technical experience  

All AI-generated material was manually reviewed, edited, and tested to ensure accuracy and reliability.

