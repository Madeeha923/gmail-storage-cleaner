# n8n Email Cleaner (Gmail Storage Optimizer)

This project contains an **n8n workflow** that helps you clean and optimize your Gmail storage.

It automatically:
 Finds emails larger than 2MB  
 Groups them by sender  
 Calculates total space usage per sender  
 Saves results into Google Sheets  
 Allows you to mark senders for deletion (Y)  
 Deletes emails from selected senders  
 Updates the sheet after completion

---

## Screenshot

  ##  Workflow Preview
![Workflow](images/sc.png)


### Part 1: Weekly Email Storage Tracking
- Runs automatically every week at 11 PM
- Fetches emails using Gmail query: `larger:2M`
- Summarizes them by sender
- Calculates total size per sender (MB)
- Logs results to Google Sheets

### Part 2: Deletion Automation (Manual)
- Reads Google Sheet rows marked with `Delete = Y`
- Deletes emails from those senders
- Updates sheet to `Delete = Done`

---

##  Nodes Used

- **Schedule Trigger** (weekly)
- **Gmail → Get Many Messages**
- **Summarize**
- **Code (JavaScript)** for formatting + categorization
- **Google Sheets → Append or Update Row**
- **Manual Trigger** (deletion flow)
- **Google Sheets → Get Rows**
- **Gmail → Delete Message**
- **Wait**
- **Google Sheets → Update Row**

---

##  Requirements

- n8n (Cloud or self-hosted)
- Gmail account connected with OAuth2
- Google Sheets account connected with OAuth2
- Google Sheet for logging senders and delete flags

---

##  Setup Guide

### 1) Import the Workflow
1. Open n8n
2. Go to **Workflows**
3. Click **Import from File**
4. Select:  
   `workflows/email_cleaner.json`

---

### 2) Create Credentials in n8n

#### Gmail OAuth2
1. n8n → **Credentials** → New
2. Search: `Gmail OAuth2`
3. Connect your Gmail account
4. Save

#### Google Sheets OAuth2
1. n8n → **Credentials** → New
2. Search: `Google Sheets OAuth2`
3. Connect your Google account
4. Save

---

### 3) Create Google Sheet Template

Create a Google Sheet with the following columns:

| Sender | Email Count | Total Size (MB) | Category | Last Active | Delete |
|-------|------------|-----------------|----------|------------|--------|

 Add this manual column:
- `Delete` → use values:
  - `Y` for deletion
  - `Done` once deleted

---

### 4) Configure Spreadsheet in Nodes
In these nodes select your sheet:
- **Append or update row in sheet**
- **Get row(s) in sheet**
- **Update row in sheet**

---

## How to Use

###  Weekly Auto-run
The Schedule Trigger runs automatically and logs large email senders into the sheet.

###  Delete Emails
1. Open the Google Sheet
2. For any sender you want to clean, set:
   - `Delete = Y`
3. Go to n8n workflow
4. Run the workflow manually using:
   - **When clicking ‘Execute workflow’**

Result:
 emails deleted  
 sheet updated to `Done`

---

##  Gmail Search Query Used

This workflow uses:

```txt
larger:2M
