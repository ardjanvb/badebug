# Files moved out of `ba12`

Moved on 2026-11-30 after a static check of `inkjet.exe` (2.0.0.3, x86 Debug, VS 2013, built 2022-10-11).

**No use found does not mean proven unnecessary.** Test on the real machine before deleting these files.

| File | Why it was moved | SHA-256 |
|---|---|---|
| MFC42D.DLL | VC6 debug MFC; only imported by MFCO42D.DLL | `31BA508E90645CA2C56749F6AE5C396DBE5A628CA5973D4EABEE65B6BB57705B` |
| MFCO42D.DLL | VC6 debug MFC/OLE; not imported | `C24F04B2BDCD9211E49853EC874C6D5C1BC6487B09C378D185AA37CCEEA5C4C5` |
| MSVCRTD.DLL | VC6 debug C runtime; only imported by MFC42D, MFCO42D and MSVCP60D | `DB39F55C12069C366E4D1CE73DC42FB76CD5587468182048CC11ECFEDD518B9A` |
| MSVCP60.DLL | VC6 C++ runtime; not imported | `5DE0FC3BEAFCDD64489A49960EDA406BE405184039E6B7B019D5BB3C8C7CB1DF` |
| MSVCP60D.DLL | VC6 debug C++ runtime; not imported | `509DF87C41B21E251BA692776013FD3745A51CC147A776910675BFB46DDC98DD` |
| msxml.dll | Old Microsoft XML parser; not imported, and no MSXML ProgIDs or the 6 class IDs searched for were found in `inkjet.exe` | `49F0F35E5D92EBD564B4AA9A9D2468B02AF7C71DDF8AE3457B2138FBD767C596` |
| FCTLMAIN.DLL | Wrapper for FireDrv.sys; no reference found | `687F6496061099FA796457786207A1D5D0BDF10CECFD3FF2E719D30434CF78AB` |
| Komfort.dll | No reference found | `B68863ADED5889E5CFE6DD9D403A5A4139AAB4B1FE892AE19BE826C5CE40F309` |
| w95_s7m.dll | Needs S7ONLINX.dll, which is not in `ba12`; no reference found | `83B33526B50AA5C55B1314D4A16EF53D0AE84DA79E2BF41D950D8BC3640CA128` |
| OMSPCIMC.DLL | Not imported; `inkjet.exe` imports OMSPCI.DLL instead | `689FAB8FA8D9805A40289A48ED5698B3FD2F2E197BE817639B427C024D26EAA1` |
| GIVEIO.SYS | Kernel driver; no reference found | `94C3294BB9E14B07448734AE65B37801D3FF15BEC987D182A929A017FEF7B276` |

## What was checked

- Normal and delay-load imports of the EXE, DLL and SYS files in `ba12`
- .NET references of `CognexSTV.exe` and the Cognex DLLs
- File names (ASCII and UTF-16) inside the other files in `ba12`, except the `.img` files
- MSXML markers in `inkjet.exe`

These checks can't rule out names built at runtime, COM registration, or use by other software, services or
drivers on the machine. Nothing was run. No drivers or COM registrations were changed.

## Restore

Close the application. In PowerShell, from the repository root, run this to put all 11 files back.
It stops with an error if a file is missing, or if a file with the same name is already in `ba12`:

```powershell
$ErrorActionPreference = 'Stop'
$names = 'MFC42D.DLL','MFCO42D.DLL','MSVCRTD.DLL','MSVCP60.DLL','MSVCP60D.DLL','msxml.dll','FCTLMAIN.DLL','Komfort.dll','w95_s7m.dll','OMSPCIMC.DLL','GIVEIO.SYS'
foreach ($n in $names) { Move-Item -LiteralPath "stvapp\_unused\$n" -Destination "stvapp\ba12\$n" }
```

## Separate known problem: wrong runtime architecture

`mfc120ud.dll`, `msvcr120d.dll` and `msvcp120d.dll` are still in `ba12`. They are **x64**, but `inkjet.exe` is
**x86** and can't load them. Matching x86 VS 2013 debug DLLs are needed to run this build. Use them only on a
development or test PC, because Microsoft's debug runtimes are not redistributable. Don't get them from DLL
download sites, and don't rename Release DLLs to the debug names. A Release build from the original source is
the right fix for production.
