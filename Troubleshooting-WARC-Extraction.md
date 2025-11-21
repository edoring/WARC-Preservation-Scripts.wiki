<h1>Troubleshooting WARC Extraction Issues</h1>

<p>
  This page provides guidance for users who encounter problems when extracting
  <code>.warc.gz</code> files using 7-Zip or Windows tools. The primary extraction
  method for this toolkit remains <strong>7-Zip</strong>, but an alternative
  Python-based extractor is included for situations where 7-Zip cannot complete
  a clean extraction.
</p>

<hr />

<h2>Unexpected Files Ending in <code>.warc.gz.open</code></h2>

<h3>What does <code>.warc.gz.open</code> mean?</h3>

<p>
  During extraction, 7-Zip (and other Windows extraction tools) temporarily
  writes output data to a file named:
</p>

<pre><code>filename.warc.gz.open
</code></pre>

<p>
  This temporary file is normally renamed to:
</p>

<pre><code>filename.warc
</code></pre>

<p>
  after a successful extraction. If the decompression is interrupted for any reason,
  the process never completes and the <code>.open</code> file is left behind.
</p>

<p>
  A <code>.warc.gz.open</code> file indicates an
  <strong>incomplete or failed extraction</strong>.
</p>

<hr />

<h2>Why This Happens</h2>

<p>Common causes include:</p>

<ul>
  <li>The original <code>.warc.gz</code> file is partially corrupted</li>
  <li>7-Zip is interrupted or closed before finishing</li>
  <li>The computer sleeps during extraction</li>
  <li>The target drive runs out of space</li>
  <li>File paths exceed Windows’ maximum length</li>
  <li>The GZIP header or body contains unreadable bytes</li>
</ul>

<p>
  If you see <code>.open</code> at the end of a filename, delete the incomplete
  file and attempt extraction again, or use the Python fallback method below.
</p>

<hr />

<h1>Alternative Extraction Method (Python Fallback)</h1>

<p>
  A Python-based extractor is included in this toolkit for situations where 7-Zip
  fails or repeatedly produces <code>.open</code> temporary files. This method
  performs a clean GZIP → WARC conversion without the intermediate
  <code>.open</code> file and is more resilient to minor file inconsistencies.
</p>

<h2>Requirements</h2>

<ul>
  <li>Python 3.8 or higher</li>
  <li>No additional libraries needed</li>
</ul>

<h2>Script Location</h2>

<pre><code>python-tools/convert_warc_gz.py
</code></pre>

<h2>Extract a Single <code>.warc.gz</code> File</h2>

<pre><code>python convert_warc_gz.py "C:\path\to\file.warc.gz"
</code></pre>

<h2>Extract All <code>.warc.gz</code> Files in a Folder</h2>

<pre><code>python convert_warc_gz.py "C:\path\to\folder"
</code></pre>

<h2>Notes</h2>

<ul>
  <li>Input <code>.warc.gz</code> files are never modified</li>
  <li>Output <code>.warc</code> files are written directly (no temp <code>.open</code> files)</li>
  <li>
    This method is recommended when 7-Zip encounters corrupted or partially
    downloaded WARC files
  </li>
</ul>
