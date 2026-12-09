# Targets

Each built-in target is a folder under `src/Honu.EntityBlueprint.Tool/templates/`. All C# targets
generate one `<Entity>.g.cs` per entity plus `Enums.g.cs`, and `Mixins.g.cs` when the model has
mixins.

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
| mixin | interface `I<Mixin>`, properties copied | same | same |
| `extends` | `class B : A`, a table per class | `class B : A`, one table (TPH) | `class B : A`, the root's collection with `_type` |
| `abstract` | `abstract` class, `protected` constructor | `abstract` class | `abstract` class |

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
- **Limitation:** a `unique` index counts `null` as a value, so two documents without a value of
  a nullable `unique` property (e.g. `Email: string(200)? unique`) collide.
- String lengths and decimal precision are ignored; LiteDB cannot enforce them.

Load references with `Include`, including inside embedded arrays:

```csharp
db.Orders().Include(x => x.Customer).Include("$.Items[*].Product").FindById(id);
```

Options: `namespace`, `database` (default `<Model>LiteDb`).

## Inheritance

*Since 0.2.0.* Each target stores a hierarchy (`extends:`) its own natural way. A strategy cannot
be chosen per target yet.

**XPO:** the derived class extends its base instead of `baseClass`, and XPO's default applies:
each class has a table of its own with its own properties, joined to the base by `Id`. XPO adds
the type column (`ObjectType`) itself. `uow.Query<Payment>()` returns every kind of payment.

**EF Core:** one table per hierarchy (TPH), named after the root (`Payments`), with a
`Discriminator` column. The configuration of a derived entity calls `HasBaseType<Payment>()`
instead of `ToTable` and `HasKey`. Columns of derived entities are nullable, because rows of other
types leave them empty. The `DbContext` has a `DbSet` for every entity, derived ones included
(`db.CardPayments`).

**LiteDB:** every document of a hierarchy lives in the root's collection (`payments`). LiteDB
writes the actual type to the `_type` field and creates the right class when reading.

- `db.Payments()` is the collection; `db.CardPayments()` is a read-only `IEnumerable` that reads
  the whole collection and keeps one type. For large data, query `db.Payments()` instead.
- `[BsonRef]` to any entity of a hierarchy points to the root's collection.
- Indexes of derived properties are created on the root's collection. A `unique` one is built on
  `COALESCE($.Prop, $._id)`: documents of other types do not have the field, and LiteDB would
  count each of them as a duplicate `null`.

## Mermaid

Produces `<Model>.md` with a Mermaid `erDiagram` that renders on GitHub, Azure DevOps, in VS Code
and on mermaid.live. Solid lines are compositions (`owned`), dashed lines associations; labels show
the navigation names on both sides. A derived entity shows only its own properties and is linked
to its base with an `is a` line.

Draw a slice around one entity with `--focus Order --depth 1`; the output is then
`<Model>.<Entity>.md`.
