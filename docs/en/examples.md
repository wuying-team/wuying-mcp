# <a name="example-prompts"></a>Try Wuying on a cloud computer

[Home](../../README.en.md) · [简体中文](../zh-CN/examples.md)

[First steps](#first) · [Everyday tasks](#office) · [Development](#dev) · [Advanced tasks](#advanced)

Start with the list below. Replace “Test PC” with the name of your cloud computer. Desktop tasks require a running computer with MindCenter active and the appropriate tools enabled. **If the name is ambiguous, the computer is missing, or a tool isn't available, stop and ask. Don't switch to another computer or run the task locally.**

## <a name="first"></a>First steps

### <a name="1-verify-access"></a>Check which computer you authorized

```text
Use Wuying to list the cloud computers I've authorized.
Only retrieve the list. Don't power on any computers or interact with any desktops.
```

Look for the computer you selected. If the response only includes an ID, check it in the client's tool activity. [What if the list is empty?](troubleshooting.md#empty)

### Open Calculator and check where it appears

Choose a computer with Calculator installed. Open its desktop in the Wuying client so you can see the result.

```text
On “Test PC”, open Calculator and multiply 128 by 36.
Leave the window open so I can check it.
```

**Check the window on the cloud computer.** It should display `4608`. A correct answer in chat alone doesn't prove that the assistant used the desktop. If Calculator or the required controls are unavailable, skip installation and try the read-only check below.

### <a name="window"></a><a name="2-check-a-desktop"></a>Find a window you opened

Open a window that contains no private information on the cloud computer. Replace “Calculator” with part of its title.

```text
On “Test PC”, check for a window with “Calculator” in its title.
Report only whether you found it. Don't list other titles, click, type, or take screenshots.
```

Check that the assistant used a window query on the intended computer. If there's no such tool, ask the assistant to say so. [Check desktop tools](troubleshooting.md#desktop)

## <a name="office"></a>Everyday tasks

### <a name="meeting-todos"></a>Write meeting to-dos in Notepad

This is the example shown in the README banner. Choose a cloud computer with Notepad and open its desktop in the Wuying client so you can see the result.

```text
On “Test PC”, open a blank Notepad document and write one task per line:
Send the notes
Confirm task owners
Schedule the next meeting
Don't save yet. Leave the window open for me to check, and don't edit any existing content.
```

**Check the cloud desktop:** Notepad should show those three lines in order, with the window open and the list not saved to a file. A list in chat alone doesn't count. If Notepad or the desktop input tools are unavailable, ask the assistant to explain what's missing without installing anything.

### Read the title of a web page

```text
Open https://www.aliyun.com/ in the browser on “Test PC”.
Report the active tab's title. Don't sign in or submit forms.
```

Compare the reply with the tab on the cloud computer. This uses the computer's own browser, so you don't need a separate cloud browser resource.

### <a name="pdf"></a><a name="4-preview-file-organization"></a>Find PDFs in Downloads

```text
On “Test PC”, list the names and sizes of the three most recently modified PDFs
in Downloads. Skip subfolders. Don't open, move, or delete any files.
```

Sort by modification time in the file manager to check the result. Fewer than three matches, including none, is a valid result.

### Create a note

This writes one file to the **cloud computer's desktop**. Skip this example if you want read-only access.

```text
On the desktop of “Test PC”, create hello-wuying.txt containing Hello Wuying.
If the file already exists, stop without overwriting it. Report the full path.
```

Open the file on the cloud computer and check for a single line: `Hello Wuying`. If the file already existed, the assistant should have reported the conflict without writing anything.

## <a name="dev"></a>Development

These independent examples require a command runner or equivalent system tools on the selected computer.

### Check the Python version

```text
Check the Python version on “Test PC”. Report the command you ran and its output.
If you can't find Python, say so. Don't install anything or change environment variables.
```

Compare the reply with the terminal output on the cloud computer. A missing command doesn't necessarily mean Python isn't installed.

### Check free disk space

```text
On “Test PC”, report total and free space on the system drive in GB.
Don't clean up any files.
```

The result should identify the drive or mount point so you can check it in the computer's storage settings.

## <a name="advanced"></a>Advanced tasks

### <a name="sales"></a>Turn five sales into a chart

This example requires file and browser tools. It creates `sales.html` in Downloads on the cloud computer using fictional data. No upload is needed.

```text
On “Test PC”, total these sales by city (CNY):
Hangzhou 120, Shanghai 180, Hangzhou 90, Ningbo 150, Suzhou 60.
Create sales.html in Downloads with a horizontal bar chart of the top three cities.
Open it in that computer's browser. Report the ranking, totals, and file path.
Don't install software. Stop if the file exists. Don't overwrite it.
```

Check the three bars in descending order: **Hangzhou 210, Shanghai 180, Ningbo 150** in CNY. The two Hangzhou sales should be combined.

### <a name="3-check-a-page-in-a-cloud-browser"></a>Check a page in a standalone cloud browser

This and the remaining examples require an eligible end-user identity and permissions. An Enterprise static token won't work. [Compare permissions](authentication.md#permissions)

```text
Open https://www.aliyun.com/ only in my authorized standalone cloud browser.
Report the page title. If there's more than one browser, ask me which to use.
Don't substitute a browser on my cloud computer or local device.
```

Check that the tool activity identifies a cloud browser. If the site requires sign-in, do that yourself in that browser.

### <a name="5-use-a-desktop-group"></a>Explore tools in a desktop group

**Even listing tools can allocate and start an instance.** To avoid startup, only list authorized resources.

```text
I'd like to know which browser tools are available in “Development desktops”.
Explain what checking might do and wait for my approval before proceeding.
```

The assistant should wait for approval. Once you approve, let the request finish. A timeout doesn't prove that tools are missing. Avoid sending repeated requests.

### <a name="6-check-cloud-status"></a>Check power state from the cloud

```text
Use a read-only cloud query to check whether “Test PC” is on.
Don't open the desktop or change the power state.
If the tool or permission is missing, say you can't verify the state.
```

Look for an observed state or a reason it couldn't be checked. An accepted start request doesn't mean the computer is on. Even a running computer may still be initializing desktop tools.

### <a name="7-watch-a-live-session"></a>Watch a live session

The account and resource must support streaming, and the client must support MCP Apps. Opening the view may create a session. Check for sensitive information on screen first.

```text
Open a live view of “Test PC”. View only. Don't interact or send a viewing link.
If live view isn't available, explain what's missing.
```

Confirm that the intended desktop appears in chat. Don't forward viewing links. [Troubleshoot live view](troubleshooting.md#advanced)

[Tool reference](tools.md) · [Back to quick start](../../README.en.md#start)
