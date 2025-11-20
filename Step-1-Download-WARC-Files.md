# Step 1 – Download WARC Files

**Goal of this step:**  
Use the `1_Download-WARCs-ByCollection.ps1` script to download WARC files from an Archive-It collection to a folder on your computer.

You do **not** need to know any command line. You will only:

- Open a folder
- Right-click on a script
- Type information when asked

---

## What You Need Before Starting Step 1

Make sure you have:

1. The **WARC Preservation Toolkit** folder extracted on your computer  
   (from the README instructions).

2. Your **Archive-It credentials**:
   - Archive-It email address  
   - Archive-It API key  

3. The **Archive-It collection ID** (a number that identifies the collection).

4. A folder where you want to save the downloaded WARC files.  
   - Example: `C:\Users\YourName\Documents\WARC_Downloads`  
   - You can create this folder ahead of time:
     - Open File Explorer  
     - Go to Documents  
     - Right-click → New → Folder → name it `WARC_Downloads`

---

## Understanding Folder Paths (Very Important)

A “path” is the full address of a folder on your computer.

Example:

- If your Windows username is `jdoe`
- And you created `WARC_Downloads` inside Documents

The path might look like:

```text
C:\Users\jdoe\Documents\WARC_Downloads
