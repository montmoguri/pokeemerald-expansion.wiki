[Branch link](https://github.com/montmoguri/pokeemerald-expansion/tree/swsh_bag_menu)

![swsh_bag_menu_demo_1](https://github.com/user-attachments/assets/520fe040-1f6d-4621-a66a-264627621c0c)
![swsh_bag_menu_demo_2](https://github.com/user-attachments/assets/a155716f-4c09-4e88-b993-864d44918ea1)
![swsh_bag_menu_demo_3](https://github.com/user-attachments/assets/824016b8-452c-4bc3-984d-fe6acf43c466)

This is a demake of the bag menu from Pokemon Sword and Shield.

# Pull instructions

With a clean working directory, run the following commands:

```bash
git remote add montblanc https://github.com/montmoguri/pokeemerald-expansion.git
git pull montblanc swsh_bag_menu
```

Then sort out any merge conflicts and commit the merge.

# Features

(Configurable in `include/config/swsh_item_menu.h`)
- Contest info for TM/HM pocket
- Berry stats and tag description
- Use/give item to Pokemon directly in bag (skip party menu)
- Use item directly in bag during battle (skip party menu)

# Notes
- Supported only for the expansion `master` branch (not upcoming)
- Up-to-date to Expansion 1.16.2

## Usage notes if using with `swsh_party_menu`

Make sure you pull at least up to [`9c2b81b`](https://github.com/rh-hideout/pokeemerald-expansion/commit/9c2b81bd46aeb81a182a1d3a302e2f1f6883a030) on the party menu branch.

# Credits
- ShantyTown (coding comfy_anim) and Archie (spreading the gospel of comfy_anim)
- Kasen (item multi use code, borrowed from party menu)
- Zatsu (visual feedback) and PCG (playtesting)

---

Reach out to me on TAH Discord **@montblanc09** if you find any bugs. (Sorry I tend to ignore DMs unless I know you)