# Step 1: Download WARC Files

This step uses the script **1_Download-WARCs-ByCollection.ps1** to download WARC files from an Archive-It collection.

You do not need technical experience to run this script. It will ask you simple questions and handle the rest automatically.

---

## Before You Begin
Make sure you have:
- Your Archive-It email address  
- Your Archive-It API key  
- The collection number you want to download  

---

## Running the Script

1. Go to the folder containing the toolkit.
2. Right-click **1_Download-WARCs-ByCollection.ps1**.
3. Select **Run with PowerShell**.
4. When prompted, enter:
   - Your Archive-It email  
   - Your Archive-It API key  
   - The collection ID  
   - The folder where files should be saved

The script will begin downloading all WARC files from the chosen collection.

---

## Result
When finished, you will have a folder of files ending in **.warc.gz**.  
These compressed files will be opened in Step 2.

---

## Continue to Next Step:
➡️ [Step 2: Extract WARC Files](Step-2-Extract-WARC-Files)
