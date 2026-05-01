# Diagram Index

This file is the map of the visual material in the repository.

## How to use this page

- Open any `.excalidraw` file in `diagrams/` for the editable source.
- Use the Mermaid diagrams below to understand how the documents and diagrams hang together.

## Repository structure

```mermaid
flowchart TD
    R[README.md\nroot index] --> D[docs/\nnarrative docs]
    R --> M[diagrams.md\ndiagram index]
    R --> X[diagrams/\nExcalidraw source files]

    D --> I[index.md]
    D --> A[architecture_philosophy.md]
    D --> C[coupling.md]
    D --> T[terms.md]
    D --> V[views.md]
```

## Conceptual map

```mermaid
flowchart TD
    C[coupling.md\nbuilding vs knowing] --> A[architecture_philosophy.md\nviews / framework / system]
    A --> V[views.md\narchitectural view types]
    A --> T[terms.md\nglossary of properties]
    V --> X1[system-properties-views.excalidraw]
    V --> X2[view-coverage-matrix.excalidraw]
    T --> X3[dual-pair-web.excalidraw]
    T --> X4[property-tradeoff-tension-map.excalidraw]
```

## Diagram relationships

```mermaid
flowchart LR
    SPV[system-properties-views.excalidraw]
    AL[abstraction-ladder-property-lifecycle.excalidraw]
    VCM[view-coverage-matrix.excalidraw]
    DPW[dual-pair-web.excalidraw]
    GDS[gds-overlay-grid.excalidraw]
    PTM[property-tradeoff-tension-map.excalidraw]

    SPV --> VCM
    SPV --> DPW
    SPV --> GDS
    SPV --> PTM
    AL --> VCM
    AL --> SPV
    DPW --> PTM
    GDS --> VCM
```

## Diagram catalog

| File | Purpose |
|---|---|
| [`system-properties-views.excalidraw`](diagrams/system-properties-views.excalidraw) | Property groups mapped to architectural views |
| [`abstraction-ladder-property-lifecycle.excalidraw`](diagrams/abstraction-ladder-property-lifecycle.excalidraw) | When properties become decidable across abstraction layers |
| [`view-coverage-matrix.excalidraw`](diagrams/view-coverage-matrix.excalidraw) | Coverage of property groups across view types |
| [`dual-pair-web.excalidraw`](diagrams/dual-pair-web.excalidraw) | Dual relationships and cross-domain cousins |
| [`gds-overlay-grid.excalidraw`](diagrams/gds-overlay-grid.excalidraw) | Architectural views overlaid with GDS primitives |
| [`property-tradeoff-tension-map.excalidraw`](diagrams/property-tradeoff-tension-map.excalidraw) | Structural tensions and property tradeoffs |

## Reading path

1. [architecture_philosophy.md](docs/architecture_philosophy.md)
2. [views.md](docs/views.md)
3. [terms.md](docs/terms.md)
4. Inspect the diagrams, starting with `system-properties-views.excalidraw`
5. Return to [coupling.md](docs/coupling.md) for the narrative framing

## Notes

The Mermaid diagrams are intentionally high-level. They are not a replacement for the Excalidraw source; they exist to make the repository easier to navigate.
