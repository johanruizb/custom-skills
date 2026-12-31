# Import-Rewrite Algorithm

Used by Step 8 and Step 9 of the screaming-architecture-refactor skill. This is the exact algorithm for computing new import paths after a file move, preserving the original import's extension pattern. Aliases resolve through the `ALIAS_MAP` input.

## Core Rule

**The new import path must match the original import's extension pattern, not the destination file's actual extension.**

| Original import | Destination file | Correct new import | Wrong new import |
|---|---|---|---|
| `./components/AppBar` | `shell/appbar/index.jsx` | `./components/shell/appbar` | `./components/shell/appbar/index.jsx` |
| `./components/AppBar.jsx` | `shell/appbar/index.jsx` | `./components/shell/appbar/index.jsx` | `./components/shell/appbar` |
| `<alias>/TextField/X` | `<alias-base>/forms/fields/X.jsx` | `<alias>/forms/fields/X` | `<alias>/forms/fields/X.jsx` |
| `<alias>/TextField/X.jsx` | `<alias-base>/forms/fields/X.jsx` | `<alias>/forms/fields/X.jsx` | `<alias>/forms/fields/X` |

`<alias>` and `<alias-base>` come from the `ALIAS_MAP` input.

## Algorithm (pseudocode)

```
FILE_EXTS = {".js", ".jsx", ".ts", ".tsx", ".mjs", ".cjs", ".json", ".css", ".scss", ".svg", ".png"}

function compute_new_import(original_import, importer_path, new_dest):
    # Match real file extensions only; dotted module names like "./user.service" have no extension.
    orig_has_ext = os.path.splitext(original_import)[1].lower() in FILE_EXTS

    for alias, base_dir in ALIAS_MAP:
        norm_alias = alias.rstrip("/") + "/"
        norm_base = base_dir.rstrip("/") + "/"
        if (original_import == alias.rstrip("/") or original_import.startswith(norm_alias)) and new_dest.startswith(norm_base):
            new_rel = new_dest[len(norm_base):]
            if not orig_has_ext:
                if basename(new_dest).startswith("index."):
                    new_rel = dirname(new_rel)
                else:
                    new_rel = splitext(new_rel)[0]
            return alias.rstrip("/") if new_rel == "" else norm_alias + new_rel

    # Relative import (or destination moved outside every alias base_dir)
    imp_dir = dirname(importer_path)
    new_rel = relpath(new_dest, imp_dir)
    if not orig_has_ext:
        if basename(new_dest).startswith("index."):
            new_rel = dirname(new_rel)
        else:
            new_rel = splitext(new_rel)[0]
    if new_rel == "":
        return "."
    return new_rel if new_rel.startswith(".") else "./" + new_rel
```

## Barrel Resolution

When an import resolves to a barrel file (e.g. `./components/AppBar` → `AppBar/index.jsx`), the new import should point to the **directory**, not the index file:

- `./components/AppBar` → `./components/shell/appbar` (not `./components/shell/appbar/index`)
- `<alias>/AppBar` → `<alias>/shell/appbar` (not `<alias>/shell/appbar/index`)

This matches how JavaScript/TypeScript module resolution works: `import from "./dir"` resolves to `./dir/index.js` automatically.

## Extension Detection

The original import's extension is determined by the string itself, not by the resolved file:

- `"./foo"` → no extension (orig_has_ext = false)
- `"./foo.jsx"` → has extension (orig_has_ext = true)
- `"./foo.js"` → has extension (orig_has_ext = true)

The destination file's actual extension is irrelevant for the output — only the original import's pattern matters.

## Deduplication

When scanning a file for imports to rewrite, use a `seen` set of `(old_import, new_import)` tuples to avoid duplicate rewrites of the same import string within the same file. This prevents a targeted edit from matching the same string twice and producing a double-replacement.
