# 010 Templates

Binary templates (`.bt`) for [010 Editor](https://www.sweetscape.com/010editor/).

## Installing

Point 010 Editor at this repo so templates load without copying them around:

**Templates &rarr; Template Repository &rarr; Options** or add this repo's
directory under **Options &rarr; Directories &rarr; Template Directories**.

To run a template ad hoc: open the binary, then **Templates &rarr; Open Template**
and pick the `.bt`.

## Conventions

- One format per file, named after the format: `png.bt`, `elf.bt`.
- Proper header comment as you get with a new template in 010 Editor.
- Set `FileMask` / `ID Bytes` in the template header so 010 can auto-select it:

      //--------------------------------------
      //--- 010 Editor Binary Template
      //
      //      File: png.bt
      //   Purpose: Parse PNG images.
      //  Category: Image
      // File Mask: *.png
      //  ID Bytes: 89 50 4E 47 0D 0A 1A 0A
      //--------------------------------------

- Prefer `BigEndian()` / `LittleEndian()` explicitly rather than inheriting
  whatever the last template left set.
- Shared includes are the exception: no `File Mask` or `ID Bytes`, so 010 never
  auto-selects them for a binary. `common.bt` holds types reused across formats
  (strings, vectors, matrices) and is pulled in with `#include "common.bt"`.
