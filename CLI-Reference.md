# CLI reference

```
honu-blueprint <blueprint.yaml> -t <target> [-t <target> ...] -o <output folder> [options]
honu-blueprint <blueprint.yaml> --check
honu-blueprint --list
```

| Option | Meaning |
|---|---|
| `-t`, `--target <target>` | Built-in target (`xpo`, `ef`, `litedb`, `dto`, `mermaid`) or a path to a template folder. Repeatable. |
| `-o`, `--out <folder>` | Output folder. With several targets, each gets its own subfolder named after the target. |
| `--templates <folder>` | Folder containing the targets (default: `templates` next to the tool). |
| `--focus <Entity>` | Keep only the part of the model around this entity; meant for diagrams. |
| `--depth <n>` | How many hops `--focus` keeps (default 1); a relation and a base/derived link are one hop each. |
| `--check` | Validate the model only. |
| `--list` | List available targets. |
| `-h`, `--help` | Show help. |

## Behaviour

- Files are written only when their content changes, so incremental builds are not triggered
  needlessly.
- `*.g.*` files in the output folder that the current run did not produce are deleted.
- Exit codes: `0` success, `1` model, template or target error, `2` unknown argument or missing
  model, target or output folder.

## Examples

```powershell
# EF Core code into the data project
honu-blueprint shop.blueprint.yaml -t ef -o src/MyApp.Data/Generated

# XPO and LiteDB at once: out/xpo and out/litedb
honu-blueprint shop.blueprint.yaml -t xpo -t litedb -o out

# Diagram of everything within two hops of Order
honu-blueprint shop.blueprint.yaml -t mermaid -o docs --focus Order --depth 2

# Custom target
honu-blueprint shop.blueprint.yaml -t ./my-templates/dapper -o src/MyApp.Data/Generated
```
