# GTNH Flow Project Plan (RecEx -> Solver -> Editable Flowchart)

## Goals
Build an end-to-end system that exports GTNH 2.8.4 recipes via RecEx, normalizes them, solves production plans for target item/fluid rates, and displays an editable draw.io-like flowchart (plus .drawio export) with machine counts, energy, inputs, and constraints.

## System Architecture
### Components
- **RecEx Exporter (in-game)**: Trigger recipe dump to JSON from a running GTNH 2.8.4 instance.
- **Ingestion + Normalizer**: Parse RecEx JSON, normalize stacks/recipes/machines, deduplicate, version datasets.
- **Recipe Graph Store**: Persist normalized entities and build a directed hypergraph index.
- **Solver Service**: MILP/LP-based optimization with heuristics fallback; outputs plan + stats + assumptions.
- **API Layer**: Search, target config, filters, solver execution, diagram XML generation.
- **UI (Web)**: Item search, target configuration, filters, solver run, results table, and **editable flowchart**.
- **Diagram Generator**: Auto-generates mxGraph XML (draw.io-compatible) + layout data.

### Data Flow
1. RecEx writes `recipes.json` (raw) from a running GTNH instance.
2. Ingestion parses raw JSON into normalized entities with stable IDs.
3. Normalized data stored in SQLite/Postgres + graph indices; cached graph loaded into memory.
4. UI calls API for item search + target definition + filters.
5. Solver runs and returns plan (machines, flows, power, inputs, buffers, byproducts).
6. Diagram generator builds mxGraph XML; UI renders an editable flowchart and can export `.drawio`.

### Component Diagram (text)
```
[RecEx Dump] -> [Ingestion + Normalizer] -> [DB + Graph Cache] -> [Solver Service]
                                        -> [API Layer] <-> [Web UI (Editable Flowchart)]
                                                        -> [Diagram Generator (mxGraph XML)]
```

## Tech Stack Recommendation
- **Backend**: Python + FastAPI (clean data tooling), OR-Tools (MILP), SQLite for MVP.
- **Frontend**: React + Vite + `@maxgraph/core` to **render and edit mxGraph XML**.
- **Diagram Export**: Use generated mxGraph XML; save as `.drawio` for edit in draw.io/diagrams.net.
- Rationale: mxGraph keeps display and export in the same format; OR-Tools is proven for MILP.

## Data Model and Normalization (RecEx JSON)
### Canonical Entities
- **ItemStack**
  - `item_id` (namespaced id), `meta`, `nbt_hash` (if present), `qty`
  - NBT rules: only include NBT in identity if RecEx marks it as functional; otherwise store as metadata.
- **FluidStack**
  - `fluid_id`, `amount_mb`
- **Recipe**
  - `recipe_id`, `machine_type_id`, `duration_ticks`, `eu_per_tick`, `inputs`, `outputs`, `not_consumed`, `chance_outputs`, `circuit_variant`, `tier_min`, `tier_max`
- **MachineType**
  - `machine_type_id`, `name`, `tier`, `parallelism_model`, `overclock_rules`
- **RecipeOutput**
  - `stack_ref`, `probability` (1.0 for deterministic)
- **NotConsumedInput**
  - `stack_ref`, `probability` (if loss chance exists), `is_tool`, `is_mold`

### Normalization Strategy
- **Canonical stack identity**: `item_id + meta + (nbt_hash or null)`.
- **Ore dictionary / unification**: store ore-dict tags and unify to preferred canonical item when possible; keep original variants for later preference weighting.
- **Circuit variants**: encode circuit setting into `recipe_id` and `circuit_variant` field.
- **Catalysts / not-consumed**: inputs with `not_consumed=true` stored separately; solver treats as reusable with optional loss probability.
- **Chance outputs**: recorded with probability; solver can treat expected value or enforce worst-case depending on mode.
- **Dataset versioning**: `dataset_version = gtnh_version + recex_dump_timestamp`.

### Deduplication Rules
- Same machine type + same inputs/outputs (normalized) + same energy/duration -> single canonical recipe; preserve source IDs for traceability.
- Optional inputs (circuits/catalysts) are part of recipe identity.

### Storage Choice
- **SQLite for MVP**, Postgres for scale. Justification: SQLite is simple and fast for dev, Postgres handles large graph queries and concurrency later.
- Maintain an in-memory graph index for solver speed (adjacency lists keyed by input/output stack IDs).

## Proposed Database Schema (SQLite/Postgres)
### Core Tables
- `datasets(id, gtnh_version, recex_timestamp, created_at)`
- `items(id, item_id, meta, nbt_hash, display_name)`
- `fluids(id, fluid_id, display_name)`
- `stacks(id, type, item_id, fluid_id, amount)`
- `machines(id, name, tier, base_parallelism, overclock_model)`
- `recipes(id, machine_id, duration_ticks, eu_per_tick, tier_min, tier_max, circuit_variant, dataset_id)`
- `recipe_inputs(id, recipe_id, stack_id, qty, is_optional, is_not_consumed, loss_chance)`
- `recipe_outputs(id, recipe_id, stack_id, qty, probability)`
- `ore_tags(id, tag)`
- `item_ore_tags(item_id, tag_id)`
- `recipe_sources(id, recipe_id, recex_source_id)`

### Graph Indices (Materialized)
- `input_index(stack_id, recipe_id)`
- `output_index(stack_id, recipe_id)`

## Solver Model (Math Formulation)
### Variables
- `x_r` = rate of recipe `r` in executions per minute (continuous)
- `m_r` = integer machine count for recipe `r`
- `f_s` = net flow rate of stack `s` (positive = produced, negative = consumed)
- `b_s` = buffer amount for stack `s` (optional)

### Constraints
- **Flow balance** for each stack `s`:
  - sum(outputs_r[s] * x_r) - sum(inputs_r[s] * x_r) = target_s - external_supply_s + waste_s
- **Machine capacity**:
  - x_r * duration_min <= m_r * throughput_per_machine
- **Tier constraints**: recipe allowed if machine tier within user constraint.
- **Power constraints**:
  - sum(eu_per_tick_r * x_r * ticks_per_min) <= max_power (if set)
- **Byproduct handling**:
  - If user chooses vent/store, allow waste_s; if closed-loop, require waste_s = 0.
- **Recipe filter constraints**:
  - Recipes excluded by filter are removed from the model; solver finds next-best path from remaining recipes.

### Objective Functions
- Minimize total EU/t
- Minimize total machines
- Minimize raw inputs (weighted sum of ore-tagged stacks)
- Minimize complexity (number of active recipes + edges)
- Minimize total processing time (sum of recipe durations weighted by rate)
- Support lexicographic objectives (solve sequentially, fix best values).

### Algorithm Choice
- **Primary**: MILP via OR-Tools (CBC) or Gurobi (optional). Integer variables for machine counts.
- **Fallback**: LP relaxation + greedy rounding + local search to fix integer feasibility.

### Handling Cycles
- Detect strongly connected components. Use:
  - net production constraints for target stacks
  - sink variables for byproducts
  - penalty on cycling flows
- Allow explicit sink recipes for venting or storage.

### Overclocking / Parallelism
- Machine throughput per recipe:
  - `base_rate = 1 / duration_min` (per machine)
  - Apply parallelism: multiblock or multi-amp tiers adjust base_rate
  - Overclock: reduce duration and increase EU/t using GTNH tier rules
- Use "effective throughput per machine" for solver; expose overclock assumptions in report.

## GTNH-Specific Mechanics (Phased)
### MVP (Approximations)
- Ignore chance outputs; treat expected value.
- Treat not-consumed catalysts as available if user has at least one.
- Model overclock as fixed tier assumption per machine type.
- Fluids/items unified; containerization ignored unless required.

### v1
- Chance outputs handled with expected vs worst-case modes.
- Catalyst reusability with loss chance.
- Circuit variants modeled as separate recipes.

### v2
- Closed-loop byproducts and sinks.
- Tier planning with explicit voltage tiers and multi-amp power.
- Optional containerization and reusable tools.

## UI/UX Plan
- **Target selection**: Typeahead search for items/fluids.
- **Rate input**: per minute, auto-converted to ticks/min (1200 ticks/min).
- **Constraints panel**: max EU/t, max machines, banned machines, min tier, allowed feedstocks.
- **Recipe filters**: exclude recipes by machine type, mod, tags, or explicit recipe IDs; filters update a "remaining recipes" count and solver uses the filtered graph.
- **In-diagram override**: right-click a recipe node -> "ignore recipe"; ignored recipes are stored per project; UI queues the change and re-solves only when the user clicks "Re-solve".
- **Flowchart editing**: nodes draggable, edges reroutable, labels editable; positions are stored per-solution so user layouts persist across re-runs when possible.
- **Objectives**: dropdown + advanced lexicographic order editor (EU/t, machines, raw inputs, time).
- **Results**: machine list with counts, EU/t (avg + peak), throughput margins, bottlenecks.
- **Flowchart view**: rendered mxGraph diagram with zoom, pan, selection, and drag handles; sidebar totals.
- **Alternative solutions**: present objective trade-offs, highlight differences.

## Diagram Generation (draw.io)
- Generate mxGraph XML with nodes for machine groups and edges for flows.
- Automatic layout: layered DAG layout (Sugiyama) with left-to-right flow; fallback to force-directed for cyclic sections.
- Node label: "Machine x N\nEU/t: X\nDuration: Y".
- Edge label: "Material rate (units/min)".
- UI renders the XML directly for **live editable flowchart display**, and also exports `.drawio` for editing in draw.io.

## API Endpoints (JSON)
- `GET /items?query=`: typeahead search
- `POST /solve`: targets + constraints + objective -> solution
- `GET /solution/{id}`: retrieve cached solution
- `POST /diagram`: solution -> mxGraph XML
- `POST /filters/preview`: validate filters + report remaining recipes
- `POST /layout/save`: persist user-adjusted node positions by solution id

## Example Output (Benzene 1000 mB/min)
```
Target: Benzene 1000 mB/min
Assumptions: MV Chemical Reactors, water free, expected chance outputs

Plan:
- Chemical Reactor x 2 (Benzene synthesis)
  EU/t: 120 (avg), 240 (peak)
  Input: Toluene 1000 mB/min, H2 1000 mB/min
  Output: Benzene 1000 mB/min
- Distillery x 1 (Toluene from Light Oil)
  EU/t: 64
  Input: Light Oil 2000 mB/min
  Output: Toluene 1000 mB/min, Byproduct: Naphtha 200 mB/min

Totals:
- Machines: 3
- EU/t avg: 184, peak: 304
- Raw inputs: Light Oil 2000 mB/min, Hydrogen 1000 mB/min
- Byproducts: Naphtha 200 mB/min (vent or store)
```

## Testing Strategy
- Unit tests for parsing/normalization.
- Regression tests using known GTNH chains (e.g., polyethylene, benzene).
- Solver validation: compare against hand-calculated chains or in-game configs.
- Flowchart rendering tests: snapshot comparison of mxGraph XML to ensure stable layout.
- UI tests: drag nodes, edit labels, ignore recipe action triggers re-solve.

## Milestones
### MVP (2?4 weeks)
- RecEx ingestion + normalized schema
- Search + target rate input
- Solver for deterministic recipes
- **Recipe filters** and basic alternative search when recipes are excluded
- **Rendered editable flowchart** + diagram export + machine/power totals

### v1
- Chance outputs + catalysts
- Multiple objectives + constraints
- Better overclock modeling

### v2
- Closed-loop byproducts
- Tier planning + power network constraints
- Module blueprints + alternative solutions

## Risks and Mitigations
- **Recipe graph size**: Use indices + cached graph, filter to relevant subgraph.
- **Cycle explosions**: SCC detection + sink penalties.
- **Data ambiguity**: Preserve original RecEx IDs and store raw records.
- **Solver performance**: LP fallback + heuristics.
- **GTNH mechanics complexity**: phased support with assumption report.

## Implementation Steps (MVP-first)
1. **Scaffold repo + tooling**: Create backend (FastAPI) and frontend (React + Vite), add OR-Tools, add API health check.
2. **RecEx ingestion pipeline**: Parse raw JSON, normalize stacks/recipes/machines, persist to SQLite, store dataset version.
3. **Graph cache + search**: Build in-memory indices (input/output -> recipes), implement item/fluid typeahead.
4. **Solver core**: Implement MILP model (flow balance, machine capacity, objectives), output assumptions report.
5. **Recipe filters + alternative solving**: Exclude recipes by filter or in-diagram “ignore recipe,” re-solve with filtered graph on manual "Re-solve".
6. **Diagram generation**: Build mxGraph XML from solution; add layout (layered DAG + cyclic fallback).
7. **Editable flowchart UI**: Render mxGraph, enable drag/reroute/edit labels, persist layout per solution; re-solve applies auto-layout again.
8. **Results + exports**: Show totals, bottlenecks, margins; export `.drawio` and save layout.
9. **Testing + validation**: Unit tests for parsing, solver regression with known chains, UI tests for ignore/drag.
10. **Polish + performance**: Subgraph pruning, caching, and improved feasibility/error reporting.
