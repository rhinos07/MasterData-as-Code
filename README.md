# MasterData-as-Code

MasterData-as-Code: declarative, version-controlled description of the
**item structure** - which physical attributes, packaging/UOM hierarchy,
tracking obligations, sourcing and lifecycle rules an item carries - as
YAML, validated via CI. This is the foundation the sibling repos below
reference by item id.

**The items in this repo are examples, not an item master.** They make
the structure concrete so it can be validated and executed. The real
item master belongs to the runtime system (the WMS, or the ERP behind
it); `schemas/item.schema.json` and the output of `tools/compile.py` are
the interface contract an item must satisfy there. See
[Warehouse-as-Code ADR-0002](https://github.com/rhinos07/Warehouse-as-Code/blob/main/docs/adr/0002-item-master-belongs-to-the-runtime-system.md).

## Related Projects

Part of a family of sibling "-as-Code" repos sharing the same declarative
pattern (JSON Schema validation, `structure/` vs. `strategies/`,
`elements/` catalogs):

| Repo | Covers |
|---|---|
| [`Topology-as-Code`](https://github.com/rhinos07/Topology-as-Code) | Physical warehouse structure, material-flow communication, movement/replenishment rules |
| [`OrderOrchestration-as-Code`](https://github.com/rhinos07/OrderOrchestration-as-Code) | How incoming orders are split, and which downstream workflow each split triggers |
| **MasterData-as-Code** (this repo) | Item structure (with example items): packaging/UOM hierarchy, tracking, sourcing & lifecycle rules |
| [`Allocation-as-Code`](https://github.com/rhinos07/Allocation-as-Code) | Stock-search configuration (search-zone sequence, selection strategy, constraints) and its inbound counterpart, putaway placement (putaway-zone sequence, placement strategy, constraints) |

This repo owns the load unit, storage condition and UOM catalogs;
`Topology-as-Code` keeps pinned copies (see "Shared Vocabulary" below).
The sibling repos reference item, category and owner ids owned by this
repo - `OrderOrchestration-as-Code`'s `material_request.item_id` and
`Allocation-as-Code`'s `applies_to.item_id`/`category`/`owner`.

## Core Principle

| Layer | What | Change Frequency | Who Changes It |
|---|---|---|---|
| `elements/` | Reusable catalogs (UOM types, packaging materials, hazmat classes) | very rarely | Architect/Compliance |
| `customers/<customer>/company.yaml` | Tenant/organization identity | very rarely (onboarding/offboarding) | Admin |
| `customers/<customer>/categories/<category>/category.yaml` | Product category/family identity | rarely | Merchandising Admin |
| `.../categories/<category>/structure/` | Example items: physical attributes, packaging/UOM hierarchy | rarely (when the item structure changes or an example is needed - not per real item) | Architect, strict review |
| `.../categories/<category>/strategies/` | Example sourcing and lifecycle rules (the shape is specification; real values follow the item into the runtime system) | rarely | Architect, lenient review |

A company can have multiple product categories, and each category groups
one or more items - **Company → Category → Item**. A category also
carries shared `default_attributes` that individual items inherit unless
overridden (same pattern as `Topology-as-Code`'s `storage_type.default_attributes`
→ `storage_point` exceptions). This mirrors the same principle both
sibling repos use: a stable identity layer, then a `structure/` vs.
`strategies/` split by change frequency and reviewer.

**What this repo is not**: it is not the item master - the real items
live in the runtime system, and the items here are examples (ADR-0002).
It does not track live inventory, stock
levels, or batch/lot instances (that's runtime state in the WMS/ERP -
here, KCC). It does not define warehouse structure or movement rules
(that's `Topology-as-Code`). It does not define how an order gets split
or which workflow that triggers (that's `OrderOrchestration-as-Code`).
This repo only defines: what an item *is* - its physical facts, how it's
packaged/converted between units, and the (slower-changing) business
rules for sourcing and lifecycle state. Analogous to Terraform: the code
describes the item's master facts, not any single unit's current stock
position.

## Repo Structure

```
master-data-definitions/
├── schemas/                  # JSON Schema for validating all YAML files
├── elements/                 # Reusable templates and catalogs
│   ├── uom_types.yaml               # Each/case/pallet/… base unit definitions
│   ├── packaging_materials.yaml     # Carton/tote/pallet carrier definitions
│   ├── hazmat_classes.yaml          # Hazardous material / compliance classifications
│   ├── load_unit_types.yaml         # Carriers (pallet, mesh box, carton, bin) incl. tare - owned here
│   └── storage_conditions.yaml      # ambient / chilled / frozen with temperature ranges
├── customers/
│   └── <customer>/                          # = Company
│       ├── company.yaml                     # Top level, lists categories and stock owners
│       ├── load_unit_types.yaml             # Optional: the customer's own carriers (extends elements/)
│       └── categories/
│           └── <category>/                  # = Product category/family
│               ├── category.yaml            # Imports structure/strategies below
│               ├── structure/                       # Item facts (stable)
│               │   ├── items.yaml                   # Example items: id, dimensions, weight, hazmat class, tracking
│               │   └── packaging.yaml               # UOM/packaging hierarchy each -> case -> pallet, barcodes per level
│               └── strategies/                       # Process rules (changes often)
│                   ├── sourcing.yaml                 # Preferred/alternate supplier per item, lead times
│                   └── lifecycle.yaml                # Seasonal windows, active/discontinued, substitution
├── tools/
│   ├── validate.py          # Validation script (schema + consistency checks)
│   ├── compile.py           # Expands any generator syntax into concrete
│   │                         #   item/UOM instances (build/ output)
│   ├── tracking.py          # Shared tracking-obligation merge (validate + compile)
│   └── barcodes.py          # GTIN check digit, per-owner barcode uniqueness
├── tests/
│   ├── test_tracking.py     # Unit tests for tracking schema, merge and checks
│   ├── test_owners.py       # Unit tests for stock-owner declaration and checks
│   ├── test_barcodes.py     # Unit tests for barcode schema, GTIN check and uniqueness
│   ├── test_load_units_and_conditions.py # Catalogs, storage conditions, carrier payload
│   └── test_customer_load_units.py # Customer-level carrier catalog
├── docs/
│   └── entity-glossary.md
└── .github/workflows/validate.yaml   # CI pipeline
```

## Schema Versioning

Every `category.yaml` declares the schema generation it conforms to:

```yaml
api_version: "masterdata-as-code/v1"
```

It sits on the category because that is this repo's self-contained,
independently loadable scope - the same role `warehouse.yaml` plays in
`Topology-as-Code`. `company.yaml` is an index pointing at categories, not
a dataset of its own, so it carries no version.

The compiled artifact from `tools/compile.py` declares both the source
`api_version` it was built from and its own
`artifact_api_version: "masterdata-as-code/artifact-v1"` - a consumer of
the artifact is affected by changes to the artifact's shape, not by every
change to the authoring schemas.

An incompatible change raises the version rather than silently
reinterpreting existing data. See
[`Warehouse-as-Code` ADR-0001](https://github.com/rhinos07/Warehouse-as-Code/blob/main/docs/adr/0001-layered-specification-model.md),
measure 2.

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Validates a company.yaml or category.yaml - cascades down to every
# category/item it references
python tools/validate.py customers/example_customer/company.yaml

# Expand any generator syntax into concrete item/packaging instances
# for one specific category
python tools/compile.py customers/example_customer/categories/beverages/category.yaml --output build/items.yaml
```

## Examples

- `customers/example_customer/categories/beverages/` - one category,
  four items: `ITEM_001`/`ITEM_002` (plain each→case→pallet hierarchy,
  `default_uom` inherited from the category's `default_attributes`),
  `ITEM_003` (seasonal - `strategies/lifecycle.yaml`'s `season_window`,
  substituted by `ITEM_002` out of season; also the item
  `Allocation-as-Code`'s `SEARCH_ITEM_003_FEFO` rule scopes to, since its
  short shelf life is exactly why that rule needs `FEFO`), and
  `ITEM_004` (hazmat-classified, case-only - `default_uom: "case"`
  overrides the category default). The category sets `tracking` for all
  four (lot required, expiry tracked, 90 days minimum remaining at
  receipt, 365 days shelf life); `ITEM_003` overrides only the two day
  values (60 / 270), `ITEM_004` switches expiry off and keeps the
  inherited lot obligation. `ITEM_001` and `ITEM_002` carry example
  barcodes per packaging level (GTINs from the GS1 restricted-circulation
  prefix range 200-299, so they cannot clash with real products). `ITEM_001`-`ITEM_003` are the same
  item ids `WMS-POC`'s scenarios and `Allocation-as-Code`'s examples
  already use, kept consistent on purpose rather than inventing new ids
  per repo.
- `customers/example_3pl/` - multi-owner example: a 3PL storing goods of
  two owners (`owner_alpha`, `owner_beta`) declared in `company.yaml`.
  Each category sets its owner once in `default_attributes.owner`;
  `ALPHA_001` and `BETA_001` inherit it. `example_customer` stays a
  single-owner warehouse and needs no owner configuration at all.

## Core Concepts (Quick Reference)

- **category** — a product family/group (e.g. `beverages`,
  `electronics`) that items belong to; carries `default_attributes`
  items inherit unless they override them.
- **item** — a single article/SKU: id, description, physical dimensions,
  weight, `hazmat_classes` (references `elements/hazmat_classes.yaml`),
  default UOM, `tracking` obligations.
- **owner** — the stock owner an item belongs to, for multi-owner
  warehouses (e.g. a 3PL). Declared in `company.yaml` `owners`; each item
  belongs to exactly one, inherited from the category. Single-owner
  warehouses omit it entirely.
- **tracking** — which identifying data stock of an item must carry: lot
  (`none`/`optional`/`required`), expiry date (tracked yes/no, minimum
  remaining shelf life at receipt, total shelf life), serial number
  capture (`none`/`outbound`/`always`). Inherited from the category
  field by field.
- **barcode** — codes per packaging level (`gtin` with verified check
  digit, or `internal`); a scan identifies item and packaging level.
  Unique per stock owner across the company.
- **packaging hierarchy / UOM conversion** — how many `each` per `case`,
  `case` per `pallet`, etc. for an item - referenced by
  `Topology-as-Code`'s `replenishment_strategy.unit_conversion` and by
  `OrderOrchestration-as-Code`'s split rules (e.g. "only split at case
  boundaries").
- **sourcing rule** — preferred and alternate supplier(s) for an item,
  lead times, minimum order quantities. Independent of packaging/UOM
  facts - same separation of concerns as structure vs. strategies
  elsewhere in this family of repos.
- **lifecycle rule** — seasonal availability windows, active →
  discontinued transitions, substitute-item rules for when an item goes
  out of stock/end-of-life.

Full glossary: [`docs/entity-glossary.md`](docs/entity-glossary.md)

## Shared Vocabulary with Topology-as-Code

**Decided:** this repo owns `elements/load_unit_types.yaml` (carriers
incl. `tare_weight`) and `elements/storage_conditions.yaml`.
`Topology-as-Code` keeps a **pinned, byte-identical copy** of both
(its `elements/catalog_sources.yaml` names the source commit; its CI
fails when the copy no longer matches that commit). Topology therefore
keeps its storage-envelope checks against carrier dimensions and
weights, and decides itself when to take over a new version here.

After changing either catalog here, update the pin in
`Topology-as-Code` (`python tools/sync_catalogs.py --source-root
<path-to-this-repo> --ref <commit>`). The schemas use the same quantity
shapes as Topology's `quantity.schema.json`, so the copy validates there
unchanged.

### Global and customer-level carriers

Carriers are defined on two levels:

| Level | File | Holds | Pinned in Topology |
|---|---|---|---|
| Global | `elements/load_unit_types.yaml` | Standards and vendor standards: EUR/industrial pallet, mesh box, AutoStore bins (`autostore_bin_220`, `_330`, `_425`) | yes |
| Customer | `customers/<customer>/load_unit_types.yaml` | Carriers that exist only for this customer, e.g. an owner's returnable crate | no |

A new customer carrier therefore needs no change to `elements/` or to
the schema. Rules (`tools/validate.py`):

- Same schema as the global catalog (`load-unit-type.schema.json`).
- A customer id must not repeat a global id, and must be unique in the
  file. The customer extends the catalog; it does not redefine a
  standard carrier.
- Packaging levels of that customer can reference both levels; the
  payload check (goods weight <= `max_weight`) applies to both.

Topology-as-Code checks storage types only against its pinned global
copy. Customer carrier ids in a storage type are checked at site level
by Warehouse-as-Code (`tools/cross_refs.py`), which knows the site's
MasterData company.

AutoStore has exactly three bin types, one per height. The former
`autostore_bin` (no height) is removed; Topology-as-Code keeps it in its
pinned copy until it re-pins and switches to the height variants.

## Open Scoping Question

Should trading-partner master data (customers, suppliers) live in this
repo alongside item master data, or in its own repo? Real-world MDM
often splits these (different owning teams - Procurement owns supplier
master, Sales/Credit owns customer master, Merchandising owns item
master). Stock owners are the first partner kind modeled: as an
`owners` list on `company.yaml`, because items reference them and a
separate repo would add a cross-repo reference for every item. Suppliers
and customers remain open; if partners join later,
consider `customers/<customer>/partners/` as a parallel top-level
sibling to `categories/`, or a fully separate repo - same
separate-owners/separate-lifecycle reasoning used to keep
`OrderOrchestration-as-Code` and `Topology-as-Code` apart.

## Next Steps for This Repo

- [x] ~~Define `schemas/category.schema.json`, `schemas/item.schema.json`,
      `schemas/packaging.schema.json`~~ - done, plus `sourcing.schema.json`,
      `lifecycle.schema.json`, and the three `elements/` catalog schemas.
- [x] ~~Build `customers/example_customer/` with a worked category +
      items~~ - `categories/beverages/` with 4 items, see "Examples".
- [x] ~~`tools/validate.py` / `tools/compile.py`~~ - done. `compile.py`
      is intentionally small: it only resolves `default_uom` and
      `tracking` inheritance (item's own value, falling back to the
      category's `default_attributes`) into a flat items artifact -
      there's no generator syntax to expand here, unlike
      `Topology-as-Code`'s `storage_point_generator`.
- [x] ~~Cross-repo checks for `tracking`: `Allocation-as-Code` FEFO or
      `min_remaining_shelf_life_days` on an item without tracked expiry;
      an outbound shelf-life floor above `min_remaining_at_receipt_days`;
      `allow_mixed_lots` in putaway rules for an item with `lot: none`~~ -
      done in Warehouse-as-Code (`tools/consistency_rules.py`, rules
      R1–R3), on this repo's compiled items (`tools/compile.py`, so
      category inheritance of `tracking` applies).
- [ ] Distinguish expiry kinds (best-before / use-by / pharma expiry) once
      a customer needs different blocking behaviour per kind.
- [x] ~~Decide the shared-vocabulary question (`load_unit_types.yaml`
      location)~~ - owned here, pinned copy in `Topology-as-Code`.
- [ ] Decide the rest of the open scoping question (suppliers, customers;
      stock owners are done) - Warehouse-as-Code backlog D5.
- [x] ~~Cross-check `Allocation-as-Code`'s `applies_to.category`/`item_id`
      against this repo's real ids~~ - done in Warehouse-as-Code: a site
      manifest per facility names this repo's company, and
      `tools/check_sites.py` resolves Allocation's item ids, categories
      and owners against it.
- [x] ~~Item ids in `OrderOrchestration-as-Code`'s illustrative
      `examples/`~~ - `ITEM_SMALL_GADGET`, `ITEM_BULKY_LAMP` and
      `ITEM_WIDGET` are defined here now, and Warehouse-as-Code's site
      check resolves the examples' item ids against this repo. Its
      configuration holds no item ids; live orders are runtime data,
      checked at order intake by the WMS.

### Out of Scope (By Design)

- **The real item master**: the articles a warehouse actually stocks are
  maintained in the WMS/ERP. This repo defines their structure and holds
  example items only (Warehouse-as-Code ADR-0002).
- **Runtime state**: live stock levels, batch/lot instances, current
  inventory positions - these live in the WMS/ERP runtime database
  (KCC), not here.
- **Order structure and splitting**: that's `OrderOrchestration-as-Code`.
- **Warehouse structure and movement rules**: physical layout,
  storage_types, `movement_rules.yaml` - that's `Topology-as-Code`.
  This repo defines what an item *is*; where it's physically stored and
  how it moves is `Topology-as-Code`'s concern.
- **Pricing, promotions, tax classification** - commercial master data
  usually owned by a separate Pricing/Finance domain, not modeled here
  unless you decide otherwise.
