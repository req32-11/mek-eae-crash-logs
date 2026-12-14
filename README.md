Six-mod reproduction, NeoForge 26.1.2.130 / Minecraft 26.1.2
Instance: 26.1.2-NeoForge_26.1.2.130 (separate test instance, not the main one)
Java: Temurin 25.0.5.1, G1GC, -Xmx7372m (this instance)

Files in this package:
01-hs_err_pid22276-redacted.log   -- hs_err from the CRASHING run (Mekanism present). "Java frames" section intact at line 43.
02-latest_crash_with_Mek.log      -- latest.log from the same CRASHING run. Last line is the blocks.png-atlas creation, then the VM dies.
03-latest_control_without_Mek.log -- latest.log from the CONTROL run (same instance, only Mekanism removed). Log shows "mekanism (version 10.8.6 -> MISSING)" and ends with a clean "Stopping!".
04-mods-folder-listing.txt        -- what was actually in mods/ of this instance.

Mod set in the crashing run (Mod List section of 02):
  AE2WTLib API 26.1.0-beta / Applied Energistics 2 26.1.15-beta / ExtendedAE 26.1-1.0.3-neoforge /
  Glodium 26.1-1.2-neoforge / GuideME 26.1.17-beta / Modern Mekanism 10.8.6 / NeoForge 26.1.2.130
  (Sodium and other mods were used in the main-instance runs, but not in this minimal test instance.)

Timeline of these two runs (log timestamps, host clock is UTC-5):
  control run  : 02:48:59 start -> world loaded -> 02:51:36 "Stopping!" (clean exit)
  crashing run : 02:52:03 start -> 02:52:11 exit (9.4 s), hs_err written at the same second

Frames of interest: the crash is inside the vanilla texture-atlas upload path --
  GL11C.nglTexSubImage2D <- GL11C.glTexSubImage2D <- GlStateManager._texSubImage2D
  <- GlCommandEncoder.writeToTexture <- SpriteContents.uploadFirstFrame
  <- TextureAtlas.uploadInitialContents <- AtlasManager $PendingStitch.joinAndUpload
No mod frames appear in this stack; the sprite data being uploaded is what differs between the two runs.

Redaction: OS user name replaced with "user", session uuid / access token / clientId / xuid removed. Nothing else was altered or truncated.