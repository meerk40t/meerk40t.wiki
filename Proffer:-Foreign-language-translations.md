# MeerK40t Translation Management: `translate.py` Script

MeerK40t uses GNU gettext for internationalization, enabling support for multiple languages via .po and .mo files in the locale directory. The translation workflow is automated by a set of helper scripts in the project root.

## Marking Strings for Translation
All user-facing strings in MeerK40t are wrapped with the _() function, which marks them for extraction and translation:
```
channel(_("Error message"))  # Marked for translation
```

## Locale Directory Structure
```
locale/
  messages.po
  <lang_code>/
    LC_MESSAGES/
      meerk40t.po
      meerk40t.mo
```

Translations are organized as follows:

- messages.po: The main English template.
- <lang_code>: Language code (e.g., de, fr, zh).
- .po: Editable translation file.
- .mo: Compiled binary file for runtime use.


## Translation Helper Scripts
MeerK40t provides several scripts to manage translations:

### translate_check.py
aaa


### translate.py
Purpose: Main entry point for translation management.
- **Validation of .po files**
  - Checks for mismatched curly braces (important for variable substitution)
  - Detects smart quotes (invalid characters)
  - Verifies consistency of curly-bracketed variables between `msgid` and `msgstr`
  - Reports empty `msgid`/`msgstr` pairs

- **Compilation**
  - Compiles valid `.po` files into `.mo` files for runtime use
  - Skips files with errors

- **Delta Integration**
  - Merges `delta_xx.po` files into main `.po` files for each locale
  - Avoids duplicates and only updates if `msgstr` is empty
  - Removes delta files after integration

- **Locale Selection**
  - Allows processing specific locales or all at once

- **Force Recompilation**
  - Optionally recompiles all `.mo` files regardless of timestamps

---

**Usage**
Run the script from the project root:
```
python translate.py [--force] [--integrate] [locales...]
```
eg ``python translate.py``

## Workflow
- Whenever new translatable strings appear, I do run ``python translate_check.py all`
- This creates a couple of new ``delta_xx.po`` files with the new strings
- If i am not familiar with the language (and that is true for most of them) i open one after the another and do ask github copilot (in agent mode) to deal with them: **this is a file with msgid/msgstr pairs in gnu gettext format. Please translate all untranslated entries into Xxxxx. Please use the appropriate terminology for a laser engraving software. Leave all strings in curly brackets as is.** 
- I then run ``python translate.py --integrate`` to integrate the content of the delta_xx.po files to the corresponding locale meerk40t.po file and to create the translated meerk40t.mo file
- These updated meerk40t.po / meerk40t.mo pair can then be provide via a pull request for upstream integration