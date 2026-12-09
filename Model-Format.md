# Model format (EAR notation)

A model is a single YAML file, by convention `*.model.yaml`. The excerpt below shows every
section; `Customer`, `OrderItem` and `Address` would be defined like `Order`. A complete model is
in `samples/shop.model.yaml`.

```yaml
model: Shop                 # model name: DbContext, LiteDB helper class, diagram title
namespace: Shop.Domain      # default namespace; each target can override it
idType: int                 # int | long | guid – the "Id" key is always generated

targets:                    # per-target options; override defaults from the target's target.yaml
  xpo:    { namespace: Shop.Data.Xpo, baseClass: XPCustomObject }
  ef:     { namespace: Shop.Data.Ef, context: ShopDbContext }
  litedb: { namespace: Shop.Data.LiteDb, database: ShopLiteDb }

enums:
  OrderStatus: [New, Paid, Shipped, Cancelled]

entities:
  Order:
    plural: Orders          # optional; otherwise an English heuristic (Address → Addresses)
    properties:
      Number: string(20) unique
      Note:   string(500)?
      Price:
        type: decimal(18,2)
        ef: { column: ListPrice }   # hint for one target only
    ef:  { table: tblOrder }        # entity-level hints

relations:
  - Customer.Orders 1--* Order.Customer
  - Order.Items     1--* OrderItem.Order  owned
  - { rel: "Order.ShippingAddress *--0..1 Address", ef: { onDelete: NoAction } }
```

Unknown keys are reported as errors, so typos do not pass silently.

## Properties

Short form: `Name: type(arguments)? flags`. Long form: a mapping with `type`, optional
`unique: true` / `index: true`, and target hints.

| Type | Arguments | C# type |
|---|---|---|
| `string` | `(100)` max length; `(max)` or none = unlimited | `string` |
| `decimal` | `(18,2)` precision, scale | `decimal` |
| `int`, `long`, `double`, `bool` | – | same |
| `guid` | – | `Guid` |
| `bytes` | – | `byte[]` |
| `datetime`, `date` | – | `DateTime` |
| enum name | – | the enum |

- `?` makes the property nullable. Without `?` the value is required (NOT NULL), strings included.
- Flags: `unique`, `index`.
- `Id` is reserved: the key is generated from `idType`.

## Relations

Short form: `Entity.navigation  multiplicity--multiplicity  Entity.navigation  [owned]`.

Multiplicities are `1`, `0..1` and `*`, written UML-style next to the entity they describe.
`Customer.Orders 1--* Order.Customer` reads: an order has exactly one customer; a customer has
any number of orders.

| Notation | Meaning |
|---|---|
| `1--*`, `0..1--*` | one-to-many; `0..1` makes the foreign key optional |
| `*--1`, `*--0..1` | the same, written from the other side (normalized automatically) |
| `1--0..1`, `1--1` | one-to-one; the **right** side holds the foreign key |
| `*--*` | many-to-many; both navigations are required |
| `owned` | the left side owns the right side (composition) |

- **Unidirectional relations:** omit the navigation on the principal side, e.g.
  `OrderItem.Product *--1 Product`. The side holding the foreign key always needs a navigation.
- **Owned entities** are deleted with their owner (XPO `[Aggregated]`, EF `Cascade`) and embedded
  in the owner's document in LiteDB. An owned entity may reference other entities, but nothing
  else may reference it and it cannot take part in many-to-many relations.
- **Many-to-many with attributes** (a date, a role…): model an explicit link entity with two
  one-to-many relations.
- **Long form:** `{ rel: "…", name: AssociationName, owned: true, <target>: { … } }`. `name`
  overrides the generated association name (XPO); target mappings are relation hints.

## Hints

Hints are target-specific exceptions that keep the neutral model small. They are plain YAML
mappings keyed by target name, allowed on entities, properties and relations. A template reads
them as `entity.hints.ef.table`; a missing hint is simply null.

Hints used by the built-in templates:

| Where | Hint | Effect |
|---|---|---|
| entity | `xpo: { table: … }` | `[Persistent("…")]` on the class |
| entity | `ef: { table: … }` | `ToTable("…")` (default: plural name) |
| entity | `litedb: { collection: … }` | collection name (default: camelCase plural) |
| property | `xpo: { column: … }` | `[Persistent("…")]` on the property |
| property | `ef: { column: … }` | `HasColumnName("…")` |
| property | `litedb: { field: … }` | `[BsonField("…")]` |
| relation | `ef: { onDelete: … }` | `DeleteBehavior` override |

Custom templates can read any hint you invent; see [Writing templates](Writing-Templates).

## Validation

`honu-ear model.yaml --check` validates without generating. Among other things it reports:

- unknown types, flags and keys, and invalid identifiers,
- duplicate entities, properties and navigation names (including collisions with generated
  foreign key names such as `CustomerId`),
- relations to unknown entities, a missing navigation on the foreign-key side, M:N without both
  navigations,
- invalid ownership: `owned` on M:N, an owner that is not on the left, an entity owned twice,
  references to an owned entity, ownership cycles.
