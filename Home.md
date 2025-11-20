# WARC Preservation Toolkit – Step-by-Step Guide

This documentation explains how to use the WARC Preservation Toolkit to process Archive-It WARC files on a Windows computer.

---

## What This Toolkit Does

The toolkit helps you:

- Download WARC files from an Archive-It collection  
- Extract compressed WARC files (`.warc.gz`) into standard WARC files (`.warc`)  
- Rename WARC files using a clear pattern (AgencyName + Date)  
- Identify seed URLs (the original website addresses that were crawled)  
- Create spreadsheet files (CSV) with metadata for tracking and preservation  

All of this is done using scripts that you run with a **right-click** in Windows. You do **not** need to write or understand code.

---

## What You Need Before You Start

Before using the toolkit, make sure:

1. You have downloaded and extracted the toolkit folder  
   (Instructions are in the README file under “How to Download the Full Toolkit”).  

2. Python is installed on your computer  
   (Instructions are in the README file under “How to Install Python”).  

3. PowerShell can run scripts on your computer  

4. You have:
   - Your Archive-It email address  
   - Your Archive-It API key  
   - The Archive-It collection ID you want to work with  

---

## A Note About PowerShell

Some of these instructions ask you to choose **“Run with PowerShell.”**

- PowerShell is a tool built into Windows that lets the scripts do their work.
- You do **not** need to type commands yourself (unless specifically told to paste a path).
- You will mainly:
  - Right-click a script file  
  - Choose **Run with PowerShell**  
  - Read the prompts and type answers like email, folder paths, or agency name  

---

## Steps in the Workflow

The process is divided into four main steps, each with its own page:

1. [Step 1 – Download WARC Files](Step-1-Download-WARC-Files)  
2. [Step 2 – Extract WARC Files](Step-2-Extract-WARC-Files)  
3. [Step 3 – Rename WARC Files](Step-3-Rename-WARC-Files)  
4. [Step 4 – Identify Seed URLs](Step-4-Identify-Seed-URLs)  

You should complete the steps in this order.

---

## Recommended Order

1. Read the README on the main repository page  
2. Confirm Python is installed  
3. Confirm you can run PowerShell scripts  
4. Follow Step 1 → Step 2 → Step 3 → Step 4 using this Wiki
