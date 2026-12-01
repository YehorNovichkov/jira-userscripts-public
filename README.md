### Installation

**Manual Installation:**
1. Install Tampermonkey/Violentmonkey or similar extension
2. Create new script in extension's dashboard
3. Paste the code of the script that you want to use from this repo
4. Hit save and reload Jira tab

**Install from GitHub URL (Auto-updating):**
1. Navigate to the script you want to install in this repository on GitHub.
2. Click the "Raw" button to get the raw URL of the script.
3. In Tampermonkey, go to the "Utilities" tab.
4. Paste the raw URL in the "Import from URL" field and click "Install".
5. In the script's settings, check if the "Update URL" was correctly set to enable auto-updates.

**Customizing settings:**
Some scripts have settings at the top of the code that you are expected to edit (signature text, your name, Jira time zone, hidden columns, queue name, bot keywords). An update replaces the whole file with the version from this repo, so **your edits are lost on every update**. If you change a script's settings, either turn off updates for that script in your extension, or re-apply your edits after each update.

### Scripts

* **`bot_human_highlighter.js`**: Visually separates monitoring alerts from human requests, and cleans up long subject lines.
* **`compact_ticket_table.js`**: Makes the Jira service desk ticket list table more compact and allows hiding or resizing specific columns.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/highlight_compact.png" alt="Compact Ticket Table Preview">
  </details>
* **`header_proxy.js`**: Hides main header with a toggle button to reveal it for editing.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/header.png" alt="Header Proxy Preview">
  </details>
* **`heatmap_update_time.js`**: Colors tickets by update age, adds unread dot, and auto-cleans old view data.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/heatmap.png" alt="Heatmap Update Time Preview">
  </details>
* **`notification_filter_tab.js`**: Hides notifications from your own actions and Automation for Jira from Direct/Watching lists and routes them into a dedicated 'Self & Automation' tab.
* **`order_number_extractor.js`**: Extracts 10xx/30xx orders from the issue description and lists them for quick copying.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/orders.png" alt="Order Number Extractor Preview">
  </details>
* **`queue_alert.js`**: Plays an alert sound when tickets are in the "Waiting for Triage" queue, and a distinct sound when chats are pending under "Open Chats" on the "Live chat" page (keeps alerting in background tabs). Compact icon button opens a dropdown to toggle alerts, switch chime/alarm modes, and preview sounds.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/alert.png" alt="Queue Alert Preview">
  </details>
* **`queue_auto_refresh.js`**: Automatically forces data refresh every minute on the "Waiting for Triage" queue. Compact icon button opens a dropdown with a live countdown, activity guard status, Soft SPA or Hard Reload modes, and manual refresh.
* **`recovery_signal.js`** (deprecated): Adds a pulsing green indicator if the 'recovered' label is present on the issue.
* **`signature.js`**: Adds a button to insert a standard signature in the Jira comment editor.
* **`starred_queues_bar.js`**: Duplicates starred queues into a neat, responsive horizontal bar in the queue header for fast one-click switching. Features drag-to-reorder, local queue renaming, and single-row collapse with an expand toggle.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/queues_bar.png" alt="Starred Queues Bar Preview">
  </details>
* **`ticket_list_highlighter.js`**: Dynamically highlights rows in the Jira issue list when their status is "In Progress".
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/highlight_compact.png" alt="Ticket List Highlighter Preview">
  </details>
* **`worklog_helper.js`**: Auto-expands the 'Log Work' modal, adds quick time buttons to it, and adds one-click buttons under the status button that log time instantly via the Jira REST API.
  <details>
    <summary>Preview</summary>
    <br>
    <img src="assets/screenshots/worklog.png" alt="Worklog Helper Preview">
  </details>
