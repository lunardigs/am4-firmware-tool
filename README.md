# Firmware Upload and Presets+System Settings Backup+Restore Tool for the Fractal AM4 Amp Modeler

![Description](am4-firmware-tool_screenshot-1a.jpg)

Native Linux tools for the Fractal Audio AM4. They back up presets and settings, restore presets, and install firmware and cab packs. These are the Fractal-Bot jobs that don't work in AM4-Edit under Wine/Proton.

The protocol was worked out from AM4-Edit 1.01.00 and tested on a real AM4 running firmware 3.00 Beta4. This is an unofficial project, not affiliated with Fractal Audio. Use at your own risk.

## Requirements

- Linux with the AM4 connected by USB. It is a class-compliant MIDI device, so no driver is needed.
- Python 3. The command-line tools use only the standard library.
- For the GUI: GTK 4 and PyGObject (`gtk4` and `python-gobject` on Arch/Manjaro).
- Close AM4-Edit, including under Wine, before you start. Only one program can use the AM4's MIDI port at a time.

## The app

Start **AM4 Tools** from the applications menu, or run `./am4-gui`.

- **Back up:** saves everything, all presets, system settings only, or presets you pick from a grid. Nothing on the AM4 is changed.
- **Send a file:** drop in any `.syx` file. The app checks it and works out what it is:
  - **Firmware or cab pack:** installs it.
  - **Backup:** restores all presets or a chosen few. You can also load one preset into the edit buffer to try it without saving it.

The title bar shows whether the AM4 is connected. The menu in the corner sets the MIDI port and turns on troubleshooting logs.

## Safety

- Every file is checked before anything is sent.
- Each message waits for the AM4 to confirm it, as AM4-Edit does. Any error stops the job.
- Before presets are replaced, the current ones are saved to `AM4-before-restore-<time>.syx`. Afterwards, each restored preset is read back and compared with the file.
- If a restore stops partway, the tool lists which slots were written and how to put the old presets back.
- Don't disconnect or switch off the AM4 during a firmware or cab-pack install. If an install stops, send the file again.

## Command-line tools

The app runs these tools; you can also use them directly.

| Tool | Purpose |
|---|---|
| `am4-backup all` / `presets` / `system` / `preset A1 C3` | Back up (`-o FILE` to name the file) |
| `am4-restore FILE` | List the presets in a backup (sends nothing) |
| `am4-restore FILE --presets A1 [--to Z4] --send` | Restore presets, optionally into another slot |
| `am4-restore FILE --all-presets --send` | Restore every preset in the file |
| `am4-restore FILE --edit-buffer C2 --send` | Load one preset into the edit buffer only |
| `am4-syx-send FILE` | Show what would be sent (dry run) |
| `am4-syx-send FILE --send` | Install firmware or a cab pack |
| `am4-syx-verify FILE…` | Check `.syx` files offline |

Options common to the tools that talk to the AM4:
- `--port /dev/snd/midiCxDy` picks the port; normally it's found automatically. `am4-syx-send --list-ports` lists the ports.
- `--log PATH` records all MIDI traffic.

Without `--send`, `am4-restore` and `am4-syx-send` only show what they would do.

## Tested on hardware

| Job | Result |
|---|---|
| Firmware 3.00 Beta4 install | 7,513 messages, about 7 min |
| Dyna Cabs 1.10 install | 32,235 messages, about 29 min |
| Backup of system settings and 104 presets | About 18 s; repeat backups are byte-identical |
| Preset restore (one preset, all presets, edit buffer) | Every slot read back identical |

## Limitations

- **System settings are backed up, but can't be restored yet.** The format AM4-Edit expects for a system restore is unknown. A system backup made with AM4-Edit on Windows would show it.
- User cab and NAM backups are not supported.

## Files

- `am4-protocol-notes.md`: technical notes on the AM4's SysEx protocol.
- `logs/`: troubleshooting logs, created only when logging is turned on.
- Launcher: `~/.local/share/applications/local.am4tools.gui.desktop`. If you move this folder, update its `Exec=` line.
