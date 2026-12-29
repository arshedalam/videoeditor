# VideoEditor — News Video Editing Software

Online news video editor codebase. Video upload kore edit kore
MP4/WebM download kora jay. Shob browser-ei hoy, video server-e upload hoy na.

## Feature
- 16:9 / 9:16 (Reels) / 1:1 / 4:5 size
- Breaking news / general / live template
- Headline, scrolling ticker, BREAKING/LIVE badge
- Channel name, logo, place/reporter
- Trim, volume, speed, color filter
- MP4/WebM download + PNG thumbnail
- Export real-time: 1 minute video export hote pray 1 minute lagbe

## Localhost-e chalano

### Windows (PowerShell)
```powershell
git clone https://github.com/arshedalam/videoeditor.git
cd .\videoeditor
.\start.ps1
```
Tarpor browser-e: http://localhost:8000

PowerShell script block korle:
```powershell
py -m http.server 8000
```

### Mac / Linux
```bash
git clone https://github.com/arshedalam/videoeditor.git
cd videoeditor
python3 -m http.server 8000
```

## Update ana
```powershell
git pull origin main
```

## Codebase structure
```
videoeditor/
├── index.html    # Editor app (HTML + CSS + JavaScript)
├── package.json  # Project info + start script
├── start.ps1     # Windows PowerShell launcher
├── start.bat     # Windows double-click launcher
├── .gitignore
└── README.md
```
