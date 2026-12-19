<p align="center">
  <img src="docs/assets/header.gif" alt="Brother QL-820NWB Device Labels" width="900">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/printer-Brother%20QL--820NWB-e3342f" alt="Brother QL-820NWB">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT licence">
</p>

# Brother QL-820NWB Device Labels (console)

A small, modular PowerShell script that prints IT device status labels on a
**Brother QL-820NWB** using **29 mm x 90 mm** labels (DK-11201). It runs in the
console: you pick a template, answer its prompts and choose how many copies to
print. Templates are plain `.psm1` files in `modules/`, so adding a new label
means adding one file.

<p align="center">
  <img src="docs/assets/usage.gif" alt="Running PrintBrotherLabel.ps1" width="760">
</p>

## Templates

| Module | Label | Prompts |
|--------|-------|---------|
| `QuarantinedDevice.psm1` | Quarantined Device | Last user, ticket number, organisation. The quarantine end date is filled in as today + 5 days. |
| `ReadyForSetup.psm1` | Ready for User Setup | Status text (default "Wiped and ready to use"). The date prepared is filled in as today. |
| `NameAndTicket.psm1` | Name and Ticket | Name, ticket number |
| `BorderTest.psm1` | Border Scale Test | None. Prints nested borders to check printer alignment. |

## Requirements

- Windows 10 or 11 with Windows PowerShell 5.1 (uses `System.Drawing` and `Get-Printer`)
- Brother QL-820NWB with the Brother driver installed, loaded with 29 mm x 90 mm continuous labels

## Setup

```powershell
git clone https://github.com/DuseTrive/Brother-QL-820nwb-device-labels.git
cd Brother-QL-820nwb-device-labels

# Find the exact Windows name of your printer
Get-Printer | Select-Object Name
```

The default printer name is `Printer - Brother QL-820NWB (P-touch Label)`.
If yours differs, pass `-PrinterName`.

If scripts are blocked: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Usage

```powershell
# Interactive: choose a template, fill in the prompts, choose 1-5 copies
.\PrintBrotherLabel.ps1

# Use a printer with a different Windows name
.\PrintBrotherLabel.ps1 -PrinterName "Brother QL-820NWB"
```

`-PrinterName` is the only parameter. Everything else is asked at run time.
At most 5 copies can be printed at once. The script exits with code 1 if the
modules folder, the templates or the printer are missing, or if printing fails.

## Adding a template

Create `modules/<Name>.psm1` with two functions, `Get-<Name>Info` and
`Draw-<Name>`. Every `.psm1` in `modules/` is loaded automatically.

```powershell
function Get-MyLabelInfo {
    return @{
        DisplayName = "My Label"
        Description = "What this label is for"
        Parameters  = @(
            @{ Name = "Message"; DisplayName = "Message"; DefaultValue = ""; UseDefault = $false }
        )
    }
}

function Draw-MyLabel {
    param([System.Drawing.Graphics]$Graphics, [float]$Width, [float]$Height, [hashtable]$Parameters)
    # Measured edge loss on the QL-820NWB: keep drawing inside these limits
    $rect = New-Object System.Drawing.RectangleF(4, 7, ($Width - 27), ($Height - 14))
    $font = New-Object System.Drawing.Font("Arial", 12, [System.Drawing.FontStyle]::Bold)
    $Graphics.DrawString($Parameters["Message"], $font, [System.Drawing.Brushes]::Black, $rect)
    $font.Dispose()
}

Export-ModuleMember -Function Get-MyLabelInfo, Draw-MyLabel
```

A parameter with `UseDefault = $true` is not asked; its `DefaultValue` is used.

**Calibration.** The printer loses about 25 units on the right edge and 12 at
the bottom (at the 100 DPI drawing scale). The built-in templates offset their
drawing to compensate. Use the Border Scale Test template to check a new printer.

## Project layout

```
PrintBrotherLabel.ps1   Loads templates, asks for values and copies, prints
modules/                One .psm1 per label template
docs/assets/            README images
```

## Security notes

- No credentials, network calls or logging. Label text is typed at run time
  and sent only to the local Windows print queue.
- Labels may show a person's name and ticket number; dispose of misprints securely.

## Testing

There are no automated tests. Print the Border Scale Test label to check alignment.

## Licence

MIT, see [LICENSE](LICENSE).
