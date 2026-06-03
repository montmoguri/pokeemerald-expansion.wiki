[Branch link](https://github.com/montmoguri/pokeemerald-expansion/tree/swsh_summary_screen)

![swsh_summary_screen_demo_1](https://github.com/user-attachments/assets/8ce7a0c8-90bc-4d58-a233-f4a4594c2c3c)
![swsh_summary_screen_demo_2](https://github.com/user-attachments/assets/d27495e8-df34-401d-8a16-803cc571c781)
![swsh_summary_screen_demo_3](https://github.com/user-attachments/assets/7246feaa-45d5-47be-ae3c-250a7fac5718)

This is a demake of the summary screen from Pokemon Sword and Shield. It is based heavily on RavePossum's [BW Summary Screen for Expansion](https://github.com/ravepossum/pokeemerald-expansion/tree/bw_summary_screen_expansion). (Yeesh, even this whole wiki page markdown is heavily borrowed from Rave's.)

# Pull instructions

With a clean working directory, run the following commands:

```bash
git remote add montblanc https://github.com/montmoguri/pokeemerald-expansion.git
git pull montblanc swsh_summary_screen
```

Then sort out any merge conflicts and commit the merge.

# Features
(Most are configurable in `include/swsh_summary_screen.h`)
- Nature colors (indicator for mint nature)
- Show/hide: IV/EVs, PSS icons, Friendship level, Gigantamax, Tera type
- SwSh type icons (w/ option to use SV type palette)
- Egg step-counter until hatch
- Characteristic on memo page
- Scrolling animated background

# Notes
- Supported only for the expansion master branch (not upcoming).
  - 2026-03-08: Updated to expansion 1.15.0

## Usage notes if using with `swsh_party_menu`

- As of 2026-05-29, the 2 branches should be able to merge together cleanly without issues.

**KNOWN ISSUE(S)**
> - Most item descriptions on current expansion **should** fit in the Held Item print area. If not, edit item descriptions in `src/data/items.h`.

There are some planned future work if I get around to it, but no deadline.

## Additional font setup (recommended)

The UI works with the default font sheets in current expansion. However, I did include 'FRLG' inspired font sheets that specifically reduces the height of numbers and some punctuations to align with text height. (I think mine looks slightly better anyways...)

### Post-1.15.2

Changes in `fonts.c`

```diff
-ALIGNED(4) const u16 gFontShortLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_short.png", ".latfont");
+ALIGNED(4) const u16 gFontShortLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_frlg_nums.png", ".latfont");

-ALIGNED(4) const u16 gFontShortNarrowLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_short_narrow.png", ".latfont");
+ALIGNED(4) const u16 gFontShortNarrowLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_frlg_nums_narrow.png", ".latfont");

-ALIGNED(4) const u16 gFontShortNarrowerLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_short_narrower.png", ".latfont");
+ALIGNED(4) const u16 gFontShortNarrowerLatinGlyphs[] = INCGFX_U16("graphics/fonts/latin_frlg_nums_narrower.png", ".latfont");
```

### Pre-1.15.2

Make these changes in `graphics_file_rules.mk`. You might need to `make clean` and build again, sometimes it doesn't pick up changes to this file.

```diff
- $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_short.png
+ $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_frlg_nums.png

- $(FONTGFXDIR)/short_narrow.latfont: $(FONTGFXDIR)/latin_short_narrow.png
+ $(FONTGFXDIR)/short_narrow.latfont: $(FONTGFXDIR)/latin_frlg_nums_narrow.png

- $(FONTGFXDIR)/short_narrower.latfont: $(FONTGFXDIR)/latin_short_narrower.png
+ $(FONTGFXDIR)/short_narrower.latfont: $(FONTGFXDIR)/latin_frlg_nums_narrower.png
```

## Credits
- RavePossum (BW summary screen)
- Vexx (auto-format code)
- Buffelsaft (IV/EV code)
- Dizzyegg (nature color code)
- Zeturic (wrapping summary screen)
- Greenphx9 (pokefirered reference)
- Skeli (heart indicator graphic, based on Unbound)
- Zatsu (Tera type icons)

---

Reach out to me on TAH Discord **@montblanc09** if you find any bugs. (Sorry I tend to ignore DMs unless I know you)