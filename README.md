# claude-google-sheets-apps-script

Connect Claude to Google Sheets without the official Google API - no billing account, no credit card.

## What this is

The standard way to connect to Google Sheets (Google Cloud Console + OAuth) requires a billing account with a credit card on file, even for free-tier usage. This is a blocker if you don't have one.

This setup uses Google Apps Script instead - a free scripting engine built into every Google Sheet. You publish a small script as a web app, give Claude the URL, and he can add rows and read data from your sheet directly.

No MCP server needed. No third-party services. Everything runs between Claude on your Mac and Google's servers.

## What you'll need

- [Claude Code](https://claude.ai/code) installed and running
- A Google account (free Gmail works)
- Node.js 18+ and npm (included with Claude Code)
- macOS (tested on macOS 14+)

## How it works

```
Claude - Node.js script - POST request - Google Apps Script doPost() - writes to sheet
```

Claude sends data to a URL you create inside your Google Sheet. The Apps Script function receives it and writes a row. Reading works the same way in reverse.

> **Why not curl?** Google redirects POST requests with a 302 before executing the script. curl follows the redirect but drops the request body, so the data never arrives. The Node.js approach handles this redirect correctly.

## Setup (about 1 hour)

### Step 1 - Create your Google Sheet

Go to [sheets.google.com](https://sheets.google.com) and create a new spreadsheet. Name it whatever makes sense for your use case (e.g., "Finances", "Habit Tracker", "Content Log").

Note the sheet tab name at the bottom - default is `Sheet1`. You'll need this later.

### Step 2 - Open Apps Script

Inside your spreadsheet: **Extensions > Apps Script**

A code editor opens with a file called `Kod.gs` (or `Code.gs`). Delete everything in it.

### Step 3 - Paste the script

Copy and paste this entire block:

```javascript
function doPost(e) {
  try {
    var data = JSON.parse(e.postData.contents);
    var action = data.action;

    if (action === "addRow") {
      var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(data.sheet || "Sheet1");
      sheet.appendRow(data.row);
      return ContentService.createTextOutput(
        JSON.stringify({status: "ok"})
      ).setMimeType(ContentService.MimeType.JSON);
    }

    if (action === "getRows") {
      var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(data.sheet || "Sheet1");
      var values = sheet.getDataRange().getValues();
      return ContentService.createTextOutput(
        JSON.stringify({status: "ok", data: values})
      ).setMimeType(ContentService.MimeType.JSON);
    }

  } catch(err) {
    return ContentService.createTextOutput(
      JSON.stringify({status: "error", message: err.toString()})
    ).setMimeType(ContentService.MimeType.JSON);
  }
}
```

Save the file with `Cmd+S`.

### Step 4 - Deploy as a web app

1. Click **Deploy > New deployment**
2. Click the gear icon next to "Select type" and choose **Web app**
3. Set **Execute as**: Me
4. Set **Who has access**: Anyone
5. Click **Deploy**
6. A permissions dialog appears. Click **Authorize access**
7. If you see "Google hasn't verified this app" - click **Advanced**, then **Go to [your project name] (unsafe)**. This is your own script in your own account - it's safe.
8. Copy the web app URL. It looks like:

```
https://script.google.com/macros/s/AKfycb.../exec
```

Keep this URL - it's your endpoint.

### Step 5 - Save the config on your Mac

Create this file with your actual URL:

```bash
mkdir -p ~/.claude
```

```json
{
  "script_url": "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec",
  "sheets": {
    "finance": "Sheet1"
  }
}
```

Save it to `~/.claude/google_sheets_config.json`.

Replace `YOUR_DEPLOYMENT_ID` with the ID from your deployment URL, and `Sheet1` with your actual tab name if different.

### Step 6 - Verify it works

Open a new Claude chat and run:

```
add a row to my Google Sheet: date today, type Expense, amount 100, description test
```

Check your spreadsheet. If a new row appeared, the connection works.

## How to use it

Tell Claude what to add in plain language - he figures out the format:

```
add expense 350 coffee, food category
add income 80000 salary
add expense 5500 groceries
log today: task completed, status done
add to sheet: [date], [value], [note]
```

### Read data back

```
show me everything in the sheet
show all expenses from this month
what's my total spending this week?
summarize the sheet
```

### Example: finance tracker

The sheet structure used in this setup:

| Date | Type | Amount | Description |
|---|---|---|---|
| 2026-05-27 | Expense | 350 | Coffee |
| 2026-05-27 | Income | 80000 | Salary |

Claude fills this in from natural language commands. You only look at the sheet - never type in it.

## What works / what doesn't

| Works well | Limitations |
|---|---|
| Adding rows from any chat | Script URL is not a secret - treat it like a form link |
| Reading all rows and summarizing | No row update or delete (append only by default) |
| Finance tracking, habit logging, content logs | Requires Mac to be on for Claude to send requests |
| Any structured data you'd otherwise enter manually | Google may require re-authorization after 6 months |
| Fully free - no billing, no credit card | If the script is re-deployed, the URL changes |

## Troubleshooting

**Problem:** Claude adds a row but the sheet stays empty

**Fix:** Google's 302 redirect issue. Make sure Claude is using the Node.js approach, not curl. If you're testing manually with curl, use this pattern:

```bash
node -e "
const https = require('https');
const url = new URL('YOUR_SCRIPT_URL');
const body = JSON.stringify({action:'addRow', sheet:'Sheet1', row:['test','value']});
const options = {hostname:url.hostname, path:url.pathname+url.search, method:'POST',
  headers:{'Content-Type':'application/json','Content-Length':Buffer.byteLength(body)}};
const req = https.request(options, res => {
  if (res.statusCode === 302) {
    const redirect = new URL(res.headers.location);
    const r2 = https.request({hostname:redirect.hostname, path:redirect.pathname+redirect.search,
      method:'POST', headers:{'Content-Type':'application/json','Content-Length':Buffer.byteLength(body)}},
      r => { let d=''; r.on('data',c=>d+=c); r.on('end',()=>console.log(d)); });
    r2.write(body); r2.end();
  }
});
req.write(body); req.end();
"
```

---

**Problem:** "The script does not have permission to perform that action"

**Fix:** The deployment needs "Execute as: Me" and "Who has access: Anyone". Re-deploy with these settings. If it persists, re-authorize through the Apps Script editor under Run > Review permissions.

---

**Problem:** URL stopped working after re-opening the project

**Fix:** Each new deployment creates a new URL. If you re-deployed, update the URL in `~/.claude/google_sheets_config.json`. Use **Manage deployments** in Apps Script to find active deployment URLs.

---

**Problem:** Claude can't find the sheet tab

**Fix:** The sheet name in `google_sheets_config.json` must exactly match the tab name at the bottom of your spreadsheet - including capitalization and spaces.

## Contributing

Issues and PRs welcome - especially delete/update row functionality, multi-sheet support, or Windows setup notes.

## License

MIT
