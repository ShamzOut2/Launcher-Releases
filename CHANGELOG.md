# Changelog

The section for each version is shown in the in-app update pop-up and on the release.
Each version groups its changes under `### New features`, `### Improvements` and `### Fixes`.
Add changes under `## Unreleased`; the release workflow uses it for a version without its own section.

## 0.1.2

### Fixes
- Release builds are now properly obfuscated (0.1.1 shipped without it)

## 0.1.1

### Improvements
- Release builds are now obfuscated, making the app harder to decompile

## 0.1.0

### New features
- Opens your sim racing apps when iRacing starts (it watches for iRacingUI.exe), and can close them again when iRacing closes
- Launch list with Apex Overlays, Crew Chief, Kapps, RaceLab and Trading Paints built in, each with an on/off switch. Add your own apps, with arguments and a start delay
- Finds installed apps by itself: usual install folders, then Start Menu and desktop shortcuts
- Launch iRacing button: starts iRacing, and your apps follow. Finds iRacingUI.exe by itself, or lets you choose it
- Junction links: an app or iRacing reached through a junction (for example iRacing moved to another drive with mklink /J) shows a Junction tag and where it really runs from. Find & check links lists them all
- Light and dark themes that follow Windows, and the Apex Labs purple
- Runs in the system tray. Optional: start with Windows, start minimized
- Updates: checks for new versions, shows what's new and installs them in one click
