<div class="eyebrow">BURNAMENT / SPARK</div>

# Spark

**Configurable level-set framework.** CSIRO’s Spark is a bushfire simulation framework designed to accommodate different spread relationships. A reproducible Spark experiment must identify both the framework and the fire-behaviour configuration it executes.

[Model guide](model.md){ .md-button .md-button--primary }
[Research & citations](literature.md){ .md-button }

## How this model works

The 2015 framework paper describes level-set fire-front propagation with configurable spread models and parallel computation. Framework flexibility makes configuration part of model identity.

**Comparison context.** Results from different spread equations are different configurations even if all use Spark. Avoid transferring validation from one fuel model, configuration or product edition to another.

[Upstream documentation and software](model.md#authoritative-starting-points)

!!! info "Integration status · shared tools ready"
    This is the Burnament model integration repository, separate from upstream
    Spark. Native execution is not verified for this model; see [native setup and access status](native.md). The example below
    uses synthetic polygons and does not measure Spark skill.

[Run the contract example](getting-started.md) · [Read the shared contract](contract.md)

## From inputs to comparison

<div class="grid cards" markdown>

- **Discover & record**

    Stream or subset input assets. Preserve sources, licenses, citations and exact checksums.

- **Run & reproduce**

    Capture parameters, seed, code commit, container digest and execution environment.

- **Measure & inspect**

    Validate polygon snapshots, calculate area and perimeter, and retain QA with each run.

- **Connect & compare**

    Publish immutable bundles to a shared lake. Join standardized rows across model repositories.

</div>

## Synthetic interchange demonstration

The demonstration grows a square from 100 to 300 metres on a side. Its area increases
from 10,000 to 90,000 m² while its perimeter increases from 400 to 1,200 m.

![Synthetic perimeter versus area: three square snapshots with increasing area and perimeter.](assets/perimeter-area.svg)

[Inspect the example and QA](examples.md)

## What every model contributes

A model adapter supplies elapsed-time polygon snapshots in a declared projected CRS.
The shared layer produces comparable metrics and a provenance-preserving bundle.
The tournament analysis must also match scenario, observation time, resolution and
measurement conventions before drawing conclusions.

[Set up this model integration](getting-started.md) · [Data lake and operations](operations.md)
