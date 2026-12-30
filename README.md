# Radio Studio · v0.40 beta

*Legacy Radios. Modern Windows.*

Radio Studio is an independent project working toward full Motorola Radius M1225 programming support on **Windows 10 and 11**. Today you can read a radio, inspect and compare backups, and edit settings on your PC. **This beta cannot write changes to a radio.**

**[Share a radio read or report a failed attempt in issue #1](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/issues/1)**  
We're looking for M1225s across bands, power ratings and panel types, plus other radios that may share the programming interface and protocol. Even a blank channel view helps. See the privacy guidance below before attaching anything.

## Downloads

| Windows build | What's included |
|---|---|
| [Download Radio Studio v0.40 beta ZIP](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/raw/refs/heads/main/downloads/Radio-Studio-0.40-beta.zip) | Recommended. Extract the EXE, quick start, release notes and checksums. |
| [Download the standalone EXE](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/raw/refs/heads/main/downloads/Radio-Studio-0.40-beta.exe) | Same app, no installer. |

Requires .NET Framework 4.x and a compatible programming cable and driver for live reads. The beta is unsigned. Keep security protection enabled. If a file is flagged, stop and report the detection name.

<details>
<summary>Verify the download with PowerShell</summary>

Run the command for your download and compare the SHA-256 value below.

```powershell
Get-FileHash .\Radio-Studio-0.40-beta.zip -Algorithm SHA256
# 0B0EC4BB92F23C02454CFB5CBF8B1C7E85DE10E40DB81E638D100B6E602C4BBE
Get-FileHash .\Radio-Studio-0.40-beta.exe -Algorithm SHA256
# 3EA2D12180DCBC8A24469E93810E01BEE8F912392D24DFD9731798E5A18DB02A
```

</details>

## What's new in v0.40

- **Backup recovery.** Each successful read saves a second local copy. Find it under **File inspection → Recovery copies**.
- **Channel plan.** Open **Review edits → Channel plan** to check frequencies, TPL labels, DPL codes, power, spacing and scan choices together. Copy the report or export a channel worksheet as TSV.
- **Scan and settings drafts.** Review priority channels, scan selections, button assignments and accessory options. The M34 editor follows the observed XP behavior when a channel becomes the priority. Unknown scan membership stays visible.
- **Read comparisons.** Inspect changed byte ranges, section checks and differences between a preview and an actual readback. File inspection can show model clues even when channel decoding is unavailable.
- **Offline byte preview.** Check combined M34 channel 1 edits against known examples covering frequency pairs, High/Low, spacing, RX tones and TX DPL or TPL. The latest 141.3 Hz TX prediction matched all 640 bytes of the readback.

## Try a read

1. Use a radio you own or have permission to service. Confirm the cable, pinout and programming interface are appropriate for that model. Close other software using the COM port.
2. Open **Read radio**, select the adapter and **choose Standard 1200**. The app may start on 9600, which is reserved for one development M34.
3. Choose a folder and unique filename. Click **Read radio**. Both 640-byte passes must agree before a backup is saved.
4. Keep the original `.bin`. For recognized reads, use **Edit last read** or **Settings draft → Import raw**. Save edits separately as `.r1225`. XP RSS archives have a different format.
5. **[Post your result on GitHub](https://github.com/hexfet100/motorola-M1225-win-10-11-software-development/issues/1)** with the model, band, panel, Windows version, adapter, speed, file size and any errors. Include what appeared in the channel view.

**Public uploads are optional.** Reads may contain serial numbers, frequencies, tones and operational settings. Only share a non-sensitive test read you are authorized to publish in full. ZIP one unchanged `.bin` with a neutral filename and attach it to your issue comment. A ZIP does not anonymize the data. Otherwise post a text report with identifiers removed. Recovery copies remain under `%LOCALAPPDATA%\Radio Studio\Recovery` until removed manually.

## Ongoing research

Full channel decoding currently checks the model and serial of two development radios, an M34DGC90E2AA LED and an M44DGC90J2AA LCD. Another unit, even of the same model, may save a backup without showing channels. Other models remain experimental. Verify inferred settings against Motorola RSS.

Five offline test suites passed. **144 comparisons** covered 132 directed changes and 12 unchanged controls across 12 saved M34 configurations. This measures reproduction of known files. It does not establish general programming support or measured RF power.

Our next research priorities are broader model recognition, additional TX tones, scan membership, signalling and accessory settings. The long-term goal is verified read, edit and write support on modern Windows. We welcome independent comparisons with original RSS settings.

[Previous v0.38 beta](downloads/Radius-0.38-beta.exe) · [v0.30](Radius-0.30-beta.exe) · [v0.26](Radius-0.26-beta.exe)

Radio Studio is a community project independent of Motorola and is not endorsed by Motorola.
