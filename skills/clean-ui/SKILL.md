---
name: clean-ui
description: Ten rules that keep an interface from looking AI-made. Use it ALWAYS before creating or changing any interface a person will see, even if nobody mentions design - web pages, desktop or phone apps, forms, lists, tables, dashboards, modals, loading states, HTML artifacts, designed emails, and the wording of buttons and titles. Not for code without an interface.
---

# Clean UI

Apply these while you build, not as a final touch-up. They work with any technology. What overrides them, in this order: what the user asks for, then the project's design system and its components.

1. **No colored left border.** A strip of color beside every card or row says nothing. Separate with space or a thin line. It's fine only when the color carries information (a calendar per person, a quote, a diff).
2. **Delete text nobody needs.** A field gets a label and nothing else: no subtitle repeating the title, no note explaining what the button will do. Test: if people can carry on just as well without it, remove it. Useful but secondary goes in a tooltip. Errors, costs and anything that can't be undone stay.
3. **Never a modal on top of a modal.** Solve what's missing right there: search and pick inside the field, expand the section, or move to a page. Undo beats "Are you sure?". If you do need a confirmation, it replaces the modal's content.
4. **Literal wording.** The title names what's there ("Files", not "Your files, finally free") and the button names what it does ("Upload files", not "Let's go!" or "Submit"). No slogans, no internal jargon, and one word for each thing across the whole app.
5. **Critique, then delete again.** With the screen done, ask of every part: who decides something with this? Greetings, number cards, filters for four rows and dates nobody checks go away. Repeat until removing one more thing would get in the way.
6. **Badges only for exceptions.** If every row has a label, none stands out. Mark "Overdue"; don't mark "On time". Normal doesn't need announcing.
7. **Nothing moves while loading.** Reserve the space for images, ads, errors and data (`width`/`height`, `aspect-ratio`, `min-height`). Selecting or hovering never changes font weight or size.
8. **The whole row is clickable.** Not a tiny "View" at the end. The entire row is a real link (keyboard and middle click included), with an arrow that shows before you hover. If there's another action inside, it sits apart and doesn't open the row.
9. **Look at real apps.** Before inventing, recall or look up how three good products solve that same screen, and copy the structure they share, not the look. Example: at checkout, the total sits right next to the button.
10. **One skeleton.** With the exact shape of what's coming (same number of rows, same heights) and only once: no chain of skeletons, no "No messages" flashing before the data. Show "empty" only once you know it's empty.

## Before you deliver

Look at the real screen (screenshot or browser), also narrow and while loading. Go through the ten and fix what fails. Don't explain the rules to the user or list them: deliver the result. Say which real data you removed, if any, so the user can ask for it back.

---
Based on ideas by [gokhan (@gkurttech)](https://x.com/gkurttech/status/2136014514784989589) and [grant (@gwevans6)](https://x.com/gwevans6/status/2135441238375489556), in my own words.
