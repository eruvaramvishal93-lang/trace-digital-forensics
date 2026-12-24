# Trace — Digital Forensics Workspace

## Use the app from GitHub

GitHub displays the HTML source code; its file preview does not run the app. To use it:

1. Open [`digital-forensics-investigation-tool.html`](digital-forensics-investigation-tool.html) in this repository.
2. Select **Raw** and save the page as `digital-forensics-investigation-tool.html`, or choose **Code → Download ZIP** to get the whole project.
3. Open the saved HTML file in a modern browser. It runs locally without installation or a server.

You can also clone the repository and open the HTML file from the downloaded folder:

```sh
git clone https://github.com/eruvaramvishal93-lang/trace-digital-forensics.git
```

## Basic workflow

1. The first launch contains a clearly labeled fictional sample case. Choose **New case** to start your own.
2. In **Evidence register**, choose **Add evidence** to record an exhibit, its source, and handling details. Optionally select a file to calculate its SHA-256 hash in the browser.
3. In **Chain of custody**, record each receipt, transfer, access, examination, or storage event with the responsible person and time.
4. In **Reports & exports**, download the case record as JSON or the custody log as CSV.

## Included

- Create an investigation and register evidence exhibits.
- Calculate SHA-256 locally for a file you select, or record a hash supplied by an acquisition tool.
- Compare a selected file with a recorded hash and log the result.
- Record and export chain-of-custody events.
- Export the case record as JSON.

## Data and scope

The first launch shows a clearly labeled fictional sample case. New records are saved in that browser's local storage. Export case records for backup; browser storage is not a tamper-proof audit system.

Case records remain in that browser on that device. They are not synced to GitHub or shared between users. Export a JSON backup to move or preserve a case. Selecting a file reads it locally for hashing; the file contents are not uploaded or retained by the app.

Trace is a case-recording aid. It does not acquire or image devices, write-block media, preserve volatile data, or validate evidence handling. Keep evidence files in an approved secure repository; this page does not upload or retain selected file contents.
