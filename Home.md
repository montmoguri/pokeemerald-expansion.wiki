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

https://github.com/user-attachments/assets/002d51a0-9140-4914-a9e6-f170799868e8

https://github.com/user-attachments/assets/10366c47-c9c2-4c6c-99c5-25bb869729a6

[swsh_summary_screen_demo_3.webm](https://github.com/user-attachments/assets/c118761f-c0ae-40ff-97a6-672c2b1f25ca)

This is a demake of the summary screen from Pokemon Sword and Shield. It is based heavily on RavePossum's [BW Summary Screen for Expansion](https://github.com/ravepossum/pokeemerald-expansion/tree/bw_summary_screen_expansion).

It features configs in `include/swsh_summary_screen.h` for things like:
- Nature colors
- PSS icons
- Showing IV/EVs
- Friendship level icon
- Scrolling animated background
- Show Gigantamax, Tera type
- Use SV type icon palettes instead of SwSh

**THINGS NOT SUPPORTED**
- Contest-related stuff. There is no contest-effects page. Sorry, I'm too lazy.
- Trainer memo (e.g., met/traded/hatched location and level, etc.). Only nature is kept.

> Note: This completely replaces the summary screen file, so you won’t receive upstream updates from pokeemerald-expansion for this screen.  
> Supported only for the expansion master branch (not upcoming).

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