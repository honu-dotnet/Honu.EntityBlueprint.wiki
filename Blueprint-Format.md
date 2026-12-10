# Blueprint format

A blueprint is the domain model in a single YAML file, by convention `*.blueprint.yaml` (the
extension is not enforced; `*.model.yaml` from older versions works too). The excerpt below shows
every section; `Customer`, `OrderItem` and `Address` would be defined like `Order`. A complete
blueprint is in `samples/shop.blueprint.yaml`.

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

mixins:                     # shared sets of properties, see Mixins
  Auditable:
    CreatedAt:  datetime
    ModifiedAt: datetime?

entities:
  Order:
    plural: Orders          # optional; otherwise an English heuristic (Address → Addresses)
    includes: [Auditable]   # optional; mixins
    properties:
      Number: string(20) unique
      Note:   string(500)?
      Price:
        type: decimal(18,2)
        ef: { column: ListPrice }   # hint for one target only
    ef:  { table: tblOrder }        # entity-level hints
  Payment:
    abstract: true          # optional; see Inheritance
    properties:
      Amount: decimal(18,2)
  CardPayment:
    extends: Payment        # optional; base entity
    properties:
      CardLast4: string(4)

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

## Mixins

*Since 0.1.0.* A mixin is a named set of properties that several entities share: audit fields,
a soft-delete flag, a tenant id. It has no table of its own.

```yaml
mixins:
  Auditable:
    CreatedAt:  datetime
    ModifiedAt: datetime?
    ModifiedBy: string(100)?

entities:
  Customer:
    includes: [Auditable]          # a list, or a single name: includes: Auditable
    properties:
      Name: string(100)
```

- The body of a mixin is a properties mapping in the same notation as an entity's, long form and
  hints included.
- An entity that includes a mixin gets a copy of its properties, after its own ones and in the
  order of `includes`. Every target maps them like the entity's own properties.
- The C# targets generate an interface `I<Mixin>` (`IAuditable`) in `Mixins.g.cs`, and each
  entity that includes the mixin implements it. Shared logic can then be written once:

  ```csharp
  foreach (var entry in ChangeTracker.Entries<IAuditable>())
      entry.Entity.ModifiedAt = DateTime.UtcNow;
  ```

- A mixin cannot declare `Id`, relations or entity hints. Use [inheritance](#inheritance) when
  you need a common base type that relations can point to.

## Inheritance

*Since 0.2.0.* An entity can extend another one. Relations may point to the base type, and a
query over the base returns instances of every derived type.

```yaml
entities:
  Payment:
    abstract: true                 # only derived entities are stored
    properties:
      Amount: decimal(18,2)
      PaidAt: datetime
  CardPayment:
    extends: Payment
    properties:
      CardLast4: string(4)
      AuthCode:  string(20)? unique
  BankTransfer:
    extends: Payment
    properties:
      Iban: string(34) index

relations:
  - Order.Payments 1--* Payment.Order               # any kind of payment
  - CardPayment.BillingAddress *--0..1 Address      # from a derived entity
```

- The generated class derives from its base: `class CardPayment : Payment`. Only the root of the
  hierarchy has the `Id` key.
- `abstract: true` makes the class abstract. Abstract entities can be roots or sit in the middle
  of a hierarchy.
- `properties` and relations of an entity are inherited by everything below it; a derived entity
  must not declare a member with the same name.
- Each target stores the hierarchy its own default way: EF Core one table with a discriminator
  (TPH), XPO a table per class, LiteDB the root's collection with the type in `_type`. See
  [Targets](Targets#inheritance). Choosing another strategy per target is not supported yet.
- Entity hints that name a table or collection (`ef.table`, `litedb.collection`) are read from
  the root; on a derived entity they are ignored by EF Core and LiteDB. `xpo.table` works on
  every class.
- Owned entities cannot take part in a hierarchy: they live inside their owner, while a hierarchy
  needs a table or collection of its own. An entity in a hierarchy may own other entities.
- Required properties of a derived entity are enforced by the database only where it has a table
  of its own (XPO). In a single table (EF Core TPH) their columns are nullable, as rows of other
  types leave them empty.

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

`honu-blueprint shop.blueprint.yaml --check` validates without generating. Among other things it
reports:

- unknown types, flags and keys, and invalid identifiers,
- duplicate entities, properties and navigation names (including collisions with generated
  foreign key names such as `CustomerId`),
- relations to unknown entities, a missing navigation on the foreign-key side, M:N without both
  navigations,
- invalid ownership: `owned` on M:N, an owner that is not on the left, an entity owned twice,
  references to an owned entity, ownership cycles,
- mixins: an unknown or twice-included mixin, `Id` in a mixin, a property that collides with
  one of the entity, a name clash with the generated interface; an empty or unused mixin is a
  warning,
- inheritance: an unknown base, an inheritance cycle, a member that collides with an inherited
  one, an owned entity in a hierarchy; an abstract entity that nothing extends is a warning.
