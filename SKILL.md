---
name: preview-shared-chrome-check
description: Keep shared header/footer chrome consistent across a preview page set with one canonical spec and snippet.
---

# Check shared chrome across preview pages

## Keep one canonical chrome spec

- Write the settled chrome down before you build or edit any preview page.

- Record navigation labels in order, the account entry, the logo form, the brand colour hex, the footer columns, the legal line, the mobile menu behaviour and the login wording.

- Treat that spec as the only source for chrome in the preview set.

- Update the spec first when the user settles a chrome change, then apply the change to every page in the set.

- Never invent a navigation label, a logo variant or a colour variant when the spec is silent, and ask the user instead.

## Build every page from the same snippet

- Copy the header and footer for each new preview page from one canonical snippet, and do not retype them from memory.

- Keep the brand colour in one place in the snippet, and use that value on every page.

- Keep the mobile menu in the snippet, so a page built for a small screen gets the same menu as the home page.

- Keep the footer columns and the legal line in the snippet, and do not rebuild them per page.

## Audit every page before delivery

- Read the header and footer of every page in the set and compare each one with the spec before you report the work done.

- Check navigation labels and order, the account entry, the logo, the brand colour, the footer columns, the legal line, the mobile menu and the login wording on each page.

- Check each page at desktop width and at 760 pixels or narrower, and confirm the mobile menu opens on every page.

- Fix drift on every affected page before you report the work done, and do not report a fix after changing only one page.

- Run the full audit again when the user asks whether other pages have the same problem, and report the pages you checked and what you found.

## Present the result

- Tell the user which pages you checked and that the chrome matches the spec on each one.

- Name any page that stays intentionally different and say why it differs.

- Say which pages still need the formal code step, where one shared Header will replace the copied snippet.


## Alternatives for better results

- Move a signed-off preview set into formal code with one shared Header as soon as the user approves it, so later edits cannot drift again.

- Keep the preview set small while chrome is still unsettled, and add pages only after the spec is stable.

- Ask the user to open the page and confirm the look when the live browser cannot reach it.

- Split a round that touches two regions into two rounds so each one can be checked on its own.
