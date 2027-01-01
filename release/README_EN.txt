NoRT Launcher — DOOM: The Dark Ages on graphics cards without hardware RT (GTX 1050 Ti and similar)
Author: GraZZLok. Switch the interface language in the top-right corner of the window (Русский / English).
==========================================================================================

How to start
1. Install with the installer (or unpack the folder anywhere) and run "NoRT Launcher"
   from the desktop or the Start menu.
2. If the launcher did not find the game, choose its folder with "Browse…".
3. Start the game through the launcher instead of DOOMTheDarkAges.exe: pick the resolution and texture cache,
   turn ray tracing on/off and press "PLAY". Settings are stored in launcher.ini.
   Everything else (sound, controls, brightness, FSR) is in the game's own menu and can be changed freely.

What the launcher does
- loads the VkLayer_rtemu layer (only for this launch, nothing is registered in the system):
  it emulates ray tracing and FP16 in software, which GTX 10xx cards lack;
- does NOT touch the game's graphics settings: the game checks a checksum of its settings file and resets
  all settings to defaults after any outside change. Set graphics in the game menu (see below);
- ray tracing is off by default on 4 GB cards (it does not fit in memory); turn it on with the checkbox or RayTracing=1;
- animated models are excluded from RT effects (2x faster; to bring them back: AnimRT=1);
- saves video memory (the game is made for 8 GB; on 4 GB it does not fit and drops to ~10 fps):
  * 512 MB texture cache instead of 2 GB ("Texture cache" in the window, TexturePoolMB); the game will not go below 512;
  * on cards up to 4.5 GB it starts the game in fullscreen 1280x720 ("Resolution" in the window, Resolution in
    launcher.ini; "As in game settings" — leave as is); with FSR 1080p is possible — sharper, but lower fps;
  * with ray tracing off, RT buffers (~0.65 GB) are moved from video memory to regular RAM.
  For 4 GB: ray tracing off + 720p = ~3.5 GB of video memory; with ray tracing ~0.65 GB more.
- shows at the bottom of the window which programs use video memory (browser, Discord, overlays). On 4 GB
  closing them before playing is the easiest way to remove stutters: often 300–800 MB.

Important: do NOT run the launcher or the game as administrator (and untick that option in the
DOOMTheDarkAges.exe properties, "Compatibility" tab). With admin rights Windows does not load the
emulation layer, and the game will say the graphics card does not support ray tracing.

Processor
The game needs AVX2 instructions: Intel Core i5/i7 4th gen or newer, Xeon E5 v3 or newer, AMD Ryzen. On older ones
(for example i5-3570, i7-3770) it crashes while loading a level, and the launcher cannot fix that. The launcher warns
you about such a processor before starting the game.

If you tried another way to run the game without RT before
Such methods put their own vulkan-1.dll into the game folder, and the game crashes with it. The launcher disables that
file before starting the game: it is not deleted, only renamed to vulkan-1.dll.nort_off. To go back to the other method,
restore the original file name.

If you own the game on Steam
Start Steam and sign in first, then press PLAY in the launcher. If the game still closes or says the graphics card is
not supported: Steam -> DOOM: The Dark Ages -> Properties -> General -> Launch Options, paste
  "full path\DoomLauncher.exe" %command%
(the launcher offers to copy the ready line). After that, Play in Steam opens NoRT Launcher.

FSR frame generation (recommended for GTX 10xx: about twice as many frames on screen)
Once, in the game menu: Settings -> Video ->
  * Upscaling method: FSR;
  * FSR: Balanced (or Performance if fps is low);
  * FSR frame generation: On;
  * press R (Apply) and confirm.
The game remembers it. The launcher (since build 17) fixes a game bug that showed copies of frames
instead of generated ones. The fix is new for the latest game version; if something looks wrong,
please send a report. To turn the fix off: FGFix=0 in launcher.ini.
Other graphics settings are best set to Low.
Input latency grows a bit. To reduce it:
  * Vertical sync: Off (triple buffering adds latency);
  * NVIDIA Reflex: On;
  * FSR: Performance — higher "real" fps, more responsive controls (slightly softer image);
  * if it still bothers you, turn FSR frame generation off.

Reports and updates (internet needed)
- If "Send a report to the developer after playing" is ticked (SendReports=1, off by default), after you quit
  the game the launcher builds a zip: logs, a copy of the game settings, launcher.ini and PC info (Windows, CPU,
  GPU, RAM, list of files in the game folder, computer name) and sends it to the developer. Personal files are
  not sent. A copy stays in the reports folder; you can attach it to an issue at
  https://github.com/GraZZLok/nort-launcher/issues
  If the box is not ticked and the game closes with an error, the launcher asks whether to send that report.
  Nothing is sent without your consent. If sending fails, the launcher sends a short version or tries again
  next time you start it.
- The "Update" button downloads a new version of the launcher and the layer and verifies checksums. On start the
  launcher checks for updates itself and shows it at the bottom of the window. The game must be closed while updating.

Performance measurement: the built-in profiler (GpuProfiler=1) writes logs\rtemu_prof_peak.txt —
it is included in the report automatically. If something is wrong with it, set GpuProfiler=0.

If it does not work, open an issue at https://github.com/GraZZLok/nort-launcher/issues and attach the zip from the reports folder or the logs folder.

Unofficial tool, not affiliated with id Software, Bethesda or ZeniMax. DOOM is a trademark of ZeniMax Media.
