# Flight_Log_Analyzer

A portable Windows forensic utility for UAS flight log analysis, automated DataFlash recovery, flight path reconstruction, and investigative reporting.

## Download

**Current Version: 2.7**

[Download the Latest Release](../../releases/latest)

[View All Releases](../../releases)

- Windows 64-bit.
- Portable executable
- No installation required
- Offline operation
- SHA-256 verification available

# UAS Flight Log Analyzer

A portable, Windows-based utility for the forensic examination, analysis, and recovery of Unmanned Aircraft System (UAS) flight logs.

UAS Flight Log Analyzer is designed to assist digital forensic examiners, law enforcement personnel, investigators, researchers, and UAS professionals in extracting and interpreting flight controller data.

The application provides a graphical interface for examining flight activity, identifying system characteristics, reconstructing flight paths, reviewing recorded events, and recovering supported damaged or fragmented flight logs.

The application operates locally without requiring an internet connection, cloud-based processing, or a separate Python installation.

———

## Features

### Flight Log Analysis

- Flight start and end timestamps
- Flight duration
- Total distance traveled
- Maximum recorded altitude
- Estimated altitude above ground level (AGL)
- GPS coordinate extraction
- Flight path reconstruction
- Flight mode and control phase identification
- Chronological event analysis

### System Identification

Where supported by the recorded data, the application identifies:

- Flight controller firmware
- Aircraft frame configuration
- Hardware identifiers and serial numbers
- Radio control protocols
- Flight controller parameters
- Custom and unrecognized parameters

### System Health and Diagnostics

- Battery performance
- Voltage and current information
- Vibration analysis
- Flight controller performance
- Communication and datalink events
- Recorded system warnings and errors

### Automated Flight Log Recovery

Introduced in version 2.7, automatic recovery assists in examining damaged, incomplete, or fragmented ArduPilot DataFlash BIN files.

Recovery capabilities include:

- Scanning for embedded DataFlash format definitions
- Identifying recoverable record sections
- Skipping unrecognized or incomplete data
- Recovering multiple embedded log sections independently
- Preserving the original source file
- Generating SHA-256 hashes
- Documenting recovered byte ranges
- Generating a JSON recovery manifest
- Automatically analyzing recovered data

Recovered logs are clearly identified as:

RECOVERED LOG — PARTIAL DATA

Recovery is dependent upon the availability and integrity of embedded message definitions and recorded data.

———

## Supported Flight Log Formats

| Format | Platform | Support |
|---|---|---|
| .BIN | ArduPilot DataFlash | Analysis and automatic recovery |
| .TLOG | MAVLink Telemetry | Analysis |
| .ULG | PX4 ULog | Analysis |
| .BBL | Betaflight / Cleanflight / iNav Blackbox | Analysis |
| .BFL | Blackbox Flight Logs | Analysis |
| .ACLOG | ACFly Flight Controllers | Experimental analysis |

Available information varies depending on the flight controller, firmware version, logging configuration, and integrity of the source data.

Support for a file format does not guarantee that every message type or recorded parameter will be decoded.

———

## Report and Export Capabilities

### HTML Reports

Generate human-readable reports containing available flight information, system characteristics, performance statistics, and chronological events.

### KMZ Export

Export geographical flight information for visualization in Google Earth or other compatible geospatial applications.

### CSV Export

Export decoded flight log messages for additional examination, filtering, validation, and independent analysis.

### Recovery Manifest

Version 2.7 generates a JSON recovery manifest for successfully recovered flight logs containing:

- Original filename
- Original file size
- Original SHA-256 hash
- Recovered filenames
- Recovered SHA-256 hashes
- Starting byte offsets
- Retained source byte ranges
- Skipped byte counts
- Recovery status
- Timestamp source

———

## Forensic Considerations

### Original Evidence Preservation

The application is designed to preserve original flight log files during analysis and recovery.

Recovered data is written to separate files. Original flight logs are not intentionally modified by the recovery process.

Examiners should continue to follow established forensic acquisition, verification, documentation, and chain-of-custody procedures.

Working from verified forensic copies is recommended.

### Timestamp Handling

Beginning with version 2.6, the application relies on timestamp information contained within the imported flight logs.

The application does not apply:

- Manual timezone adjustments
- Longitude-based timezone estimation
- Automatic local timezone conversions
- Filename-derived ACFly timestamps
- File modification dates as substitute ACFly timestamps

Where absolute timestamps are unavailable, supported relative time counters may be displayed.

Recorded timestamps are dependent upon the configuration and accuracy of the originating flight controller, GPS receiver, and associated systems.

A displayed UTC timestamp does not independently establish the accuracy of the device clock.

### Recorded and Inferred Information

The application presents both recorded and calculated information.

Examples of recorded information may include:

- GPS coordinates
- Recorded timestamps
- Battery measurements
- Flight modes
- System parameters
- Controller messages

Examples of calculated or inferred information may include:

- Total distance traveled
- Flight duration
- Relative altitude
- Flight phase classification
- Certain system and event interpretations

Calculated and inferred information should be independently evaluated against the underlying recorded data.

### Recovered Data Limitations

Recovered flight logs may contain missing records, discontinuities, incomplete message definitions, or unrelated data.

The first and last recovered records do not necessarily establish the actual beginning or end of a flight.

Recovered sections do not necessarily represent separate flights.

Recovery results should be treated as partial data and independently validated before being relied upon for investigative conclusions.

———

## Installation

UAS Flight Log Analyzer is distributed as a portable Windows executable.

### System Requirements

- Windows 10 or Windows 11, 64-bit
- Sufficient available memory for the flight log being examined
- A writable directory for application diagnostics and output
- Google Earth Pro (optional, for KMZ visualization)

### Getting Started

1. Navigate to the Releases section of this repository.
2. Download the desired Windows executable.
3. Download the corresponding SHA-256 checksum file.
4. Verify the executable's integrity.
5. Launch the application.
6. Select Open Flight Log.
7. Select the desired flight log.
8. Configure the available analysis options.
9. Select Start Analysis.
10. Review and export the results.

No installer or separate Python environment is required.

———

## Verifying Download Integrity

Each release includes a SHA-256 checksum file.

To calculate the SHA-256 hash of the downloaded executable, open PowerShell in the download directory and run:

Get-FileHash .\UAS-Flight-Log-Analyzer-v2.7-Windows-x64.exe -Algorithm SHA256

Compare the resulting hash with the value published in the corresponding SHA256SUMS.txt file.

The distributed executable is currently unsigned and may generate a Windows SmartScreen notification.

———

## Automatic Recovery Workflow

Version 2.7 automatically attempts supported DataFlash recovery when an invalid initial header or certain decoding failures are encountered.

Successfully recovered files are stored under:

%USERPROFILE%\UAS Recovered Logs\

Each successful recovery creates a separate directory.

Example directory structure:

UAS Recovered Logs/
└── Recovery-Directory/
    ├── part-01.recovered.BIN
    ├── part-02.recovered.BIN
    ├── part-03.recovered.BIN
    └── recovery.json

The first recovered section is automatically opened for analysis.

Additional recovered sections may be opened individually.

Keep recovered files and their corresponding recovery manifest together to preserve their documented relationship.

———

## Version History

### Version 2.7 — Automated Flight Log Recovery

- Added automatic ArduPilot DataFlash recovery.
- Added recovery of multiple embedded log sections.
- Added original and recovered file SHA-256 hashing.
- Added JSON recovery manifests.
- Added source byte-range documentation.
- Added partial recovery warnings.
- Added recovery folder access.
- Added safeguards against overwriting active source logs during export.
- Added handling for unreliable recovered GPS timestamp sequences.

### Version 2.6 — Timestamp Integrity and Stability

- Removed manual timestamp adjustments.
- Removed automatic GPS-based timezone estimation.
- Removed ACFly filename and file modification timestamp fallbacks.
- Improved embedded timestamp handling.
- Improved malformed DataFlash BIN handling.
- Addressed application termination during certain BIN parsing failures.
- Updated portable Windows distribution.

———

## Known Limitations

- Automatic recovery currently applies to supported ArduPilot DataFlash BIN files.
- Severely damaged logs may be unrecoverable.
- Logs without sufficient embedded format definitions may not be decoded.
- Missing GPS records may prevent geographical reconstruction.
- Large flight logs may require significant memory and processing time.
- Flight controller timestamps may be inaccurate or improperly configured.
- ACFly parsing and timestamp interpretation remain experimental.
- Analysis capabilities vary between firmware versions and logging configurations.
- Successful parsing does not establish that a flight log is complete or authentic.

———

## Privacy and Data Handling

Flight log analysis is performed locally on the examiner's computer.

The application does not require flight logs to be uploaded to an external analysis service.

Flight logs and generated reports may contain sensitive information, including:

- Geographic coordinates
- Flight locations
- Device identifiers
- Serial numbers
- Operational timestamps
- Aircraft configuration information

Users are responsible for appropriately securing source files, recovered files, diagnostic logs, and exported reports.

———

## Reporting Issues

Bug reports, compatibility issues, and feature suggestions are welcome through GitHub Issues.

When reporting a problem, please include:

- Application version
- Windows version
- Flight controller platform
- Flight log format
- Approximate file size
- Description of the issue
- Steps required to reproduce the issue
- Relevant error messages

Please review diagnostic files before sharing them.

Do not publicly upload sensitive investigative evidence, confidential information, or flight logs containing restricted location information.

———

## Development and Acknowledgments

Created and maintained by John Theriault

With assistance from:

- Ben Mastin
- Manjot Sandhu

This application utilizes several third-party and open-source projects, including:

- PySide6 / Qt
- pymavlink
- pyulog
- Orangebox
- NumPy
- Jinja2
- SimpleKML
- PyYAML
- PySerial
- PyInstaller

The contributions of the developers and maintainers of these projects are gratefully acknowledged.

———

## Disclaimer

UAS Flight Log Analyzer is provided as an investigative, analytical, and research utility.

The software is provided as-is, without guarantees regarding the accuracy, completeness, reliability, or suitability of its output for any particular purpose.

Users are responsible for independently validating analytical results, recovered data, calculated values, and interpretations.

The application is intended to supplement established forensic examination procedures.

Use of this software does not independently establish evidentiary authenticity, forensic validity, or admissibility in legal proceedings!
