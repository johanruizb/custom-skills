# Batch-Scan Strategy for Large Directories

Used by Step 2 of the screaming-architecture-refactor skill. When `TARGET_PATH` has 50+ files, reading them one at a time is prohibitively slow. Use this two-pass approach instead.

## Pass 1 — Gather metadata in bulk

Use the code-runner capability to run a short script that reads the first ~60 lines + imports/exports of every file in one batch. Store results in a JSON file.

```python
import fnmatch, json, os, re, tempfile

ROOT = "/path/to/project"
TARGET = "<TARGET_PATH>"  # relative to ROOT
SKIP_DIRS = {".git", "node_modules", "__pycache__", ".venv", "venv", "dist", "build", ".next", "target"}
TEXT_EXTS = {".ts", ".tsx", ".js", ".jsx", ".mjs", ".cjs", ".py", ".rs", ".go", ".json", ".yaml", ".yml", ".md", ".css", ".html", ".sql"}
SECRET_TEMPLATES = {".env.example", ".env.sample", ".env.template", ".env.dist"}
SECRET_PATTERNS = (
    ".env", ".env.*", "*.pem", "*.key", "*.p12", "*.pfx",
    "id_rsa*", "id_ed25519*", "id_ecdsa*",
    "*credentials*.json", "*service-account*.json", "*service_account*.json",
)

def is_secret_file(name):
    lower = name.lower()
    if lower in SECRET_TEMPLATES:
        return False
    return any(fnmatch.fnmatch(lower, pat) for pat in SECRET_PATTERNS)

results = []

for root, dirs, files in os.walk(os.path.join(ROOT, TARGET)):
    dirs[:] = [d for d in dirs if d not in SKIP_DIRS]
    for f in files:
        path = os.path.join(root, f)
        rel = os.path.relpath(path, ROOT)
        if is_secret_file(f):
            # Record secret-bearing files by path only (SKILL.md Step 1); never open them.
            results.append({"file": rel, "head": "", "imports": [], "exports": [], "size": 0, "skipped_secret": True})
            continue
        if os.path.splitext(f)[1].lower() not in TEXT_EXTS:
            continue
        with open(path, encoding="utf-8", errors="replace") as fh:
            text = fh.read()
        lines = text.split("\n")
        head = "\n".join(lines[:60])
        # Starter JS/TS extractors; adapt for Python (import/from/def/class), Rust (use/pub), or Go (import/func).
        imports = re.findall(r"""(?:from|import)\s+['"]([^'"]+)['"]""", text)
        imports += re.findall(r"""(?:require|import)\s*\(\s*['"]([^'"]+)['"]\s*\)""", text)
        exports = re.findall(r"""export\s+(?:default\s+)?(?:const|function|class|let|var|type|interface|enum)\s+(\w+)""", text)
        results.append({
            "file": rel,
            "head": head,
            "imports": imports,
            "exports": exports,
            "size": len(text),
        })

fd, out_path = tempfile.mkstemp(prefix="arch-scan-", suffix=".json")
with os.fdopen(fd, "w", encoding="utf-8") as fh:
    json.dump(results, fh, ensure_ascii=False)
print(f"Scanned {len(results)} files -> {out_path}")
```

## Pass 2 — Classify from metadata

Iterate over the stored JSON (read from the printed `out_path`) and assign capability + role to each file. Only re-read a file individually when the head + exports are insufficient to classify.

```python
import json

results = json.load(open(out_path, encoding="utf-8"))
for r in results:
    head = r["head"]
    exports = r["exports"]
    imports = r["imports"]
    # Classify based on:
    # - First meaningful line (not import/comment/blank)
    # - Export names (domain-specific naming)
    # - Import patterns (what domain modules it imports from)
    # - File path (which domain folder it lives in)
    # - File name conventions
    ...
```

## When to re-read individually

Only re-read a file when:
- The head doesn't contain a meaningful line (all imports, comments, or blank)
- The exports are empty and the filename is generic (e.g. `index.jsx`, `utils.js`)
- The imports reference multiple domains and you can't tell which one is primary
- The file is a barrel that re-exports from multiple submodules

## Performance

This replaces N individual file reads with two batch calls regardless of directory size. Remove the temp JSON file after Step 6 completes.
