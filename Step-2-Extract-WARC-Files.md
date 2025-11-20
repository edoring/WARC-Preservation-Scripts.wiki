
# Step 2 – Extract WARC Files

**Purpose:**  
Convert downloaded `.warc.gz` files into standard `.warc` files using the script `2_Extract-Folder-Warcs.ps1`.

---

## Before You Start

Make sure:

1. You completed **Step 1 – Download WARC Files**
2. You have a folder that contains `.warc.gz` files  
   Example:  
   `C:\Users\YourName\Documents\WARC_Downloads`

---

## Confirming Your Download Folder

1. Open **File Explorer**.
2. Navigate to your download folder.
3. Verify the folder contains files ending in `.warc.gz`.
4. Click in the **address bar** and copy the full path.

You will paste this path into the script.

---

## How to Run the Extract Script

1. Open **File Explorer** again.
2. Go to your Toolkit folder, for example:  
   `C:\Users\YourName\Documents\WARC-Preservation-Scripts`
3. Locate the file:  
   **`2_Extract-Folder-Warcs.ps1`**
4. Right-click the file.
5. Choose **Run with PowerShell**.

A PowerShell window will open.

---

## What the Script Will Ask

The script will ask for:

**“Enter the path to the folder containing your .warc.gz files”**

Paste the folder path you copied earlier and press **Enter**.

---

## While the Script Is Running

- Each `.warc.gz` file will be opened and extracted.
- New `.warc` files will appear in the same folder.
- The original `.warc.gz` files will **not** be deleted.

Do not close the PowerShell window until it finishes.

---

## When the Script Finishes

1. Return to your download folder.
2. You should now see both:
   - `.warc.gz` files  
   - `.warc` files  

Example:

ARCHIVEIT-XXXX-JOBXXXXX-...warc.gz
ARCHIVEIT-XXXX-JOBXXXXX-...warc


Continue with the `.warc` files in **Step 3**.

---

## Continue to Next Step

➡️ **[Step 3 – Rename WARC Files](Step-3-Rename-WARC-Files)**
