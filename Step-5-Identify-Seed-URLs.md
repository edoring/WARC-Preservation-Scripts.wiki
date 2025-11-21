<h1>Step 5 – Identify Seed URLs</h1>

<p><strong>Purpose:</strong><br>
Use the script <code>5_Identify-Seeds.ps1</code> to scan each WARC file and extract the best possible seed URLs. 
This step reads every WARC and looks for the domains inside it, selecting both a ROOT seed and a CONTENT seed. 
An Excel file is created with detailed results for preservation and metadata use.</p>

<hr>

<h2>Before You Start</h2>

<p>You should have:</p>

<ul>
  <li>Completed <strong>Step 4 – Rename WARC Files</strong> (recommended)</li>
  <li>A folder containing your <code>.warc</code> or <code>.warc.gz</code> files (either original or renamed)</li>
</ul>

<p>Example folder:</p>

<pre><code>D:\Webcrawl Tools\WARC-Preservation-Scripts\WARCs\Collection-2568\renamed
</code></pre>

<hr>

<h2>What This Step Does</h2>

<p>The seed identification tool:</p>

<ul>
  <li>Reads all URLs from each WARC file</li>
  <li>Groups URLs by host/domain</li>
  <li>Identifies the <strong>primary host</strong> (the domain with the most URLs)</li>
  <li>Determines two seed URLs:
    <ul>
      <li><strong>ROOT Seed</strong> – <code>scheme://host/</code> (like <code>https://www.ok.gov/</code>)</li>
      <li><strong>CONTENT Seed</strong> – the shallowest, cleanest real page (example: <code>https://ok.gov/omvc/</code>)</li>
    </ul>
  </li>
  <li>Creates an Excel file named <strong>warc_seed_report.xlsx</strong> in the same folder as your WARCs</li>
  <li>Includes two worksheets:
    <ul>
      <li><strong>All Hosts</strong> – every host found in every WARC</li>
      <li><strong>Primary Seeds</strong> – one best seed pair per WARC</li>
    </ul>
  </li>
</ul>

<hr>

<h2>How to Run the Seed Identification Script</h2>

<ol>
  <li>Open <strong>File Explorer</strong>.</li>
  <li>Go to your Toolkit folder (example):<br>
      <code>D:\Webcrawl Tools\WARC-Preservation-Scripts</code></li>
  <li>Find the file:<br>
      <strong>5_Identify-Seeds.ps1</strong></li>
  <li>Right-click it.</li>
  <li>Select <strong>Run with PowerShell</strong>.</li>
</ol>

<p>A PowerShell window will open.</p>

<hr>

<h2>What the Script Will Ask</h2>

<p>You will be prompted for:</p>

<ul>
  <li>The <strong>full path</strong> to either:
    <ul>
      <li>a single WARC file, or</li>
      <li>a folder containing WARCs</li>
    </ul>
  </li>
  <li>Whether to search inside subfolders (Y/N)</li>
</ul>

<p>The tool automatically chooses the correct location to save the Excel report.</p>

<hr>

<h2>How the Tool Selects Seeds</h2>

<p>For each WARC file, the script determines:</p>

<ul>
  <li><strong>Primary Host</strong> – the domain with the most URLs</li>
  <li><strong>ROOT Seed</strong> – <code>scheme://host/</code></li>
  <li><strong>CONTENT Seed</strong> – best real page on that host, chosen by:
    <ul>
      <li>no query string</li>
      <li>shallowest path</li>
      <li>HTTPS preferred</li>
      <li>shortest URL wins ties</li>
    </ul>
  </li>
</ul>

<p>You will see output in PowerShell such as:</p>

<pre><code>[*] PRIMARY 2568_20250107.warc | HOST: www.ok.gov | 
    ROOT SEED: https://www.ok.gov/ | CONTENT SEED: https://www.ok.gov/omvc/ | 312 URLs
</code></pre>

<hr>

<h2>When the Script Finishes</h2>

<p>You will find an Excel file in the same folder as your WARCs:</p>

<pre><code>warc_seed_report.xlsx
</code></pre>

<p>It contains two sheets:</p>

<ul>
  <li><strong>All Hosts</strong> – every domain found in every WARC</li>
  <li><strong>Primary Seeds</strong> – the best ROOT and CONTENT seed for each WARC</li>
</ul>

<p>This completes the metadata needed for loading your WARCs into a preservation system like Preservica.</p>

<hr>

<h2>End of Workflow</h2>

<p>You have now completed all steps of the WARC Preservation Toolkit workflow:</p>

<ul>
  <li>Downloaded WARCs</li>
  <li>Verified & repaired downloads</li>
  <li>Extracted files</li>
  <li>Renamed WARCs</li>
  <li>Identified seed URLs</li>
</ul>

<p>Your collection is now fully processed and ready for archival preservation.</p>
