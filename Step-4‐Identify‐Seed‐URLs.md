# Step 4: Identify Seed URLs

This step uses **4_Identify-Seeds.ps1** to read each WARC file and identify the seed URL(s) used during the crawl.

This script automatically runs the Python seed-detection tool. No technical knowledge is required.

---

## Running the Script

1. Go to the folder containing the toolkit.
2. Right-click **4_Identify-Seeds.ps1**.
3. Select **Run with PowerShell**.
4. When prompted, choose the folder containing your `.warc` files.

The script will:
- Scan each WARC file
- Identify the seed URL
- Note files that contain multiple or missing seeds
- Create a CSV spreadsheet of all results

---

## Result
You will receive a clear spreadsheet listing the seed URLs for each WARC file.  
This completes the WARC processing workflow.

---

## Return to Start:
⬅️ [Back to Home](Home)
