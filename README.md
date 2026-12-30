# Radius 1225 Bench Reader

We’re working toward **full-featured Motorola Radius M1225 programming software for Windows 10 and 11**. Our goal is to let you read, edit, and program supported radios directly from a modern Windows PC.

The current beta can read radios, compare backups, and save settings drafts on your PC. **It cannot yet write changes to a radio.**

## [Download v0.38 beta for Windows](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/raw/refs/heads/main/downloads/Radius-0.38-beta.exe)

Standalone EXE · 141,824 bytes · Intended for Windows 10 and 11

Start with **v0.38**. The 0.26 and 0.30 files in the repository are older builds kept for existing links. You only need one EXE.

The beta is unsigned. Windows may show a publisher or reputation warning. If security software flags the file, stop and report the detection name. Leave your protection enabled.

<details>
<summary>Check the v0.38 download with PowerShell</summary>

Run this in the download folder.

```powershell
Get-FileHash .\Radius-0.38-beta.exe -Algorithm SHA256
```

Expected SHA-256

```text
59C5C3890E7A3CDCC23E0C20B407C7012D1A70E477090141227122CE0B1B597C
```

A matching hash confirms the downloaded bytes match this build. It does not establish safety or publisher identity.

</details>

## What's new in v0.38

- **Name your backup.** Choose a folder and filename before reading. The reader adds `.bin`, remembers the folder, and protects existing files from being overwritten.
- **Find renamed reads.** Latest M34 and Latest M44 use file modification times and check the radio identity inside the backup. Backup history groups identical reads.
- **Review scan settings.** The draft editor supports single and dual priority for the tested LCD radio. Scan summary separates enabled, disabled, and unknown selections and shows which channel is reserved for priority.

## First read

1. Connect a compatible programming cable or RIB and select its COM port. Close other programs using that port.
2. **Select Standard 1200.** The app starts with a 9600 option reserved for a single M34 development radio. Other radios, including other M34s, should use Standard 1200.
3. Click **Read radio**, enter a new name such as `Shop Radio Original.bin`, then click **Save** to begin. Cancel exits before communication starts.
4. Wait for the backup verification message and check the saved path. The reader compares two passes and verifies the saved 640-byte file. Keep the original backup.
5. Open **Channels (inferred)** to review recognized data. To inspect a saved file later, use **File inspection → Open file**.

## What works and what still needs testing

| Feature | Current support |
| --- | --- |
| Radio reads | Standard 1200 has no model or serial filter. It expects the same protocol and 640-byte memory layout. A handshake alone does not guarantee compatibility. |
| Channel decoding | Limited to two specific test radios, an M34DGC90E2AA with four channel LEDs and an M44DGC90J2AA with an LCD. The decoder checks model and serial. Another radio with the same model number may save a backup without displaying channels. |
| Channel details | RX and TX frequencies, tested TPL and DPL combinations, power, spacing, and LCD aliases on the tested three-channel configuration. Some values are inferred. Verify them against Motorola RSS. |
| Settings drafts | Review and edit channels, buttons, radio-wide settings, accessories, and scan options. Save local work as `.r1225`. Some signalling and phone settings are draft-only. |
| Scan membership | Raw reads do not yet establish which channels belong to the scan list. Unknown does not mean disabled. |
| Comparison and export | Compare two recognized reads from the same radio, compare a draft with a file, or export the channel worksheet as tab-separated text. |
| XP RSS archives | Limited inspection of 700-byte archives. These are different from reader backups and cannot be imported as raw reads. |

## Help test another radio

Please include the full model number, LED or LCD panel, Windows version, reader version, selected speed, and the exact result or error message. If a backup was saved, mention its size and whether the channels appeared. A successful backup with a blank channel view is useful feedback.

**Keep serial numbers and raw backups private.** A backup can contain identifiers, frequencies, and operational settings. Redact screenshots and arrange a private transfer before sharing files.

This community project is independent of Motorola and is not affiliated with or endorsed by Motorola.
