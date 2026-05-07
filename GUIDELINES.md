# Amphetamine Localization Guidelines

These guidelines consolidate all translation rules from the repository (README and Localizable.strings headers). Follow them for every language file.

## Workflow
- Before starting: Submit a ticket at <https://iffy.freshdesk.com/support/tickets/new> with the target language and wait for confirmation to avoid duplicate work.
- Use the English source files from /English as the baseline. Translate only the text values, never the keys.
- Deliver the finished files via the same support portal.

## Editing Rules
- Translate only the right side of each entry: "key" = "value"; Keep keys unchanged.
- Preserve quotation marks and trailing semicolons on every line.
- Keep file encoding ASCII/UTF-8 and avoid adding extra whitespace.
- Maintain the original order and spacing of entries.

## Placeholders and Line Breaks
- Never remove or alter placeholders: `%@`, `%li`, `%li%%`, `%.f`, etc. Move them only if grammar requires it.
- Keep `\n` and `\n\n` intact for line and paragraph breaks; do not add spaces around them.
- Examples:
  - "Power adapter %@" → keep placeholder; in Spanish: "Adaptador de corriente %@".
  - "text\nnext" should remain without spaces around `\n`.

## Proper Nouns and Branded Terms
- Do not translate: Amphetamine, Triggers, Drive Alive, Power Protect, and the word "Quick" in "Quick Preferences/Settings" (translate "Preferences/Settings" using macOS's standard localization).
- Preserve capitalization for branded features.
- Ensure technical terminology matches Amphetamine features.

## Tone and Content
- Sarcasm/cheekiness: remove if it does not fit the target language; replace with a clear, neutral message.
- Idioms: translate the meaning or substitute a local equivalent; avoid literal translations that read oddly.
- Conciseness: UI space is limited—prefer shorter, clear phrasing.

## Verification Checklist
- Keys unchanged; values translated.
- Placeholders and `\n` preserved and positioned correctly.
- Quotes and semicolons present on every line.
- Proper nouns capitalized; branded terms untranslated.
- Text concise and idioms adapted.

## Support
- For questions or issues, open a ticket at <https://iffy.freshdesk.com/support/tickets/new>.
