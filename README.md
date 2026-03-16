# GS1-like Web Ontology (Subset)

This folder contains a *subset* of a GS1-style ontology encoded as JSON-LD files, structured to show class hierarchies and properties similar to https://github.com/GS1-Switzerland/WebOntology.

## Structure
- `classes/` — class files organized in nested folders per hierarchy
- `properties/` — GS1-like property definitions
- `index.jsonld` — single-file `@graph` containing all classes and properties for quick loading

## Namespaces
- `gs1:` → `https://gs1.org/voc/`
- `rdfs:` → `http://www.w3.org/2000/01/rdf-schema#`
- `skos:` → `http://www.w3.org/2004/02/skos/core#`
- `schema:` → `http://schema.org/`

> Note: This is not the full GS1 ontology and is intended for testing/demo purposes.
# jsonld-examples
