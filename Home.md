# Montblanc's Pokeemerald Expansion Feature Branch(es)

This is a feature branch repo for **RHH's pokeemerald-expansion** based on **pret's pokeemerald decomp**. The current version was built on 1.13.0, so I would recommend updating before pulling.

I stand on the shoulder of giants, so please credit all creators listed.

---

## Pull instructions

With a clean working directory, run the following commands:

```bash
git remote add montblanc https://github.com/montmoguri/pokeemerald-expansion.git
git pull montblanc <branch-name>
```

Then sort out any merge conflicts and commit the merge.

---

## swsh_summary_screen
[Branch link](https://github.com/montmoguri/pokeemerald-expansion/tree/swsh_summary_screen)

![swsh_summary_screen_demo_1](https://github.com/user-attachments/assets/8ce7a0c8-90bc-4d58-a233-f4a4594c2c3c)
![swsh_summary_screen_demo_2](https://github.com/user-attachments/assets/d27495e8-df34-401d-8a16-803cc571c781)
![swsh_summary_screen_demo_3](https://github.com/user-attachments/assets/7246feaa-45d5-47be-ae3c-250a7fac5718)



This is a demake of the summary screen from Pokemon Sword and Shield. It is based heavily on RavePossum's [BW Summary Screen for Expansion](https://github.com/ravepossum/pokeemerald-expansion/tree/bw_summary_screen_expansion). (Yeesh, even this whole wiki page markdown is heavily borrowed from Rave's.)

It features configs in `include/swsh_summary_screen.h` for things like:
- Nature colors
- Show/hide: IV/EVs, PSS icons, Friendship level, Gigantamax, Tera type
- Use SV type icon palettes instead of SwSh
- Scrolling animated background

**NOTES**
> - This completely replaces the summary screen file, so you won’t receive upstream updates from pokeemerald-expansion for this screen. Supported only for the expansion master branch (not upcoming).
> - NOT SUPPORTED: Contest-related stuff. There is no contest-effects page. Sorry, I'm too lazy.
> - NOT SUPPORTED: Trainer memo (e.g., met/traded/hatched location and level, etc.). Only nature is kept.

**KNOWN ISSUE(S)**
> - ⚠️ If you have the move Dragon Cheer in the first slot and press A to view its details on the Battle Moves page, the game will crash/reset. At the moment I'm not sure what's causing it. 🤷
> - Most item descriptions on current expansion **should** fit in the Held Item print area; but there are cases, like `Leek` for example, that will not fit. Either change to FONT_SMALL or edit item descriptions in `src/data/items.h`.

There are some planned future work if I get around to it, but no deadline.

### Additional font setup (recommended)

The UI works with the default font sheets in current expansion. However, I did include 'FRLG' inspired font sheets that specifically reduces the height of numbers and some punctuations to align with text height. (I think mine looks better anyways...)

Make these changes in `graphics_file_rules.mk`. You might need to `make clean` and build again, sometimes it doesn't pick up changes to this file.

```diff
- $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_short.png
+ $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_frlg_nums.png
```


```diff
- $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_short_narrow.png
+ $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_frlg_nums_narrow.png
```


```diff
- $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_short_narrower.png
+ $(FONTGFXDIR)/short.latfont: $(FONTGFXDIR)/latin_frlg_nums_narrower.png
```

### Credits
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