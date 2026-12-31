# UAS Flight Log Analyzer v2.6 | Portable Windows x64

This release removes manual and GPS-based timezone adjustments and includes the PX4 ULog reader in the portable build.

The BIN crash fix switches to the Python indexer. A missing or incomplete initial DataFlash header produces a decoding error and leaves the app open. Indexing large files may take longer.

Version 2.6 does not reconstruct damaged files. Use v2.7 for automatic recovery of supported fragments.
## Running the portable app

Save the Windows x64 executable in a writable folder. Double-click it, choose **Open Flight Log**, select a log and click **Start Analysis**. No installer or separate Python installation is required. The app writes debug_log.txt beside the executable. Review logs and exports for sensitive data before sharing.

The executable is unsigned. Windows may show a security warning. Compare the result of this PowerShell command in your download folder with SHA256SUMS.txt.

~~~powershell
Get-FileHash .\UAS-Flight-Log-Analyzer-v2.6-Windows-x64.exe -Algorithm SHA256
~~~

## Timestamps

The analyzer uses log timestamps without manual or longitude-based timezone adjustments. ACFly dates come from the embedded header. Filename dates and file modification times are no longer used. Short boot-relative values display as counters. A UTC label does not independently verify the device clock or timezone.
