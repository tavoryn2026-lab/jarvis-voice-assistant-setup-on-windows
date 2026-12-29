# Patch plan (approach approved: settings plus small patch)

1. tools/_confirm.py: confirmation enforced in code. Gated: Discord send, lock, sleep, TV power-off,
   forget, installer/uninstaller launches. JARVIS asks the question itself and runs the action only if
   the user's next utterance is an explicit yes. Expires after 60 s.
2. Pause: button, Ctrl+P and "stop listening"; closes the microphone stream. ui.py --minimized.
3. claude -p runs with --setting-sources project,local. WEB_ENABLED defaults to False.

Alternatives considered: settings only (leaves confirmation and pause unmet); prompt-only
confirmation (the model could still act without a yes).
