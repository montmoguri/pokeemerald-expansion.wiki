[Branch link](https://github.com/montmoguri/pokeemerald-expansion/tree/swsh_party_menu)

![swsh_party_screen_demo_1](https://github.com/user-attachments/assets/b00a3f8f-47d3-4938-bf5b-69ad5259455b)
![swsh_party_screen_demo_2](https://github.com/user-attachments/assets/0b3e6304-6900-4a67-bea9-85ed17345a22)
![swsh_party_screen_demo_3](https://github.com/user-attachments/assets/1066a6ed-31d2-4aaa-82a4-41c14fc9bb5e)

This is a demake of the party menu from Pokemon Sword and Shield.

## Pull instructions

With a clean working directory, run the following commands:

```bash
git remote add montblanc https://github.com/montmoguri/pokeemerald-expansion.git
git pull montblanc swsh_party_menu
```

Then sort out any merge conflicts and commit the merge.

## Notes
- Supported only for the expansion `master` branch (not upcoming)
- Up-to-date to Expansion 1.15.0
- **If you are currently using `swsh_summary_screen` branch, it is recommended that you update to current `swsh_summary_screen` before pulling this.** I have simplified a lot of summary screen call sites compared to earlier releases. If you do not want to update, then reference all the `_SwSh` call sites in `src/party_menu.c` and copy them into `src/swsh_party_menu.c`

## Credits
- RavePossum (animated mon sprite code from BW summary screen)
- Kasen (item multi-use for medicine, exp/rare candies, EV items/berries)
- hedara (idea of ~~sprite~~ text printing on transparent window and sprite 1 priority below)
- Archie (comfy_anim spam)
- Doodle (idea to animate item switching)
---

Reach out to me on TAH Discord **@montblanc09** if you find any bugs. (Sorry I tend to ignore DMs unless I know you)