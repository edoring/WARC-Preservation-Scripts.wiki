# Step 3: Rename WARC Files

This step uses **3_Rename_WARCs.ps1** to rename all `.warc` files with the correct agency name and capture date.

This script automatically runs the Python renaming tool for you, so you do not need to open or run Python manually.

---

## Running the Script

1. Go to the folder containing the toolkit.
2. Right-click **3_Rename_WARCs.ps1**.
3. Select **Run with PowerShell**.
4. When prompted:
   - Choose the folder containing your `.warc` files  
   - Enter the agency name (example: ODL)

The script will:
- Detect the date for each WARC  
- Create new filenames in the format:  
  **AgencyName_YYYYMMDD.warc**
- Save renamed copies into a new folder called **renamed**
- Create a CSV spreadsheet listing original and new names

---

## Result
All WARC files are now renamed consistently and stored in the **renamed** folder.

---

## Continue to Next Step:
➡️ [Step 4: Identify Seed URLs](Step-4-Identify-Seed-URLs)
