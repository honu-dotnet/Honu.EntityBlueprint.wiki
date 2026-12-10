# Honu.EntityBlueprint wiki

Honu.EntityBlueprint generates persistence code from one target-neutral domain model. You write
the model as a **blueprint**, a compact YAML file. The `honu-blueprint` command renders it through
per-target Scriban templates into DevExpress XPO, Entity Framework Core and LiteDB code and into
Mermaid ER diagrams.

```
shop.blueprint.yaml ──honu-blueprint──┬─ xpo      → XPCustomObject classes, [Association], [Aggregated]
                                      ├─ ef       → POCOs + IEntityTypeConfiguration + DbContext
                                      ├─ litedb   → POCOs, owned entities embedded, references via [BsonRef]
                                      ├─ dto      → plain DTOs with INotifyPropertyChanged (OData or REST client)
                                      └─ mermaid  → ER diagram (whole model or a focused slice)
```

## Names

| Name | What it is |
|---|---|
| **Honu.EntityBlueprint** | The project, and the library that loads and validates blueprints. |
| **Honu.EntityBlueprint.Tool** | The NuGet package you install. |
| **`honu-blueprint`** | The command that package installs. |
| **blueprint** | Your domain model: one YAML file, by convention `*.blueprint.yaml`. |

Versions up to 0.1.0 installed the command as `honu-ear` and called the format "EAR notation";
only the names changed.

## Pages

- [Getting started](Getting-Started): install the tool, write a first blueprint, generate code.
- [Blueprint format](Blueprint-Format): the complete reference of the YAML format, including
  [mixins](Blueprint-Format#mixins) and [inheritance](Blueprint-Format#inheritance).
- [Targets](Targets): what each target generates and where your own code goes.
- [Writing templates](Writing-Templates): change the generation rules or add a target.
- [CLI reference](CLI-Reference): every `honu-blueprint` option.

## Design principles

- **The blueprint is the single source of truth.** Generated code and diagrams are views of it.
- **Generation is deterministic.** The same blueprint always produces the same files, so diffs
  stay reviewable. Use an AI assistant to edit the blueprint if you like; the generator never
  guesses.
- **Hand-written code is never overwritten.** Everything is generated as `partial` classes in
  `*.g.cs` files; your code lives in the other half of the class.
- **Rules live in templates, not in the generator.** Changing how a relation maps to EF Core is
  a template edit, not a recompile.

## Projects

| Project | Purpose |
|---|---|
| `Honu.EntityBlueprint` | Library: loads and validates blueprints into a resolved, target-neutral object model. |
| `Honu.EntityBlueprint.Tool` | .NET tool `honu-blueprint`: renders templates, ships the built-in targets. |
| `samples/Shop.*` | Smoke tests that run the generated code against SQLite (XPO, EF Core) and LiteDB, and check the DTOs (change notification, JSON). |
