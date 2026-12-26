# clean-ui

Ten rules that keep an interface from looking AI-made, as a skill your AI tool follows while it builds.

![The same bike repair app before and after: a purple dashboard full of cards and badges, and a plain list with one button](images/before-after.png)

Same demo app, same data.

## Install

For Claude Code, Codex, Cursor and [other agents](https://github.com/vercel-labs/skills):

```
npx skills add fernando-gallegos/clean-ui
```

As a Claude Code plugin:

```
/plugin marketplace add fernando-gallegos/clean-ui
/plugin install clean-ui@clean-ui
```

Then ask for a screen as usual. To fix one you already have: "Clean up this screen with clean-ui."

## The rules

1. No colored left border
2. Delete text nobody needs
3. Never a modal on top of a modal
4. Literal wording
5. Critique, then delete again
6. Badges only for exceptions
7. Nothing moves while loading
8. The whole row is clickable
9. Look at real apps
10. One skeleton

The [skill](skills/clean-ui/SKILL.md) explains each one, with its exceptions.

## Want it done for you?

I clean up AI-built apps directly in your code: [see the service on Fiverr](https://www.fiverr.com/galher/redesign-your-ai-generated-app-ui-so-it-looks-professional).

## Credits

Based on ideas by [gokhan (@gkurttech)](https://x.com/gkurttech/status/2136014514784989589) and [grant (@gwevans6)](https://x.com/gwevans6/status/2135441238375489556), in my own words. [MIT license](LICENSE).
