# AM4 Tools for Linux - Firmware and File upload, plus Backup and Restore

![AM4-Tools Screenshot](am4-firmware-tool_screenshot-1a.jpg)

Native Linux tools for the Fractal Audio AM4. They back up presets and settings, restore presets, install firmware and cab packs, and manage your own impulse responses (User Cab IRs) and NAM models. These are the jobs that don't work in AM4-Edit under Wine/Proton.

The protocol was worked out from AM4-Edit 1.01.00 and tested on a real AM4 running firmware 3.00 Beta4. This is an unofficial project, not affiliated with Fractal Audio. Use at your own risk.

## Requirements

- Linux with the AM4 connected by USB. It is a class-compliant MIDI device, so no driver is needed.
- Python 3. The command-line tools use only the standard library.
- For the GUI: GTK 4 and PyGObject (`gtk4` and `python-gobject` on Arch/Manjaro).
- Close AM4-Edit, including under Wine, before you start. Only one program can use the AM4's MIDI port at a time.

## The app

Start **AM4 Tools** from the applications menu, or run `./am4-gui`.

- **Back up:** saves everything, all presets, system settings only, presets you pick from a grid, all user cab IRs, or all NAM models. Nothing on the AM4 is changed.
- **Send a file:** drop in a file. The app checks it and works out what it is:
  - **Firmware or cab pack** (`.syx`): installs it.
  - **Preset backup** (`.syx`): restores all presets or a chosen few. You can also load one preset into the edit buffer to try it without saving it.
  - **Impulse response** (`.wav`): stores it in a User Cab slot (1–256).
  - **NAM model** (`.nam`, NAM A2 only): stores it in a NAM slot (1–128), or sends it to the scratchpad so you can try it in a NAM block set to TEMP without storing it.
  - **IR or NAM backup** (`.syx`): puts the slots in the file back where they were.

  For an IR or NAM model, **See what's in the slots** reads the slot names from the AM4, so you can pick an empty slot. It takes a minute or two. A slot that's in use is marked, and the button changes to **Replace**.

  To send several files in a row, press **Send another file** after each one and drop the next file onto the file card. A "Last sent" line shows the previous file and where it went.

The title bar shows whether the AM4 is connected. The menu in the corner sets the MIDI port and turns on troubleshooting logs.

## Safety

- Every file is checked before anything is sent.
- Each message waits for the AM4 to confirm it, as AM4-Edit does. Any error stops the job.
- Before presets are replaced, the current ones are saved to `AM4-before-restore-<time>.syx`. Before an IR or NAM slot is written, its contents are saved to `AM4-CAB-before-<time>.syx` or `AM4-NAM-before-<time>.syx`. Afterwards, everything written is read back and compared.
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
| `am4-cab list` / `backup` | Show or save the User Cab IRs (`--slots 1-10`, `--skip-empty`) |
| `am4-cab install IR.wav --slot 5 --send` | Store a `.wav` IR in User Cab 5 (`--name`, `--phase min\|trim\|none`) |
| `am4-cab convert IR.wav --slot 5` | Make a `.syx` from a `.wav` without sending it |
| `am4-cab restore FILE --send` | Put User Cab slots back from a backup (`--slots`, `--to`) |
| `am4-nam list` / `backup` | Show or save the NAM models |
| `am4-nam install MODEL.nam --slot 3 --send` | Store a NAM A2 model in NAM slot 3 |
| `am4-nam audition MODEL.nam --send` | Send a model to the scratchpad (TEMP) to try it |
| `am4-nam convert` / `info` / `restore` | As for `am4-cab` |

Options common to the tools that talk to the AM4:
- `--port /dev/snd/midiCxDy` picks the port; normally it's found automatically. `am4-syx-send --list-ports` lists the ports.
- `--log PATH` records all MIDI traffic.

Without `--send`, `am4-restore`, `am4-syx-send`, `am4-cab` and `am4-nam` only show what they would do. `am4-cab` and `am4-nam` ask you to type `overwrite` before writing; add `--yes` when there's no keyboard, e.g. from a script.

## Tested on hardware

| Job | Result |
|---|---|
| Firmware 3.00 Beta4 install | 7,513 messages, about 7 min |
| Dyna Cabs 1.10 install | 32,235 messages, about 29 min |
| Backup of system settings and 104 presets | About 18 s; repeat backups are byte-identical |
| Preset restore (one preset, all presets, edit buffer) | Every slot read back identical |
| NAM A2 model: scratchpad and stored slot | Plays; slot read back identical |
| `.wav` IR into a User Cab slot | Read back identical; sounds the same as the slot AM4-Edit wrote |

## Limitations

- **System settings are backed up, but can't be restored yet.** The format AM4-Edit expects for a system restore is unknown. A system backup made with AM4-Edit on Windows would show it.
- IRs: the conversion matches AM4-Edit's closely but not bit for bit; the difference is far below hearing. Stereo files use the left channel. Files that aren't 48 kHz are resampled by this tool, not the way AM4-Edit does it. These cases are untested on hardware.
- NAM: only NAM A2 files (with a small and a large model) are accepted, as in AM4-Edit.

## Files

- `logs/`: troubleshooting logs, created only when logging is turned on.
- Launcher: `~/.local/share/applications/local.am4tools.gui.desktop`. If you move this folder, update its `Exec=` line.

## Created with Claude Code and REA

Vibed into existence
