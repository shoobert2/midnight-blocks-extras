# Midnight Blocks extras

Optional `userChrome.css` for the **Midnight Blocks** Firefox theme (dark navy, isometric block art, muted green outlines).

The theme works fine on its own. This file adds two things a theme can't do by itself:

- a recessed, darker address bar with a thinner focus ring
- a raised, slightly see-through active tab with a soft shadow and a light edge

Install the theme from addons.mozilla.org first, then add this file.

## Install

1. Open `about:config` in Firefox and accept the warning.
2. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
3. Open `about:support`.
4. Next to **Profile Folder**, click **Open Folder**.
5. In that folder, create a folder named `chrome` if there isn't one.
6. Put `userChrome.css` inside the `chrome` folder.
7. Fully close and reopen Firefox.

## Tweaks

- **Tab see-through level:** edit the two `0.65` values in the active tab rule. `1` is solid, `0.5` is half see-through.
- **Address bar glass reflection:** there's a commented-out rule near the middle of the file. Delete the comment markers around it to turn it on.

## Remove

Delete `userChrome.css` from the `chrome` folder and restart Firefox.

## Notes

- Made and tested on Firefox 161 (Nova design) on Windows 11. I haven't tested other versions or systems.
- It relies on Firefox's internal element names, so a future Firefox update could break it. The theme itself would be unaffected.
- If nothing changes after step 7, double-check that the preference in step 2 is `true` and that the file is named exactly `userChrome.css` (not `userChrome.css.txt`).

## License

Licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/), the same as the Midnight Blocks theme. You can use and modify it, just credit the original.
