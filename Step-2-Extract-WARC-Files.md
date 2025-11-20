
---

## 3️⃣ Step 2 page (`Step 2-Extract-WARC-Files`)

```markdown
# Step 2 – Extract WARC Files

**Goal of this step:**  
Turn the downloaded `.warc.gz` files into standard `.warc` files using the `2_Extract-Folder-Warcs.ps1` script.

You are still only:

- Opening folders
- Right-clicking a script
- Entering the path to your download folder

---

## What You Need Before Starting Step 2

You should have:

1. Completed **Step 1 – Download WARC Files**.  
2. A folder that contains `.warc.gz` files from that step.  
   - Example path:  
     `C:\Users\YourName\Documents\WARC_Downloads`

---

## Confirming the Download Folder

1. Open **File Explorer**.

2. Navigate to your download folder (e.g. `WARC_Downloads`).

3. Confirm that you see files ending in `.warc.gz`.

4. Click once in the address bar at the top of File Explorer, then copy the full path (e.g. `C:\Users\YourName\Documents\WARC_Downloads`).  
   You will paste this into PowerShell in a moment.

---

## Running the Extract Script

1. Open **File Explorer** in a new window.

2. Navigate to your **WARC Preservation Toolkit** folder, for example:
   - `C:\Users\YourName\Documents\WARC-Preservation-Scripts-main`

3. Find the file named:  
   **`2_Extract-Folder-Warcs.ps1`**

4. Right-click on `2_Extract-Folder-Warcs.ps1`.

5. Click **Run with PowerShell**.

6. A blue PowerShell window will open.

---

## What the Script Will Ask You

The script will ask for the **folder path** where your downloaded `.warc.gz` files are stored.

When prompted:

1. Go back to your File Explorer window that shows the folder with `.warc.gz` files.

2. Click in the **address bar** at the top to highlight the path.

3. Press **Ctrl + C** to copy the path.

4. Click inside the PowerShell window.

5. Right-click to paste the folder path (or use Ctrl + V).

6. Press **Enter**.

---

## While the Script is Running

- The script will:
  - Look through the folder you provided
  - Find all files ending in `.warc.gz`
  - Extract them into `.warc` files

- You may see messages about files being processed.

- Do not close the window until it has finished.

---

## When the Script is Finished

1. Return to **File Explorer** and open the folder you used in this step (e.g. `WARC_Downloads`).

2. You should now see **additional files** ending in `.warc`, for example:

   - `ARCHIVEIT-2091-QUARTERLY-JOB2065163-...warc`

3. The original `.warc.gz` files will still be there. The `.warc` files are the extracted versions.

These `.warc` files are the ones you will rename in **Step 3 – Rename WARC Files**.

---

## Next Step

➡️ Continue to **[Step 3 – Rename WARC Files](Step-3-Rename-WARC-Files)**.
