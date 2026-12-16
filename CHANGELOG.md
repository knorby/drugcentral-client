# Changelog

## 0.2.1

### Patch Changes

- 42e75ad: Internal maintenance release: update development dependencies to clear the semver audit advisory, update CI actions and pre-commit hooks, and align formatting with Biome 2.6.11.

## 0.2.0

### Minor Changes

- 54d8ae9: Resolve external identifiers by exact value and support every DrugCentral
  crosswalk vocabulary, including PubChem, ChEMBL, UMLS, KEGG, INN, IUPHAR,
  ChEBI, and Inxight. UNII values remain case-insensitive, source identifier
  spellings are preserved, and `cd_id` is no longer documented as a PubChem ID.

## 0.1.1

### Patch Changes

- 47204a8: Refresh development dependencies, require 100% test coverage, upload coverage to Codecov in CI, and add README status badges.

## 0.1.0

### Minor Changes

- c602063: Initial release: fully-typed, zero-dependency universal TypeScript client for the DrugCentral DRS API.

  - Complete typed resource coverage (structures, synonyms, identifiers, id types, products, ATC, drug classes, struct2atc/struct2obprod, OMOP relationships, FAERS incl. male/female strata, act_table_full, target metadata cluster) with list/getAll pagination that handles the upstream unhonored-limit quirk, plus raw CSV/TSV exportText where offered.
  - Guided domain layer with provenance envelopes: searchStructuresByName (ambiguity preserved), resolveIdentifier/resolveByRxcui/resolveByUnii (validated vocabularies; NDC resolution documented-unsupported), getStructureProfile, getConditionRelationships/getIndications/getOffLabelUses/getContraindications (exact-label filtering; upstream substring trap avoided), getFaersSignals (population-stamped signals, never incidence), getTargetActivity (drug-target, not DDI).
  - Typed error taxonomy incl. DrugCentralNotFoundError for the no-match-as-404 behavior and DrugCentralInvalidResponseError for transient non-JSON bodies; opt-in bounded 5xx retry; injectable fetch; consumer-abort passthrough.
  - Live fixture capture + OpenAPI snapshot, shape-snapshot drift tooling (drift:check/drift:capture), deterministic offline tests, and opt-in live smoke tests (test:live).
  - Consumer-feedback refinements: named root exports for all record types, removal of the permanently empty `StructureProfile.drugClasses` field, and client-side `limit` options with labeled truncation on relationship getters.
  - Documented and tested guided no-match 404 normalization, prominent API-host stability guidance, and release gates for version metadata and package contents.

<!-- Changesets generates entries below this line. Do not edit manually. -->
