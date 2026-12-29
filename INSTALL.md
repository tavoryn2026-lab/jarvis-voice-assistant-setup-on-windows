# JARVIS on Windows 10: install, test, use, remove

Run these in an ordinary (not Administrator) PowerShell window, one section at a time.
Stop if a step shows an error. First save
[`jarvis-safety.patch`](https://raw.githubusercontent.com/tavoryn2026-lab/jarvis-voice-assistant-setup-on-windows/main/jarvis-safety.patch)
to your Downloads folder (open the link, then press Ctrl+S).

## 1. Check the PC (changes nothing)

```powershell
Get-CimInstance Win32_OperatingSystem | Select Caption, BuildNumber, OSArchitecture, FreePhysicalMemory
Get-CimInstance Win32_Processor | Select Name, NumberOfLogicalProcessors
claude --version
Test-Path $HOME\jarvis
```

You need build 17763 or higher, 64-bit, and `Test-Path` showing `False`.
If it shows `True`, do not continue: you already have a folder with that name.
If `claude` is not found, install it from https://code.claude.com/docs/en/setup.

## 2. Install Python 3.13 and Git (only if missing)

```powershell
winget install -e --id Python.Python.3.13
winget install -e --id Git.Git
```

If `winget` is not available, use the installers from python.org and git-scm.com.
Close PowerShell and open it again afterwards.

## 3. Get JARVIS and apply the patch

```powershell
cd $HOME
git clone -c core.autocrlf=false https://github.com/Thorkungs/jarvis jarvis
cd jarvis
git checkout 1f8560e          # the exact version that was inspected
git apply $HOME\Downloads\jarvis-safety.patch
```

A "detached HEAD" message is expected.

## 4. Install the packages and wake-word files

These stay inside the `jarvis` folder.

```powershell
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -c "from openwakeword.utils import download_models; download_models(['hey_jarvis_v0.1'])"
.venv\Scripts\python -m unittest discover -s tests
```

The last line should end with `OK`.

## 5. Configure

```powershell
'{
  "CLAUDE_BACKEND": "claude_code",
  "WHISPER_MODEL": "base.en",
  "CLAUDE_CODE_MEMORY_EXTRACT": false,
  "WEB_ENABLED": false,
  "DISCORD_ENABLED": false
}' | Set-Content settings.json -Encoding ascii

.venv\Scripts\python setup.py
```

In the wizard choose **2** (Claude subscription) and answer **No** to phone access and Discord.
It also asks your name, the voice, and whether to allow screenshots and download announcements.

## 6. Test (use `python`, not `pythonw`, the first time)

The first voice run downloads the speech model, so let it finish in this window.

```powershell
.venv\Scripts\python jarvis.py --say "what time is it"   # Claude login works
.venv\Scripts\python jarvis.py --list-devices            # your microphone is marked default
.venv\Scripts\python jarvis.py --calibrate               # tunes the wake word to your voice
.venv\Scripts\python jarvis.py                           # talk to it; Ctrl+C stops
```

If the microphone is silent, check Settings > Privacy > Microphone > "Allow desktop apps".

| Test | Pass |
|---|---|
| Say "Jarvis" 10 times at your desk and 10 times across the room | 18 of 20 wake it |
| 10 minutes of talking or TV without saying "Jarvis" | 1 false wake or fewer |
| "Jarvis" ... "open Notepad" | Notepad opens and it replies aloud |
| "Jarvis" ... "lock the computer" ... "no" | Nothing happens |
| Same again, answering "yes" | The PC locks |
| "Jarvis" ... "stop listening" (window version) | Shows PAUSED, microphone icon goes away |

**Memory.** Close other Claude Code windows. Start JARVIS, then run this in a second PowerShell
window and give a voice command while it counts:

```powershell
$peak = 0; $low = 1e9
1..120 | % {
  $used = (Get-Process python*, claude -ErrorAction SilentlyContinue | Measure-Object WorkingSet64 -Sum).Sum / 1MB
  $free = (Get-CimInstance Win32_OperatingSystem).FreePhysicalMemory / 1KB
  if ($used -gt $peak) { $peak = $used }; if ($free -lt $low) { $low = $free }
  Start-Sleep -Milliseconds 500
}
"JARVIS peak: {0:N0} MB   lowest free RAM: {1:N0} MB" -f $peak, $low
```

If free RAM drops below about 300 MB or replies are very slow, close the browser and retry.
You can also set `WHISPER_MODEL` to `tiny.en` in `settings.json` (lighter, mishears more).

## Start

Do this only after the tests pass. It opens minimized to the taskbar.

```powershell
Start-Process $HOME\jarvis\.venv\Scripts\pythonw.exe -ArgumentList "$HOME\jarvis\ui.py", "--minimized" -WorkingDirectory $HOME\jarvis
```

Nothing starts automatically at login. Do not run `install_shortcut.ps1 -Startup` yet.

## Pause and resume

- Say "Jarvis, stop listening", or click **Pause** (Ctrl+P). The microphone is closed.
- Click **Resume** to listen again. You cannot resume by voice, because the microphone is off.

## Stop

Click the **✕** in the JARVIS window. If it is stuck:

```powershell
Get-CimInstance Win32_Process | ? { $_.Name -like 'python*' -and $_.CommandLine -like '*\jarvis\*' } |
  % { Stop-Process -Id $_.ProcessId }
```

## What asks for a "yes"

Sending a Discord message, lock, sleep, TV power-off, erasing remembered facts, and opening
apps with "install", "uninstall" or "setup" in the name. JARVIS asks, and you have 60 seconds.
Any other answer cancels.

Opening ordinary apps and web pages, volume, media keys, other TV controls, notes, timers,
screen layouts and screenshots happen without asking. The check goes by app name, so an
installer with a different name would open without asking (Windows' own prompts still apply).

## Uninstall

1. Stop JARVIS.
2. Copy anything you want to keep from `notes.md` or `profile.json` in the `jarvis` folder.
3. Run:

```powershell
cd $HOME
Remove-Item -Recurse -Force $HOME\jarvis
Remove-Item -Recurse -Force "$HOME\.cache\huggingface\hub\models--Systran--faster-whisper-base.en"
```

Also delete `models--Systran--faster-whisper-tiny.en` or `-small.en` there if you used them.
Python and Git can be removed from Settings > Apps if nothing else needs them. Your Claude Code
login and settings are not touched. Claude Code keeps a history of voice conversations under
`$HOME\.claude\projects`, in the folder whose name contains `jarvis`; delete only that folder
if you want the history gone.
