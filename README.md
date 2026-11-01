![Downloads](https://img.shields.io/badge/dynamic/json?logo=obsidian&color=%23483699&label=downloads&query=%24%5B%22attachment-placement%22%5D.downloads&url=https%3A%2F%2Fraw.githubusercontent.com%2Fobsidianmd%2Fobsidian-releases%2Fmaster%2Fcommunity-plugin-stats.json)

> This project is completed and likely will not receive any new features, only maintenance updates.

## Overview
An Obsidian plugin that makes attachment placement more flexible and context-aware.

Instead of forcing all new attachments into a single hardcoded folder, it lets you define where they should go based on the file or folder you're currently working in. It's likely most useful for people who paste in a lot of images and want them better organized.

**Setup:** Install the plugin from **Settings › Community plugins** in Obsidian, or from the [Plugin Page](https://community.obsidian.md/plugins/attachment-placement).

**Links:**
- [Plugin Page](https://community.obsidian.md/plugins/attachment-placement)
- [Help Page](https://www.hunter-baker.com/pages/other/obsidian-attachment-placement-help.html)

> View more about the project on its [showcase page](https://www.hunter-baker.com/pages/projects/obsidian-attachment-plugin.html).

## Usage
To get started, open the plugin settings and define some placement rules. Rules can target individual `.md` files for per-note precision, or entire folders for broader coverage. Once rules are set, the plugin handles new attachments as they're created.

When a new attachment is created:
1. The plugin checks if the active file itself has a placement rule.
2. If not, it checks the file's parent folder.
3. If not, it checks the parent folder's parent, and so on.
4. The attachment is placed according to the first matching rule found.

If no rule is found, the plugin uses the fallback location defined in settings.

### Example
Given the following structure:

```
/
├── attachments/
│   ├── school/
│   ├── journal/
│   └── videogames/
├── journal/
├── league-of-legends/
├── dragon-age-origins/
└── school/
    └── math/
        ├── factoring.md
        └── addition.md
```

If we are working within `addition.md`, we first check if there is a rule for `addition.md` itself. If not, we check its parent folder (`math/`), then `school/`, continuing upward until a rule is found or the root is reached.

These are what the placement rules for that structure might look like:

<img src="https://github.com/user-attachments/assets/79d44fbe-d42d-433e-81c5-577afa1c3e86" alt="Example placement rules in the plugin settings">

For another example, check out the [Help Page](https://www.hunter-baker.com/pages/other/obsidian-attachment-placement-help.html).

## Support
If you found this project helpful or enjoyable, and want to support future work, you can buy me a coffee on Ko-fi
<br><br>
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S71TM9XT)
