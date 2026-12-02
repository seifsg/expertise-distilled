# Media access and setup

Read when source media must be retrieved or transcribed, a capability is missing, or a source is blocked.

## Find a working route

- Use supplied local media or reliable transcripts first. Use an authorized browser for a hosted listing when needed. Follow the listing's pagination and capture stable item links. Test retrieval on one link before scaling.
- Prefer available captions when timing, language, and content are credible. Check that a downloaded file has the expected content. An HTML sign-in page can arrive with a media filename.
- For a supported public item URL, [yt-dlp](https://github.com/yt-dlp/yt-dlp) is one possible retrieval tool. If it can retrieve a clip but cannot list the profile, take item links from the authorized browser listing. Test media decoding with an available tool such as `ffprobe` or PyAV.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) is one local transcription option. Check that the required package and a compatible speech model are usable. A working import does not confirm the weights are available. If GPU initialization fails, try a compatible CPU route within the available compute budget.
- If login or consent blocks access, ask the user to complete that step where appropriate. Accept direct links, exported captions, or media from the user as an alternative. Keep authorization data out of diagnostics. Preserve partial inventory when the listing's end is uncertain.

## Set up dependencies

Reuse working software and cached models first. If the user selects **auto**, their request authorizes free task-local installs from official sources subject to host policy. Otherwise ask before installing. Request specific approval for system-wide changes, elevated privileges, substantial downloads or compute, paid services, and uploading source material to another service.

For a small Python dependency, a task-local virtual environment keeps installation isolated. Use the environment's Python to install, verify, and run the tool. For example, when an authorized public-media route requires yt-dlp:

```sh
python3 -m venv .expertise-distilled-venv
.expertise-distilled-venv/bin/python -m pip install yt-dlp
.expertise-distilled-venv/bin/python -m yt_dlp --version
```

```powershell
python -m venv .expertise-distilled-venv
.\.expertise-distilled-venv\Scripts\python.exe -m pip install yt-dlp
.\.expertise-distilled-venv\Scripts\python.exe -m yt_dlp --version
```

Use the host's available Python launcher. Install only what the selected route needs. If bootstrap fails or is denied, preserve useful work and try an existing tool, supplied file, or a captions-only route. Capture the failed probe and its safe error text. Ask for the smallest missing capability or input.
