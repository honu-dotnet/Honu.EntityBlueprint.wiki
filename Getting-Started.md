# Getting started

## Install

Install the tool from [nuget.org](https://www.nuget.org/packages/Honu.EntityBlueprint.Tool/) as a
global tool:

```powershell
dotnet tool install --global Honu.EntityBlueprint.Tool --prerelease
honu-blueprint --list
```

`--list` prints the built-in targets: `dto`, `ef`, `litedb`, `mermaid`, `xpo`.

To pin the version for a repository, install it as a local tool instead and run it through
`dotnet`:

```powershell
dotnet new tool-manifest
dotnet tool install Honu.EntityBlueprint.Tool --prerelease
dotnet honu-blueprint --list
```

The commands on these pages use the global `honu-blueprint`; with a local tool, prefix them with
`dotnet`.

## Write a blueprint

Create `shop.blueprint.yaml`:

```yaml
model: Shop
namespace: Shop.Data
idType: int

enums:
  OrderStatus: [New, Paid, Shipped]

entities:
  Customer:
    properties:
      Name:  string(100) index
      Email: string(200)? unique
  Order:
    properties:
      Number: string(20) unique
      Status: OrderStatus
  OrderItem:
    properties:
      Quantity:  int
      UnitPrice: decimal(18,2)
  Product:
    properties:
      Name: string(200)

relations:
  - Customer.Orders   1--* Order.Customer
  - Order.Items       1--* OrderItem.Order  owned
  - OrderItem.Product *--1 Product
```

Every entity gets an `Id` key automatically. See [Blueprint format](Blueprint-Format) for the full
notation.

## Validate and generate

```powershell
honu-blueprint shop.blueprint.yaml --check
honu-blueprint shop.blueprint.yaml -t ef -o Data/Generated
honu-blueprint shop.blueprint.yaml -t mermaid -o docs
```

Errors are reported with line numbers, for example
`shop.blueprint.yaml(12): error: B.X: unknown flag 'unqiue' (allowed: unique, index)`.

## Add your own code

Never edit `*.g.cs` files. Put hand-written members in a second `partial` class with the same
name and namespace:

```csharp
namespace Shop.Data;

public partial class Order
{
    public decimal Total => Items.Sum(i => i.Quantity * i.UnitPrice);
}
```

EF Core additionally offers partial configuration hooks; see [Targets](Targets).

## Regenerate

Re-run the same command after every model change. Files are only rewritten when their content
changes, and `*.g.*` files that the model no longer produces (for example after deleting an
entity) are removed from the output folder.

## Let an AI agent edit the model

`honu-blueprint --agent-help` prints instructions for AI coding agents, matching the installed
version. Point the agents in your repository to them once:

```powershell
honu-blueprint shop.blueprint.yaml --init-agents
```

This adds a short section to `AGENTS.md` (read by Codex, Copilot, Cursor, Gemini and others) and
updates it on later runs; `--agents-file CLAUDE.md` writes to another file. See
[CLI reference](CLI-Reference).

## The samples

`samples/` contains a full blueprint (`shop.blueprint.yaml`) and three console projects that
exercise the generated code against a real database:

```powershell
.\samples\generate.ps1
dotnet run --project samples/Shop.Ef
```
