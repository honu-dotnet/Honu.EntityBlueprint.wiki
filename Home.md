# Honu.EntityBlueprint wiki

Honu.EntityBlueprint generates persistence code from one target-neutral domain model. You write
the model in **EAR notation**, a compact YAML format. The `honu-ear` tool renders it through
per-target Scriban templates into DevExpress XPO, Entity Framework Core and LiteDB code and into
Mermaid ER diagrams.

```
shop.model.yaml ──honu-ear──┬─ xpo      → XPCustomObject classes, [Association], [Aggregated]
                            ├─ ef       → POCOs + IEntityTypeConfiguration + DbContext
                            ├─ litedb   → POCOs, owned entities embedded, references via [BsonRef]
                            └─ mermaid  → ER diagram (whole model or a focused slice)
```

## Pages

- [Getting started](Getting-Started): install the tool, write a first model, generate code.
- [Model format](Model-Format): the complete EAR notation reference, including
  [mixins](Model-Format#mixins) and [inheritance](Model-Format#inheritance).
- [Targets](Targets): what each target generates and where your own code goes.
- [Writing templates](Writing-Templates): change the generation rules or add a target.
- [CLI reference](CLI-Reference): every `honu-ear` option.

## Design principles

- **The model is the single source of truth.** Generated code and diagrams are views of it.
- **Generation is deterministic.** The same model always produces the same files, so diffs stay
  reviewable. Use an AI assistant to edit the model if you like; the generator never guesses.
- **Hand-written code is never overwritten.** Everything is generated as `partial` classes in
  `*.g.cs` files; your code lives in the other half of the class.
- **Rules live in templates, not in the generator.** Changing how a relation maps to EF Core is
  a template edit, not a recompile.

## Projects

| Project | Purpose |
|---|---|
| `Honu.EntityBlueprint` | Library: loads and validates EAR models into a resolved, target-neutral object model. |
| `Honu.EntityBlueprint.Tool` | .NET tool `honu-ear`: renders templates, ships the built-in targets. |
| `samples/Shop.*` | Smoke tests that run the generated code against SQLite (XPO, EF Core) and LiteDB. |
