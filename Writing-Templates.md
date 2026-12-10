# Writing templates

A target is a folder containing `target.yaml` and [Scriban](https://github.com/scriban/scriban)
templates. Built-in targets live in `src/Honu.EntityBlueprint.Tool/templates/`; your own can live
anywhere: `-t` accepts a folder path.

The generator resolves the model (normalizes relations, decides which side holds the foreign key,
computes ownership) before any template runs. Templates only format.

## target.yaml

```yaml
description: DevExpress XPO persistent classes
defaults:
  baseClass: XPCustomObject        # available as target.options.baseClass
outputs:
  - template: entity.sbn
    foreach: entity                # entity | enum | omitted = once per model
    path: "{{ entity.name }}.g.cs" # rendered with Scriban as well
  - template: enums.sbn
    path: "Enums.g.cs"
```

- Model options under `targets.<name>` override `defaults`.
- An output that renders to whitespace only is not written.
- Name generated files `*.g.*` so stale ones are cleaned up automatically.
- `{{ include "_helpers.sbn" }}` loads a file from the target folder.

## Globals

| Variable | Content |
|---|---|
| `model` | the whole model |
| `target.name`, `target.namespace`, `target.options` | the current target |
| `entity` / `enum` | the current item when `foreach` is used |
| `focus` | entity name passed to `--focus`, otherwise null |
| `camel s` | function: lower-cases the first character |

Members use snake_case: `Entity.IsOwned` becomes `entity.is_owned`. Accessing a member of a
missing hint returns null, so `{{ if entity.hints.ef.table }}` is safe.

## Object reference

**model:** `name`, `namespace`, `id_type`, `id_clr_type`, `source_file`, `enums`, `mixins`,
`entities`, `relations`, `targets`.

**enum:** `name`, `values`.

**mixin:** `name`, `properties`, `interface_name` (`I` + name).

**entity:** `name`, `plural`, `properties`, `navigations`, `mixins`, `hints`, `is_owned`,
`owner`, `owned_by` (relation), `references` (navigations holding a FK), `collections`,
`indexed_properties`.

`properties` and `navigations` hold what the entity declares itself: its own properties, then
those of its mixins. Inherited members are not repeated; the generated class gets them from its
base.

Inheritance (since 0.2.0): `is_abstract`, `base` (null without `extends`), `derived` (direct
subclasses), `is_derived`, `has_derived`, `is_in_hierarchy`, `root` (the top of the hierarchy, or
the entity itself), `ancestors` (nearest first), `descendants`, `all_properties` (inherited
first, from the root down, then the entity's own).

**property:** `name`, `type` (model type), `clr_type` (C# type without `?`), `is_enum`,
`is_string`, `is_decimal`, `is_reference_type`, `length` (null = unlimited), `precision`,
`scale`, `nullable`, `unique`, `index`, `hints`, `mixin` (the mixin it comes from, or null).

**navigation:** `name`, `target` (entity), `relation`, `inverse` (null if unidirectional),
`is_collection`, `is_reference`, `is_principal_side`, `is_dependent_side`, `has_foreign_key`,
`fk_name`, `required`, `is_owning`, `is_owner_reference`, `is_one_to_one`, `is_one_to_many`,
`is_many_to_many`.

**relation:** `kind`, `principal`, `principal_nav`, `dependent`, `dependent_nav`,
`principal_multiplicity`, `dependent_multiplicity`, `owned`, `required`, `name`, `source`,
`hints`, `is_one_to_one`, `is_one_to_many`, `is_many_to_many`. The principal is always on the
left; the dependent holds the foreign key.

The authoritative list is `src/Honu.EntityBlueprint/Model.cs`.

## Example

A minimal target that lists entities and their properties:

```
templates/
  summary/
    target.yaml
    summary.sbn
```

```yaml
# target.yaml
outputs:
  - template: summary.sbn
    path: "{{ model.name }}.summary.txt"
```

```scriban
{{~ for e in model.entities ~}}
{{ e.name }}{{ if e.base }} : {{ e.base.name }}{{ end }}{{ if e.is_owned }} (owned by {{ e.owner.name }}){{ end }}
{{~ for p in e.properties ~}}
  {{ p.name }}: {{ p.clr_type }}{{ if p.nullable }}?{{ end }}
{{~ end ~}}
{{~ end ~}}
```

```powershell
honu-blueprint shop.blueprint.yaml -t ./templates/summary -o out
```

## Whitespace

`{{~` and `~}}` trim whitespace around a tag, including the line break after it, so control-flow
lines (`if`, `for`, `end`) leave no empty lines in the output. Use them on lines that contain
only a tag.
