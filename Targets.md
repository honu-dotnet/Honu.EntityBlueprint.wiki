# Targets

Each built-in target is a folder under `src/Honu.EntityBlueprint.Tool/templates/`. All C# targets
generate one `<Entity>.g.cs` per entity plus `Enums.g.cs`.

## How model concepts map

| Model | XPO | EF Core | LiteDB |
|---|---|---|---|
| key `Id` | `[Key(AutoGenerate = true)]` | `HasKey` | `[BsonId]` (owned entities have none) |
| 1:N | `[Association]` + `XPCollection` | navigation + FK, `Restrict` / `SetNull` | `[BsonRef]` on the N side; the collection is not stored |
| 1:N `owned` | `[Association, Aggregated]` | `Cascade` | `List<T>` embedded in the document |
| 1:1 | two references kept in sync by the setters | `HasOne().WithOne()` + FK | `[BsonRef]` on the right side |
| 1:1 `owned` | `[Aggregated]` | `Cascade` | embedded object |
| M:N | `[Association]` on both collections | skip navigations (join table) | `[BsonRef] List<T>` on the left side |
| `unique` / `index` | `[Indexed]` | `HasIndex` | `EnsureIndexes()` |
| `string(n)` | `[Size(n)]` | `HasMaxLength` | – |
| `decimal(p,s)` | `[DbType("decimal(p,s)")]` | `HasPrecision` | – |
| required | `[Nullable(false)]` (not on references) | `IsRequired` | non-nullable type |

## XPO

- Classes derive from `XPCustomObject` (option `baseClass`) with a `Session` constructor.
- Properties use the `SetPropertyValue(nameof(X), ref fX, value)` pattern.
- **Limitation:** XPO does not allow `[Nullable(false)]` on references to persistent objects.
  Required references get a doc comment saying so; validate them in code.
- Your code: a second `partial class`.

Options: `namespace`, `baseClass` (default `XPCustomObject`).

## EF Core

- POCO entities with explicit foreign key properties (`CustomerId`, nullable for `0..1`) and
  nullable reference types enabled.
- One `IEntityTypeConfiguration<T>` per entity; relations are configured on the side holding the
  foreign key, many-to-many on the left side.
- Delete behaviour: `owned` → `Cascade`, required → `Restrict`, optional → `SetNull`; override per
  relation with `ef: { onDelete: … }`.
- A `DbContext` with a `DbSet` per entity that applies all configurations.

Your code:

```csharp
public partial class Order { /* members */ }

public partial class OrderConfiguration
{
    partial void ConfigurePartial(EntityTypeBuilder<Order> b) { /* extra configuration */ }
}

public partial class ShopDbContext
{
    partial void OnModelCreatingPartial(ModelBuilder modelBuilder) { /* model-wide configuration */ }
}
```

Options: `namespace`, `context` (default `<Model>DbContext`).

## LiteDB

- Owned entities are embedded in their owner's document and get no collection or `Id`. Their
  back-reference to the owner is `[BsonIgnore]`.
- Other relations are stored once, as `[BsonRef]`: on the N side of 1:N, on the right side of 1:1,
  on the left side of M:N. The other side is not stored; the generated class carries a comment
  with the query to use instead, e.g. `db.Orders().Find(x => x.Customer.Id == Id)`.
- A static helper class with collection names, typed collection accessors
  (`db.Orders()`) and `EnsureIndexes()`.
- String lengths and decimal precision are ignored; LiteDB cannot enforce them.

Load references with `Include`, including inside embedded arrays:

```csharp
db.Orders().Include(x => x.Customer).Include("$.Items[*].Product").FindById(id);
```

Options: `namespace`, `database` (default `<Model>LiteDb`).

## Mermaid

Produces `<Model>.md` with a Mermaid `erDiagram` that renders on GitHub, Azure DevOps, in VS Code
and on mermaid.live. Solid lines are compositions (`owned`), dashed lines associations; labels show
the navigation names on both sides.

Draw a slice around one entity with `--focus Order --depth 1`; the output is then
`<Model>.<Entity>.md`.
