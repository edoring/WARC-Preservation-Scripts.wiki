# Step 3 – Rename WARC Files

**Purpose:**  
Use the script `3_Rename_WARCs.ps1` to rename WARC files using a standard naming format and to create a metadata CSV file documenting changes.

The script automatically uses Python in the background; you do not run Python manually.

---

## Before You Start

Ensure:

1. You completed **Step 2 – Extract WARC Files**
2. You have a folder containing `.warc` files  
   Example:  
   `C:\Users\YourName\Documents\WARC_Downloads`
3. You have chosen an **agency name** for the filenames  
   Example: `ODL`

---

## About the Naming Format

Renamed files will follow this pattern:

AgencyName_YYYYMMDD.warc


The script also produces a **CSV file** showing:

- Original filename  
- New filename  
- Extracted date  
- Any errors or warnings  

---

## How to Run the Rename Script

1. Open **File Explorer**.
2. Navigate to your `.warc` file folder.
3. Copy the full folder path from the address bar.
4. Open a new File Explorer window.
5. Go to the Toolkit folder:  
   `C:\Users\YourName\Documents\WARC-Preservation-Scripts`
6. Locate:  
   **`3_Rename_WARCs.ps1`**
7. Right-click → **Run with PowerShell**

---

## What the Script Will Ask You

The script will prompt for:

1. **Folder containing `.warc` files**  
   - Paste the folder path  
   - Press **Enter**

2. **Agency name**  
   - Type it exactly (e.g., `ODL`)  
   - Press **Enter**

The script will begin processing.

---

## While the Script Is Running

You may see messages about:

- Reading files  
- Extracting dates  
- Creating renamed versions  
- Writing CSV metadata  

A new folder named **`renamed`** will be created inside the folder you provided.

---

## When the Script Finishes

1. Open the folder containing your `.warc` files.
2. Open the new **`renamed`** folder.
3. You should see files named like:  
   - `ODL_20110428.warc`  
   - `ODL_20130418.warc`

4. Look for the CSV metadata file created by the script.  
   Open it with Excel if needed.

---

## Continue to Next Step

➡️ **[Step 4 – Identify Seed URLs](Step-4-Identify-Seed-URLs)**

