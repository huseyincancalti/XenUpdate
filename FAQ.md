# FAQ

**What do I need to run XenUpdate?**
Windows 11 with `winget` for app updates; it has not been tested on Windows 10. The .NET runtime is inside the zip, so there is nothing else to install: unzip and run `XenUpdate.exe`.

**Windows says "Windows protected your PC". What do I do?**
Choose **More info → Run anyway**. The source code is in this repository.

**Why does it ask for administrator rights?**
Installing drivers and Windows updates and creating restore points need them, so XenUpdate asks when it starts.

**App updates say "Could not start winget". How do I fix it?**
Check that **App Installer** from the Microsoft Store is installed and up to date; it provides `winget`.

**Will it install my GPU driver or BIOS by itself?**
No. For those it detects your hardware and walks you through the manual steps in the guides.

**Where are my settings and logs?**
Settings are in `%APPDATA%\XenUpdate\settings.json` and logs in `%APPDATA%\XenUpdate\logs`.

**How do I update XenUpdate?**
It tells you when a new release is out and opens the release page. Close XenUpdate, download the new zip and unzip it.

**Is it free?**
Yes, it is MIT-licensed.
