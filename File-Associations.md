<html><body>
<!--StartFragment--><html><head></head><body><h1>File Associations</h1>
<p>How to make Seti Astro Suite Pro the default app for astronomy and image files on your system.</p>
<p><strong>TL;DR:</strong> Open SASpro → <strong>About</strong> → <strong>File Associations…</strong> The dialog detects how SASpro was launched (installer / pip / source), shows where its executable lives, and (on Windows and Linux) can register the astronomy file types for you with no admin rights needed.</p>
<hr>
<h2>Why isn't SASpro showing up when I right-click → Open With?</h2>
<p>Windows only lists apps in the Open With menu if they've registered themselves for that file type. There are three ways SASpro can get registered:</p>
<ol>
<li><strong>The installer</strong> (<code>SetiAstroSuitePro_Setup.exe</code>) — if you ticked the "Associate astronomy files" checkbox during install, SASpro is already registered system-wide for <code>.fits</code>, <code>.fit</code>, <code>.fts</code>, and <code>.xisf</code>.</li>
<li><strong>The in-app dialog</strong> — About → File Associations… writes per-user registrations into your Windows registry (no admin), so you'll see SASpro in Open With right after clicking Register.</li>
<li><strong>Manual pointer</strong> — Right-click → Open With → Choose another app → More apps → "Look for another app on this PC" → browse to the executable.</li>
</ol>
<p>If you never ran the installer, option 2 is usually the fastest fix.</p>
<hr>
<h2>Where is the SASpro executable?</h2>
<p>Depends on how you installed it. The in-app File Associations dialog shows this to you automatically, but for reference:</p>
<h3>Installer build (<code>SetiAstroSuitePro_Setup.exe</code>)</h3>

OS | Path
-- | --
Windows | C:\Program Files\SetiAstroSuitePro\SetiAstroSuitePro.exe
macOS | /Applications/SetiAstroSuitePro.app


<hr>
<h2>Removing file associations</h2>
<h3>From the in-app dialog</h3>
<p>About → File Associations… → <strong>Unregister all</strong> removes SASpro's per-user entries. On Windows it clears HKCU; on Linux it deletes the <code>.desktop</code> file.</p>
<p><strong>Caveat:</strong> the installer's system-wide entries (HKLM on Windows) are managed by the installer's uninstaller, not by the in-app dialog. If you installed via the installer, uninstall it from Settings → Apps to remove those.</p>
<h3>Manually</h3>
<p><strong>Windows:</strong> <code>regedit</code> → <code>HKEY_CURRENT_USER\Software\Classes\</code> → delete <code>.fits</code>, <code>.fit</code>, <code>.fts</code>, <code>.xisf</code> and all <code>SetiAstroSuitePro.*</code> keys. Or just right-click a file → Open With → Choose another app → pick something else and tick "Always use this app".</p>
<p><strong>macOS:</strong> Finder → Get Info → Open with → change to a different app → Change All….</p>
<p><strong>Linux:</strong> <code>rm ~/.local/share/applications/setiastrosuitepro.desktop</code> then clear SASpro from <code>~/.config/mimeapps.list</code> under <code>[Default Applications]</code>.</p>
<hr>
<h2>FAQ</h2>
<p><strong>Q: I installed with the installer, then pip-installed too. Which one opens my files?</strong>
A: Whichever registered last wins. The installer wrote to HKLM (system-wide); the in-app dialog writes to HKCU (per-user). HKCU wins for Explorer queries, so your most recent in-app choice is what runs.</p>
<p><strong>Q: Does <code>--new-instance</code> affect file associations?</strong>
A: No. File associations tell Windows <em>which</em> app to launch. Once SASpro starts, its own single-instance handoff decides whether to open the file in an existing window or spawn a new one. <code>--new-instance</code> only overrides the handoff step, not the association.</p>
<p><strong>Q: I uninstalled the installer version but Open With still points at the old path.</strong>
A: The installer's uninstaller should clean up the HKLM entries. If a stale pointer remains, use About → File Associations… → Register selected in your current (pip or source) SASpro to overwrite it with a working path.</p>
<p><strong>Q: Why don't you register .cr2, .nef, etc. by default?</strong>
A: Those are RAW formats that most users have another app set up for (Lightroom, Capture One, their camera vendor's tool, etc.). The in-app dialog offers them as an opt-in with a warning. The installer doesn't offer them at all — if we did, we'd break too many people's existing workflows.</p></body></html><!--EndFragment-->
</body>
</html>