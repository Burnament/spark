# Spark: model and integration guide

CSIRO’s Spark is a bushfire simulation framework designed to accommodate different spread relationships. A reproducible Spark experiment must identify both the framework and the fire-behaviour configuration it executes.

## Formulation and scientific context

The 2015 framework paper describes level-set fire-front propagation with configurable spread models and parallel computation. Framework flexibility makes configuration part of model identity.

Miller, Hilton, Sullivan and Prakash (2015) describe the original framework. Distinguish that publication from later operational products and the exact equations configured in any tournament run.

## Inputs and outputs

**Inputs.** Fuel and terrain maps; weather and wind; ignition; configured spread equations, fuel mapping, numerical resolution and output cadence.

**Outputs.** Fire progression and behaviour products from the selected configuration. Export cumulative burned area at known elapsed times with explicit grid and CRS metadata.

## Scope and limitations

Results from different spread equations are different configurations even if all use Spark. Avoid transferring validation from one fuel model, configuration or product edition to another.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a Spark simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Use CSIRO’s product and access pages to select the appropriate Spark offering, then pin the release and configuration. Confirm access and runtime requirements with the chosen distribution and reproduce a supplied example.

**Access and rights.** Spark Research currently exposes institutional sign-in and an access-request route. Public framework descriptions do not establish unrestricted source or executable redistribution; retain the chosen product’s terms.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `spark` as the `model_id` in a genuine Spark run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native Spark execution and an end-to-end Spark adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [CSIRO Spark overview](https://www.csiro.au/en/research/technology-space/ai/spark)
- [Spark Research access](https://sparkresearch.sparkweb.io/)
- [2015 author manuscript](https://inria.hal.science/hal-01328559)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
