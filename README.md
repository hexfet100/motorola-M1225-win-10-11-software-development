# Radio Studio for Motorola Radius M1225 on Windows 10 and Windows 11

**[Download Radio Studio 0.5 Development R for Windows 10 and 11](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/raw/refs/heads/main/downloads/Radio-Studio-M1225-0.5-Dev-R.exe)** · [Report a read or get involved](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/issues/1)

Radio Studio is an independent Windows application for reading Motorola Radius M1225 radios, backing up codeplugs and planning channel changes. **Development R can read a radio and edit offline drafts. It cannot program a radio or restore a backup to hardware.** Full programming support on modern Windows is the long-term goal.

## What's new in Development R

- **Verified backups.** Two 640-byte reads must agree. Radio Studio checks 28 blocks and verifies the saved copy. Use **Save as** to choose a second filename and location.
- **M34 offline editor.** Work with two or four configured channels on supported test backups. Review RX and TX squelch, power, spacing, Local/Distance, X-Pand and TX inhibit on busy. Save a separate `.rsdraft` and recover the original file from it.
- **Frequency planning.** Enter RX and TX independently. Eight recorded pairs are available for drafts. The editor flags pairs moved to another channel. Use **Copy to worksheet → Export TSV** to keep custom plans. Compare planned frequencies with a saved read.
- **File inspection.** Compare raw backups and inspect the three-channel M44 alias layout observed in testing. M44 support is read-only.
- **Offline verification.** Separate Channel 3 RX and TX tests each reproduced all 640 bytes of a readback from the M34 test radio after programming with original Motorola RSS. Other tuning combinations remain under investigation.

## Try a read

1. Use Windows 10 or Windows 11 with .NET Framework 4.x, a compatible programming cable or RIB and its driver. Close other software using the COM port.
2. Run the standalone EXE, select your adapter and click **Read radio**. The default is 9600 baud. If the high-speed profile is unrecognized, wait for the radio to settle and try **Use 1200 baud (compatibility)**.
3. Wait for **Backup verified**. Look in `Documents\Radius1225 Backups` or click **Save as**. Keep your original `.bin`. XP RSS archives use a different format.
4. Open **File inspection** to review the backup. Detailed decoding and editing are restricted to recognized test radio IDs and layouts. A successful backup from another M1225 may have no decoded channels.

## Help expand radio support

We are developing for the M1225 first, with more models planned. [Share a result in issue #1](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/issues/1) from an M1225 or another radio known to use a compatible cable, pinout and protocol. Failed attempts are useful too.

Include the model, band, front panel, Windows version, adapter, baud rate, file size and any error message. If you can compare with Motorola RSS, tell us which settings agree.

**GitHub comments and attachments are public.** Backups and drafts can contain serial numbers, frequencies, tones and other private settings. A text report with identifiers removed is welcome. Only attach a non-sensitive test read suitable for public sharing. ZIP the unchanged `.bin` under a neutral filename. Zipping does not remove embedded identifiers.

## Verify the download

Development R is unsigned. Keep Windows security protections enabled. If the file is flagged, stop and report the detection name.

```powershell
Get-FileHash .\Radio-Studio-M1225-0.5-Dev-R.exe -Algorithm SHA256
```

Expected SHA-256 `F89E6AD53E0EEFEDFD3F6CE7F1B2DA8444B2CEC3910B9972DF6A058ECFE9C6F9`

## Older builds

[0.41 beta](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/releases/tag/v0.41-beta) · [0.40 beta ZIP](downloads/Radio-Studio-0.40-beta.zip) · [0.40 EXE](downloads/Radio-Studio-0.40-beta.exe) · [0.38](downloads/Radius-0.38-beta.exe) · [0.30](Radius-0.30-beta.exe) · [0.26](Radius-0.26-beta.exe)

Radio Studio is a community project independent of Motorola and is not endorsed by Motorola.
