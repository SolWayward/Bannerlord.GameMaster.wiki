# gm.hero.list_appearances

**Endpoint:** `gm.hero.list_appearances`

## Syntax

```
gm.hero.list_appearances
```

## Parameters

This command takes no parameters.

## Description

Lists all saved appearance files in the BLGM appearances directory. Appearance files are JSON files created by `gm.hero.save_appearance` and can be loaded onto any hero using `gm.hero.load_appearance`.

Use this command to see which appearance presets are available before loading them onto a hero.

## Examples

### List All Appearance Files

```bash
gm.hero.list_appearances
```

**Output (files found):**
```
Saved Appearance Files:
  Found 3 file(s):

  1. my_face.json
  2. king_look.json
  3. ira_look.json
```

**Output (no files):**
```
Saved Appearance Files:
  (No saved appearance files found)
  Directory: C:\...\BLGM\Appearances\
```

## Usage Tips

**Workflow - Save then List:**
```bash
# Save Derthert's appearance first
gm.hero.save_appearance derthert my_face

# Verify it was saved
gm.hero.list_appearances

# Load it onto another hero
gm.hero.load_appearance 'Ira of the Aserai' my_face
```

**File Location:** Appearance files are stored in the BLGM data directory under an `Appearances` subfolder. The exact path is shown when no files are found.

## Related Commands

- [gm.hero.save_appearance](API-Hero-save_appearance) - Save a hero's appearance to a file
- [gm.hero.load_appearance](API-Hero-load_appearance) - Load a saved appearance onto a hero
- [gm.hero.edit_appearance](API-Hero-edit_appearance) - Open the native face generator UI
- [API-Hero-Overview](API-Hero-Overview) - All hero commands

## Notes

**No Arguments Required:** This command requires no arguments and displays the directory listing immediately.

**File Format:** Saved appearance files use the `.json` extension and store body properties, face code, hair, beard, tattoos, and body shape data.

**Campaign Required:** A campaign must be active before this command can be used.

**Last Updated:** 3/3/2026
