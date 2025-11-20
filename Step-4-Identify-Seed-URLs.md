# Step 4 – Identify Seed URLs

**Purpose:**  
Use the script `4_Identify-Seeds.ps1` to read each WARC file and identify the seed URL(s) associated with the crawl.

This step creates a CSV spreadsheet listing all seed URLs found.

---

## Before You Start

You should have:

1. Completed **Step 3 – Rename WARC Files** (recommended)
2. A folder of `.warc` files to analyze  
   Example:  
   `C:\Users\YourName\Documents\WARC_Downloads\renamed`

---

## Choosing the Folder to Analyze

You may analyze:

- The original `.warc` folder  
- The `renamed` folder created in Step 3

For most workflows, the `renamed` folder is preferred.

---

## How to Run the Seed Identification Script

1. Open **File Explorer**.
2. Navigate to the folder that contains the `.warc` files you want to analyze.
3. Copy the full folder path from the address bar.
4. Open a new File Explorer window.
5. Go to your Toolkit folder:  
   `C:\Users\YourName\Documents\WARC-Preservation-Scripts`
6. Find the file:  
   **`4_Identify-Seeds.ps1`**
7. Right-click → **Run with PowerShell**

---

## What the Script Will Ask You

The script will prompt for:

**“Enter the folder path containing the WARC files to analyze”**

Paste the folder path and press **Enter**.

---

## While the Script Is Running

The script will:

- Scan each WARC file  
- Attempt to extract seed URLs  
- Flag files with:
  - No seed found  
  - More than one seed  
- Generate a CSV file with all results

Messages in the PowerShell window may indicate:

- “Processing file…”  
- “Seed found…”  
- “No seed detected…”

---

## When the Script Finishes

1. Return to the folder you provided.
2. Look for a CSV file created by the script.
3. Open it in Excel or another spreadsheet program.

The CSV typically includes:

- Filename  
- Seed URL  
- Notes for missing/multiple seeds  

You now have complete seed metadata for this collection.

---

## End of Workflow

You have now successfully:

- Downloaded WARC files  
- Extracted them  
- Renamed them  
- Identified seed URLs  
- Generated preservation metadata  

You may repeat this workflow for additional Archive-It collections as needed.
