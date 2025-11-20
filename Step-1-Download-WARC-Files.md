# Step 1 – Download WARC Files

**Purpose:**  
Use the script `1_Download-WARCs-ByCollection.ps1` to download WARC files from a selected Archive-It collection. No technical experience is required.

---

## Before You Start

You will need:

1. Your **Archive-It email**
2. Your **Archive-It API key**
3. The **Archive-It collection ID** (a number)
4. A folder where the downloaded WARC files will be saved  
   - Example: `C:\Users\YourName\Documents\WARC_Downloads`

If this folder does not exist, create it before beginning:

- Open File Explorer  
- Navigate to Documents  
- Right-click → **New > Folder**  
- Name it: `WARC_Downloads`

---

## Understanding Folder Paths

A folder “path” is the full location of a folder on your computer.

Example: C:\Users\YourName\Documents\WARC_Downloads

To copy a folder path:

1. Open the folder in File Explorer  
2. Click once in the address bar at the top  
3. Copy the highlighted text

You will paste this path into the script when prompted.

---

## How to Run the Download Script

1. Open **File Explorer**.
2. Go to your Toolkit folder (example):  
   `C:\Users\YourName\Documents\WARC-Preservation-Scripts`
3. Locate the file:  
   **`1_Download-WARCs-ByCollection.ps1`**
4. Right-click the file.
5. Select **Run with PowerShell**.

A PowerShell window will open.  
Wait for the first prompt.

---

## What the Script Will Ask You

The script will ask for information one line at a time:

1. **Archive-It username**  
   - Type your full Archive-It username 
   - Press **Enter**

2. **Archive-It API key**  
   - Paste or type your Archive-It password  
   - Press **Enter**

3. **Collection ID**  
   - Type only the number (example: `2091`)  
   - Press **Enter**

4. **Folder path for downloads**  
   - Copy your chosen folder path from File Explorer  
   - Right-click inside PowerShell to paste  
   - Press **Enter**

---

## While the Script Is Running

- You may see messages about contacting Archive-It.
- Files will begin downloading automatically.
- The window may show progress or filenames.
- Do **not** close the window until it stops printing lines.

If you see errors like:

- “Unauthorized”  
- “Invalid key”  
- “Collection not found”

Check the information you entered and try again.

---

## When the Script Finishes

1. Open the folder you selected for downloads.  
2. You should now see several files ending in `.warc.gz`.

Examples:

ARCHIVEIT-XXXX-JOBXXXXX-...warc.gz
ARCHIVEIT-XXXX-JOBXXXXX-...warc.gz


These are the compressed WARC files that will be extracted in **Step 2**.

---

## Continue to Next Step

➡️ **[Step 2 – Extract WARC Files](Step-2-Extract-WARC-Files)**


