# Future-Diary-13th-Diary-Owner-EN-Patch
English patch for the PSP Game Future Diary: the 13th Diary Owner RE:WRITE.
==========================================================================
 MIRAI NIKKI: 13-NINME NO NIKKI SHOYUUSHA RE:WRITE
 English Translation Patch - v1.0
==========================================================================

  Game        : Mirai Nikki: 13-ninme no Nikki Shoyuusha Re:Write (PSP)
  Region      : Japan
  Game ID     : ULJM06052
  Patch by    : Desi (Sunniedesi)
  Release date: 13/12/2026
  Patch file  : Mirai_Nikki_ReWrite_EN_v1.0.xdelta


--------------------------------------------------------------------------
1. ABOUT THIS PATCH
--------------------------------------------------------------------------

This is an unofficial, fan-made English translation of the PSP game
"Mirai Nikki: 13-ninme no Nikki Shoyuusha Re:Write."

The patch was translated by hand. It translates:
  - The main story: Chapters 1-6 and the bonus chapter (Reverse Memory).
  - The side stories.
  - Menus and in-game text.
  - The Dead End list, Character Diary, MurMur's minigame and other extras.

The patch contains only the differences from the original game. It does
not contain any game data. You must provide your own, legally obtained
copy of the Japanese game.


--------------------------------------------------------------------------
2. WHAT YOU NEED
--------------------------------------------------------------------------

  1. An UNMODIFIED, UNCOMPRESSED .iso of the Japanese game that matches
     the checksums in section 3. (.cso, .zip, .7z or .chd files will not
     work. Convert or extract them to .iso first.)
  2. A tool that can apply .xdelta patches (see section 4).
  3. PPSSPP to play it: https://www.ppsspp.org
     (Tested on PPSSPP v1.19.3. A recent version is recommended.)


--------------------------------------------------------------------------
3. CHECK THAT YOUR ISO IS THE RIGHT ONE
--------------------------------------------------------------------------

The patch only works on one exact version of the game. Before patching,
check that your ISO has these values.

ORIGINAL ISO (the file you must start from):

  Name  : Mirai Nikki - 13-ninme no Nikki Shoyuusha Re-Write (Japan)
          (v1.02).iso
          (Your file name may be different. Only the numbers matter.)
  Size  : 682098688 bytes (about 650 MiB)
  CRC-32: 1C9CD50D
  MD5   : 9bedd37869f46a0567d574dd16984082
  SHA-1 : 77ff148880fe548af1612568e86ac33b141429a7
  SHA-256: dc304b25f481568fb303f007c6702ec7d39010c0b7406a49d9d7566c82c0f285

How to see your checksums on Windows:

  Using 7-Zip:
    1. Right-click the ISO and select 7-zip.
    2. Choose "CRC SHA," then "*" (shows all of them) or one by one.
    3. Compare the values with the list above.

If the values do not match, you have a different dump or a modified ISO.
Find a matching dump instead. (Normally, it should have the name given
above, other versions, like the PSN one for example, will not work.) 


--------------------------------------------------------------------------
4. APPLYING THE PATCH
--------------------------------------------------------------------------

Any xdelta-compatible tool works. A few options are:

  Option A - Rom Patcher JS (in your browser):
    1. Open https://www.marcrobledo.com/RomPatcher.js/
    2. "ROM file": choose your ORIGINAL ISO.
    3. "Patch file": choose the .xdelta file from this download.
    4. Click "Apply patch." Save the resulting file when it finishes.

  Option B - An xdelta GUI patcher (e.g. Delta Patcher / xdelta UI):
    1. Select the .xdelta file as the patch.
    2. Select your ORIGINAL ISO as the source (original) file.
    3. Choose a name for the output file, for example: 
       Mirai Nikki Re-Write (English).iso
    4. Click Apply / Patch and wait until it finishes.

Patching takes from several seconds to a minute or two. If you get an
error such as "checksum mismatch," "wrong source file" or "decoding
failed," your ISO is not the right one. 


--------------------------------------------------------------------------
5. RESULT (OPTIONAL BUT WORTH CHECKING)
--------------------------------------------------------------------------

Your patched ISO should have these values:

  Size  : 604368896 bytes (about 576 MiB)
  CRC-32: 197A7DE5
  MD5   : 1171ee641a3c13a5849113064873ed30
  SHA-1 : b5993a73c7971863c7bf22771727a821563a128d
  SHA-256: e5a4bd23a43d902633123d876c1dcb317257f37e1b685e43a3ecf668d6ff2918

If the values do not match, patch again from a clean copy of the
original ISO.


--------------------------------------------------------------------------
6. PLAYING THE GAME
--------------------------------------------------------------------------

  1. Open PPSSPP and load the patched ISO (File > Load, or drag and drop).
  2. Play. No other settings are needed.

Notes:
  - Real PSP / custom firmware: the patched game uses a decrypted
    EBOOT.BIN. It runs in PPSSPP. Not yet tested on real hardware.
  - Use default settings in PPSSPP. Lazy texture caching is especially
    known to cause issues rendering the text in the game (this applies 
    to both the patch and the base game).


--------------------------------------------------------------------------
7. TROUBLESHOOTING
--------------------------------------------------------------------------

  If the patcher says the source file is wrong / checksum mismatch:
     Your ISO is not the version listed in section 3. Check your
     checksums, and make sure you are using a plain .iso (not .cso).

  If the game is still in Japanese:
     You loaded the original ISO instead of the patched one. Load the
     new file the patcher created.

  If the game does not start / shows glitches:
     Verify the patched ISO values in section 5. Update PPSSPP to the
     latest version. 


--------------------------------------------------------------------------
8. CREDITS
--------------------------------------------------------------------------

  Translation and patch by: Desi (Sunniedesi)

  Mirai Nikki is the work of Sakae Esuno / Kadokawa Shoten. The game was
  developed by Bottle Cube and published by Kadokawa Games (as credited
  in the game). All rights to the original game, its characters, story
  and assets belong to their respective owners. This patch is a
  non-commercial fan project, is not affiliated with or endorsed by
  them, and must not be sold.


--------------------------------------------------------------------------
9. DISTRIBUTION
--------------------------------------------------------------------------

  Please do not re-upload this patch elsewhere, repackage it, or
  distribute modified versions without permission. If you want to
  share it, link to the original release page.
  Do not distribute ISOs or any game data.


--------------------------------------------------------------------------
10. CHANGELOG
--------------------------------------------------------------------------

  v1.0 - 13/12/2026
    - Initial release.
